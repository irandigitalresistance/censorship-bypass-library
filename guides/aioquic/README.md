# [aioquic](https://github.com/aiortc/aioquic)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Developers use aioquic to build apps that exchange information over newer web connections. An ordinary browser may still open a page when the app’s particular connection fails.

## What you need

A small test app from a developer you trust who confirms that it uses aioquic. The official project is a Python library and needs an app around it.

## Getting started

1. Open the approved app on your usual network. Choose its built-in sample request or a sample page provided with the app.
2. Find the expected reply in the sample notes. Use an example that requires no login.

## Try it on your network

1. Send the request once and look for the actual reply, even if the app already says Connected.
2. If the same page also works in a browser, open it there and compare the text.

## What the result means

Matching text confirms delivery in both apps. The browser may have used a different way to connect, so a difference alone cannot explain the cause.

**When you finish**

Close the sample and discard any saved copy of the test reply.

## Technical notes

### How it works

In an HTTP/3 app built with aioquic, `HandshakeCompleted` marks the end of the QUIC handshake. The HTTP/3 layer reports `HeadersReceived` for response fields and `DataReceived` for body chunks. Several requests can share one connection, so each stream has its own `stream_id`.

### What to check

If the developer provides an event view, follow a single stream. Read the final response status, add the lengths of its data chunks and look for `stream_ended`. A response with no body can end with its headers. These event names apply to the library API.

### Example

For a 1,024-byte uncompressed sample, two chunks of 700 and 324 bytes with the end flag on the second match the expected size. A handshake and one 700-byte chunk alone leave completion unconfirmed.

Technical reference · [aioquic HTTP/3 events](https://aioquic.readthedocs.io/en/latest/h3.html)

## Original project

[Source code](https://github.com/aiortc/aioquic) · [Original README](https://github.com/aiortc/aioquic/blob/main/README.rst) · [Further reading](https://aioquic.readthedocs.io/en/latest/)
