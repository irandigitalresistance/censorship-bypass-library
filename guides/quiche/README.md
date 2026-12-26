# [quiche](https://github.com/cloudflare/quiche)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Cloudflare’s quiche library helps web servers deliver pages using a newer kind of web connection called HTTP/3. If that connection fails, your browser may quietly use another one.

## What you need

A computer with Chrome and a public test page whose operator confirms the server uses quiche for HTTP/3. The library runs on the server in this example.

## Getting started

1. Open the page. In Chrome’s menu choose More tools, then Developer tools and select Network.
2. Right-click the row of column headings and tick Protocol. This column shows how the browser received each item.

## Try it on your network

1. Reload the page twice. Find the row for the page itself by its name.
2. Read the Protocol column for that row and check that the expected page text appeared.

## What the result means

The label h3 means the page arrived over HTTP/3. The label h2 means another connection was used. Neither label identifies the software on the server by itself.

**When you finish**

Close the tools window. Avoid sharing the request list because it can contain private addresses.

## Technical notes

### How it works

Cloudflare’s quiche implements QUIC and HTTP/3. Chrome’s Protocol column labels an HTTP/3 response `h3` and an HTTP/2 response `h2`. A server can advertise HTTP/3 through an `Alt-Svc` response header, so the browser may learn about it on an earlier request.

### What to check

Compare the document row on each reload. Check the Protocol, Status and Size columns, and distinguish a network transfer from a memory cache, disk cache or service worker response. A page may mix protocols for different resources. The browser cannot identify the server library from `h3` alone.

### Example

A document delivered over `h2` on the first load and `h3` on the second shows a change in transport. Two `h2` results leave HTTP/3 unconfirmed. They do not establish that the network blocked it.

Technical reference · [HTTP/3 (RFC 9114)](https://www.rfc-editor.org/rfc/rfc9114.html)

## Original project

[Source code](https://github.com/cloudflare/quiche) · [Original README](https://github.com/cloudflare/quiche/blob/master/README.md) · [Further reading](https://developer.chrome.com/docs/devtools/network/reference/)
