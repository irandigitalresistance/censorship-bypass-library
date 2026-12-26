# [OpenConnect](https://gitlab.com/openconnect/openconnect)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

OpenConnect helps you reach a workplace or campus network from home. Signing in may succeed even when a particular internal site is unavailable.

## What you need

A school or employer that supports OpenConnect, its official connection details and a test page you are allowed to visit.

## Getting started

1. Use the graphical app your organization recommends for your computer. The project lists supported options on its website.
2. Add the connection details from your organization. Select its name and sign in normally. If the app warns that the server identity is wrong, stop and check with support.

## Try it on your network

1. After the app confirms the connection, open the internal test page your organization provided.
2. Compare the page title with what you expected. If it asks you to sign in separately, distinguish that from a page that never opens.

## What the result means

Reaching the internal sign-in page shows the network path works. Your account may still need permission to read the content.

**When you finish**

Sign out of the site and disconnect the work or campus connection.

## Technical notes

### How it works

In OpenConnect’s AnyConnect-compatible mode, the client authenticates over HTTPS and receives a session cookie. It uses that credential to establish the VPN. A TLS channel can carry the traffic, and a separate DTLS channel over UDP may also become available. Other supported VPN protocols have different stages.

### What to check

Check the client’s summary for successful authentication, address assignment and the active channel. Then compare the office name lookup with the web page response. Keep session cookies, login links and client logs private. A cookie can grant access to an active session.

### Example

A DTLS warning followed by an active TLS tunnel and a fresh internal page shows that the session still carried data. If the page requests a separate sign-in, that prompt belongs to the web application.

Technical reference · [OpenConnect client manual](https://www.infradead.org/openconnect/manual.html)

## Original project

[Source code](https://gitlab.com/openconnect/openconnect) · [Original README](https://gitlab.com/openconnect/openconnect/-/blob/master/README.md) · [Further reading](https://www.infradead.org/openconnect/gui.html)
