# [connect-ip-go](https://github.com/quic-go/connect-ip-go)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

An app can use this library to carry traffic through a shared gateway to a private network. The gateway may allow access to a team page but have no way to reach a different office.

## What you need

A team demonstration that uses connect-ip-go and a private page you are allowed to read.

## Getting started

1. Ask your team for a guest demonstration, the name of the shared gateway and a test page. The library comes inside the demonstration app.
2. Open the app provided by your team and select the demonstration connection.
3. Check that the expected gateway appears as connected.

## Try it on your network

1. Open the team's private page and refresh it.
2. Look for the team name and a current update, then recheck the connection status.

## What the result means

A fresh page shows the gateway could reach that service. A connected status alone leaves access to the private page unconfirmed.

**When you finish**

Close the page and restore the app's previous connection state.

## Technical notes

### How it works

`CONNECT-IP` carries whole IP packets inside an HTTP connection. The gateway can use control messages called capsules to assign an address (`ADDRESS_ASSIGN`) and describe reachable network ranges (`ROUTE_ADVERTISEMENT`). Some deployments provide that information separately. The application still has to send the test traffic along the intended route.

### What to check

Ask the demonstration host whether an address was available, the test destination was covered and packets moved in both directions. Record those answers without internal addresses. A host name lookup and an HTTP response give two more distinct checkpoints.

### Example

If the gateway accepts the session and the name resolves but the destination lies outside the advertised ranges, a page timeout leaves the gateway path unverified. A page loaded through another route would also be inconclusive.

Technical reference · [IP over HTTP (RFC 9484)](https://www.rfc-editor.org/rfc/rfc9484.html)

## Original project

[Source code](https://github.com/quic-go/connect-ip-go) · [Original README](https://github.com/quic-go/connect-ip-go/blob/master/README.md)
