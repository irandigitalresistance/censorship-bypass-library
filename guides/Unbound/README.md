# [Unbound](https://github.com/NLnetLabs/unbound)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://github.com/NLnetLabs/unbound) · [Original README](https://github.com/NLnetLabs/unbound/blob/master/README) · [Further reading](https://docs.netgate.com/pfsense/en/latest/diagnostics/dns.html)
