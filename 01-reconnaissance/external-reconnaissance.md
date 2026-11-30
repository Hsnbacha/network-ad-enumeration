# 01 — External Reconnaissance & OSINT

## Overview

External reconnaissance is the initial information-gathering phase of a security assessment. Its purpose is to build an understanding of an organisation's publicly exposed infrastructure, domain structure, technologies, and digital footprint before conducting deeper security testing.

This phase focuses primarily on passive reconnaissance: collecting information from publicly available sources without directly interacting with or disrupting the target's systems.

The information gathered can help identify additional assets, understand the organisation's infrastructure, discover potential attack surfaces, and prepare for subsequent enumeration.

> **Scope and authorisation:** All reconnaissance activities must comply with the agreed assessment scope. Discovering an asset does not automatically mean it is authorised for active testing.

---

## 1. ASN and IP Address Research

An Autonomous System Number (ASN) identifies a network or group of IP networks under a common routing policy.

Investigating an organisation's ASN and associated IP address ranges can help identify infrastructure that may belong to or be operated by the organisation.

This is useful because larger organisations may operate their own network infrastructure, while smaller organisations may rely on third-party hosting providers or cloud platforms.

### Useful resources

| Resource | Purpose |
|---|---|
| [IANA](https://www.iana.org/) | Internet number resource coordination |
| [RIPE NCC](https://www.ripe.net/) | Regional Internet registry for Europe, the Middle East and parts of Central Asia |
| [ARIN](https://www.arin.net/) | Regional Internet registry for North America |
| [BGP Toolkit](https://bgp.he.net/) | ASN, IP range and routing information |

### Practical methodology

1. Identify the organisation's primary domain.
2. Search for associated IP addresses and ASN information.
3. Review announced IP prefixes and network ownership.
4. Identify potential hosting providers and infrastructure relationships.
5. Record relevant findings for further validation.

**Example finding format:**

| Data point | Finding |
|---|---|
| Primary domain | `example.com` |
| ASN | To be identified |
| IP ranges | To be identified |
| Hosting provider | To be identified |
| Nameservers | To be identified |

*The values above are placeholders. Findings should be based on actual research.*

---

## 2. DNS and Domain Enumeration

Domain Name System (DNS) records provide useful information about an organisation's internet-facing infrastructure.

DNS enumeration can help identify associated hosts, mail servers, nameservers, and potentially interesting subdomains.

### Useful resources

- [DomainTools](https://www.domaintools.com/)
- [ViewDNS](https://viewdns.info/)
- [ICANN Lookup](https://lookup.icann.org/)
- [Google Admin Toolbox Dig](https://toolbox.googleapps.com/apps/dig/)

### Basic DNS queries

Resolve a domain:

```bash
nslookup example.com
```

Query a specific nameserver:

```bash
nslookup ns1.example.com
```

Query DNS records using `dig`:

```bash
dig example.com A
dig example.com MX
dig example.com NS
dig example.com TXT
```

### Important DNS records

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| NS | Identifies authoritative nameservers |
| TXT | Stores text information, often including email security policies |
| CNAME | Creates an alias pointing to another domain |
| PTR | Provides reverse DNS lookup information |

### What to look for

- Additional subdomains.
- Mail infrastructure.
- Nameserver relationships.
- Cloud-hosted services.
- Unexpected or potentially exposed services.
- DNS configurations that may warrant further investigation.

**Important:** An identified IP address or subdomain must be checked against the assessment scope before active scanning or testing.

---

## 3. Public Information and OSINT

Publicly available information can reveal details about an organisation's structure, technologies, employees, and infrastructure.

Useful sources include:

### Corporate websites

Review publicly accessible pages such as:

- About Us
- Contact Us
- Careers
- Technical documentation
- Publicly available reports and PDF documents

These sources may reveal employee names, email addresses, technology references, organisational structure, and other useful information.

### Social and professional platforms

Platforms such as LinkedIn can provide insight into:

- Employee roles and departments.
- Technology stacks.
- Organisational structure.
- Publicly mentioned infrastructure.
- Potential username and email naming conventions.

### Public repositories and cloud storage

Public development repositories and exposed storage resources may contain information relevant to an organisation's security posture.

Useful tools and resources include:

- [GitHub](https://github.com/)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog)
- [GrayhatWarfare](https://buckets.grayhatwarfare.com/)

When reviewing publicly accessible material, look for accidental exposure of sensitive information and report findings through an appropriate disclosure or assessment process. Do not attempt to use discovered credentials.

---

## 4. Email and Username Enumeration

Publicly available contact information can help identify an organisation's email address structure.

For example, an organisation may use formats such as:

```text
first.last@example.com
flast@example.com
firstinitial.lastname@example.com
```

Identifying a consistent naming convention can help document the organisation's externally visible identity footprint.

### Useful resources

- [LinkedIn](https://www.linkedin.com/)
- [linkedin2username](https://github.com/initstring/linkedin2username)
- [Have I Been Pwned](https://haveibeenpwned.com/)

### Example search queries

Search for publicly indexed email addresses:

```text
site:example.com "@example.com"
```

Search for publicly indexed PDF documents:

```text
site:example.com filetype:pdf
```

These searches can help locate public documents, contact information, and other relevant material.

**Security considerations:**

- Do not publish personal employee information unnecessarily.
- Do not attempt to authenticate using discovered credentials.
- Treat breach-data findings as sensitive.
- Follow applicable privacy and data-protection requirements.

---

## 5. Documentation and Findings

Reconnaissance is only useful when findings are recorded and can be validated.

For each discovery, document:

| Field | Description |
|---|---|
| Asset | Domain, IP address, subdomain or public resource |
| Source | Where the information was discovered |
| Observation | What was identified |
| Relevance | Why the finding matters |
| Scope status | In scope, out of scope or requires clarification |
| Next step | Further validation or reporting |

### Example reconnaissance workflow

```text
Organisation Domain
        |
        v
ASN and IP Research
        |
        v
DNS Enumeration
        |
        v
Public Information Gathering
        |
        v
Email and Username Pattern Analysis
        |
        v
Asset Documentation
        |
        v
Scope Validation
        |
        v
Internal / External Enumeration
```

---

## Key Takeaways

External reconnaissance helps establish an initial understanding of an organisation's publicly visible attack surface.

The most important outcomes are:

1. Identifying associated domains and infrastructure.
2. Understanding DNS and hosting relationships.
3. Collecting relevant public information.
4. Identifying publicly visible email and username patterns.
5. Documenting discoveries and validating assessment scope.

The objective is not simply to collect as much information as possible. It is to identify relevant information, understand its security implications, and use it to guide the next phase of an authorised security assessment.

---

## References

- [IANA](https://www.iana.org/)
- [RIPE NCC](https://www.ripe.net/)
- [Hurricane Electric BGP Toolkit](https://bgp.he.net/)
- [ICANN Lookup](https://lookup.icann.org/)
- [ViewDNS](https://viewdns.info/)
- [Have I Been Pwned](https://haveibeenpwned.com/)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog)
- [MITRE ATT&CK](https://attack.mitre.org/)

*This document is a personal learning and practical reference. Testing should only be performed against systems for which explicit authorisation has been obtained.*
