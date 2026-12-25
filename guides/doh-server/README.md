# [doh-server](https://github.com/DNSCrypt/doh-server)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md)

**Server or shared service**

This service receives requests for website addresses over an encrypted web connection. It can accept a request yet return no address if the next service in the chain is down.

## What you need

A network whose administrator already provides doh-server and a computer set up to use that service in Firefox. Installing the server is a job for its operator.

## Getting started

1. In Firefox open Settings, then Privacy & Security. Find DNS over HTTPS, the feature that sends address requests over a secure web connection.
2. Check that the provider is the one your administrator confirmed. If it differs, leave it alone and stop here.

## Try it on your network

1. Note whether Firefox shows the service as active. Open a public page you rarely visit.
2. Check whether the page opens, then return to the settings page and look for a warning or a change of status.

## What the result means

An active service and a loaded page are useful clues. Firefox may reuse an old answer, so the owner’s service records are needed to confirm this particular request.

**When you finish**

Close Settings without changing the provider or the level of protection.

## Original project

[Source code](https://github.com/DNSCrypt/doh-server) · [Original README](https://github.com/DNSCrypt/doh-server/blob/master/README.md) · [Further reading](https://support.mozilla.org/en-US/kb/dns-over-https)
