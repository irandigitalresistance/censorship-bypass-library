# [NGINX](https://github.com/nginx/nginx)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md)

**Server or shared service**

NGINX can show stored pages itself and pass other requests to another program. That is why a shop’s logo might still load while its search box stops responding.

## What you need

A site you operate or have permission to test. Its owner should confirm that NGINX serves a fixed page and passes a search request to another application.

## Getting started

1. Get the address of a simple page and a harmless search word that should return a known item.
2. Open a fresh browser window on your normal connection. For this check the site owner runs NGINX, so you only need the browser.

## Try it on your network

1. Open the fixed page and check a heading or picture.
2. Use the site’s search box once and look for the expected item.

## What the result means

If the fixed page loads but the search fails, the search service or its connection may need attention. This comparison alone cannot isolate the fault.

**When you finish**

Close the browser window. You do not need to restart or change the web server.

## Original project

[Source code](https://github.com/nginx/nginx) · [Original README](https://github.com/nginx/nginx/blob/master/README.md) · [Further reading](https://nginx.org/en/docs/beginners_guide.html)
