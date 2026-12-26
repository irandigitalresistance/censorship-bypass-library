# [Stubby](https://github.com/getdnsapi/stubby)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Stubby can send requests for website addresses over an encrypted connection. If it cannot confirm the identity of the answering service, a lookup may stop before your browser reaches the site.

## What you need

A computer with Stubby and the optional Stubby Manager already installed. This check is for someone who has permission to view their own connection settings.

## Getting started

1. For first use, check the project’s page for Stubby Manager on your operating system. Ask the person who manages your device to help with the initial address settings.
2. Open Stubby Manager and find your current network on its main screen.
3. Check whether Stubby is on and note which group of settings, or profile, is in use. Leave its switches alone.

## Try it on your network

1. Open a public page you have not visited recently. If it fails, note the time and the words in the browser error.
2. Open Logs in Stubby Manager. See whether a connection or identity check failed at that time.

## What the result means

A matching error points to a problem while finding the address. A page that opens without an error cannot by itself confirm that the lookup was encrypted.

**When you finish**

Close the logs without sharing them and leave your original profile selected.

## Technical notes

### How it works

Stubby acts as a local DNS client. With a strict DNS-over-TLS profile, it opens a TCP connection to the resolver, negotiates TLS and checks the resolver’s identity before accepting answers. A single authenticated connection can carry several lookups.

### What to check

In Stubby Manager’s existing logs, compare the time of the browser failure with a connection timeout, certificate error or DNS response. Check whether the active profile requires authentication. A reused connection may have completed its handshake well before the lookup.

### Example

A certificate validity error can come from an incorrect device clock or an expired certificate. Check the displayed date and time and ask the operator to verify the certificate. Keep validation enabled. An `NXDOMAIN` reply occurs later, after a DNS service has answered.

Technical reference · [DNS privacy profiles (RFC 8310)](https://www.rfc-editor.org/rfc/rfc8310.html)

## Original project

[Source code](https://github.com/getdnsapi/stubby) · [Original README](https://github.com/getdnsapi/stubby/blob/develop/README) · [Further reading](https://dnsprivacy.org/dns_privacy_daemon_-_stubby/stubby_manager_gui/)
