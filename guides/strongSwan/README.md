# [strongSwan](https://github.com/strongswan/strongswan)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

The strongSwan VPN client can connect your phone to a private office network. Even when the phone shows a VPN symbol, a particular office service may be unavailable.

## What you need

An Android phone, a strongSwan profile file from your administrator and an internal page you may read.

## Getting started

1. Use the Google Play link in the official Android guide to install strongSwan VPN Client.
2. Open the profile file from your administrator with strongSwan and review the office name before saving.
3. Select the saved profile and complete the usual sign-in.

## Try it on your network

1. Check that the app shows the office connection as active.
2. Refresh the internal page and check for a recent update.

## What the result means

An active connection and a fresh page together confirm access to that service. A missing page alone cannot tell you whether the office server is down.

**When you finish**

Close the page and use Disconnect in the app when the office connection is no longer needed.

## Technical notes

### How it works

In an IKEv2 connection, strongSwan negotiates an `IKE_SA` to authenticate the peers and manage the session. A related `CHILD_SA` protects application traffic using IPsec. Its traffic selectors describe which source and destination ranges the agreement covers.

### What to check

If your support team has access to session status, ask whether the IKE association is established, the child association is installed and its incoming and outgoing packet counts change during the page refresh. Share the states and counts without identities or private address ranges.

### Example

`ESTABLISHED` with no installed child association shows progress in negotiation but no confirmed data channel. If both counts increase and the office page asks you to sign in, check the website login separately.

Technical reference · [strongSwan session status and counters](https://docs.strongswan.org/docs/latest/swanctl/swanctlListSas.html)

## Original project

[Source code](https://github.com/strongswan/strongswan) · [Original README](https://github.com/strongswan/strongswan/blob/master/README) · [Further reading](https://docs.strongswan.org/docs/latest/os/androidVpnClient.html)
