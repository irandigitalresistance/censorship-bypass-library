# [qBittorrent](https://github.com/qbittorrent/qBittorrent)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

qBittorrent collects pieces of a file from other people. A download can stop at 99 percent if no one connected has the last piece.

## What you need

A computer and a small torrent from its publisher that you may legally download and share. Other participants can see your network address, and the app can upload pieces during the download.

[qBittorrent downloads](https://www.qbittorrent.org/download)

## Getting started

1. Install qBittorrent from the project’s download page.
2. Open the publisher’s torrent file in qBittorrent. Check the file names and total size before choosing an empty destination folder.

## Try it on your network

1. Start the transfer and see whether the percentage increases.
2. Check whether the download reaches 100 percent and matches the expected file size. There is no need to run anything.

## What the result means

Complete means the pieces passed the transfer checks. It does not guarantee that the contents are safe. A stalled transfer may simply lack people sharing the file.

**When you finish**

Pause the test item and remove it from the list. Keep the downloaded files unless you meant to discard them.

## Technical notes

### How it works

qBittorrent uses libtorrent to fetch and verify pieces. In a version 1 torrent, the publisher’s metadata lists a hash for each piece. A connected peer can offer just a subset of pieces. A seed has the entire torrent, although several partial peers together can also provide a complete copy.

### What to check

Compare progress, connected seeds, availability and the transfer’s error message. A disk write error calls for checking storage. If peers are connected but none offers a required piece, a faster connection alone cannot finish the transfer.

### Example

If 99 of 100 equal pieces have been verified and every connected peer lacks the same last piece, progress can stay at 99%. A matching piece hash confirms consistency with the torrent metadata. It says nothing about whether a downloaded program is trustworthy.

Technical reference · [BitTorrent version 1 (BEP 3)](https://www.bittorrent.org/beps/bep_0003.html)

## Original project

[Source code](https://github.com/qbittorrent/qBittorrent) · [Original README](https://github.com/qbittorrent/qBittorrent/blob/master/README.md)
