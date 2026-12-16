# Ekin Deveci

I measure how secure things on the internet really are, and I build small security tools in Python.

I'm finishing Computer Science at Dalhousie University (December 2026) with the Certificate in Communication Technologies and Cyber Security. I've done two NSERC-funded research terms, one on post-quantum TLS and one using Shodan to study exposed IoT devices and industrial control systems, plus a co-op at IMP Aerospace & Defence.

## Who in Canada is ready for quantum computers?

[![Dot chart: of 746 Canadian domains scanned, 333 have post-quantum TLS. 325 of those end at a CDN and 8 on their own servers.](pqc-canada.svg)](https://ekindeveci1907.github.io/dashboard/)

My summer 2026 research at Dalhousie. I wrote a scanner that makes one TLS handshake to each of 2,761 domains in 34 countries and records which ones have moved to post-quantum encryption. The data and the code are public, so anyone can rebuild the numbers.

[Live dashboard](https://ekindeveci1907.github.io/dashboard/) · [Code](https://github.com/EkinDeveci1907/dashboard)

## Security tools

- [home-soc-lite](https://github.com/EkinDeveci1907/home-soc-lite) reads login, web and firewall logs and catches brute force, password spraying, off-hours admin logins and scanning. Each rule is one SQL query mapped to MITRE ATT&CK. On the sample logs it found all 12 attacks I planted, with no false alarms. [Live demo](https://ekindeveci1907.github.io/home-soc-lite/)
- [iam-access-review](https://github.com/EkinDeveci1907/iam-access-review) finds accounts that shouldn't have the access they have, then writes an Excel review pack that says who has to fix what, and by when.
- [phishing-triage](https://github.com/EkinDeveci1907/phishing-triage) reads an email file, decides if it's phishing, and explains why in words anyone can follow.

All three have tests and run on made-up data, so nothing in them comes from a real company or person.

## Open source

[Pull request #2100](https://github.com/commitizen-tools/commitizen/pull/2100) to commitizen: a config option that lets `cz bump` retry after a failed commit. Approved in review, waiting to be merged.

## What I use

Python and SQL most of the time. Also C, C#, JavaScript, React, Django, FastAPI and Linux.

[LinkedIn](https://www.linkedin.com/in/ekin-deveci-b57196299)
