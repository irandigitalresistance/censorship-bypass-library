# [quic-go](https://github.com/quic-go/quic-go)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Some web servers, including Caddy, use quic-go to send pages and files. A weak connection may let a short page open but interrupt a longer download.

## What you need

A small public test file of known size on a site you control or have permission to test. Ask its operator to confirm that the server uses quic-go and can report which connection served the file.

## Getting started

1. Choose a test file that contains no personal data. Note its name and expected size.
2. Open the site in your usual browser. The site provides the library, so there is nothing extra to install on your device.

## Try it on your network

1. Download the file once and compare the saved size with the expected size.
2. Tell the operator the file name and time. Ask whether that request used HTTP/3, the web connection handled by this library.

## What the result means

A complete download confirmed as HTTP/3 supports a successful test. A complete file delivered another way still works for the reader, but leaves this library untested.

**When you finish**

Remove the test download if you no longer want it. Do not send your browsing history to the operator.

## Technical notes

### How it works

A quic-go HTTP/3 server handles a request and its response on one QUIC stream. The connection can remain open after that stream ends or fails. A browser may retry the download or resume it with a byte-range request, sometimes using another protocol.

### What to check

Ask the operator for the negotiated HTTP version, status and response byte count for the test window. Compare them with the saved size. For an uncompressed file, `200` usually carries the full representation and `206` carries a requested range. Check whether there were multiple attempts.

### Example

If an 8 MiB file completed after a 6 MiB HTTP/3 transfer and a 2 MiB HTTP/2 resume, the file arrived. Only the first 6 MiB are attributable to HTTP/3. Report both attempts separately.

Technical reference · [Serving HTTP/3 with quic-go](https://quic-go.net/docs/http3/server/)

## Original project

[Source code](https://github.com/quic-go/quic-go) · [Original README](https://github.com/quic-go/quic-go/blob/master/README.md) · [Further reading](https://quic-go.net/docs/)
