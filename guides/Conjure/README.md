# [Conjure](https://github.com/refraction-networking/conjure)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Conjure is a research system that relies on equipment run by participating network operators. A demonstration may work on a campus network but be unavailable on another connection.

## What you need

A demonstration hosted by a network operator or research group that can confirm whether its system handled a test request.

## Getting started

1. Ask the research group or your instructor for a guest session. The operator runs the equipment and you observe the result.
2. Ask the host which network is covered and what the sample page should show.
3. Use the existing demonstration on that network with the host's permission.

## Try it on your network

1. Open the sample page once and check for the expected content.
2. Ask the host to confirm whether the system handled that request using its own test record.

## What the result means

The page confirms delivery. Only the operator's record can confirm participation in this check. Without it, record participation as unknown.

**When you finish**

Close the demonstration. Keep the operator's records private and leave all network settings unchanged.

## Technical notes

### How it works

Conjure involves a participating network operator. The research station handles registration and transport as separate events. Registration records an intended session. A later event at the station is needed to establish that the experiment actually carried data through it.

### What to check

For a hosted demonstration, ask for a temporary run label and three yes-or-no results from the host’s existing records. Was registration accepted, did the station observe the matching session, and did the expected content arrive? Use one time window and omit network identifiers.

### Example

If the page loads and registration succeeded but the host cannot match a station event, record “page available, path unconfirmed.” A cached response or a different path could produce the same browser result.

Technical reference · [Refraction Networking research](https://refraction.network/)

## Original project

[Source code](https://github.com/refraction-networking/conjure) · [Original README](https://github.com/refraction-networking/conjure/blob/master/README.md)
