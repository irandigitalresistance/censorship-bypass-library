# [Remnawave Backend](https://github.com/remnawave/backend)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Remnawave’s backend keeps account details and usage reports in sync across servers. If one server loses contact, its usage figures can arrive late.

## What you need

Permission to view a Remnawave dashboard and a device assigned to a test account.

## Getting started

1. Ask the administrator for the dashboard address and your own login. The backend runs on their server.
2. Sign in through your browser and choose the test server from the list.
3. Find the test account’s usage and note the figure.

## Try it on your network

1. On the assigned device, use the test account to download a small public sample file from a trusted site.
2. After the usual reporting delay, refresh the dashboard and check the server status and usage.

## What the result means

A completed transfer with an unchanged report may reflect a reporting delay. A successful download and an updated report are separate observations.

**When you finish**

Delete the test download and sign out of the dashboard.

## Technical notes

### How it works

Remnawave separates the backend that keeps user records from the nodes that handle connections. A node can finish a transfer before the backend displays the usage. A user total may also include traffic from other nodes.

### What to check

Match the test account and node to the same time window. Record when the download finished and when the first higher total appeared. Check the node status between readings. Polling frequency limits how precisely you can measure the delay.

### Example

If a file finishes at 10:00:00 and the total first rises at 10:00:30, you observed a 30-second gap. With one check every 30 seconds, the update could have arrived anywhere in that interval.

Technical reference · [Remnawave node component](https://github.com/remnawave/node)

## Original project

[Source code](https://github.com/remnawave/backend) · [Original README](https://github.com/remnawave/backend/blob/main/README.md) · [Further reading](https://docs.rw/)
