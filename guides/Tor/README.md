# [Tor](https://gitlab.torproject.org/tpo/core/tor)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Tor passes a request through several computers before it reaches a website. If one part of that path stops responding, a page may take longer to open or fail to load.

## What you need

A computer with Tor Browser. It includes the software that connects to Tor, so you can check a real connection without setting up a relay.

[Get Tor Browser](https://www.torproject.org/download/) · [Tor connection check](https://check.torproject.org/)

## Getting started

1. Get Tor Browser for your computer from the Tor Project. Install it and open it.
2. Choose Connect and wait for the browser to finish connecting. Note whether it completes this step before you open a site.

## Try it on your network

1. In Tor Browser, open check.torproject.org and read the connection message.
2. Open example.com in a second tab. See whether you can read the words “Example Domain”.

## What the result means

The first page checks whether the request came through Tor. The second checks delivery of an ordinary web page. Neither check identifies the exact software release or covers other apps.

**When you finish**

Close both tabs and quit Tor Browser. Keep connection details to yourself.

## Technical notes

### How it works

Tor calls its startup sequence bootstrapping. The client contacts the network, obtains directory information about relays and builds a circuit. Application connections are streams carried over circuits. The percentage shown during bootstrap describes progress through those stages and has no fixed relationship to elapsed time.

### What to check

If progress is visible, note the last stage reached and the time until Tor becomes ready. Then record the result of the Tor check and the ordinary page separately. Keep relay identifiers and complete logs out of your notes.

### Example

Reaching 80% in 4 seconds does not predict that startup will finish in 5 seconds. If it reaches 100% and the Tor check succeeds but the example page times out, startup succeeded. Delivery to that destination remains unresolved.

Technical reference · [Tor status events and bootstrap progress](https://spec.torproject.org/control-spec/replies.html)

## Original project

[Source code](https://gitlab.torproject.org/tpo/core/tor) · [Original README](https://gitlab.torproject.org/tpo/core/tor/-/blob/main/README.md) · [Further reading](https://support.torproject.org/tor-browser/getting-started/about-tor-browser/)
