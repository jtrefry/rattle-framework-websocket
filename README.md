<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-websocket: Live messages, both ways. Checked, limited, compressed. The picture is of Tidecaller, a sea green rattlesnake on a tropical beach.">
</p>

<h1 align="center">rattle-framework-websocket</h1>

<p align="center">
  <b>WebSockets for <a href="https://github.com/anthropics/rattle">Rattle</a>. Every message is checked against your own types.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-websocket/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-websocket/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

A WebSocket is a connection that stays open, so that the server and the browser can send each other messages at any time. You describe the messages with two types: one for what the browser sends, and one for what the server sends. The library checks every message against those types.

Your handler is a normal function. The connection closes when the function returns.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

A WebSocket stays open for a long time, and a stranger controls the other end. They can send huge messages, thousands of messages a second, or data that your code does not expect. The library handles all of that before your code sees anything.

It is separate from the server library so that an app without live updates does not include any WebSocket code.

## An example

This program counts the letters in each message.

```rust
#![dialect(Rust)]
#![never_panics]

use std::process::ExitCode;

use axum::json::{FromJson, Schema, ToJson};
use axum::{routes, Answered, HttpError, ServeConfig};
use websocket::WebSocketUpgrade;

#[derive(FromJson, Schema)]
/// What the browser sends.
struct Say {
    text: String,
}

#[derive(ToJson, Schema)]
/// What the server answers.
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

Send `{"text":"hello"}` and it answers `{"letters":5}`. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `WebSocketUpgrade<Takes, Sends>` | The browser's request to open a WebSocket. Call `accept` to open it, or return an error to refuse it. Without the two types, messages are plain text and bytes |
| `receive`, `send_json` | Receives and sends messages of your types |
| `recv`, `send` | Receives and sends raw messages: text, bytes, or a close |
| `sender()` | Returns a `WebSocketSender`, which other threads can use to send messages |
| `max_message_size`, `rate_limit` | Changes the default limits |
| `compress` | Turns on compression |
| `frame` | Works with single WebSocket frames, for example to write a test client |

## What it protects you from

- **Other websites.** If a page on another site tries to open a WebSocket to your app, it gets a `403` error.
- **Messages of the wrong type.** The connection is closed, and your code never sees the message.
- **Huge messages.** The limit is 64 KiB. For a compressed message, the limit applies to its size after unpacking.
- **Too many messages.** By default a client can send 50 messages a second on average, and up to 100 at once.
- **Connections that nobody uses.** If a client sends nothing for 60 seconds, the connection is closed. Clients should send a short message more often than that. You can change the time with `ServeConfig::websocket_idle`.

## Compression

Compression is off unless you call `compress`. It works best when each message is similar to the one before it. Live updates like that can shrink to a few percent of their size. It uses about 450 KB of memory for each connection.

**Do not turn it on if your messages contain both a secret and text that a stranger can choose.** The stranger could learn the secret by watching how the size of the messages changes.

## Good to know

- Each open WebSocket uses one thread and counts toward the server's `max_connections`.
- When the server shuts down, it does not wait for open WebSockets.
- The message types are included in your app's list of routes, so [rattle-framework-typescript](https://github.com/jtrefry/rattle-framework-typescript) can generate a typed client for the browser.

## How do I add this library to my app?

You can add this library with the framework script, or you can add it by hand. If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), the script adds the library and the libraries it needs. If you set up your app by hand, you clone this library and point Bazel at that folder. The shared registry and clone instructions are in [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

### How do I add it with the script?

If you created your app with rattle-framework, run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add websocket
```

The script also adds any other libraries that this one needs.

### How do I add it by hand?

If you set up your app by hand, clone this library next to the app. The module name is `rattle_framework_websocket`. Add this to `MODULE.bazel`, and add `@rattle_framework_websocket//:websocket` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_websocket")
local_path_override(
    module_name = "rattle_framework_websocket",
    path = "../rattle-framework-websocket",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-http`, `rattle-framework-json`, `rattle-framework-gzip` and `rattle-framework-axum`. Add those libraries in the same way.

For the shared registry and clone instructions, see [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Every move that a player makes, and every update they get back, travels over this WebSocket code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that each kind of frame has the number that the WebSocket standard gives it, and that any other number is refused. A new socket takes 50 frames a second and 100 at once, and each setting of `WebSocketUpgrade` changes only itself. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Tidecaller. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
