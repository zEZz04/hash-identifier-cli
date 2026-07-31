<pre style="background: none; border: none; font-family: monospace; line-height: 1.2;">
<span style="color: #00f3ff; font-weight: bold;">██╗  ██╗  █████╗  ███████╗██╗  ██╗</span><span style="color: #3b82f6; font-weight: bold;">██╗██████╗ </span>
<span style="color: #00f3ff; font-weight: bold;">██║  ██║ ██╔══██╗ ██╔════╝██║  ██║</span><span style="color: #3b82f6; font-weight: bold;">██║██╔══██╗</span>
<span style="color: #2563eb; font-weight: bold;">███████║ ███████║ ███████╗███████║</span><span style="color: #6366f1; font-weight: bold;">██║██║  ██║</span>
<span style="color: #2563eb; font-weight: bold;">██╔══██║ ██╔══██║ ╚════██║██╔══██║</span><span style="color: #6366f1; font-weight: bold;">██║██║  ██║</span>
<span style="color: #7c3aed; font-weight: bold;">██║  ██║ ██║  ██║ ███████║██║  ██║</span><span style="color: #8b5cf6; font-weight: bold;">██║██████╔╝</span>
<span style="color: #7c3aed; font-weight: bold;">╚═╝  ╚═╝ ╚═╝  ╚═╝ ╚══════╝╚═╝  ╚═╝</span><span style="color: #8b5cf6; font-weight: bold;">╚═╝╚═════╝ </span>
</pre>

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Security-Pentest_Tools-red?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/License-AGPL_v3-blue?style=for-the-badge" />
</p>

## Description

A fast, terminal-based hash recognition tool written in Python. Detects ~30 hash formats, PHC prefixes, salt structures, and encoding patterns directly in the command line.

---

## Features

- **Prefix Matching:** Instant detection of modular formats like Bcrypt (`$2b$`), Argon2 (`$argon2id$`), Apache MD5 (`$apr1$`), and PHC/LDAP strings.
- **Hex & Length Analysis:** Identifies standard cryptographic hashes (MD5, SHA-1, SHA-256, SHA-512, BLAKE2, SHA-3) based on charset and length heuristics.
- **Pattern Recognition:** Detects specialized types such as MySQL, NetNTLM, Unix DES, and flags non-hash strings like JWT or Base64.

---

## Installation

Ensure you have Python 3.10+ installed.

```bash
# Clone the repository
git clone [https://github.com/zEZz04/hash-identifier-cli.git](https://github.com/zEZz04/hash-identifier-cli.git)

# Navigate to the project directory
cd hash-identifier-cli
```

---

## How to Use

Run the tool directly from your terminal:

### Identify a Single Hash

```bash
python hash-identifier.py "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8"
```

### Identify Hashes with Salt or Prefix

```bash
python hash-identifier.py "$2b$12$e86a/aW./cW610wT2r/rDe7a1VnI431qJ..."
```

---

## Example Output

```text
[+] Input: 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
[+] Length: 64 characters (Hex)

[+] Possible Hash Types:
    - SHA-256 (High Confidence)
    - BLAKE2s (Medium Confidence)
```

---

## Acknowledgments

Inspired by and built upon educational materials from:
* [CarterPerez-dev / Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects/tree/main/PROJECTS/foundations/hash-identifier)

---

## License

Distributed under the AGPLv3 License. See `LICENSE` for more information.
