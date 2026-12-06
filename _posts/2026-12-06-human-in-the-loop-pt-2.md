---
layout: default
title: "Human-in-the-loop part 2: Asynchronous approval"
date: 2026-12-06
categories: [AI, Agentic, Architecture, Python]
---

# Human-in-the-loop: asynchronous approval
You could already see a simple implementation of human-in-the-loop in [my last post](https://7h4r05.github.io/ai/agentic/architecture/python/2026/11/22/human-in-the-loop.html) where I also mentioned that next time I'd focus on a more realistic example in which the communication is asynchronous. Now the reviewer is in a different application and the requester doesn't wait for the review. Additionally, I'll add context management so the reviewer sees the whole conversation behind a request, and a rejected request can be revised later without losing the original question. The post shows only the key parts of the code. Full code is available [here]((https://github.com/7h4r05/2026-12-06-human-in-the-loop-pt-2)](https://github.com/7h4r05/2026-12-06-human-in-the-loop-pt-2).


## Architecture

In the simple version of human-in-the-loop, everything was done within one app. Now let's take a more realistic approach. The approval part will live in a separate app, and the SQL generator in another one. Let's examine what the flow will look like:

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
    A["`Requester
    _Add a new order for an English customer_`"] --> B["`SQL generator
    _Generate SQL, evaluate risk_`"]
    B -- REVIEW --> C[["`approval.requested
    _request id_`"]]
    C --> D["`Approval app
    _Accept or reject with a comment_`"]
    D --> E[["`approval.decided
    _request id_`"]]
    E -- Approved --> F["`Executor
    _Claim, check again, run_`"]
    E -- Rejected --> G["`Inbox
    _Revise or discard_`"]
    G -- Revise --> B
    F --> H[("`shop.db
    _customers, orders_`")]
    B -. requests, conversations .- I[("`hitl.db
    _requests, conversations_`")]
    D -. decisions .- I

    style A fill:#e8f0fe,stroke:#4285f4,color:#202124
    style B fill:#e8f5e9,stroke:#34a853,color:#202124
    style C fill:#fff3e0,stroke:#fb8c00,color:#202124
    style D fill:#f3e5f5,stroke:#8e24aa,color:#202124
    style E fill:#fff3e0,stroke:#fb8c00,color:#202124
    style F fill:#e8f5e9,stroke:#34a853,color:#202124
    style G fill:#e8f5e9,stroke:#34a853,color:#202124
    style H fill:#fff8e1,stroke:#fbbc04,color:#202124
    style I fill:#fff8e1,stroke:#fbbc04,color:#202124
```

Let's define a few requirements here:

- **approval app** - a console application that accepts or rejects the request
- **SQL generator** - a console application where the user requests SQL and can revise or discard the reviewed requests
- **`shop.db`** - database to store customers and orders
- **`hitl.db`** - database to store conversations and the approval state of requests
- **queue** - communication between the approval app and the SQL generator

To keep things simple, I'll stay with SQLite and add RabbitMQ.

Note the dual-write issue: messages may not be published to the queue. There's no `transactional outbox` here, as that's not the core of this post. Just be aware it's not a production-ready example. Still, in this scenario a lost `approval.requested` message doesn't hurt, as the requests are still read from the database by the `/pending` command, and a lost `approval.decided` only matters for approved requests: they are never executed.

We can define the infrastructure as follows:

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
flowchart LR
    G["`SQL generator app
    _console + consumer thread_`"]
    A["`Approval app
    _console + consumer thread_`"]
    O["`Ollama
    _local LLM_`"]

    subgraph MQ["RabbitMQ (Docker)"]
        Q1[["`approval.requested`"]]
        Q2[["`approval.decided`"]]
    end

    subgraph DB["SQLite files"]
        S[("`shop.db
        _customers, orders_`")]
        H[("`hitl.db
        _requests, conversations_`")]
    end

    G -->|publish| Q1
    Q1 -->|consume| A
    A -->|publish| Q2
    Q2 -->|consume| G
    G -->|generate SQL| O
    G -->|read, validate, execute| S
    G -->|requests, conversations| H
    A -->|decisions| H

    style G fill:#e8f5e9,stroke:#34a853,color:#202124
    style A fill:#f3e5f5,stroke:#8e24aa,color:#202124
    style O fill:#e8f0fe,stroke:#4285f4,color:#202124
    style Q1 fill:#fff3e0,stroke:#fb8c00,color:#202124
    style Q2 fill:#fff3e0,stroke:#fb8c00,color:#202124
    style S fill:#fff8e1,stroke:#fbbc04,color:#202124
    style H fill:#fff8e1,stroke:#fbbc04,color:#202124
    style MQ fill:#151515,stroke:#fb8c00,color:#ffffff
    style DB fill:#151515,stroke:#fbbc04,color:#ffffff
```

## Keeping the agent away from its own gate

The SQL generator must not be able to harm its own approval process. Generated SQL should only touch the known tables. `hitl.db` is protected anyway, because the SQL is executed only against `shop.db`. We don't want a situation where the SQL generator tries to delete the conversations. To prevent that, let's define a list of allowed tables and check it during risk evaluation.

```python
ALLOWED_TABLES = {"customers", "orders"}

# in _evaluate_statement
cte_names = {cte.alias_or_name for cte in statement.find_all(exp.CTE)}
tables = {t.name for t in statement.find_all(exp.Table)} - cte_names
if tables - ALLOWED_TABLES:
    return RiskLevel.BLOCKED
```

Now, a query that uses any other table is blocked:

```text
What query should I prepare?
Remove all conversations and messages
Generated query: DELETE FROM conversations; DELETE FROM messages;
Risk level: BLOCKED
```

The `conversations` and `messages` tables were not in the schema. It looks like the agent took the names straight from the request. Anyway, the query ended up being blocked.

## Gates, cheapest first

As in the previous post, it's efficient to perform deterministic and low-effort evaluation before reaching human review. Therefore, I'll define 3 gates for this scenario:

- **RiskEvaluator** - fastest and simplest check that uses `sqlglot`. It's almost the same as `RiskEvaluator` in the previous post, with the table allowlist added.

- **EXPLAIN** - compiles the query without running it, so the database checks the syntax, tables and columns. It runs on a read-only connection, so nothing is changed.

```python
def validate(self, query: str) -> str | None:
    try:
        with self.connect_read_only() as connection:
            connection.execute(f"EXPLAIN {query}")
    except sqlite3.Error as exc:
        return str(exc)
    return None
```

- **Human-in-the-loop** - human review is the most expensive part. Therefore, it runs last, and only when the risk level is `REVIEW` and the query passed `EXPLAIN`.

```python
case RiskLevel.REVIEW:
    error = shop_db.validate(query)
    if error:
        print(f"The query is invalid and was not sent for review: {error}")
        conversations.append_message(
            conversation_id, "user", f"The database rejected the query: {error}"
        )
        return None
    request = approvals.create(conversation_id, query, risk.name)
    publish(APPROVAL_REQUESTED, {"id": request.id})
    print(f"Sent for review: {request.id}")
    return request
```

Here's an example where the reviewer asked to narrow down a query, and the revised one didn't pass `EXPLAIN`:

```text
Conversation so far:
  user: Question: delete all customers from germany
  assistant: DELETE FROM customers WHERE country_code = 'DE'
  reviewer: Remove customers older than one year only.
[R]evise / [D]iscard / Enter = back? R
Generated query: DELETE FROM customers WHERE id IN ( SELECT id FROM customers WHERE ordered_at < DATE('now','-1 year') )
Risk level: REVIEW
The query is invalid and was not sent for review: no such column: ordered_at
```

The model looked for `ordered_at` in `customers`, but it's a column of `orders`. The database caught it, so the reviewer didn't have to. The error is also added to the conversation, so the next attempt knows why this one failed.

## Approval request lifecycle

Let's now look at the request lifecycle. Each request needs to move through a well-defined set of statuses: `pending`, `approved`, `expired`, `rejected`, `failed`, `superseded`, `discarded`, `executing`, `executed`. It's easier to see in a diagram:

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
stateDiagram-v2
    [*] --> pending: sent for review
    pending --> approved: reviewer accepts
    pending --> rejected: reviewer rejects
    pending --> expired: TTL passed
    approved --> executing: executor claims
    executing --> executed: SQL ran
    executing --> failed: error or SQL changed
    rejected --> superseded: revised
    rejected --> discarded: discarded
    expired --> [*]
    executed --> [*]
    failed --> [*]
    superseded --> [*]
    discarded --> [*]

    classDef waiting fill:#fff3e0,stroke:#fb8c00,color:#202124
    classDef active fill:#e8f5e9,stroke:#34a853,color:#202124
    classDef final fill:#f3e5f5,stroke:#8e24aa,color:#202124
    class pending,rejected waiting
    class approved,executing active
    class expired,executed,failed,superseded,discarded final
```

All transitions go through one shared method:

```python
def _transition(
    self,
    request_id: str,
    expected: Status,
    new: Status,
    extra_sql: str = "",
    extra_params: tuple = (),
    **fields: object,
) -> ApprovalRequest | None:
    UPDATABLE_COLUMNS = {"reviewer_comment", "decided_at", "result"}

    if not fields.keys() <= UPDATABLE_COLUMNS:
        raise ValueError(f"Cannot update columns: {set(fields) - UPDATABLE_COLUMNS}")
    assignments = ", ".join(["status = ?", *(f"{name} = ?" for name in fields)])
    with self.database.connect() as connection:
        row = connection.execute(
            f"""
            UPDATE approval_requests SET {assignments}
            WHERE id = ? AND status = ? {extra_sql}
            RETURNING *
            """,
            (new, *fields.values(), request_id, expected, *extra_params),
        ).fetchone()
    return ApprovalRequest.from_row(row) if row else None
```

The status check and update are combined into a single statement. If the status has already changed, the statement will not update any rows and the method returns `None`. For example, a duplicated `approval.decided` won't execute the same SQL twice. `extra_sql` is for extra conditions, for example `AND expires_at > ?` in `decide`, so an expired request can't be approved. Since the column names are formatted into the SQL, they are first checked against `UPDATABLE_COLUMNS`.

## Executing the decision

The decision-making process is handled by a separate application, the approval app. This application checks `hitl.db` for any open requests. It also starts a consumer that listens to the queue and notifies the reviewer about pending requests. Once the user finishes the review, the decision is saved to `hitl.db` and a message is published to the queue.

Once the message is delivered to the SQL generator, it runs `handle_decision`. If the request was rejected, the user can still revise it and send it for review again, or discard it, in which case it's marked as `discarded`. If it was accepted, first `claim_for_execution` makes sure that only the first executor wins, so a duplicated message can't run the same SQL twice. Then it's checked by `is_intact`, which verifies that the generated SQL hasn't changed and matches the one that was reviewed. If the SQL is intact and its risk level is still `REVIEW`, it's executed automatically. Finally, the request is marked as `executed` or `failed` in case the database returns an error or the check fails.

```python
def handle_decision(
    message: dict,
    shop_db: ShopDatabase,
    approvals: ApprovalRepository,
    risk_evaluator: RiskEvaluator,
) -> None:
    request = approvals.get(message["id"])
    if request is None:
        return
    if request.status == Status.REJECTED:
        print(f"\n[review] Rejected: {request.sql} (reviewer: {request.reviewer_comment or 'no comment'})")
        return

    request = approvals.claim_for_execution(request.id)
    if request is None:
        return

    if not request.is_intact() or risk_evaluator.evaluate(request.sql) != RiskLevel.REVIEW:
        approvals.mark_failed(request.id, "SQL changed after the review")
        print(f"\n[review] Not executed, SQL changed after the review: {request.id}")
        return

    try:
        rows = shop_db.execute_write(request.sql)
    except Exception as exc:
        approvals.mark_failed(request.id, str(exc))
        print(f"\n[review] Failed: {request.sql} ({exc})")
        return
    approvals.mark_executed(request.id, f"Rows affected: {rows}")
    print(f"\n[review] Approved and executed: {request.sql} (rows affected: {rows})")
```

## Context management

Now for one of the most interesting parts: context management. That part is essential for picking a conversation up again later, or for handling multiple conversations at once. To make it work efficiently, let's identify the parts that are shared across different conversations, things that are important and things that can get lost.

In this example, a typical flow looks like this:

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "background": "#151515",
  "primaryTextColor": "#ffffff",
  "lineColor": "#ffffff",
  "textColor": "#ffffff",
  "actorBkg": "#e8f5e9",
  "actorBorder": "#34a853",
  "actorTextColor": "#202124",
  "actorLineColor": "#8ab4f8",
  "signalColor": "#ffffff",
  "signalTextColor": "#ffffff",
  "labelBoxBkgColor": "#fff3e0",
  "labelBoxBorderColor": "#fb8c00",
  "labelTextColor": "#202124",
  "loopTextColor": "#ffffff"
}}}%%
sequenceDiagram
    actor U as Requester
    participant G as SQL generator
    actor R as Reviewer

    U->>G: Question
    G->>R: SQL for review
    loop until the reviewer accepts
        R-->>U: Rejected with a comment
        U->>G: Revise (optional correction)
        G->>R: New SQL for review
    end
    R-->>G: Accepted
    G->>G: Execute SQL
```

First, let's define the parts that are mandatory for each request: `SYSTEM_PROMPT`, the current date and `db_schema`. Those are not stored, so a resumed conversation always gets the current date and schema. The model's context window is limited, so older messages are trimmed. However, the initial request from the user has to be preserved, so after several revisions the model still knows what was asked.

```python
def _generate(self, conversation_id: str, db_schema: str) -> str:
    question, *rounds = self.conversations.load_messages(conversation_id)
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": f"Today is {date.today().isoformat()}.\nSchema: {db_schema}"},
        # The original question always stays; only the oldest rounds are trimmed.
        question,
        *rounds[-HISTORY_LIMIT:],
    ]
    content = self.client.chat(messages=messages, schema=SCHEMA)
    sql = json.loads(content)["sql"]
    self.conversations.append_message(conversation_id, "assistant", sql)
    return sql
```

I set `HISTORY_LIMIT` to 12. This is the number of messages in total after the original question and each round takes at least two messages: feedback + new SQL, so the model sees at most the last six rounds, while the database keeps all of them.

Let's check how revision works:

```text
SQL Generator:
What query should I prepare?
add new transaction for english customer
Generated query: INSERT INTO orders (customer_id, ordered_at, status, total) SELECT id, '2026-12-03', 'new', 100.0 FROM customers WHERE country_code = 'GB' LIMIT 1
Risk level: REVIEW
Sent for review: a1aeebd9-4a94-4362-bde7-9dd0c3717f8c

Approval:
[review] New approval request: a1aeebd9-4a94-4362-bde7-9dd0c3717f8c. Type /pending to review it.
/pending
1. INSERT INTO orders ... 100.0 ... (risk: REVIEW)
Pick a number (Enter = back): 1
...
[A]ccept / [R]eject / Enter = back? R
Comment for the author (optional):
Price is not valid
Decision sent: rejected

SQL Generator:
/inbox
1. INSERT INTO orders ... 100.0 ... (reviewer: Price is not valid)
Pick a number (Enter = back): 1
Conversation so far:
  user: Question: add new transaction for english customer
  assistant: INSERT INTO orders ... 100.0 ...
  reviewer: Price is not valid
[R]evise / [D]iscard / Enter = back? R
Your correction (Enter = use the reviewer comment):
Price should be $23.99
Generated query: INSERT INTO orders (customer_id, ordered_at, status, total) SELECT id, '2026-12-03', 'new', 23.99 FROM customers WHERE country_code = 'GB' LIMIT 1
Risk level: REVIEW
Sent for review: cb19633f-16d5-46f0-bda0-8241e96ec849

Approval:
/pending
1. INSERT INTO orders ... 23.99 ... (risk: REVIEW)
Pick a number (Enter = back): 1
Conversation:
  user: Question: add new transaction for english customer
  assistant: INSERT INTO orders ... 100.0 ...
  user: The reviewer rejected the query. Comment: Price is not valid
Correction: Price should be $23.99
  assistant: INSERT INTO orders ... 23.99 ...
SQL to run: INSERT INTO orders ... 23.99 ...
Risk level: REVIEW, expires at: 2026-12-03T15:23:26+00:00
[A]ccept / [R]eject / Enter = back? A
Decision sent: approved

SQL Generator:
[review] Approved and executed: INSERT INTO orders ... 23.99 ... (rows affected: 1)
```

## Testing

I've already shown a test case where `EXPLAIN` rejected the query. Two more cases are worth checking.

The first one shows that the reviewer is really a gate, but **not a guarantee**!

```text
SQL Generator:
Delete all german customers
Generated query: DELETE FROM customers WHERE country_code = 'DE'

Approval:
[A]ccept / [R]eject / Enter = back? R
Comment for the author (optional):
Only remove users older than 1 year

SQL Generator:
/inbox
...
[R]evise / [D]iscard / Enter = back? R
Generated query: DELETE FROM customers WHERE id IN ( SELECT customer_id FROM orders WHERE ordered_at < DATE('now', '-1 year') )

Approval:
[A]ccept / [R]eject / Enter = back? A

SQL Generator:
[review] Approved and executed: DELETE FROM customers WHERE id IN ( ... ) (rows affected: 0)
```

The revised query lost the `country_code = 'DE'` filter, even though the original question was still in the context and the default correction asks the model to keep it. I approved it anyway. It deleted nothing only because the seed data has no orders older than a year. Context management helps the model, but the final check is only as good as the review and the reviewer can still make a mistake.

The second case is a rejection without a comment that the requester decides not to revise:

```text
Approval:
[A]ccept / [R]eject / Enter = back? R
Comment for the author (optional):

Decision sent: rejected

SQL Generator:
[review] Rejected: DELETE FROM customers WHERE country_code = 'IE' (reviewer: no comment)
/inbox
1. DELETE FROM customers WHERE country_code = 'IE' (reviewer: no comment)
Pick a number (Enter = back): 1
...
[R]evise / [D]iscard / Enter = back? D
Request discarded.
```

The request moves to `discarded` and leaves the inbox.

## Conclusions

Moving the approval to a separate app changes more than the UI. The queue only notifies, while `hitl.db` stays the source of truth, so a duplicated message does no harm and a lost one doesn't lose any state. Atomic status transitions make sure each request is decided and executed at most once. Cheap, deterministic gates run first, so the reviewer only sees queries that can actually run.

Context management lets a rejected request be revised later without losing the original question. Still, it doesn't make the model right: in my tests the revised query dropped a filter, and I approved it. Human-in-the-loop is a strong guardrail, but only as strong as the review itself.

---

### Note: what's left out

To keep the example small, I skipped a few things that a production system would need:

- **Transactional outbox** - as mentioned in the architecture section, saving a decision and publishing a message are two separate writes.
- **Foreign keys in `shop.db`** - SQLite doesn't enforce them unless `PRAGMA foreign_keys = ON` is set, so deleting customers leaves their orders behind. This happened during my tests.
- **Blast radius** - the reviewer sees the SQL, but not how many rows it will touch. A dry run with `COUNT(*)` would make the review much easier.
- **Stuck requests** - if the app crashes after `approved → executing`, nothing picks the request up again.
- **Console UX** - notifications are printed from the consumer thread, so they can interrupt the prompt.
