# Censorship Bypass Library

**English** · [فارسی](./README.fa.md)

A guide to 65 projects for studying internet censorship and the tools people use to bypass it. Each entry links to the original repository and explains what the project does, what connections it needs and what can interrupt them.

We test selected software in the [Iran Censorship Simulator](https://github.com/irandigitalresistance/iran-censorship-simulator). The [research notes](https://github.com/irandigitalresistance/iran-censorship-simulator/tree/main/evidence/review) show what we tested in the lab and what we reviewed from source. Results can vary by provider and date.

## Browse by topic

**Access and communication** · [Proxies](#proxies) · [Relay networks](#relay-networks) · [VPNs and remote access](#vpns-and-remote-access) · [Messaging](#messaging) · [Shared and offline content](#shared-and-offline-content)

**Supporting tools and measurement** · [Domain names](#domain-names) · [Web connections](#web-connections) · [Management panels](#management-panels) · [Network measurement](#network-measurement)

**In this repository** · [Nova Tunneling](#nova-tunneling)

## Proxies

**[Xray-core](https://github.com/XTLS/Xray-core)** — Xray-core handles connections for several proxy protocols. A client can reach the relay and still receive no content if the relay cannot reach the destination.

**[V2Ray Core](https://github.com/v2fly/v2ray-core)** — V2Ray Core lets applications route connections through different services. A disruption on one route can interrupt the applications that use it while other traffic continues.

**[sing-box](https://github.com/SagerNet/sing-box)** — sing-box combines proxy connections, routing and domain name lookup. If name lookup fails, sites can become unavailable even when the proxy is online.

**[Shadowsocks C](https://github.com/shadowsocks/shadowsocks-c)** — This C implementation of Shadowsocks relays application traffic through a remote server. Requests that depend on a domain name can fail if the server cannot resolve it.

**[Shadowsocks Go](https://github.com/shadowsocks/shadowsocks-go)** — This archived version of Shadowsocks helps researchers compare older clients with modern ones. Both ends need compatible software, so a connection can fail even on a healthy network.

**[Shadowsocks Rust](https://github.com/shadowsocks/shadowsocks-rust)** — This Rust edition includes both a Shadowsocks client and a relay. Web pages may still load on a network that drops the UDP traffic a voice call depends on.

**[Outline Tunnel Server](https://github.com/OutlineFoundation/tunnel-server)** — Outline’s server handles Shadowsocks connections for multiple users. If its internet connection fails, users can still reach the server but lose access to external sites.

**[Outline Server](https://github.com/OutlineFoundation/outline-server)** — Outline Server manages access to a shared proxy. An administrator may still be able to update accounts during an outage that prevents people from reaching websites through the server.

**[Trojan](https://github.com/trojan-gfw/trojan)** — Trojan carries application requests over an encrypted connection to a proxy. The connection depends on the client being able to verify the server’s identity, even when the server is reachable.

**[Trojan-Go](https://github.com/p4gefau1t/trojan-go)** — This Go implementation of Trojan can carry several requests over one shared connection. If that connection drops, multiple requests can fail together.

**[Hysteria](https://github.com/HyNetworks/hysteria)** — Hysteria carries application traffic through a relay. It depends on a type of traffic called UDP, so a network that blocks UDP can prevent the connection from starting.

**[TUIC](https://github.com/tuic-protocol/tuic)** — TUIC is a shared specification for proxy software. Implementations need compatible versions and a network that carries UDP traffic. A mismatch can interrupt the session before data moves.

**[NaïveProxy](https://github.com/klzgrad/naiveproxy)** — NaïveProxy uses Chromium’s networking software to carry application traffic through a proxy. The connection depends on both the client reaching the proxy and the proxy reaching the requested service.

## Relay networks

**[Tor](https://gitlab.torproject.org/tpo/core/tor)** — Tor carries traffic through a chain of relays. It needs enough reachable relays to form a path, and the final service can still be offline once that path exists.

**[Tor Browser](https://gitlab.torproject.org/tpo/applications/tor-browser)** — Tor Browser uses the Tor network for web browsing. A connection to Tor can succeed while an individual site refuses visitors from the network or takes too long to respond.

**[Orbot for Android](https://github.com/guardianproject/orbot-android)** — Orbot connects Android applications to Tor. When a phone switches between Wi-Fi and mobile data, a break in connectivity can interrupt the apps using that connection.

**[Rdsys](https://gitlab.torproject.org/tpo/anti-censorship/rdsys)** — Tor uses Rdsys to share information about entry points called bridges. If the service goes offline, people may lose access to new information while known bridges keep working.

**[Lyrebird](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/lyrebird)** — Lyrebird provides several ways for Tor software to communicate with a bridge, including obfs4 and meek. An unavailable bridge can interrupt the connection even when ordinary web pages load.

**[Snowflake](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake)** — Snowflake connects people to Tor through temporary volunteer relays. The connection can pause when a volunteer disconnects or when the network interrupts real-time communications.

**[WebTunnel](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/webtunnel)** — WebTunnel connects a Tor client to a bridge over a web connection. A page on the same server may load even if the bridge service is unavailable.

**[Psiphon Tunnel Core](https://github.com/Psiphon-Labs/psiphon-tunnel-core)** — This library manages connections between Psiphon apps and the Psiphon network. An app needs a reachable server to connect, and an interruption later in the session can still stop a download.

**[Psiphon Conduit](https://github.com/Psiphon-Inc/conduit)** — Conduit lets volunteers relay connections between users and the Psiphon network. Service depends on both the user's connection to the volunteer and the volunteer's connection to Psiphon.

**[Lantern Headless Client](https://github.com/getlantern/lantern-headless-client)** — This client connects applications to Lantern without a graphical interface. An application can reach the local client but receive no page if the client loses contact with Lantern.

**[I2P](https://github.com/i2p/i2p.i2p)** — The Java implementation of I2P connects peers and services within a separate network. Internal sites can remain available while ordinary websites are unreachable because access to the public web requires a separate gateway.

**[Conjure](https://github.com/refraction-networking/conjure)** — Conjure is a research system in which a participating network operator relays traffic. Its availability depends on whether the connection passes through infrastructure that supports the system.

## VPNs and remote access

**[wireguard-go](https://git.zx2c4.com/wireguard-go)** ([GitHub mirror](https://github.com/WireGuard/wireguard-go)) — This implementation of WireGuard creates an encrypted link between devices. It needs a network that carries UDP traffic, and sustained packet loss can interrupt the link.

**[AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go)** — AmneziaWG is a VPN derived from WireGuard. Both ends need compatible software and a working UDP path, so a version mismatch can disrupt the connection even on a healthy network.

**[OpenVPN](https://github.com/OpenVPN/openvpn)** — OpenVPN connects devices or whole networks through an encrypted tunnel. Both ends must agree on how to carry traffic, and a network restriction on that traffic can interrupt the tunnel.

**[OpenVPN 3 Core](https://github.com/OpenVPN/openvpn3)** — OpenVPN 3 Core is a library that applications use to connect to OpenVPN servers. A reachable server can still refuse a session if the client and server require incompatible features.

**[OpenConnect](https://gitlab.com/openconnect/openconnect)** — OpenConnect lets people connect to a private network from another location. A slow or unstable link to the organization’s gateway can interrupt a session even after a successful sign-in.

**[ocserv](https://gitlab.com/openconnect/ocserv)** — Organizations use ocserv to accept remote connections to their network. A user can connect to the gateway but still lose access to a particular service if its internal network is down.

**[strongSwan](https://github.com/strongswan/strongswan)** — Organizations use strongSwan to connect devices or offices over a private link. If the network interrupts encrypted traffic, users may appear connected while no data arrives.

**[SoftEther VPN](https://github.com/SoftEtherVPN/SoftEtherVPN)** — SoftEther connects users or entire sites to a private network using several VPN protocols. A session can start successfully yet leave individual services unreachable if the VPN server has no route to them.

**[Windscribe Desktop](https://github.com/Windscribe/Desktop-App)** — This public mirror contains Windscribe’s desktop VPN application. A connection depends on access to the selected server, and an interruption between that server and a website can still prevent a page from loading.

**[Portable OpenSSH](https://github.com/openssh/openssh-portable)** — OpenSSH lets people sign in to a remote computer and transfer files. On an unstable connection, a short sign-in may succeed while a longer transfer stops midway.

## Messaging

**[Briar](https://code.briarproject.org/briar/briar)** — Briar synchronizes messages directly between contacts. Nearby contacts can exchange messages over a local link during an internet outage, while delivery to a distant contact can wait until a connection returns.

**[Signal TLS Proxy](https://github.com/signalapp/Signal-TLS-Proxy)** — Signal’s proxy relays traffic between the messaging app and Signal’s servers. If the proxy loses its connection to Signal, messages can stall even while the app can reach the proxy.

**[Telegram MTProxy](https://github.com/TelegramMessenger/MTProxy)** — MTProxy relays Telegram traffic between the app and Telegram’s network. Slow or interrupted links on either side can delay updates in the app.

## Shared and offline content

**[Ceno Browser for Android](https://gitlab.com/ceno-app/ceno-android)** ([GitHub mirror](https://github.com/ceno-app/ceno-android)) — Ceno is an Android browser that can retrieve copies of public web pages from other users. When the original site is offline, a page may still open if a reachable peer holds a copy, though it may be out of date.

**[Ouinet](https://gitlab.com/equalitie/ouinet)** ([GitHub mirror](https://github.com/equalitie/ouinet)) — Ouinet is the library behind Ceno's shared web cache. It can retrieve stored content from reachable peers, but a stored page alone cannot process a new form submission.

**[Kubo](https://github.com/ipfs/kubo)** — Kubo is software for running an IPFS node that finds and shares content by its identifier. Even with a valid identifier, a file stays unavailable if no reachable node holds its data.

**[qBittorrent](https://github.com/qbittorrent/qBittorrent)** — qBittorrent downloads and shares files in pieces across a network of peers. A transfer can stall near completion if none of the connected peers has the remaining pieces.

**[rsync](https://github.com/RsyncProject/rsync)** — Publishers use rsync to keep copies of files in sync across servers. If the link to the source goes down, a mirror can keep serving its last copy while new changes wait.

**[libkiwix](https://github.com/kiwix/libkiwix)** — Kiwix applications use this library to read and search offline collections. A local collection stays usable during an outage, but it contains only the material included when that edition was prepared.

## Domain names

**[Unbound](https://github.com/NLnetLabs/unbound)** — Unbound looks up the addresses of websites and saves the answers for reuse. If its connection to other name services fails, familiar sites may still open while new lookups fail.

**[CoreDNS](https://github.com/coredns/coredns)** — CoreDNS helps applications find services by name on private and public networks. It can still answer for local services during an outage while queries that depend on external DNS servers fail.

**[AdGuard DNSProxy](https://github.com/AdguardTeam/dnsproxy)** — This tool looks up website addresses through one or more name services. It can reuse a saved answer during an outage, but a new lookup needs a working connection to a service.

**[Stubby](https://github.com/getdnsapi/stubby)** — Stubby sends requests for website addresses over an encrypted connection. Lookups can fail if the service goes offline or its identity cannot be verified.

**[dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)** — This proxy encrypts requests for website addresses. It needs access to a compatible service, and a correct address alone cannot guarantee that the website will open.

**[doh-server](https://github.com/DNSCrypt/doh-server)** — This server receives address requests over a secure web connection. It can accept a request but return no usable answer if it loses contact with the service that looks up the address.

**[odoh-go](https://github.com/cloudflare/odoh-go)** — This archived library splits a domain lookup between two services. One sees the user’s address and the other reads the question. If either service is unreachable, the lookup fails.

## Web connections

**[NGINX](https://github.com/nginx/nginx)** — NGINX serves web content and forwards requests to application servers. When an application server goes offline, NGINX may still serve local files while requests for live data fail.

**[aioquic](https://github.com/aiortc/aioquic)** — This Python library helps applications connect to websites using HTTP/3. Networks that restrict UDP traffic can interrupt these connections while other web requests still succeed.

**[quiche](https://github.com/cloudflare/quiche)** — Cloudflare’s quiche library helps applications and web servers communicate over HTTP/3. If network traffic can travel in only one direction, the exchange cannot complete.

**[quic-go](https://github.com/quic-go/quic-go)** — This library provides QUIC connections for applications written in Go. Lost packets can slow a transfer, and a network that blocks UDP traffic prevents the connection from starting.

**[masque-go](https://github.com/quic-go/masque-go)** — This library lets applications exchange short messages through a web proxy. The proxy may accept a connection but receive no replies if the network between it and the destination drops those messages.

**[connect-ip-go](https://github.com/quic-go/connect-ip-go)** — Applications use this library to carry network traffic through a web proxy. The proxy needs both a route to the destination network and permission to send traffic there.

## Management panels

**[3x-ui](https://github.com/MHSanaei/3x-ui)** — 3x-ui lets administrators manage Xray accounts and monitor usage in a browser. The dashboard can stay available even when users lose their connection to the relay.

**[x-ui (vaxilu)](https://github.com/vaxilu/x-ui)** — This Xray panel manages users across multiple servers. If the panel loses contact with one server, its status can fall out of date while the others keep reporting.

**[x-ui (alireza0)](https://github.com/alireza0/x-ui)** — This version of x-ui tracks traffic allowances and account expiry. Its records help distinguish an expired account from an interruption between the user and the server.

**[Marzban](https://github.com/Gozargah/Marzban)** — Marzban brings Xray user accounts and subscriptions into one dashboard. Clients need access to the subscription service to receive updates, even when their existing connections still work.

**[Hiddify Manager](https://github.com/hiddify/Hiddify-Manager)** — Hiddify Manager brings several proxy services into one control panel. Users can have different experiences on the same network when it restricts only some kinds of traffic.

**[Remnawave Backend](https://github.com/remnawave/backend)** — Remnawave’s backend coordinates accounts and managed servers. A break in communication with a server can delay account changes and usage reports for that server.

## Network measurement

**[OONI Probe CLI](https://github.com/ooni/probe-cli)** — OONI Probe measures whether websites and online services respond from a particular network. A temporary outage or a problem at the website can also cause a failed test.

**[curl and libcurl](https://github.com/curl/curl)** — curl and its library transfer data and help researchers compare how services respond across networks. A request can fail at several stages, from looking up the address to verifying the server’s identity or receiving the content.

## Nova Tunneling

**[Nova Tunneling](./Nova%20Tunneling/)** — NovaNet is the project maintained here. It explores how data travels over a live call. An unstable or interrupted call can slow or stop the transfer even when ordinary messages still arrive.

[Back to topics](#browse-by-topic) · [فارسی](./README.fa.md)
