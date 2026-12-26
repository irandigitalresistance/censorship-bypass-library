# [ocserv](https://gitlab.com/openconnect/ocserv)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Ocserv is the part of a remote access service that runs at a school or workplace. A problem inside the organization can leave you connected to its front door but unable to reach the files you need.

## What you need

An existing ocserv service and an account provided by its administrator. The administrator runs this software. Your computer needs a compatible VPN app.

## Getting started

1. Ask the administrator for the approved app, connection profile and name of a harmless internal page.
2. Open the profile with that app and sign in with your account. Do not change the organization’s server settings.

## Try it on your network

1. Check whether the app accepts the account and reports a connected session.
2. Open the agreed page. If the app connects but the page does not load, note those two results separately.

## What the result means

A connected session shows that the service accepted you. Loading the internal page also checks that you can reach something behind it.

**When you finish**

Disconnect. If you need help, give support the time and which of the two checks failed, without sending your password.

## Technical notes

### How it works

After authentication, ocserv can assign a VPN address and provide routes to the client. The host network must still forward packets to the internal service and carry replies back. The administrator’s `occtl` tool can show active sessions. An active session establishes only part of that path.

### What to check

Ask the administrator to confirm the test session’s start time, whether an address was assigned and whether the expected route was provided. If accounting is available, compare traffic in both directions during one refresh. Ask for a summary without names, addresses or session IDs.

### Example

If the client shows a connection but the server has no corresponding session, first compare the selected gateway and time window. If the session is present and the expected page returns `403`, the web service replied with an access decision.

Technical reference · [ocserv session and network handling](https://ocserv.gitlab.io/www/manual.html)

## Original project

[Source code](https://gitlab.com/openconnect/ocserv) · [Original README](https://gitlab.com/openconnect/ocserv/-/blob/master/README.md) · [Further reading](https://ocserv.gitlab.io/www/clients.html)
