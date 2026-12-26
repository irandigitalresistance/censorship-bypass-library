# [CoreDNS](https://github.com/coredns/coredns)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

CoreDNS helps programs and devices find services by name. A workplace calendar might still open on the local network while sites outside the office are unavailable.

## What you need

A network that uses CoreDNS for your device, a working internal page and permission to visit it. Many installations serve only the organization’s apps, so check that yours also serves your device.

## Getting started

1. Connect to the approved office or home network. Get the exact internal page name from its owner.
2. Open a fresh browser window. The network runs CoreDNS, so there is no separate reader app to install.

## Try it on your network

1. Open the internal page by name and check for the expected heading.
2. In the same window try a familiar public page. Notice whether the browser reports an unknown address or shows a page with a sign-in prompt.

## What the result means

A sign-in prompt means you reached a service. If only the internal name fails, the name or local network may need checking. Browser results alone cannot identify the cause.

**When you finish**

Close the pages and sign out if needed. Keep internal service names private.

## Technical notes

### How it works

CoreDNS matches a query to the most specific configured DNS zone, then processes it through that zone’s plugins. An office name might be answered locally, while the `forward` plugin sends public queries to another resolver. A cache can serve either kind of answer.

### What to check

Compare the same record type for the internal and public names. Ask the administrator whether both queries reached CoreDNS and which returned a DNS error. A search suffix on the device can turn a short office name into a different query, so use the full name supplied by the owner.

### Example

If the internal name returns an address and the public lookup reports `SERVFAIL`, check the public lookup path and its upstream service. If the public site returns a sign-in page, the browser already received a web response.

Technical reference · [CoreDNS forward plugin](https://coredns.io/plugins/forward/)

## Original project

[Source code](https://github.com/coredns/coredns) · [Original README](https://github.com/coredns/coredns/blob/master/README.md) · [Further reading](https://coredns.io/manual/toc/)
