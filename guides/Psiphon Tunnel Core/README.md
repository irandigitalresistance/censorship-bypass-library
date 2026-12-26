# [Psiphon Tunnel Core](https://github.com/Psiphon-Labs/psiphon-tunnel-core)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

This library manages connections inside Psiphon apps. A page may start loading and then stop if the app loses touch with its server.

## What you need

A device supported by the official Psiphon app and a familiar public page with text and a small picture.

[Psiphon apps](https://psiphon.ca/en/download.html)

## Getting started

1. Open Get Started on the Psiphon help page and follow the installation guide for your device. The app includes the library.
2. Open the app and check its connection status.
3. Once connected, open the browser used by the app.

## Try it on your network

1. Load the familiar page and check for both the text and the picture.
2. Return to the app and see whether the connection stayed active.

## What the result means

If the page stopped loading when the connection dropped, the interruption could explain the missing content. A single missing picture can also be a website issue.

**When you finish**

Close the test tab and leave the app in its original connection state.

## Technical notes

### How it works

Psiphon Tunnel Core can carry individual connections from a local proxy or IP packets from a virtual interface, depending on the host app. A page usually needs several requests. Its HTML text and its pictures may come from different servers, and the browser may already have one of them cached.

### What to check

Check whether the browser is covered by the current session. If the browser offers a Network panel, compare the document and image entries, their status codes and any cache label. Match a failed request’s time to a change in the app’s status.

### Example

A fresh document with `200` and a missing image with `404` shows both requests got replies. An image stuck in “pending” during a reconnect is a different observation. Its delivery is still unresolved.

Technical reference · [Chrome Network panel](https://developer.chrome.com/docs/devtools/network/reference/)

## Original project

[Source code](https://github.com/Psiphon-Labs/psiphon-tunnel-core) · [Original README](https://github.com/Psiphon-Labs/psiphon-tunnel-core/blob/master/README.md) · [Further reading](https://psiphon.ca/en/faq.html)
