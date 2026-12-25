# [Lyrebird](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird) · [Original README](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird/-/blob/main/README.md) · [Further reading](https://support.torproject.org/tor-browser/encountering-issues/troubleshooting/)
