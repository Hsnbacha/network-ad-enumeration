# Network & Active Directory Enumeration

A practical cybersecurity knowledge base documenting network reconnaissance, host discovery, service enumeration, and Active Directory assessment methodologies.

This repository contains structured technical notes, practical command examples, tools, observations, and defensive considerations developed through authorised cybersecurity labs and independent learning.

## Objectives

- Understand external reconnaissance and OSINT techniques.
- Identify hosts and services within authorised network environments.
- Explore common network protocols and their security implications.
- Understand Active Directory enumeration methodologies.
- Document security weaknesses and appropriate remediation.
- Develop a repeatable approach to technical security assessments.

> Study/reference notes, not a specific engagement write-up. For hands-on
> attack-path assessments against real lab targets, see
> [ad-attack-path](https://github.com/Hsnbacha/ad-attack-path).

## Contents

| File | Covers |
|---|---|
| [01-network-service-password-attacks.md](01-network-service-password-attacks.md) | SSH, RDP, HTTP login form attacks with Hydra |
| [02-password-cracking-fundamentals.md](02-password-cracking-fundamentals.md) | Encryption vs hashing, Hashcat/John basics, cracking time |
| [03-wordlist-mutation-and-rules.md](03-wordlist-mutation-and-rules.md) | Wordlist prep, Hashcat rule files, custom rules |
| [04-password-manager-and-ssh-key-attacks.md](04-password-manager-and-ssh-key-attacks.md) | KeePass database and SSH private key cracking |
| [05-ntlm-hash-extraction-and-cracking.md](05-ntlm-hash-extraction-and-cracking.md) | SAM/Mimikatz extraction, NTLM cracking |
| [06-pass-the-hash.md](06-pass-the-hash.md) | PtH via smbclient, psexec, wmiexec |
| [07-net-ntlmv2-capture-and-cracking.md](07-net-ntlmv2-capture-and-cracking.md) | Responder capture, Net-NTLMv2 cracking |
| [08-ntlm-relay.md](08-ntlm-relay.md) | NTLM relay with ntlmrelayx |
| [09-detection-and-remediation.md](09-detection-and-remediation.md) | Blue-team controls and Event ID monitoring |

## Methodology

Each topic aims to include:

1. Objective
2. Methodology
3. Tools and commands
4. Practical examples
5. Analysis and observations
6. Security implications
7. Detection and remediation

## Environment

Practical exercises are performed in controlled lab environments, including authorised training platforms and personal virtualised labs.

## Disclaimer

This repository is intended for educational purposes and authorised security assessments only. Never test systems without explicit permission and an agreed scope.

## Author

**Hassan Bacha**

MSc Information Security | Cybersecurity

[GitHub](https://github.com/Hsnbacha)
