# [Psiphon Conduit](https://github.com/Psiphon-Inc/conduit)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Conduit lets volunteers share part of their connection with Psiphon users. A volunteer's device can be online yet carry no traffic when nobody is using it.

## What you need

A volunteer willing to show you their existing station. You can take part as an observer.

## Getting started

1. Ask the volunteer to show you a live activity total without sharing any personal details. You can follow along on their device.
2. Have the volunteer open the station's activity screen.
3. Note the current status and the amount of data transferred.

## Try it on your network

1. Leave the station unchanged for a minute.
2. Compare the data total with your first reading and check for any connection warning.

## What the result means

A rising total indicates activity. An unchanged total can mean the station is idle, so it does not establish a connection failure.

**When you finish**

Close the activity screen without changing the volunteer's settings or sharing activity records.

## Technical notes

### How it works

A Conduit station runs Psiphon’s relay component. A coordination service matches a client to an available station. The station then carries traffic between that client and Psiphon infrastructure. Being available, having an active match and transferring bytes are separate states.

### What to check

Read the station’s own cumulative data total twice and check the number of active connections if visible. Keep the display units and reporting period the same. A whole-device data meter can include unrelated apps. Avoid recording client details.

### Example

A station total rising from 25 to 28 MB over 60 seconds averages 50 kB per second using decimal units. A zero change with no active clients is consistent with an idle station. It gives no estimate of the station’s maximum speed.

## Original project

[Source code](https://github.com/Psiphon-Inc/conduit) · [Original README](https://github.com/Psiphon-Inc/conduit/blob/main/README.md) · [Further reading](https://conduit.psiphon.ca/en/faq)
