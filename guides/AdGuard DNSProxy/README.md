# [AdGuard DNSProxy](https://github.com/AdguardTeam/dnsproxy)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md)

**Server or shared service**

AdGuard DNSProxy helps a device turn a site name into an address. It may remember the address of a familiar site even when it cannot look up a new one.

## What you need

An existing AdGuard Home installation on your network, permission to view its Query Log and a device that already uses it. AdGuard Home includes DNSProxy.

## Getting started

1. Connect your device to that network and open the AdGuard Home dashboard.
2. Choose Query Log and filter it to your device. If logging is off, leave it off and skip this check.

## Try it on your network

1. Open a public page you rarely visit. Note the site name and time.
2. In the dashboard, look for that name at the same time and open the matching entry.

## What the result means

An address in the answer shows that the lookup worked. A missing entry can mean the device already knew the address or used a different service.

**When you finish**

Clear the filter and sign out. Leave other people’s entries untouched.

## Original project

[Source code](https://github.com/AdguardTeam/dnsproxy) · [Original README](https://github.com/AdguardTeam/dnsproxy/blob/master/README.md) · [Further reading](https://adguard-dns.io/kb/adguard-home/faq/)
