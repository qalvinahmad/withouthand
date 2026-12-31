# WithoutHand documentation

WithoutHand is an HTTP and HTTPS debugging proxy for developers who want to inspect the traffic of their own apps and devices. It records each request, shows how far it got, and explains a failure with the evidence it found. It is a first stage, tested on Linux against local servers; it has not yet been tested on a real Mac, with a phone, or with a real AI provider, and there is no installer yet.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://withouthand.vercel.app) in a browser.
- Watch the [promo video](https://withouthand.vercel.app/showcase/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- HTTP and HTTPS proxy for HTTP/1.1 and HTTP/2
- Explains failed requests with evidence, marked as fact or likely
- TLS decryption only for hosts you choose
- Breakpoints to edit a request or response
- Map an address to a local file or another host
- WebSocket message inspection
- Network simulation: latency, bandwidth and dropped connections
- HAR export with secrets masked
- Optional Ask AI panel, off by default, that sends findings only
- Command line and desktop interface in English and Indonesian

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Developer Tools |
| Platforms | Linux |
| Built with | Rust, Tokio, hyper, rustls, Tauri, React, TypeScript, Vite |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
