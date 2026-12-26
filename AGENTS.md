# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- This library is planned. Its place in the order of work, and its design, are in [the plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md).
- Its one job: WebSockets. Anything else belongs in another library.
- It may be built on `axum-core`, `rattle-gzip`, and nothing else.
- When the first code lands, update `README.md`, and [the features](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) in `rattle-framework`.
