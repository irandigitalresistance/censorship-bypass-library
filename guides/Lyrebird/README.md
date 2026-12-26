# [Lyrebird](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Lyrebird is a helper inside Tor software. It handles several ways of reaching a Tor entry point. If that first connection fails, the browser may get stuck before it even asks for a page.

## What you need

A copy of Tor Browser that already uses a connection handled by Lyrebird. The helper has no separate home screen. A normal Tor connection alone cannot identify it.

[Tor Browser downloads](https://www.torproject.org/download/)

## Getting started

1. Use the browser version approved for your device. Check its release information or ask the person who supplied your existing connection whether it uses Lyrebird.
2. Open the browser’s connection settings. Check the name of the selected connection without copying its private details or changing the selection.

## Try it on your network

1. Start the saved connection and note whether the browser gets past its connection screen.
2. Once connected, open example.com. Check whether the heading appears or a new error replaces the page.

## What the result means

A failure before the browser connects happened earlier than the page request. Success shows the saved connection can carry that page. It does not isolate Lyrebird from the other components.

**When you finish**

Close the browser. If you ask for help, describe the stage that failed and omit server addresses and logs.

## Technical notes

### How it works

Lyrebird is a helper process that implements several Tor pluggable transports. Tor starts the helper and waits for it to report which methods are ready locally. Only then can Tor use a reported method to contact a remote entry point and continue building a circuit.

### What to check

If the application exposes startup messages, separate helper launch, method readiness and Tor bootstrap progress. In the managed transport specification, `CMETHOD` reports a local client method and `CMETHOD-ERROR` reports a problem initializing one. Keep the event category without the rest of the line.

### Example

A helper startup error before any method becomes ready is a local failure. A ready method followed by stalled Tor startup leaves remote connectivity uncertain. A browser page error after Tor has connected belongs to a later stage.

Technical reference · [Tor pluggable transport interface](https://spec.torproject.org/pt-spec/index.html)

## Original project

[Source code](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird) · [Original README](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird/-/blob/main/README.md) · [Further reading](https://support.torproject.org/tor-browser/encountering-issues/troubleshooting/)
