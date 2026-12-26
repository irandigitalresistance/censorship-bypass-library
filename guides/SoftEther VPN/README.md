# [SoftEther VPN](https://github.com/SoftEtherVPN/SoftEtherVPN)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

SoftEther VPN lets people at different locations share a private network. You might be able to read a branch office calendar while its shared drive is still out of reach.

## What you need

A Windows computer, a connection file from your office and two internal resources you may open.

## Getting started

1. Install the office-approved SoftEther VPN Client and open VPN Client Manager.
2. Under Connect choose Import VPN Connection Setting and select the file your office supplied.
3. Open the imported office connection and sign in if asked.

## Try it on your network

1. Refresh an internal page such as the branch calendar.
2. Open a shared folder and check that its file list loads.

## What the result means

If only one resource opens, the office connection is carrying some traffic. The other resource may need separate permission or may be offline.

**When you finish**

Close both resources and disconnect the office session in Client Manager when finished.

## Technical notes

### How it works

In the native SoftEther client, a virtual network adapter exchanges Ethernet frames with a Virtual Hub. The hub acts like a network switch. Connecting to it and obtaining usable IP settings, often through DHCP, are separate steps. The calendar and the file share can then use different application protocols.

### What to check

Look at the connection state and whether the virtual adapter has an address appropriate for the office. Ask support to confirm the range privately. Compare a name lookup error, a connection timeout and a file permission prompt as distinct outcomes.

### Example

If the calendar loads and the file server asks for credentials, both services have replied. If the adapter has only a self-assigned `169.254.x.x` address where the office expects DHCP, check address assignment first.

Technical reference · [SoftEther Virtual Hub functions](https://www.softether.org/4-docs/1-manual/3/3.4)

## Original project

[Source code](https://github.com/SoftEtherVPN/SoftEtherVPN) · [Original README](https://github.com/SoftEtherVPN/SoftEtherVPN/blob/master/README.md) · [Further reading](https://www.softether.org/4-docs/1-manual/4/4.4)
