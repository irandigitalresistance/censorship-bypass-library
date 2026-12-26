# [Ouinet](https://gitlab.com/equalitie/ouinet)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Ouinet helps apps such as Ceno share saved web pages. A saved article may still be readable when its publisher is offline, but sending a new comment needs a working connection to the site.

## What you need

Ceno for Android and a harmless public page. Use this check only if you are comfortable making the page address public and sharing its contents.

[Ceno Browser](https://ceno.app/en/download.html)

## Getting started

1. Open Ceno on your phone. The app already includes Ouinet.
2. Choose a Public tab. Keep personal pages, accounts and search terms out of this tab.

## Try it on your network

1. Open your chosen page, then tap the Ceno button next to the address.
2. Look at the counts for the website, Ceno network and Ceno cache. Each part of the page can come from a different place.

## What the result means

A cache count above zero means saved material contributed to the page. A direct visit with zero cached items is normal too.

**When you finish**

Close the tab and return to Personal mode. Clearing local copies cannot recall material already shared.

## Technical notes

### How it works

Ouinet treats a web page as a collection of resources. A service called an injector can retrieve and sign public content. Other devices can supply cached copies that the client can verify. A distributed lookup helps find those copies. A valid signature alone cannot establish that the copy is the newest edition.

### What to check

In Ceno’s page details, read the resource counts for the website, Ceno network and Ceno cache. Keep these separate from bytes transferred. A small icon and a large video can each contribute one resource. Avoid collecting the page URLs.

### Example

If the counts are 1, 2 and 7 respectively, seven of ten reported resources came from cache. That is 70% by count. It gives no percentage for bytes and does not tell you which source supplied the article text.

## Original project

[Source code](https://gitlab.com/equalitie/ouinet) · [Original README](https://gitlab.com/equalitie/ouinet/-/blob/main/README.md) · [GitHub mirror](https://github.com/equalitie/ouinet) · [Further reading](https://ceno.app/user-manual/en/public-or-personal.html)
