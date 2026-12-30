# Security & Disclosure Policy

Security and transparency are core priorities across **LUXA Ecosystem** and **Spider Vault**. We publish an honest, verifiable security posture — without unverified audit badges or fabricated claims.

## Official Security Resources

- **Security Portal:** [https://spidervault.app/security](https://spidervault.app/security)
- **RFC 9116 `security.txt`:** [https://spidervault.app/.well-known/security.txt](https://spidervault.app/.well-known/security.txt)
- **Private Vulnerability Reports:** `security@spidervault.app`
- **General / Backup Contact:** `info@luxaecosystem.xyz`

## Core Security Controls

- **Client-Side Key Isolation:** Spider Vault encrypts mnemonics and private keys exclusively inside local browser/device storage using **AES-256-GCM** and **PBKDF2 (210,000 iterations)**.
- **Non-Custodial Architecture:** Neither LUXA Ecosystem nor Spider Vault can access, freeze, or move user funds.
- **Open-Source Core:** Compiler (`luxa-lang`), chain (`luxa-chain`), recovery tools (`ibc-rescue-hub`), and explorer components are publicly auditable on GitHub.
- **Explicit Risk Warnings:** Spider Vault warns users on zero-gas EVM transfers and displays true route/bridge providers (**Circle CCTP v2**, **IBC**, **Axelar**, **Hyperlane**, **Stargate**, **LayerZero**) before signing.

## Responsible Disclosure Guidelines

If you discover a security vulnerability in `luxa-1`, Spider Vault, Spider Hub, Spider Scan, or Spider API:

1. Email **`security@spidervault.app`** with clear reproduction steps, affected component/URL, and potential impact.
2. Please avoid exploiting live user funds, disrupting public RPC infrastructure, or disclosing vulnerabilities publicly before we coordinate a fix.
3. We aim to acknowledge valid reports promptly and credit researchers who disclose responsibly (when requested).

{% hint style="danger" %}
**Anti-Phishing Reminder:** The LUXA / Spider Vault team will **never** ask for your recovery phrase, private key, or password, and will never initiate unsolicited DMs offering airdrops, support fixes, or token migrations.
{% endhint %}
