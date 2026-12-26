# [I2P](https://github.com/i2p/i2p.i2p)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

I2P connects services inside a separate network. A community page there can still open even when an ordinary website is unavailable.

## What you need

A computer you manage, permission to join I2P and a familiar internal page you may visit.

[I2P downloads](https://i2p.net/en/download/)

## Getting started

1. Choose the desktop installer for your system on the official I2P Downloads page. Follow its setup wizard and review the network usage choices.
2. Open the Router Console from the installed application.
3. Find the number of active peers, which are other connected devices.

## Try it on your network

1. Check whether the console shows active peers after the app has had time to start.
2. Open the familiar internal page in the browser prepared for I2P and check its heading.

## What the result means

Active peers show contact with other devices. Seeing the expected page confirms access to that internal service only.

**When you finish**

Close the page and console. If you started I2P only for this check, use the application's shutdown option.

## Technical notes

### How it works

I2P builds temporary, one-way paths called tunnels. Your router uses outbound tunnels to send messages and inbound tunnels to receive them. To reach a particular destination, it also needs current information about that destination’s inbound tunnels, published in a record called a `LeaseSet`.

### What to check

Read the local router console in stages. Check whether peers are visible, whether the application has usable tunnels in both directions and whether a destination lookup error appears. Record counts and error categories only. A peer count measures neighboring routers.

### Example

A router can list 12 peers yet have no ready outbound tunnel for the browser. If both directions are ready and only one destination lookup expires, the evidence concerns that destination during the test.

Technical reference · [I2P tunnel routing](https://i2p.net/en/docs/overview/tunnel-routing/)

## Original project

[Source code](https://github.com/i2p/i2p.i2p) · [Original README](https://github.com/i2p/i2p.i2p/blob/master/README.md) · [Further reading](https://i2p.net/en/downloads/)
