# [aioquic](https://github.com/aiortc/aioquic)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://github.com/aiortc/aioquic) · [Original README](https://github.com/aiortc/aioquic/blob/main/README.rst) · [Further reading](https://aioquic.readthedocs.io/en/latest/)
