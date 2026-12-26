# [wireguard-go](https://git.zx2c4.com/wireguard-go)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Some WireGuard apps use this software to make a private connection, for example to a shared folder at work. An unstable link can interrupt a file transfer.

## What you need

A workplace WireGuard profile and permission to read a small sample document.

## Getting started

1. Ask your support team which WireGuard app uses this component on your device. Get that app from the official installation page.
2. Open the work profile supplied by support in the app. Keep the profile private.
3. Select the work connection and turn it on if needed.

## Try it on your network

1. Open the shared folder and refresh its contents.
2. Open the sample file without editing it and check the last page.

## What the result means

Seeing the last page shows that the file opened. If the folder loads but the file fails, ask about file permissions before assuming the connection dropped.

**When you finish**

Close the file and turn off the connection only if you turned it on for this check.

## Technical notes

### How it works

wireguard-go reads IP packets from a virtual network interface and exchanges encrypted UDP packets with a configured peer. A handshake establishes shared session keys. The operating system still has to send office traffic through that interface, and the file service checks your permissions separately.

### What to check

If your client displays peer statistics, compare `latest handshake` and the changes in received and sent bytes while opening the document. An idle connection can have an old handshake. A small traffic increase can also come from background communication.

### Example

A recent handshake, traffic in both directions and an “access denied” reply from the file server point to a permission check. Sent bytes increasing with no reply gives less information. It leaves the return path and the service unconfirmed.

Technical reference · [WireGuard peer statistics](https://man7.org/linux/man-pages/man8/wg.8.html)

## Original project

[Source code](https://git.zx2c4.com/wireguard-go) · [Original README](https://git.zx2c4.com/wireguard-go/tree/README.md) · [GitHub mirror](https://github.com/WireGuard/wireguard-go) · [Further reading](https://www.wireguard.com/install/)
