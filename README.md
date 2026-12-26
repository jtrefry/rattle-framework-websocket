<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-websocket: Live messages, both ways. Typed, capped, and compressed. The picture is of Tidecaller, a sea green rattlesnake on a tropical beach.">
</p>

<h1 align="center">rattle-websocket</h1>

<p align="center">
  <b>WebSockets for <a href="https://github.com/anthropics/rattle">Rattle</a>, with messages of your own types.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Say what the browser sends and what the server answers, as two types. Whatever does not fit is refused before your code sees it, and so is a message that is too big or a sender that is too fast.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use axum::json::{FromJson, Schema, ToJson};
use axum::{Answered, HttpError};
use websocket::WebSocketUpgrade;

/// What the browser sends.
#[derive(FromJson, Schema)]
pub struct Say {
    text: String,
}

/// What the server answers.
#[derive(ToJson, Schema)]
pub struct Heard {
    letters: usize,
}

pub fn live(upgrade: WebSocketUpgrade<Say, Heard>) -> Result<Answered, HttpError> {
    // Until `accept`, the handler can still refuse with a normal answer.
    let mut socket = upgrade.accept()?;
    while let Some(said) = socket.receive() {
        if socket.send_json(&Heard { letters: said.text.len() }).is_err() {
            break;
        }
    }
    Ok(Answered)
}
```

A handler is a plain function. The socket closes when it returns.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `WebSocketUpgrade<Takes, Sends>` | The request to open a socket. Refuse it, or `accept` it |
| `receive`, `send_json` | Messages as your types |
| `sender()` | A handle that other threads can send with |
| `max_message_size`, `rate_limit` | Limits, which are on from the start |
| `compress` | Messages packed with help from the ones before them |

## Until it is here

`WebSocketUpgrade` is in [rattle-axum](https://github.com/jtrefry/rattle-axum) today, and works. It moves here so that an API without live messages does not carry it.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Every move that a player makes, and every update they get back, travels over the WebSocket code that moves here. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `axum-core`, `rattle-gzip`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Tidecaller. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
