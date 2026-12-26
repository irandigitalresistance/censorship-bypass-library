# [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

This background program can protect the requests your computer makes to find website addresses. It needs a compatible service on the other end, and a successful lookup still leaves the website itself to respond.

## What you need

A Windows computer where dnscrypt-proxy is already set up as the name service. Initial installation changes network settings, so use the project guide with whoever manages the computer.

## Getting started

1. If you are starting from scratch, open the Windows installation guide below with the person who manages the computer. Note the original network settings together before making any change.
2. Search the Windows Start menu for Services and open it.
3. Find dnscrypt-proxy and check that its status is Running. If it is missing or stopped, confirm the installation before continuing.

## Try it on your network

1. In your browser open a familiar public website, then a different page you have not visited recently.
2. Check whether both load or one shows a message about a name or address that could not be found.

## What the result means

Two loaded pages are a useful sign that browsing works. Only a separate service check can establish which program handled the lookups and whether it encrypted them.

**When you finish**

Close Services and the browser tabs without changing the saved network settings.

## Technical notes

### How it works

dnscrypt-proxy can accept a local DNS question, check its cache and send a new question to a resolver over an encrypted protocol such as DNSCrypt or DNS over HTTPS. A Windows service marked Running has started, but the browser can still use its own resolver.

### What to check

Ask the administrator whether the test lookup reached this process, whether it came from cache and whether the upstream resolver replied. Use existing diagnostics only. A timeout means no timely answer arrived. `SERVFAIL` is an actual DNS reply reporting failure.

### Example

If the familiar site has a cached address and the new site gets `SERVFAIL`, only the second name needs investigation. The service log can tell you whether that lookup reached an upstream resolver. Neither result by itself establishes how the next HTTPS connection behaved.

Technical reference · [DNSCrypt protocol comparisons](https://dnscrypt.info/faq)

## Original project

[Source code](https://github.com/DNSCrypt/dnscrypt-proxy) · [Original README](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/README.md) · [Further reading](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-Windows)
