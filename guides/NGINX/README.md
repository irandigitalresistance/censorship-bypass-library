# [NGINX](https://github.com/nginx/nginx)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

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

## Technical notes

### How it works

NGINX can read a static file from disk and send a search request to an upstream application. In an access log, `$status` is the response sent to the browser. `$upstream_status` describes the upstream result, and `$upstream_response_time` tracks time spent receiving that response in seconds.

### What to check

If the site already records these fields, ask the operator for the test’s status and timing values only. Compare them with `$request_time`, which covers the wider request. A dash in an upstream field is common for a local file. Multiple values can reflect retries.

### Example

A search that took 2.4 seconds with 2.2 seconds upstream spent most of its recorded time on the application side. The remaining 0.2 seconds can include client transfer time. It cannot be attributed entirely to NGINX processing.

Technical reference · [NGINX upstream variables](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)

## Original project

[Source code](https://github.com/nginx/nginx) · [Original README](https://github.com/nginx/nginx/blob/master/README.md) · [Further reading](https://nginx.org/en/docs/beginners_guide.html)
