# [Rdsys](https://gitlab.torproject.org/tpo/anti-censorship/rdsys)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Rdsys helps Tor share information about entry points called bridges. If that information service goes down, someone with an existing connection may keep browsing while a newcomer cannot get started.

## What you need

A regular browser for the public status check. Only an operator with access to the service can verify a particular request inside Rdsys.

[Tor service status](https://status.torproject.org/)

## Getting started

1. Open the project’s explanation of Rdsys to see how bridge distribution differs from using a bridge.
2. Open the Tor Project status page. You do not need to install server software or request a private bridge address.

## Try it on your network

1. Look for a current or recent incident about bridge distribution. Check its time and which service it names.
2. Compare that time with the issue you are investigating. If no entry covers the service or period, mark the result unknown.

## What the result means

A matching incident can explain a problem shared by many people. A green status page cannot confirm delivery to one user. This is a public status check only.

**When you finish**

Close the page. A private note with the incident title and time is enough.

## Technical notes

### How it works

Rdsys maintains a collection of resources, including information about Tor bridges. Separate distributors handle requests for those resources. Obtaining bridge information, reaching a bridge and building a Tor circuit are independent events. An existing user can keep using saved information while distribution is unavailable.

### What to check

On the public status page, identify the affected component, start time, resolution time and time zone. Compare only reports that concern the same distribution service. A missing incident record means public evidence is unavailable. An operator would need internal records to verify a particular request.

### Example

If an incident spans 09:10 to 09:40 UTC, a request at 09:25 overlaps it and one at 09:50 falls outside the reported window. The overlap supports a timing comparison. It cannot establish the cause of an individual failure.

Technical reference · [Rdsys architecture](https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/blob/main/doc/architecture.md)

## Original project

[Source code](https://gitlab.torproject.org/tpo/anti-censorship/rdsys) · [Original README](https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/blob/main/README.md) · [Further reading](https://blog.torproject.org/making-connections-from-bridgedb-to-rdsys/)
