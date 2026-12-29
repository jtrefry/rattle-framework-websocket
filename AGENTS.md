# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: WebSockets. Anything else belongs in another library.
- It may be built on `axum-core`, `rattle-framework-gzip`, and what `axum-core` is built on. Only the example and the tests in `tests/` may use `axum`.
- A stranger is on the other end. Every new thing that a peer can send needs a limit, and a test that goes past it.
- **After a write that failed, write nothing more. Close the connection.** Part of the message may have gone out, and the next one would end up inside it.
- The numbers of the frame types are those of the standard. The contracts of `OpCode` say so, and that every other number is refused.
- `README.md` shows `examples/letters.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
