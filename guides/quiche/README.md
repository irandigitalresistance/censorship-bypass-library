# [quiche](https://github.com/cloudflare/quiche)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://github.com/cloudflare/quiche) · [Original README](https://github.com/cloudflare/quiche/blob/master/README.md) · [Further reading](https://developer.chrome.com/docs/devtools/network/reference/)
