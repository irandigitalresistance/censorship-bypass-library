# [OONI Probe CLI](https://github.com/ooni/probe-cli)

[Censorship Bypass Library](../../README.md#network-measurement) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

OONI Probe checks whether a website or service answers from a particular network. It helps document a problem, but a failed check can also mean the website itself was down.

## What you need

The linked code is the command-line edition. The mobile app is easier to try. Tests can be visible to the network and results may be public. Read the risks before deciding whether to run one.

[Read the risks first](https://ooni.org/about/risks/) · [OONI Explorer guide](https://ooni.org/support/ooni-explorer/) · [OONI Probe apps](https://ooni.org/install/)

## Getting started

1. If you only want to read existing results, open OONI Explorer. You can do that without running a test.
2. For a new measurement, get OONI Probe from the official app page. Review the data sharing and automatic testing options before proceeding. Skip the test if exposure could put you at risk.

## Try it on your network

1. On a network where testing is permitted, choose a single service you normally use instead of running the entire collection.
2. Open the result and note the service, time and outcome. Compare it with what happened when you used that service normally.

## What the result means

An unexpected result is a reason to investigate. It does not establish who caused the problem. A result in Explorer may describe someone else’s network.

**When you finish**

Review automatic tests before closing the app. Stopping future tests does not remove measurements already published.

## Technical notes

### How it works

OONI’s Web Connectivity test compares observations from a network with a control measurement. Its results can distinguish DNS lookup, TCP connection and web request failures. An anomaly means the observations differed in a way that needs interpretation. Other OONI tests have their own fields and decision rules.

### What to check

Use an existing public result in OONI Explorer. Compare the test name and version, time in UTC, network number (`ASN`), tested service and failure stage. Check whether the control also failed. Avoid publishing private targets, personal identifiers or additional logs.

### Example

If three reports show a timeout and two also show control errors, those two have a weak comparison. Keep them separate from the report with a successful control. Even repeated timeouts alone cannot establish intent or identify a filtering device.

Technical reference · [OONI Web Connectivity methodology](https://ooni.org/nettest/web-connectivity/)

## Original project

[Source code](https://github.com/ooni/probe-cli) · [Original README](https://github.com/ooni/probe-cli/blob/master/Readme.md) · [Further reading](https://ooni.org/support/ooni-probe-mobile/)
