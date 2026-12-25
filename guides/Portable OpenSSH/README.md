# [Portable OpenSSH](https://github.com/openssh/openssh-portable)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md)

**App or utility**

OpenSSH lets you sign in to a remote computer and transfer files securely. On a shaky connection you might sign in successfully but lose the connection halfway through a transfer.

## What you need

An account on a computer that already offers OpenSSH file transfers, a small sample document and an approved file transfer app.

## Getting started

1. Ask the computer owner for the approved app and a saved connection for your account. The file transfer service is called SFTP.
2. Open that connection in the app. Have the owner verify the computer's identity before you accept a first connection.
3. Stop on any identity warning. Otherwise sign in with your own account.

## Try it on your network

1. Find the sample document on the remote computer and note its size.
2. Download a copy to an empty folder and compare the two file sizes.

## What the result means

Matching sizes are a useful first check that the transfer finished. A smaller copy suggests that the download was incomplete.

**When you finish**

Sign out and remove only the downloaded test copy. Leave the original on the other computer.

## Original project

[Source code](https://github.com/openssh/openssh-portable) · [Original README](https://github.com/openssh/openssh-portable/blob/master/README) · [Further reading](https://www.openssh.org/manual.html)
