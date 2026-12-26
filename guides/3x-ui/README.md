# [3x-ui](https://github.com/MHSanaei/3x-ui)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Management panel**

3x-ui shows how much data an account has used. The dashboard can open even when the person using that account cannot load a page.

## What you need

A browser, permission to view usage in 3x-ui and a device assigned to a test account.

## Getting started

1. Ask the panel owner for the private sign-in page and a personal account that can view usage. Keep everyone’s login details separate.
2. Open the page in a browser, sign in and find the test account in the user list.
3. Note its data total and when the panel last updated.

## Try it on your network

1. On the test device, connect with the assigned account and open a familiar public page.
2. Wait for the next update and compare the total with your note.

## What the result means

A fresh page and a higher total are consistent with traffic passing through the account. Small transfers may fall below the display’s rounding limit.

**When you finish**

Close the page, end any connection you started and sign out of the panel.

## Technical notes

### How it works

3x-ui counts traffic at several levels. An inbound is the entry point that can serve many clients. Its total includes other accounts. The client counter covers one account, including all devices sharing it. If the panel reports MiB, each unit is 1,048,576 bytes.

### What to check

Read the same client’s upload and download counters before and after the test. Wait for a fresh sample, then subtract each starting value from its ending value. If either counter fell, check for a quota reset before calculating usage.

### Example

A rise from 12 to 15 MiB downloaded and from 1 to 1.5 MiB uploaded gives 3.5 MiB of recorded traffic. Background requests can contribute, so the page itself may be smaller.

## Original project

[Source code](https://github.com/MHSanaei/3x-ui) · [Original README](https://github.com/MHSanaei/3x-ui/blob/main/README.md) · [Further reading](https://github.com/MHSanaei/3x-ui/blob/main/docs/content/docs/en/guide/index.mdx)
