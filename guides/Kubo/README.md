# [Kubo](https://github.com/ipfs/kubo)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Kubo helps you find a particular version of a file by its unique code. Even with the right code, the download can stall if no computer sharing the file is reachable.

## What you need

IPFS Desktop and the content code, called a CID, of a small public picture from a trusted publisher. Other participants may see your network address and the requested code.

## Getting started

1. Follow the official IPFS Desktop guide for your computer. The app includes Kubo.
2. Open the app and check its status for connected computers, called peers. Do not add private files.

## Try it on your network

1. Open the IPFS icon menu, choose Download and paste the picture’s code.
2. Save the picture in an empty folder and check it against the publisher’s preview.

## What the result means

If the picture opens, this computer could retrieve it. Seeing connected peers alone does not mean they have that picture.

**When you finish**

Quit IPFS Desktop from its menu and delete the test download if you no longer need it.

## Technical notes

### How it works

Kubo retrieves IPFS content by a content identifier (`CID`). A file can be split into blocks linked by a root block. The CID identifies that structure and lets Kubo check the blocks it receives. The same file can have different root CIDs when prepared with different chunking settings.

### What to check

Check whether the publisher’s identifier refers to a file or a directory and whether the download actually finished. A local block cache can satisfy some or all of a request. Do not compare the text of the CID directly with a plain file checksum.

### Example

Finding the root block and seeing a filename proves that some metadata was available. If a required image block remains unavailable, the file can still be incomplete. A successful local reopen leaves current peer availability unknown.

Technical reference · [IPFS content identifiers](https://docs.ipfs.tech/concepts/content-addressing/)

## Original project

[Source code](https://github.com/ipfs/kubo) · [Original README](https://github.com/ipfs/kubo/blob/master/README.md) · [Further reading](https://docs.ipfs.tech/install/ipfs-desktop/)
