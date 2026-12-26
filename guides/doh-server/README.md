# [doh-server](https://github.com/DNSCrypt/doh-server)

[Censorship Bypass Library](../../README.md#domain-names) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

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

## Technical notes

### How it works

This project’s `doh-proxy` accepts DNS over HTTPS and passes the DNS question to a separate resolver. The result has two layers. HTTP reports whether the web exchange succeeded. The DNS response code (`RCODE`) describes what happened to the name lookup inside it.

### What to check

Check Firefox’s provider status at the time of the request. If the administrator has existing diagnostics, ask for the HTTP code and DNS result for just the sample. Some browser protection modes permit a fallback, so a loaded page alone cannot identify the resolver.

### Example

`HTTP 200` carrying `SERVFAIL` means a DNS response arrived but the lookup failed. `HTTP 503` means the web service was unavailable for this request. A DNS result cannot be inferred from that status alone.

Technical reference · [DNS over HTTPS (RFC 8484)](https://www.rfc-editor.org/rfc/rfc8484.html)

## Original project

[Source code](https://github.com/DNSCrypt/doh-server) · [Original README](https://github.com/DNSCrypt/doh-server/blob/master/README.md) · [Further reading](https://support.mozilla.org/en-US/kb/dns-over-https)
