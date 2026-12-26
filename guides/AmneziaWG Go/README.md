# [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

AmneziaWG Go is part of the software some VPN apps use to reach a private network. An older app and a newer server may disagree about how to connect even when ordinary websites load.

## What you need

A connection file and a private test page provided by your network owner.

## Getting started

1. Ask the owner which AmneziaWG app uses this component on your device. Use the official app guide to obtain it.
2. Check that the app version matches one the owner supports.
3. Open the file supplied by the owner using the app's import option and select that connection.

## Try it on your network

1. Check whether the app reports a connection.
2. Open the private test page and look for its expected heading.

## What the result means

A connection without the expected page may indicate a problem reaching that particular service. The app version can help the owner check compatibility.

**When you finish**

Close the page and restore the connection to its previous state.

## Technical notes

### How it works

AmneziaWG Go runs the network interface inside a user-space process. The app first reads the profile, then creates a virtual interface and tries to establish a session with its peer. Different releases can recognize different profile fields. A successful import only confirms that the local app accepted the file.

### What to check

Compare the app version and supported profile generation with the owner’s records. If available, check for an import error, a recent handshake and a change in received bytes during the page request. Never paste the profile or its keys into a report.

### Example

An “unknown field” error during import occurs before the peer can reply. A recent handshake followed by a page name lookup error places the problem later, at the stage where the device needs the internal site’s address.

## Original project

[Source code](https://github.com/amnezia-vpn/amneziawg-go) · [Original README](https://github.com/amnezia-vpn/amneziawg-go/blob/master/README.md) · [Further reading](https://docs.amnezia.org/documentation/instructions/use-amneziawg-app/)
