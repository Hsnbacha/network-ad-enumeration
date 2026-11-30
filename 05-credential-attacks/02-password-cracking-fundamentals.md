# Password Cracking Fundamentals

## 1. Encryption vs Hashing

| Property | Encryption | Hashing |
|---|---|---|
| Direction | Reversible | Designed to be one-way |
| Key | Required | Not normally required |
| Output | Ciphertext | Fixed-length digest |
| Examples | AES, RSA | SHA-256, SHA-512 |
| Purpose | Confidentiality | Integrity and verification |

**Symmetric encryption** (e.g. AES) uses the same key to encrypt and
decrypt. **Asymmetric encryption** (e.g. RSA) uses a public/private key
pair — the public key encrypts, only the matching private key decrypts.

**Password hashing** should always use algorithms purpose-built for the
job: Argon2id, bcrypt, scrypt, or PBKDF2, each with a unique salt per
password. General-purpose fast hashes like MD5 or plain SHA-256 are
unsuitable for storing passwords directly, because their speed is exactly
what makes offline cracking fast.

## 2. Generating and Comparing Hashes

```bash
echo -n "password123" | sha256sum
echo -n "password123" | md5sum
echo -n "password123" | sha512sum
```

The `-n` flag prevents an added newline character from silently changing
the resulting hash — a common source of "why doesn't this match" confusion.

## 3. Identifying Hash Types

```bash
hashid <HASH>
hash-identifier
```

Search Hashcat's supported algorithm list:

```bash
hashcat --help
hashcat --help | grep -i ntlm
```

Check available compute devices and benchmark them:

```bash
hashcat -I
hashcat -b
```

## 4. Hashcat Basics

```bash
# Dictionary attack
hashcat -m <MODE> <HASH_FILE> <WORDLIST>

# Dictionary attack with a rule file
hashcat -m <MODE> <HASH_FILE> <WORDLIST> -r <RULE_FILE>

# Brute-force mask attack
hashcat -m <MODE> -a 3 <HASH_FILE> '?a?a?a?a?a?a'

# Show already-recovered passwords
hashcat -m <MODE> <HASH_FILE> --show

# Check progress of a running session
hashcat --status

# Resume an interrupted session
hashcat --restore
```

## 5. John the Ripper Basics

```bash
john --wordlist=<WORDLIST> <HASH_FILE>
john --wordlist=<WORDLIST> --rules <HASH_FILE>
john --show <HASH_FILE>
john --list=formats
```

**Hashcat and John support different formats and attack modes** —
knowing both matters, since a hash one tool handles natively might need
format conversion for the other.

## 6. Estimating Cracking Time

```text
Keyspace = Character set size ^ Password length
```

```bash
python3 -c "print(62**8)"
python3 -c "print((62**8)/1000000000)"   # seconds, at an assumed 1B guesses/sec
```

Actual performance depends heavily on the algorithm, hardware, and
implementation — a slow algorithm like bcrypt at a few thousand
guesses/second behaves completely differently from NTLM at tens of
billions/second on a GPU.

**Key insight:** password **length** increases the keyspace
exponentially; character-set **complexity** increases it only
polynomially. A policy that favors longer passwords over "must contain a
symbol" is the stronger defense.

## 7. Key Takeaways

- Never store passwords with a fast general-purpose hash — this is one of
  the most common and most damaging findings in a real assessment.
- Length beats complexity for cracking resistance; this is worth stating
  explicitly in a remediation recommendation.
- Hashcat and John complement each other; learn the basics of both rather
  than relying on just one.

## 8. Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| Hashcat | GPU-accelerated password/hash cracking | [Website](https://hashcat.net/hashcat/) |
| John the Ripper | CPU-focused password cracking | [Website](https://www.openwall.com/john/) |
| hashid / hash-identifier | Hash type identification | [hashid GitHub](https://github.com/psypanda/hashID) |

## 9. References

- [Hashcat Documentation](https://hashcat.net/wiki/)
- [John the Ripper](https://www.openwall.com/john/)
- [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

**Disclaimer:** For authorized penetration testing and controlled lab
environments only.
