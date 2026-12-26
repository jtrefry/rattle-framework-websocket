<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-websocket: Live messages, both ways. Typed, capped, and compressed. The picture is of Tidecaller, a sea green rattlesnake on a tropical beach.">
</p>

<h1 align="center">rattle-websocket</h1>

<p align="center">
  <b>WebSockets for <a href="https://github.com/anthropics/rattle">Rattle</a>, with messages of your own types.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-websocket/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-websocket/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-it-does-for-you">What it does for you</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Say what the browser sends and what the server answers, as two types. Whatever does not fit is refused before your code sees it, and so is a message that is too big or a sender that is too fast.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::process::ExitCode;

use axum::json::{FromJson, Schema, ToJson};
use axum::{routes, Answered, HttpError, ServeConfig};
use websocket::WebSocketUpgrade;

/// What the browser sends.
#[derive(FromJson, Schema)]
struct Say {
    text: String,
}

/// What the server answers.
#[derive(ToJson, Schema)]
struct Heard {
    letters: usize,
}

fn live(upgrade: WebSocketUpgrade<Say, Heard>) -> Result<Answered, HttpError> {
    // Until `accept`, the handler can still refuse with a normal answer.
    let mut socket = upgrade.accept()?;
    while let Some(said) = socket.receive() {
        let letters = said.text.chars().filter(|letter| letter.is_alphabetic()).count();
        if socket.send_json(&Heard { letters }).is_err() {
            break;
        }
    }
    Ok(Answered)
}

struct App;

routes! { App { GET "/live" public => live } }

fn main() -> ExitCode {
    axum::exit(axum::run(App, ([127, 0, 0, 1], 8080).into(), ServeConfig::new()))
}
```

A handler is a plain function, and the socket closes when it returns. Send `{"text":"hello"}` and it answers `{"letters":5}`. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `WebSocketUpgrade<Takes, Sends>` | The request to open a socket. Refuse it, or `accept` it. Without types, messages are text and bytes |
| `receive`, `send_json` | Messages as your types |
| `recv`, `send` | A `Message` as it came: text, bytes, or a close |
| `sender()` | A `WebSocketSender`, which can be cloned and used from any thread |
| `max_message_size`, `rate_limit` | Other limits than the usual ones |
| `compress` | Messages packed with help from the ones before them |
| `frame` | Single frames, such as for a client in a test |

## What it does for you

- **Another site cannot open your sockets.** A browser that comes from another site's page gets `403`, and a plain request gets `426`.
- **A message of the wrong type closes the socket.** Your code never sees it.
- **Big messages are refused.** The limit is 64 KiB, and it counts what a compressed message unpacks to.
- **Floods are refused.** A peer may send 50 frames a second on average, with bursts of 100.
- **Quiet sockets end.** One that sends nothing for `ServeConfig::websocket_idle`, 60 seconds unless you change it, is closed. So a client should send something more often than that.
- **The types are documented.** They are in the app's list of routes, so [rattle-web](https://github.com/jtrefry/rattle-web) can write a typed client for the browser.

**Do not compress a socket that carries a secret along with text that a stranger chose**, because the size of a message can then give the secret away. It is off until you call `compress`, and takes about 450 KB for each socket. For live updates that repeat most of the last one, it can cut the traffic to a few percent.

Each open socket holds a thread, and counts toward `max_connections`. Stopping the server does not wait for open sockets.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add websocket
```

In any other, add this to `MODULE.bazel`, and `@rattle_websocket//:websocket` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_websocket")
local_path_override(
    module_name = "rattle_websocket",
    path = "../rattle-websocket",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-http`, `rattle-json`, `rattle-gzip` and `rattle-axum` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Every move that a player makes, and every update they get back, travels over this WebSocket code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No TLS.** Put a proxy such as Caddy in front, so browsers can use `wss://`.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on `axum-core`, which is in [rattle-axum](https://github.com/jtrefry/rattle-axum), and on [rattle-gzip](https://github.com/jtrefry/rattle-gzip). [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Tidecaller. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
