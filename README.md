# Crypto Exchange Security Checklist

A practical checklist for securing a centralised crypto exchange: wallets, withdrawals, keys and monitoring. Each control has an ID, a reason and a way to check it, so teams can use this list in design reviews, audits and launch sign-offs.

This is a reference document. It contains no exchange code and is not tied to any product.

## Table of contents

- [Why this list exists](#why-this-list-exists)
- [How to use it](#how-to-use-it)
- [1. Wallet architecture](#1-wallet-architecture)
- [2. Key management](#2-key-management)
- [3. Withdrawals](#3-withdrawals)
- [4. User accounts](#4-user-accounts)
- [5. Infrastructure and supply chain](#5-infrastructure-and-supply-chain)
- [6. Monitoring and response](#6-monitoring-and-response)
- [Withdrawal flow diagram](#withdrawal-flow-diagram)
- [Launch gate](#launch-gate)
- [References](#references)
- [Licence](#licence)

## Why this list exists

Chainalysis counted more than $3.4 billion in crypto stolen in 2025. One event made up a large share of that. On or about 21 February 2025, about $1.5 billion was taken from the exchange Bybit, and the FBI attributed the theft to North Korea. Investigators traced the attack to malicious code in the web interface of the third-party multisig wallet that Bybit's signers used. The signers approved a transaction that did not do what their screens showed.

The lesson is simple. Cold storage and multisig are not enough on their own. Every layer between a key and a signature needs a control. Coinsclone is not affiliated with Bybit or with the wallet provider involved.

## How to use it

- Give each control an owner and a status: `Not started`, `In place`, `Verified`.
- "Verified" means someone other than the owner tested it and kept evidence.
- Treat every **Must** item as a launch blocker.
- Re-run the list after any change to wallets, signers, vendors or the front end.

## 1. Wallet architecture

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| W1 | Split funds into hot, warm and cold wallets with written limits for each | Must | Limits the loss from any one compromised wallet | Policy document plus live balance report |
| W2 | Keep only a day or two of expected withdrawals in the hot wallet (set your own number) | Must | Hot keys are online and most exposed | Compare hot balance with 30-day withdrawal data |
| W3 | Refill the hot wallet in fixed batches that need fresh approval | Must | Stops a silent drain from cold to hot | Review refill logs for approvals |
| W4 | Use separate wallets per chain and per asset type | Should | One chain bug cannot reach other assets | Wallet inventory |
| W5 | Reconcile on-chain balances with the internal ledger every day | Must | Finds theft or bugs early | Signed daily reconciliation report |

## 2. Key management

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| K1 | Keep cold keys in HSMs, MPC or multisig with no single person able to sign | Must | Removes the single point of failure | Signing policy and quorum test |
| K2 | Spread signers across people, devices and locations | Must | One phished laptop must not reach the quorum | Signer register |
| K3 | Sign from dedicated, locked-down devices used for nothing else | Must | Shared devices get infected | Device inventory and build images |
| K4 | Run key ceremonies with a script, two witnesses and a written record | Should | Keys are created once, mistakes last forever | Ceremony record |
| K5 | Test backup and recovery of keys at least twice a year | Must | An untested backup is not a backup | Recovery drill report |
| K6 | Rotate signers when staff leave or devices are lost | Must | Old access is a quiet risk | Offboarding checklist |

## 3. Withdrawals

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| X1 | Decode and show every transaction in plain words before signing (no blind signing) | Must | Signers must see what they sign, on a second device | Signing demo with a tampered transaction |
| X2 | Check the transaction on an independent device or tool before the final signature | Must | A compromised front end cannot fool two separate views | Signing procedure |
| X3 | Add a time delay to new withdrawal addresses | Must | Gives users and staff time to spot account takeovers | Test: new address cannot withdraw at once |
| X4 | Set velocity limits per user, per asset and per hour for the whole platform | Must | Caps the damage from any single failure | Limit config and alert test |
| X5 | Require four-eyes approval above a set amount | Must | No single insider can move large sums | Approval logs |
| X6 | Screen withdrawal addresses against sanctions and known theft lists | Must | Legal duty in most markets and a fraud signal | Screening logs |
| X7 | Pause withdrawals per asset with one action | Should | Stops bleeding during an incident | Incident drill |

## 4. User accounts

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| U1 | App-based or hardware-key 2FA for login and withdrawals | Must | SMS codes can be hijacked | Account settings audit |
| U2 | Anti-phishing code shown in every official email | Should | Helps users spot fake emails | Email template check |
| U3 | Lock withdrawals for a period after password, 2FA or email changes | Must | Common pattern in account takeovers | Test the lock |
| U4 | Device and session list with remote sign-out | Should | Users can cut off a stolen session | UI test |
| U5 | Rate-limit login and alert on new devices or locations | Must | Slows credential stuffing | Load test and alert test |

## 5. Infrastructure and supply chain

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| I1 | Pin and review every third-party script and package in the signing path | Must | The 2025 theft came through a third-party front end | Dependency list with owners |
| I2 | Use Subresource Integrity and a strict Content Security Policy on admin and signing pages | Must | Blocks swapped scripts from running | Browser header check |
| I3 | Keep secrets in a vault, never in code or images | Must | Leaked secrets are a top cause of breaches | Secret scan on every build |
| I4 | Put the admin panel behind VPN or zero-trust access with hardware keys | Must | Admin access is the keys to the kingdom | Access test from outside |
| I5 | DDoS protection and a web application firewall on public endpoints | Should | Keeps the exchange up during attacks | Provider config |
| I6 | Commission an independent penetration test before launch and after major changes | Must | Fresh eyes find what builders miss | Test report and fix log |

## 6. Monitoring and response

| ID | Control | Priority | Why | How to verify |
|---|---|---|---|---|
| M1 | Alert on unusual on-chain outflows from every exchange wallet in real time | Must | Minutes matter in a drain | Alert test |
| M2 | Log every admin action to storage that admins cannot edit | Must | Evidence and deterrence | Log integrity check |
| M3 | Keep a written incident plan with named roles and contacts | Must | Nobody should be guessing at 3 a.m. | Tabletop exercise record |
| M4 | Publish a proof of reserves on a regular schedule | Should | Builds user trust and catches gaps | Published report |
| M5 | Run a bug bounty with clear scope and rewards | Should | Pays researchers to report rather than exploit | Programme page |

## Withdrawal flow diagram

The flow below shows where each withdrawal control sits. A request should fail closed at any check.

```mermaid
flowchart TD
    A[User requests withdrawal] --> B{2FA and session valid?}
    B -- No --> R[Reject and alert]
    B -- Yes --> C{Address older than delay window?}
    C -- No --> H[Hold until delay ends]
    C -- Yes --> D{Within user and platform limits?}
    D -- No --> Q[Manual review queue]
    D -- Yes --> E{Sanctions and risk screen clear?}
    E -- No --> Q
    E -- Yes --> F{Amount above four-eyes threshold?}
    F -- Yes --> G[Second approver checks decoded transaction]
    F -- No --> S[Hot wallet signs]
    G --> S
    S --> M[Broadcast and monitor on chain]
```

## Launch gate

Do not open withdrawals to the public until all of these are true:

1. Every **Must** control is `Verified`, not just `In place`.
2. A recovery drill restored keys from backup within the agreed time.
3. A tampered-transaction test was caught by signers (X1 and X2).
4. The penetration test has no open critical or high findings.
5. The incident plan has been rehearsed once with the real team.

## References

- FBI public service announcement on the February 2025 theft: <https://www.ic3.gov/PSA/2025/PSA250226>
- Chainalysis 2025 theft figures, as reported by The Block: <https://www.theblock.co/post/382477/crypto-hack-2025-chainalysis>
- OWASP Application Security Verification Standard: <https://owasp.org/www-project-application-security-verification-standard/>
- MDN guide to Subresource Integrity: <https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity>

## Maintained by

Maintained by Coinsclone, a crypto and blockchain development company that has built crypto products since 2018 and delivered 350+ platforms for 200+ clients across 20 industries. For a longer walk through these ideas, see [how to build a secure crypto exchange](https://www.coinsclone.com/how-to-build-a-non-hackable-crypto-exchange/?utm_source=github&utm_medium=parasite&utm_campaign=coinsclone-dec26&utm_content=day14-a).

Pull requests that add a control, a better test or a public reference are welcome.

## Licence

This document is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit.
