# [x-ui (vaxilu)](https://github.com/vaxilu/x-ui)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Management panel**

This edition of x-ui helps you check several servers in one place. One server’s information can go stale while the others keep reporting.

## What you need

A browser and permission to view two servers in an administrator’s x-ui panel.

## Getting started

1. Get the private panel address and a personal login from the administrator.
2. Open the address in your browser, sign in and select the server list.
3. Choose two servers you manage and note their status and latest figures.

## Try it on your network

1. Refresh the list after its normal update interval.
2. Check whether each server is still reporting and whether your own panel page reloads.

## What the result means

If one server stops reporting while the other stays current, the gap may be between that server and the panel. It does not show whether every user has lost service.

**When you finish**

Sign out without restarting either server or changing any accounts.

## Technical notes

### How it works

In the multi-node edition of x-ui, the browser talks to a central panel. Each managed server, called a node, reports its own state to that panel. The page can reload from stored data even while one node has stopped sending updates.

### What to check

Compare the online indicator and load readings for two nodes over two refreshes. Use the last report time if shown. Keep the time your browser refreshed separate from the time the node supplied the data. A steady load alone is normal on an idle server.

### Example

If both rows reload at 10:05 but only node B has reported since 10:00, mark A’s reading as stale. A user connection through A needs its own check.

## Original project

[Source code](https://github.com/vaxilu/x-ui) · [Original README](https://github.com/vaxilu/x-ui/blob/main/README.md)
