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

### Hash Identifier CLI Tool

A lightweight, terminal-based hash recognition tool written in Python. Identifies over 30 common algorithm formats based on string prefixes, length constraints, and character set analysis — designed as the initial step in a penetration testing or hash-cracking workflow.

---

## Technical Focus
The tool focuses on deterministic pattern matching and clean CLI interaction:

*   **Prefix Detection**: High-confidence detection of modern and legacy password hashes (`$2b$`, `$argon2id$`, `$apr1$`, `pbkdf2_sha256$`, `{SSHA}`, etc.).
*   **Hex Length Analysis**: Heuristic mapping for standard cryptographic hashes (MD5, SHA-1, SHA-256, SHA-512, NTLM, BLAKE2, and SHA-3 family).
*   **Format Recognition**: Custom regex-free layout validation for non-standard shapes like MySQL5, NetNTLMv1/v2 captures, and 13-character Unix DES crypt.
*   **Non-Hash Filtering**: Early identification of false positives like JWT tokens (`eyJ...`) and raw Base64 blobs.
*   **Terminal Rendering**: Clean CLI UI with rich-formatted confidence scoring (High / Medium / Low) and explanatory rationale per match.

---

## Key Challenges
Building and refining the detection logic involved solving several practical constraints:

*   **Ambiguity Resolution**: Differentiating between identical length outputs (e.g., 32-character hex matching MD5, NTLM, or MD4) by implementing confidence ranking.
*   **Shell Input Mangling**: Mitigating shell variable expansion bugs caused by `$` symbols in PHC-formatted hashes.
*   **Pure-Standard Architecture**: Achieving rapid execution without external network or filesystem dependencies, keeping the execution pipeline side-effect free.
*   **Character Set Validation**: Writing fast, memory-efficient charset checks for hexadecimal and traditional POSIX crypt encodings.

---

## Acknowledgments & Learning Context
This project was developed as a hands-on learning exercise to understand cryptographic hash structures, Python typing, and CLI tool design.

Inspired by and built upon educational materials from:
*   [CarterPerez-dev / Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects/tree/main/PROJECTS/foundations/hash-identifier)

---

## License
Distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the `LICENSE` file for full terms.
