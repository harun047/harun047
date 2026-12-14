# Harun Ndichu

I'm a systems and network engineer in Nairobi. I build and run Linux and
network infrastructure, and I'm LFCS certified.

## What I've built

- **[TunlKit](https://tunlkit.com)**: a WireGuard-based tunneling platform
  for customers behind CGNAT. Spring Boot control plane, C++ node agent over
  gRPC with mutual TLS, and my own C++ libraries for WireGuard,
  [nftables](https://github.com/harun047/nftpp) and Traefik
  configuration.
- **[nftpp](https://github.com/harun047/nftpp)**: a modern C++ RAII
  wrapper around libnftnl for building nftables rulesets in code. Rule changes
  go through the nftnl batch API, so they apply atomically. It powers
  TunlKit's firewall and NAT rules. Work in progress: better batch error
  handling and docs are next.
- **[Oversight](https://oversight.co.ke)**: billing and subscriber management
  for small ISPs in Kenya, with MikroTik, M-Pesa and Pesapal integration.
- **[RotaEngine](https://rota.co.ke)**: a C++17, Qt6 and SQLite desktop app
  that a school uses for duty scheduling.

## Tools I work with

Linux, MikroTik RouterOS, WireGuard, nftables, netlink, C++, Java and Spring
Boot, TypeScript and React, Docker, Nginx

## Now

- Finishing and documenting nftpp
- Looking for a Linux sysadmin or systems engineering role

## Find me

[harunsys.com](https://harunsys.com) · harun@harunsys.com
