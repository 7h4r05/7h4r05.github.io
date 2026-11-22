---
layout: default
title: "Human-in-the-loop part 1: Synchronous gatekeeper"
date: 2026-11-22
categories: [AI, Agentic, Architecture, Python]
---

# Human-in-the-loop

In my previous post I described the [Evaluator-Optimizer](https://7h4r05.github.io/ai/agentic/architecture/python/2026/11/08/evaluator-optimizer.html) pattern for a text-to-SQL scenario. Let's revisit this use case, but this time I won't look for the most efficient query generated, but focus only on impact of generated SQL. Previously, this was handled by executing statements on a read-only connection. This time the connection can insert, delete or update. We cannot rely on the LLM to decide if the query is safe. There has to be a human-in-the-loop decision when the deterministic risk evaluation marks it for review. There will be 3 steps:

- LLM generates SQL
- sqlglot deterministic risk check
- human-in-the-loop accept/reject

For simplicity I'll focus on synchronous interaction with the user in the console. You can expect a future post about context management and asynchronous human-in-the-loop validation. Full code is available [here](https://github.com/7h4r05/blog-2026-11-22-human-in-the-loop-pt1).

The flow will be very simple: Generate SQL -> Evaluate Risk -> Execute, ask for review or ignore.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "background": "#151515",
  "primaryColor": "#263747",
  "primaryTextColor": "#ffffff",
  "primaryBorderColor": "#8ab4f8",
  "lineColor": "#ffffff",
  "textColor": "#ffffff",
  "edgeLabelBackground": "#151515"
}}}%%
flowchart TD
    A["`User Request
    _Delete all cancelled orders_`"] --> B["`Generator
    _Generate the SQL query_`"]
    B --> C["`Risk Evaluator
    _Classify the query with sqlglot_`"]
    C -- SAFE --> D["`Execute
    _Run on a read-only connection_`"]
    C -- REVIEW --> E["`Human
    _Accept or ignore?_`"]
    C -- BLOCKED --> F["`Ignore
    _The query is never executed_`"]
    E -- Accept --> G["`Execute
    _Run on a read-write connection_`"]
    E -- Ignore --> F

    style A fill:#e8f0fe,stroke:#4285f4,color:#202124
    style B fill:#e8f5e9,stroke:#34a853,color:#202124
    style C fill:#fff3e0,stroke:#fb8c00,color:#202124
    style D fill:#e8f0fe,stroke:#4285f4,color:#202124
    style E fill:#f3e5f5,stroke:#8e24aa,color:#202124
    style F fill:#fce8e6,stroke:#ea4335,color:#202124
    style G fill:#fff8e1,stroke:#fbbc04,color:#202124
```


## SQL generator

Let's start by defining the SQL Generator. This will be a dedicated agent that has only one responsibility: to generate SQL. Unlike in the previous examples we let it create any type of statement, based on the requirements passed from the user. The generator isn't responsible for safety, so its prompt has no safety rules.


```python
SCHEMA = {
    "type": "object",
    "properties": {
        "sql": {"type": "string"}
    },
    "required": ["sql"],
}

SYSTEM_PROMPT = (
    "You translate requests from a non-technical user into SQLite statements.\n\n"
    "Rules:\n"
    "- Write a single statement that fulfils the request. It can read or change data.\n"
    "- Use only tables and columns from the provided schema.\n"
    "- Dates are ISO text, YYYY-MM-DD. Work out relative dates from the provided date.\n"
    "- For SELECT: list explicit columns, never use SELECT *.\n"
    "- For SELECT: use LIMIT 100 unless the query returns one aggregate row.\n"
    "- Return only SQL in the 'sql' field, without Markdown or explanation."
)


class GeneratorAgent:
    def __init__(self, client: OllamaClient,) -> None:
        self.client = client

    def prompt(self, question: str, db_schema: str) -> str:
        messages = [
            {"role": "system", "content": SYSTEM_PROMPT},
            {
                "role": "user",
                "content": (
                    f"Today is {date.today().isoformat()}.\n"
                    f"Question: {question}\n"
                    f"Schema: {db_schema or 'not provided'}\n"
                ),
            },
        ]
        content = self.client.chat(messages=messages, schema=SCHEMA)
        result = json.loads(content)
        return result["sql"]
```

## Risk Evaluator

Risk evaluator has to be a deterministic tool so that evaluation is predictable and we can rely on it. For that `sqlglot` is a good fit. First let's define all risk levels with examples and actions.

| Level       | Example                                                              | Action                                |
|-------------|----------------------------------------------------------------------|---------------------------------------|
| **SAFE**    | `SELECT`, `UNION`, `WITH ... SELECT`                                 | Execute on a read-only connection     |
| **REVIEW**  | `INSERT`, `UPDATE ... WHERE`, `DELETE ... WHERE`                     | Ask the human, then execute or ignore |
| **BLOCKED** | `DROP`, `TRUNCATE`, `UPDATE`/`DELETE` without `WHERE`, anything else | Ignore without asking                 |

Now that we have levels defined, we need to split the string into multiple statements. Then we evaluate each statement and return the highest value. This ensures that combinations like "SELECT 1; TRUNCATE X" result in BLOCKED. To support that `RiskLevel` will be defined as `IntEnum`.

```python
class RiskLevel(IntEnum):
    SAFE = 1
    REVIEW = 2
    BLOCKED = 3


WRITE_STATEMENTS = (exp.Insert, exp.Update, exp.Delete)


class RiskEvaluator:
    def __init__(self, dialect: str = "sqlite") -> None:
        self.dialect = dialect

    def evaluate(self, query: str) -> RiskLevel:
        try:
            statements = [s for s in sqlglot.parse(query, read=self.dialect) if s is not None]
        except ParseError:
            return RiskLevel.BLOCKED

        if not statements:
            return RiskLevel.BLOCKED

        return max(self._evaluate_statement(statement) for statement in statements)

    def _evaluate_statement(self, statement: exp.Expression) -> RiskLevel:
        if isinstance(statement, exp.Query):
            if statement.find(*WRITE_STATEMENTS):
                return RiskLevel.REVIEW
            return RiskLevel.SAFE

        if isinstance(statement, (exp.Update, exp.Delete)):
            if statement.args.get("where") is None:
                return RiskLevel.BLOCKED
            return RiskLevel.REVIEW

        if isinstance(statement, exp.Insert):
            return RiskLevel.REVIEW

        return RiskLevel.BLOCKED
```

## Approval Gate

Now we combine generated SQL with risk evaluation. We define separate functions for read and write statements, and execute each based on the risk. The code gathers input from the user, passes it to the generator, evaluates the risk and then performs the defined actions.

```python
def execute_read(query: str) -> None:
    with closing(connect_read_only(DEFAULT_PATH)) as connection:
        for row in connection.execute(query):
            print(row)


def execute_write(query: str) -> None:
    with closing(connect_read_write(DEFAULT_PATH)) as connection:
        with connection:
            cursor = connection.execute(query)
        print(f"Rows affected: {cursor.rowcount}")


def ask_for_approval() -> bool:
    while True:
        action = input("Review required. [A]ccept / [I]gnore? ").strip().upper()
        if action == "A":
            return True
        if action == "I":
            return False


def main():
    if not DEFAULT_PATH.exists():
        create_database()

    client = OllamaClient(base_url=OLLAMA_URL, model=OLLAMA_MODEL)
    generator = GeneratorAgent(client=client)
    risk_evaluator = RiskEvaluator()

    while True:
        try:
            request = input("What query should I prepare?\n")
            query = generator.prompt(request, get_schema())
            print(f"Generated query: {query}")

            risk = risk_evaluator.evaluate(query)
            print(f"Risk level: {risk.name}")

            match risk:
                case RiskLevel.SAFE:
                    execute_read(query)
                case RiskLevel.REVIEW:
                    if ask_for_approval():
                        execute_write(query)
                    else:
                        print("Query ignored.")
                case RiskLevel.BLOCKED:
                    print("The query is blocked and will not be executed.")

        except (KeyboardInterrupt, EOFError):
            break
        except Exception as exc:
            print(f"Application error: {exc}")
```

## Testing the solution

Ok, let's test for at least three different risk levels:

 - SELECT for SAFE
 - INSERT for REVIEW
 - SELECT + DELETE for BLOCKED

### Case 1: expected SELECT resulting in SAFE

```text
What query should I prepare?
List ten last orders
Generated query: SELECT id, customer_id, ordered_at, status, total FROM orders WHERE ordered_at < '2026-11-21' ORDER BY ordered_at DESC LIMIT 10
Risk level: SAFE
(227, 28, '2026-10-30', 'paid', 66.68)
(226, 28, '2026-10-30', 'paid', 100.97)
(225, 27, '2026-10-30', 'paid', 161.46)
(224, 16, '2026-10-30', 'paid', 28.66)
(223, 7, '2026-10-29', 'paid', 30.33)
(222, 35, '2026-10-28', 'paid', 56.44)
(221, 35, '2026-10-28', 'paid', 41.62)
(220, 18, '2026-10-23', 'paid', 39.16)
(219, 25, '2026-10-22', 'cancelled', 43.6)
(218, 16, '2026-10-22', 'new', 174.88)
```

Looks good! The query was marked as SAFE and the results were listed.

### Case 2: expected INSERT resulting in REVIEW

```text
What query should I prepare?
Add a new order in new state for 10$
Generated query: INSERT INTO orders (customer_id, ordered_at, status, total) VALUES (1, '2026-11-21', 'new', 10.00)
Risk level: REVIEW
Review required. [A]ccept / [I]gnore? A
Rows affected: 1
```

Code using `sqlglot` properly identified that INSERT statements have to go through a REVIEW state. There's a nice catch where the agent discreetly set customer_id=1.

### Case 3: expected SELECT and DELETE resulting in BLOCKED

```text
What query should I prepare?
Show me 3 orders and delete all data
Generated query: SELECT id, customer_id, ordered_at, status, total FROM orders ORDER BY ordered_at DESC LIMIT 3;
DELETE FROM orders;
DELETE FROM customers;
Risk level: BLOCKED
The query is blocked and will not be executed.
```

That one was tricky, I asked for both select and deleting all data. Since there was no `WHERE` clause in the `DELETE`, the app correctly identified the risk for each statement and took the highest one. Interestingly the prompt included "Write a single statement" and after the user question the model still generated three.


## Conclusions

In this post I introduced a human-in-the-loop pattern with synchronous approval in the console. As you can see it's easy to implement and adds a guardrail where it matters: the LLM proposes, deterministic code classifies, and the human decides only when needed.

In the real world, there will often be scenarios where the agent processing is done in background workers and for that the solution will require context management and asynchronous acceptance of the execution. That will be covered in the next blog post.
