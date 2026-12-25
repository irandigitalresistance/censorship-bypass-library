# Censorship Bypass Library

**English** · [فارسی](./README.fa.md)

Why do messages still arrive when calls keep dropping? How can you read an article when its website is down? Explore 65 projects and our own Nova tool to see how people stay connected and where each approach can fail.

**Choose a name to open its guide.** You’ll find what you need, how to get started and a small check you can try on your own network. Some entries are apps. Others are parts of a service you may already use.

We also test selected projects in the [Iran Censorship Simulator](https://github.com/irandigitalresistance/iran-censorship-simulator). These guides work independently of the lab.

## Browse by topic

**Access and communication** · [Proxies](#proxies) · [Relay networks](#relay-networks) · [VPNs and remote access](#vpns-and-remote-access) · [Messaging](#messaging) · [Shared and offline content](#shared-and-offline-content)

**Supporting tools and measurement** · [Domain names](#domain-names) · [Web connections](#web-connections) · [Management panels](#management-panels) · [Network measurement](#network-measurement)

**In this repository** · [Nova Tunneling](#nova-tunneling)

## Proxies

**[Xray-core](./guides/Xray-core/README.md)** — Some apps use Xray-core to send your requests through another computer. Your app can show a connection to that computer even if it cannot reach the page you asked for.

**[V2Ray Core](./guides/V2Ray%20Core/README.md)** — V2Ray Core helps apps send data through different connections. A browser can work while another app on the same device cannot refresh its content.

**[sing-box](./guides/sing-box/README.md)** — sing-box helps apps find a site by name and connect to it. If the name lookup fails, the page can stay blank even though the app is online.

**[Shadowsocks C](./guides/Shadowsocks%20C/README.md)** — This version of Shadowsocks passes requests on to a website for you. If the computer in the middle cannot find the site’s address, a page may stay blank even after you connect.

**[Shadowsocks Go](./guides/Shadowsocks%20Go/README.md)** — This older edition of Shadowsocks has been retired. Its documentation can help you make sense of an old connection test, especially when newer apps no longer support the same features.

**[Shadowsocks Rust](./guides/Shadowsocks%20Rust/README.md)** — The Rust edition of Shadowsocks supports different kinds of app traffic. A page can load normally while an audio check breaks up on the same network.

**[Outline Tunnel Server](./guides/Outline%20Tunnel%20Server/README.md)** — An Outline server carries requests for people who share a private service. They may stay connected to the server even when it loses its internet connection.

**[Outline Server](./guides/Outline%20Server/README.md)** — Outline Server manages who can use a shared connection. You join through an invitation in the Outline app. Even a valid invitation needs the server to be online.

**[Trojan](./guides/Trojan/README.md)** — Trojan is a way for an app to send requests through an encrypted connection. A warning about the server’s identity can stop a page from loading even when the network is up.

**[Trojan-Go](./guides/Trojan-Go/README.md)** — Trojan-Go can carry several requests over one connection. If that shared link drops, two pages can stop loading at the same time.

**[Hysteria](./guides/Hysteria/README.md)** — Hysteria carries your app’s traffic through a shared server. A small page may open quickly on an unstable connection while a larger download stops halfway.

**[TUIC](./guides/TUIC/README.md)** — TUIC describes how a connection app and a relay exchange data. If they use different versions of the rules, a page may never load.

**[NaïveProxy](./guides/Na%C3%AFveProxy/README.md)** — NaïveProxy lets an app ask another computer to fetch a page for you. The app can reach that computer and still show a blank page if the computer has lost its own internet connection.

## Relay networks

**[Tor](./guides/Tor/README.md)** — Tor passes a request through several computers before it reaches a website. If one part of that path stops responding, a page may take longer to open or fail to load.

**[Tor Browser](./guides/Tor%20Browser/README.md)** — Tor Browser sends your browsing through a series of computers run by volunteers. It can connect successfully even if a particular website still asks for an extra check or refuses a visit.

**[Orbot for Android](./guides/Orbot%20for%20Android/README.md)** — Orbot lets you send traffic from selected Android apps through Tor. One app can be connected while another still uses your phone’s usual connection.

**[Rdsys](./guides/Rdsys/README.md)** — Rdsys helps Tor share information about entry points called bridges. If that information service goes down, someone with an existing connection may keep browsing while a newcomer cannot get started.

**[Lyrebird](./guides/Lyrebird/README.md)** — Lyrebird is a helper inside Tor software. It handles several ways of reaching a Tor entry point. If that first connection fails, the browser may get stuck before it even asks for a page.

**[Snowflake](./guides/Snowflake/README.md)** — With Snowflake, a volunteer’s device briefly helps your browser connect to Tor. If the volunteer goes offline, you may notice a pause, much like a call breaking up when someone loses their signal.

**[WebTunnel](./guides/WebTunnel/README.md)** — WebTunnel connects Tor Browser to a computer that provides an entry into Tor. A normal web page on that computer can still open when its Tor service is unavailable.

**[Psiphon Tunnel Core](./guides/Psiphon%20Tunnel%20Core/README.md)** — This library manages connections inside Psiphon apps. A page may start loading and then stop if the app loses touch with its server.

**[Psiphon Conduit](./guides/Psiphon%20Conduit/README.md)** — Conduit lets volunteers share part of their connection with Psiphon users. A volunteer's device can be online yet carry no traffic when nobody is using it.

**[Lantern Headless Client](./guides/Lantern%20Headless%20Client/README.md)** — This version of Lantern runs in the background without its own window. A browser can reach it on your computer even when it has lost contact with Lantern's servers.

**[I2P](./guides/I2P/README.md)** — I2P connects services inside a separate network. A community page there can still open even when an ordinary website is unavailable.

**[Conjure](./guides/Conjure/README.md)** — Conjure is a research system that relies on equipment run by participating network operators. A demonstration may work on a campus network but be unavailable on another connection.

## VPNs and remote access

**[wireguard-go](./guides/wireguard-go/README.md)** — Some WireGuard apps use this software to make a private connection, for example to a shared folder at work. An unstable link can interrupt a file transfer.

**[AmneziaWG Go](./guides/AmneziaWG%20Go/README.md)** — AmneziaWG Go is part of the software some VPN apps use to reach a private network. An older app and a newer server may disagree about how to connect even when ordinary websites load.

**[OpenVPN](./guides/OpenVPN/README.md)** — OpenVPN can connect your laptop to a workplace network so you can read an internal noticeboard. The connection may fail if your saved settings no longer match the workplace service.

**[OpenVPN 3 Core](./guides/OpenVPN%203%20Core/README.md)** — OpenVPN 3 Core is the part of apps such as OpenVPN Connect that handles VPN connections. A company server may answer but still decline a connection if it requires a feature the app lacks.

**[OpenConnect](./guides/OpenConnect/README.md)** — OpenConnect helps you reach a workplace or campus network from home. Signing in may succeed even when a particular internal site is unavailable.

**[ocserv](./guides/ocserv/README.md)** — Ocserv is the part of a remote access service that runs at a school or workplace. A problem inside the organization can leave you connected to its front door but unable to reach the files you need.

**[strongSwan](./guides/strongSwan/README.md)** — The strongSwan VPN client can connect your phone to a private office network. Even when the phone shows a VPN symbol, a particular office service may be unavailable.

**[SoftEther VPN](./guides/SoftEther%20VPN/README.md)** — SoftEther VPN lets people at different locations share a private network. You might be able to read a branch office calendar while its shared drive is still out of reach.

**[Windscribe Desktop](./guides/Windscribe%20Desktop/README.md)** — Windscribe connects your computer to a VPN service. You might be able to sign in and see your account while a connection to the selected server still fails.

**[Portable OpenSSH](./guides/Portable%20OpenSSH/README.md)** — OpenSSH lets you sign in to a remote computer and transfer files securely. On a shaky connection you might sign in successfully but lose the connection halfway through a transfer.

## Messaging

**[Briar](./guides/Briar/README.md)** — Briar lets two people exchange messages directly. Nearby contacts can sometimes keep chatting during an internet outage, but a distant contact may get the message later.

**[Signal TLS Proxy](./guides/Signal%20TLS%20Proxy/README.md)** — A Signal proxy passes messages between your app and Signal's servers. A message can wait in the app if either part of that journey is interrupted.

**[Telegram MTProxy](./guides/Telegram%20MTProxy/README.md)** — MTProxy relays Telegram traffic. If its network connection slows down, a note saved on your phone may take longer to appear on your computer.

## Shared and offline content

**[Ceno Browser for Android](./guides/Ceno%20Browser%20for%20Android/README.md)** — Ceno is an Android browser that can open a copy of a public article shared by another reader. If nobody has a recent copy, you may see an older version or no page at all.

**[Ouinet](./guides/Ouinet/README.md)** — Ouinet helps apps such as Ceno share saved web pages. A saved article may still be readable when its publisher is offline, but sending a new comment needs a working connection to the site.

**[Kubo](./guides/Kubo/README.md)** — Kubo helps you find a particular version of a file by its unique code. Even with the right code, the download can stall if no computer sharing the file is reachable.

**[qBittorrent](./guides/qBittorrent/README.md)** — qBittorrent collects pieces of a file from other people. A download can stop at 99 percent if no one connected has the last piece.

**[rsync](./guides/rsync/README.md)** — You can use rsync to keep a second copy of a folder on another computer. If the connection drops, that copy may be missing your latest edits.

**[libkiwix](./guides/libkiwix/README.md)** — Kiwix uses this library to let you read a collection of articles without internet access. You can only read what was included in the edition you downloaded.

## Domain names

**[Unbound](./guides/Unbound/README.md)** — Unbound looks up website addresses and remembers the answers for a while. During an outage, a site you opened earlier may still load while a new one fails.

**[CoreDNS](./guides/CoreDNS/README.md)** — CoreDNS helps programs and devices find services by name. A workplace calendar might still open on the local network while sites outside the office are unavailable.

**[AdGuard DNSProxy](./guides/AdGuard%20DNSProxy/README.md)** — AdGuard DNSProxy helps a device turn a site name into an address. It may remember the address of a familiar site even when it cannot look up a new one.

**[Stubby](./guides/Stubby/README.md)** — Stubby can send requests for website addresses over an encrypted connection. If it cannot confirm the identity of the answering service, a lookup may stop before your browser reaches the site.

**[dnscrypt-proxy](./guides/dnscrypt-proxy/README.md)** — This background program can protect the requests your computer makes to find website addresses. It needs a compatible service on the other end, and a successful lookup still leaves the website itself to respond.

**[doh-server](./guides/doh-server/README.md)** — This service receives requests for website addresses over an encrypted web connection. It can accept a request yet return no address if the next service in the chain is down.

**[odoh-go](./guides/odoh-go/README.md)** — This archived project splits a website address lookup between two services. One sees where the request came from, the other reads the name. If either is unavailable, the lookup can fail.

## Web connections

**[NGINX](./guides/NGINX/README.md)** — NGINX can show stored pages itself and pass other requests to another program. That is why a shop’s logo might still load while its search box stops responding.

**[aioquic](./guides/aioquic/README.md)** — Developers use aioquic to build apps that exchange information over newer web connections. An ordinary browser may still open a page when the app’s particular connection fails.

**[quiche](./guides/quiche/README.md)** — Cloudflare’s quiche library helps web servers deliver pages using a newer kind of web connection called HTTP/3. If that connection fails, your browser may quietly use another one.

**[quic-go](./guides/quic-go/README.md)** — Some web servers, including Caddy, use quic-go to send pages and files. A weak connection may let a short page open but interrupt a longer download.

**[masque-go](./guides/masque-go/README.md)** — This library lets an app send small packets of data through an intermediary, for example during a voice check. The app can connect to the intermediary even when no sound comes back.

**[connect-ip-go](./guides/connect-ip-go/README.md)** — An app can use this library to carry traffic through a shared gateway to a private network. The gateway may allow access to a team page but have no way to reach a different office.

## Management panels

**[3x-ui](./guides/3x-ui/README.md)** — 3x-ui shows how much data an account has used. The dashboard can open even when the person using that account cannot load a page.

**[x-ui (vaxilu)](./guides/x-ui%20%28vaxilu%29/README.md)** — This edition of x-ui helps you check several servers in one place. One server’s information can go stale while the others keep reporting.

**[x-ui (alireza0)](./guides/x-ui%20%28alireza0%29/README.md)** — This version of x-ui tracks when an account expires and how much data it can use. An exhausted allowance can look like a network outage.

**[Marzban](./guides/Marzban/README.md)** — Marzban manages accounts and the connection details that apps receive through a subscription. An app can keep using saved details even when it cannot retrieve updates.

**[Hiddify Manager](./guides/Hiddify%20Manager/README.md)** — Hiddify Manager puts several connection services in one dashboard. A working account page tells you little about whether your app can reach the site you need.

**[Remnawave Backend](./guides/Remnawave%20Backend/README.md)** — Remnawave’s backend keeps account details and usage reports in sync across servers. If one server loses contact, its usage figures can arrive late.

## Network measurement

**[OONI Probe CLI](./guides/OONI%20Probe%20CLI/README.md)** — OONI Probe checks whether a website or service answers from a particular network. It helps document a problem, but a failed check can also mean the website itself was down.

**[curl and libcurl](./guides/curl%20and%20libcurl/README.md)** — curl can ask for a page without opening a browser. If a browser shows a saved copy, a fresh request with curl can help you see whether the site is answering right now.

## Nova Tunneling

**[Nova Tunneling](./Nova%20Tunneling/README.md)** — NovaNet is our project for studying how a data connection depends on a live call. Messages may still arrive while an interruption to the call stops a transfer.

[Back to topics](#browse-by-topic) · [فارسی](./README.fa.md)
