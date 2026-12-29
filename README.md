# Ballistica – Client IP API Modification

This repository is a modified fork of [Ballistica](https://github.com/efroemling/ballistica), introducing additional server-side networking functionality for **modding, server administration, security, and development purposes**.

One of the additions exposes the remote IP address of connected clients through the Python API:

```python
import bascenev1 as bs

ip = bs.get_client_ip(client_id)
```

## Disclaimer & Intended Use

This modification is provided strictly for legitimate modding, educational, development, and server administration purposes.

The functionality exposed by this modification is intended to help server operators manage their servers, investigate suspicious activity, prevent abuse, and improve server security.

**This modification must not be used for malicious purposes**, including but not limited to:

- Harassing, stalking, threatening, or targeting players.
- Doxxing or publicly exposing players' IP addresses.
- Unauthorized tracking, surveillance, or identification of individuals.
- Using collected information to conduct attacks or other unlawful activities.

Server operators are responsible for how they use this functionality and must comply with applicable privacy laws and regulations. IP addresses should be handled responsibly, stored securely when necessary, and never disclosed publicly without a legitimate basis.

By using this modification, you acknowledge that you are responsible for your use of the software and any information obtained through it.

**This project is an independent community modification and is not an official Ballistica release or endorsed by the original developers.**

## Upstream Project

Original project: https://github.com/efroemling/ballistica
