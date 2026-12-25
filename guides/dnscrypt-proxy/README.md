# [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://github.com/DNSCrypt/dnscrypt-proxy) · [Original README](https://github.com/DNSCrypt/dnscrypt-proxy/blob/master/README.md) · [Further reading](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-Windows)
