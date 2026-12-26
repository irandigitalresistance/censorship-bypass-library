# [rsync](https://github.com/RsyncProject/rsync)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

You can use rsync to keep a second copy of a folder on another computer. If the connection drops, that copy may be missing your latest edits.

## What you need

A Linux computer, the Grsync desktop app and a shared folder on your own network where you may save files.

## Getting started

1. Install Grsync from your Linux software center. It gives rsync a window with buttons.
2. Make one empty test folder on your computer and another on the shared drive. Save a small text file in the first.
3. In Grsync choose the first folder as the source and the second as the destination. Leave all deletion options off.

## Try it on your network

1. Use Simulation to check that only your test file will be copied, then run the copy.
2. Add a line to the original, save and run the copy again. Open the copy on the other computer.

## What the result means

If you see the new line, the second copy arrived. If it is missing, check the selected folders and access to the shared drive.

**When you finish**

Remove only the two test folders you created.

## Technical notes

### How it works

By default, rsync uses file size and modification time to decide which files need updating. For a remote rsync transfer it can reuse matching blocks. A shared drive mounted as a local folder usually looks like a local copy to rsync, which defaults to copying changed files in full.

### What to check

Compare the source and destination sizes, modification times and final line. If Grsync shows statistics, distinguish file length from `Literal data` (new content sent) and `Matched data` (content reused). The preview calculates proposed changes without copying data.

### Example

Adding one line to a 10 MiB file on a mounted drive can cause the whole file to be copied again. A successful second run with zero files transferred can be normal when nothing else changed.

Technical reference · [rsync transfer statistics](https://download.samba.org/pub/rsync/rsync.1)

## Original project

[Source code](https://github.com/RsyncProject/rsync) · [Original README](https://github.com/RsyncProject/rsync/blob/master/README.md) · [Further reading](https://www.opbyte.it/grsync/)
