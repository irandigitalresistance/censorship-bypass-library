# [x-ui (alireza0)](https://github.com/alireza0/x-ui)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Management panel**

This version of x-ui tracks when an account expires and how much data it can use. An exhausted allowance can look like a network outage.

## What you need

A browser, administrator access to this edition of x-ui and a test account.

## Getting started

1. Get the panel’s private sign-in address and a personal administrator login from its owner.
2. Sign in with a browser, open the user list and select the test account.
3. Compare the expiry date with today and look for any data limit.

## Try it on your network

1. Refresh the panel to check that you have the latest figures.
2. If the account is active, use its assigned device to connect and open a familiar public page.

## What the result means

An expired account or a used-up allowance can explain lost access even if the panel responds. An active account alone cannot confirm a working connection.

**When you finish**

End the test connection and sign out of the panel without changing any limits.

## Technical notes

### How it works

This edition of x-ui can start a validity period on first use. A fixed expiry date, a duration counted from activation and a traffic allowance answer different questions. An account can run out of time with data remaining, or run out of data before its end date.

### What to check

Check which expiry mode applies, the panel’s time zone and the current usage period. For a finite quota, subtract the combined upload and download from the allowance. Read the account’s own row, since the server total may include other people.

### Example

An account with 5 GiB allowed, 4 GiB downloaded and 1 GiB uploaded has used its full quota. A future expiry date alone would miss this cause of failure.

## Original project

[Source code](https://github.com/alireza0/x-ui) · [Original README](https://github.com/alireza0/x-ui/blob/main/README.md)
