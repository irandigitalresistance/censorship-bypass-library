# [Shadowsocks C](https://github.com/shadowsocks/shadowsocks-c)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

This version of Shadowsocks passes requests on to a website for you. If the computer in the middle cannot find the site’s address, a page may stay blank even after you connect.

## What you need

A trusted service using Shadowsocks C and a browser.

## Getting started

1. Ask the service administrator to confirm the C edition and provide a personal account for the supported app.
2. Get the app from its official publisher, select the supplied account and start the connection.
3. Choose a familiar public page with a short line of text you recognize.

## Try it on your network

1. Check the current connection status in your app.
2. Open the page through your usual connection and see whether the expected text appears.

## What the result means

If the app connects but the page is missing, the problem could be beyond the relay or at the site. This check cannot locate it on its own.

**When you finish**

Close the test page and return the app to its earlier state.

## Technical notes

### How it works

A browser using the Shadowsocks C client can give its local SOCKS5 proxy either a host name or an address. The SOCKS5 address-type field (`ATYP`) distinguishes them. With a name, the relay can perform the lookup. With an address, some earlier component already chose the destination IP.

### What to check

If the service offers diagnostics, ask which address type reached the relay and whether it reported a resolver error or a connection error. Keep only the type and error category. The browser’s own DNS history covers just the lookups it performed.

### Example

An `ATYP` of `0x03` means a domain name. A matching relay lookup failure would explain why a local connection opened but no page appeared. With `0x01` the request already contains an IPv4 address.

Technical reference · [SOCKS5 address types (RFC 1928)](https://www.rfc-editor.org/rfc/rfc1928.html)

## Original project

[Source code](https://github.com/shadowsocks/shadowsocks-c) · [Original README](https://github.com/shadowsocks/shadowsocks-c/blob/master/README.md)
