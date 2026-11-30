# Wordlist Mutation and Rule-Based Attacks

## 1. Overview

Wordlist mutation is a password-cracking technique that applies predefined transformations to dictionary entries to generate additional password candidates.

Common wordlists such as `rockyou.txt` contain passwords that may not directly match an organization's password patterns or policies.

Hashcat rule-based attacks automate these transformations, including:

- Changing letter capitalization.
- Appending numbers or special characters.
- Replacing characters.
- Reversing words.
- Duplicating characters or words.
- Combining multiple transformations.

Rather than manually creating thousands of password variations, rules automate the process and expand the candidate set.

**Objective:** Understand how to prepare wordlists, apply built-in rules, create custom rules and evaluate the resulting password candidates.

## 2. Locating and Preparing Wordlists

List available wordlists:

```bash
ls -lah /usr/share/wordlists/
```

Extract RockYou if compressed:

```bash
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

Inspect the first entries:

```bash
head /usr/share/wordlists/rockyou.txt
```

Count the entries:

```bash
wc -l /usr/share/wordlists/rockyou.txt
```

Create a working directory:

```bash
mkdir -p ~/password-attacks
cd ~/password-attacks
```

Create a smaller test wordlist:

```bash
head -n 100 /usr/share/wordlists/rockyou.txt > demo.txt
```

Remove entries beginning with a digit:

```bash
sed -i '/^[0-9]/d' demo.txt
```

Verify the result:

```bash
head demo.txt
wc -l demo.txt
```

**Why start small?**

Testing against a smaller wordlist allows you to verify transformations and understand the generated candidates before processing a much larger dataset.

Note that filtering entries by their first character does not guarantee compliance with a password policy.

## 3. Hashcat Rule Files

Locate installed rule files:

```bash
ls -lah /usr/share/hashcat/rules/
```

Common rule files include:

| Rule file | Purpose |
|---|---|
| `best64.rule` | Compact collection of commonly effective transformations |
| `rockyou-30000.rule` | Large ruleset based on RockYou password patterns |
| `dive.rule` | Extensive collection of password mutations |
| `d3ad0ne.rule` | Additional password mutation patterns |
| `leetspeak.rule` | Common character substitutions |

Availability depends on the installed Hashcat version and package.

### Run a rule-based attack

General syntax:

```bash
hashcat -m <MODE> -a 0 <HASH_FILE> <WORDLIST> -r <RULE_FILE>
```

Example:

```bash
hashcat -m 1000 -a 0 ntlm.hash demo.txt -r /usr/share/hashcat/rules/best64.rule
```

Parameters:

| Option | Description |
|---|---|
| `-m` | Hash algorithm/mode |
| `-a 0` | Straight dictionary attack |
| `-r` | Specify a rule file |
| `--show` | Display recovered passwords |

## 4. Writing Custom Rules

Create a custom rule file:

```bash
nano custom.rule
```

Example:

```text
:
c
u
l
$1
$!
c$1$!
```

### Understanding the rules

| Rule | Operation |
|---|---|
| `:` | No modification |
| `c` | Capitalize first letter and lowercase the rest |
| `u` | Convert entire word to uppercase |
| `l` | Convert entire word to lowercase |
| `$1` | Append digit 1 |
| `$!` | Append special character ! |
| `c$1$!` | Capitalize, append 1, then append ! |

### Example transformations

| Original | Rule | Result |
|---|---|---|
| password | `c` | Password |
| password | `u` | PASSWORD |
| password | `$1` | password1 |
| password | `$!` | password! |
| password | `c$1$!` | Password1! |

### Apply the custom rules

```bash
hashcat -m 1000 -a 0 ntlm.hash demo.txt -r custom.rule
```

## 5. Preview Generated Password Candidates

One useful Hashcat feature is `--stdout`.

It allows you to preview the generated candidates without performing a cracking operation.

Using a built-in ruleset:

```bash
hashcat --stdout demo.txt -r /usr/share/hashcat/rules/best64.rule
```

Using custom rules:

```bash
hashcat --stdout demo.txt -r custom.rule
```

Save the generated candidates:

```bash
hashcat --stdout demo.txt -r custom.rule > mutated.txt
```

Inspect the output:

```bash
head mutated.txt
```

Count generated candidates:

```bash
wc -l mutated.txt
```

Check for duplicate entries:

```bash
sort mutated.txt | uniq -d | head
```

This is particularly useful when developing custom rules and verifying that the transformations behave as expected.

## 6. Building Rules From Observed Patterns

Effective rules should be informed by the available assessment evidence.

Examples of patterns worth investigating:

- Organization-specific naming conventions.
- Common capitalization patterns.
- Known password rotation conventions.
- Appended digits or years.
- Frequently observed special characters.
- Previously recovered password patterns within the authorized engagement.

For example, if an assessment identifies a pattern involving a capitalized word followed by a year and a special character, a corresponding custom rule can be developed and tested.

Avoid assuming that every user follows the same password pattern.

## 7. Practical Methodology

A structured workflow:

1. Identify the approved wordlist.
2. Inspect its contents and size.
3. Create a smaller test dataset.
4. Identify relevant password patterns.
5. Select an appropriate built-in ruleset.
6. Develop custom rules when justified.
7. Preview generated candidates using `--stdout`.
8. Check for duplicates and unexpected transformations.
9. Run the assessment against the approved hash dataset.
10. Document the results and defensive recommendations.

## 8. Key Takeaways

- Wordlist mutation increases the number of password candidates.
- Hashcat supports built-in and custom rule files.
- `best64.rule` is a useful starting point for experimentation.
- `--stdout` allows candidate generation without cracking hashes.
- Custom rules should reflect observed password patterns.
- Larger rulesets increase candidate volume and computational requirements.
- A successful password assessment should also evaluate password storage, MFA and authentication controls.

## 9. Tools Reference

| Tool | Purpose | Reference |
|---|---|---|
| Hashcat | Password recovery and rule-based attacks | [Official website](https://hashcat.net/hashcat/) |
| RockYou | Common password wordlist | Kali wordlists |
| John the Ripper | Password auditing and cracking | [Official website](https://www.openwall.com/john/) |

## 10. References

- [Hashcat — Rule-Based Attack Documentation](https://hashcat.net/wiki/doku.php?id=rule_based_attack)
- [Hashcat — Official Rule Definitions](https://github.com/hashcat/hashcat/blob/master/docs/rules.txt)
- [Hashcat — Official Rule Files](https://github.com/hashcat/hashcat/tree/master/rules)
- [MITRE ATT&CK — Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)

---

**Disclaimer:** All techniques documented here are intended for authorized penetration testing, controlled laboratories, CTF environments and defensive security research.
