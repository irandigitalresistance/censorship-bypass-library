# [Nova Tunneling](./web-tunnel/)

[Censorship Bypass Library](../README.md#nova-tunneling) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Local project · NovaNet 0.4.2**

NovaNet is our project for studying how a data connection depends on a live call. Messages may still arrive while an interruption to the call stops a transfer.

## What you need

An approved copy of the NovaNet client and a private test profile from the person running your service. This folder contains source code and project notes. It does not include an installer or a public account.

## Getting started

1. Check the version with your administrator. The archived notes here describe 0.4.2. Use a test device and a profile issued just to you.
2. Open the client and import that profile privately. If the source is unfamiliar, stop. A profile can give someone access to a session.

## Try it on your network

1. Start your approved session. Check whether the app reports a connection before you open a page.
2. Use the browser assigned to the session to open a harmless page supplied by your administrator. Compare its heading with the one you expected.

## What the result means

A connection indicator describes the session. Seeing the expected page also checks delivery. Neither confirms the privacy of a call or the behavior of another network.

**When you finish**

Stop the session and remove a temporary profile. Never post the profile or a screenshot of its contents.

## Technical notes

### How it works

In NovaNet’s V2 code, the call carries a shared data channel. The multiplexer gives each TCP stream a number so several transfers can use that channel. A `tcp-open` message requests a stream. The remote service still has to reach the destination and return data.

### What to check

If the test build exposes events, line up the channel state, the first data received on the test stream and the close reason. Use elapsed times and a temporary label. Leave room names, addresses and profiles out of your notes.

### Example

If stream 1 closes while stream 3 keeps receiving data, the shared channel still works for one transfer. If both end with the same transport close event, investigate the shared session first.

Technical reference · [NovaNet V2 stream handling](./web-tunnel/shared/src/mux-v2.ts)

## Original project

[Source code](./web-tunnel/) · [Original README](./NovaNet.md)

The original notes describe version 0.4.2. Their paths start in this folder. The software workspace is the web-tunnel folder.
