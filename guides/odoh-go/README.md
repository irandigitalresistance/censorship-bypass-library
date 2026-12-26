# [odoh-go](https://github.com/cloudflare/odoh-go)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Archived library**

This archived project splits a website address lookup between two services. One sees where the request came from, the other reads the name. If either is unavailable, the lookup can fail.

## What you need

A developer’s existing demonstration that explicitly uses odoh-go and shows the steps of a lookup. This archived code has no stand-alone app for everyday use.

## Getting started

1. Use the demonstration on your normal connection. Keep the internet settings on your own device unchanged.
2. Find the sample name and the expected answer that the developer supplied. Use only a public sample.

## Try it on your network

1. Start one sample lookup. Check whether the first service accepted the request.
2. Look for a reply from the second service and compare the returned address with the expected one.

## What the result means

A matching address shows that this example completed. If the demo only shows an ordinary web page, you cannot tell whether it used this library.

**When you finish**

Close the demonstration. Leave the archived code out of your everyday network settings.

## Technical notes

### How it works

In Oblivious DNS over HTTPS, the client encrypts a DNS question for a target resolver and sends it through a proxy. The proxy sees the client connection. The target reads the question and sees a connection from the proxy. This separation depends on the two services keeping their information apart.

### What to check

In the existing demonstration, identify the library version, the proxy’s HTTP status, whether the client could open the encrypted reply and the DNS result inside it. The archived odoh-go README describes an early protocol version. Check compatibility before comparing it with later implementations.

### Example

An `HTTP 200` response followed by a client decoding error leaves the DNS answer unknown. A successfully decoded `NXDOMAIN` is a completed exchange reporting that the name was absent. Neither outcome proves that the two operators are independent.

Technical reference · [Oblivious DNS over HTTPS (RFC 9230)](https://www.rfc-editor.org/rfc/rfc9230.html)

## Original project

[Source code](https://github.com/cloudflare/odoh-go) · [Original README](https://github.com/cloudflare/odoh-go/blob/master/README.md)
