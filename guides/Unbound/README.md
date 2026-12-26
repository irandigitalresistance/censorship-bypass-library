# [Unbound](https://github.com/NLnetLabs/unbound)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Unbound looks up website addresses and remembers the answers for a while. During an outage, a site you opened earlier may still load while a new one fails.

## What you need

For this example, a pfSense router you manage with Unbound already running as its DNS Resolver. If you have no access to the router, ask its owner to run this check with you.

## Getting started

1. Open the router’s usual management page. Under Services, confirm that DNS Resolver is enabled. Leave all settings as they are.
2. Choose Diagnostics, then DNS Lookup. Have the name of a public website ready.

## Try it on your network

1. Enter just the site name, without the page path, and choose Lookup.
2. Look at Results and the timing row for the router itself, marked 127.0.0.1. Repeat once with the same name.

## What the result means

A local answer shows that the router responded. A quicker repeat can be consistent with a saved answer. If the local row is missing, the other rows cannot verify Unbound.

**When you finish**

Sign out of the router. There is no need to save changes or clear its memory.

## Technical notes

### How it works

Unbound can answer from a local DNS cache or obtain a new answer. Each record has a lifetime called `TTL`, measured in seconds. Prefetching can refresh a record early. When serving expired data is enabled, Unbound may return an older answer while it tries to refresh it.

### What to check

In pfSense compare the same name and record type in the `127.0.0.1` row. This is the router querying its own resolver. Compare answer, response time and remaining TTL if displayed. Leave the cache intact so other users keep their current service.

### Example

A first lookup of 85 ms and a second of 2 ms with the same answer and a lower TTL are consistent with reuse. A faster second response alone cannot establish where caching happened or whether the upstream resolver is currently reachable.

Technical reference · [Unbound cache behavior after expiry](https://unbound.docs.nlnetlabs.nl/en/latest/topics/core/serve-stale.html)

## Original project

[Source code](https://github.com/NLnetLabs/unbound) · [Original README](https://github.com/NLnetLabs/unbound/blob/master/README) · [Further reading](https://docs.netgate.com/pfsense/en/latest/diagnostics/dns.html)
