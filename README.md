# Shadab Ahmed

B.Tech student in Artificial Intelligence and Data Science, graduating in 2027. I work mostly in Python and SQL, and I'm interested in what has to surround a language model before it can be trusted with real data.

**I'm looking for an internship in AI/ML, data science or software development.**

## Krew.sh

**[github.com/KrewSh/Krew.Sh](https://github.com/KrewSh/Krew.Sh)** · co-developed with [Vibhor Joshi](https://github.com/vibhorrrrr) · Python, FastAPI, PostgreSQL, React, TypeScript

A bakery operations platform with an AI ordering agent. Customers order in plain language, but the model can only *propose* an order. Separate code checks it, the customer confirms it, and a verifier re-reads the saved order from the database.

<a href="https://github.com/KrewSh/Krew.Sh"><img src="https://raw.githubusercontent.com/KrewSh/Krew.Sh/main/docs/screenshots/03-order-desk-order-slip.png" alt="Krew.sh Order Desk: an order slip waiting for the customer to confirm or decline" width="100%"></a>

<sub>An order waiting for confirmation. Captured with the project's rule-based test provider, not a live LLM.</sub>

Vibhor built the original prototype, including the agent loop, controller, verifier and evaluation engine, and later refined the interface. My work turned it into a tool for running the bakery:

- **Operations:** order fulfilment, ingredient stock and production planning, from the database tables to the React screens.
- **Data integrity:** row-locked cancellation and production, so two simultaneous requests can't return or use the same stock twice.
- **LLM reliability:** request limits for the Gemini API and clear errors when a call fails.
- **Testing:** grew the backend suite from 22 to 144 tests and added a regression baseline for the 15-scenario evaluation.

### A bug worth reading about

At 3:55 PM in India, the app would still accept a 3:00 PM pickup. Slots were stored and compared as if the bakery ran on UTC, so a time that had passed locally still looked like the future.

I gave the app a single bakery clock and now check the pickup time twice: when the agent proposes the order and again when it is saved, under a row lock. That way, an old confirmation can't book a slot that has already started. Nine tests with a frozen clock cover it.

[The fix](https://github.com/KrewSh/Krew.Sh/commit/45be5f0) · [The tests](https://github.com/KrewSh/Krew.Sh/blob/main/backend/tests/test_pickup_time.py)

### Where to look in the code

| If you're interested in | Start with |
|---|---|
| Transactions and row locking | [`bakery.py`](https://github.com/KrewSh/Krew.Sh/blob/main/backend/app/services/bakery.py) |
| Concurrency tests | [`test_cancellation.py`](https://github.com/KrewSh/Krew.Sh/blob/main/backend/tests/test_cancellation.py) |
| Handling LLM limits and failures | [`test_llm_safeguards.py`](https://github.com/KrewSh/Krew.Sh/blob/main/backend/tests/test_llm_safeguards.py) |

## Skills

- **Used in Krew.sh:** Python, SQL, TypeScript, FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, pytest, Docker, Git
- **AI:** LLM tool calling with the Gemini API, AI agents, scenario-based evaluation
- **Studying in my degree:** machine learning, data analysis, data science

**Certification:** Oracle Agentic AI Certified Foundations Associate (2026)
