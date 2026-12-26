# [sing-box](https://github.com/SagerNet/sing-box)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

sing-box helps apps find a site by name and connect to it. If the name lookup fails, the page can stay blank even though the app is online.

## What you need

A supported sing-box app, a trusted service account and a browser with a familiar bookmark.

## Getting started

1. Find the official client for your device on the project’s website or ask your service owner for its store listing.
2. Open the app and select the account your service assigned to you.
3. Start the connection and check its status in the app.

## Try it on your network

1. Open that bookmark in your usual browser.
2. If it fails, read the browser’s message and see whether it mentions a name or address it could not find.

## What the result means

A missing address points to a problem finding the site by name. A page that opens slowly may have a different cause.

**When you finish**

Close the tab and stop the test connection. Leave the device’s address lookup settings unchanged.

## Technical notes

### How it works

When sing-box handles a DNS lookup, it can reuse a cached answer or ask a configured resolver. An `A` record supplies an IPv4 address and an `AAAA` record supplies an IPv6 address. The app must then open a connection to a usable address.

### What to check

Look for the query type, the DNS result and the first connection error in the app’s existing diagnostics. A browser with its own resolver can take a different path. Check which component made the lookup before attributing an error to sing-box.

### Example

An empty `AAAA` answer with `NOERROR` and a valid `A` answer can be normal for an IPv4-only site. If the next error is a TCP timeout to that IPv4 address, name lookup already succeeded.

Technical reference · [sing-box DNS settings](https://sing-box.sagernet.org/configuration/dns/)

## Original project

[Source code](https://github.com/SagerNet/sing-box) · [Original README](https://github.com/SagerNet/sing-box/blob/testing/README.md) · [Further reading](https://sing-box.sagernet.org/)
