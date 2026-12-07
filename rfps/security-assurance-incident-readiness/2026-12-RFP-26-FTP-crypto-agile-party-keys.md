## Development Fund Proposal

### Proposal Information

| Field | Details |
|---|---|
| **Author** | nicky2pc |
| **Organization** | FTP |
| **RFP** | RFP-26, RFP-14 |
| **Champion** | - |
| **Total Funding Request** | Up to 950,000 CC |
| **Project Duration** | Milestone 1 by week 26; Milestones 2 and 3 by month 18 |
| **Status** | Submitted |
| **PR** | - |
| **Created** | 2026-12-05 |
| **Approved** | - |
| **Label** | wallet-apps |

---

## Abstract

Canton accepts four party key types: Ed25519, P-256, P-384 and secp256k1. The official TypeScript wallet stack in `canton-network/wallet` signs only with Ed25519. DA asked to make the key type configurable in [wallet#641](https://github.com/canton-network/wallet/issues/641). The secure chips in phones and PCs, Azure Key Vault and Oracle's OCI Vault cannot sign with Ed25519, so a wallet that signs inside them cannot use the official stack.

We add P-256, P-384 and secp256k1 to the wallet SDK and Wallet Gateway, using `core-encodings` and `core-canton-crypto`, the two packages DA proposed in [wallet#559](https://github.com/canton-network/wallet/issues/559). Ed25519 stays the default. If Canton accepts ML-DSA-65 signatures from external parties within 16 months of approval, we add this post-quantum key type too.

The request is up to 950,000 CC: up to 405,000 CC to build and up to 545,000 CC after adoption, including 65,000 CC for ML-DSA-65.

---

## Specification

### 1. Objective

Wallets can create and sign with every key type Canton accepts for external parties, and with ML-DSA-65 if Canton accepts it, through the official wallet SDK and through the Wallet Gateway with any signing driver that supports them.

Out of scope: the dApp API (CIP-0103), new key types in the browser extensions, custodian and KMS signing drivers, HD key derivation, hardware wallets, multi-signature and key rotation.

### 2. Implementation Mechanics

**What Canton requires.**
- The Ledger API [accepts external-party signatures](https://github.com/digital-asset/canton/blob/v3.8.0/community/ledger/ledger-api-core/src/main/scala/com/digitalasset/canton/ledger/api/validation/CryptoValidator.scala#L62-L77) with Ed25519, ECDSA-SHA256 for P-256 and secp256k1, and ECDSA-SHA384 for P-384. ECDSA signatures are DER-encoded.
- Non-Ed25519 public keys are DER SubjectPublicKeyInfo, and the party namespace is the [hash of those exact bytes](https://github.com/digital-asset/canton/blob/v3.8.0/community/base/src/main/scala/com/digitalasset/canton/crypto/Signing.scala#L1540-L1551).
- Splice [builds every Global Synchronizer](https://github.com/canton-network/splice/blob/0.10.5/apps/sv/src/main/scala/org/lfdecentralizedtrust/splice/sv/LocalSynchronizerNode.scala#L107-L108) with Canton's default crypto settings, which accept all four key types.

**What we change.**
- **Crypto packages.** `@canton-network/core-encodings` and `@canton-network/core-canton-crypto` with key generation, fingerprints, sign and verify for each key type. They use `@noble/curves` 2.x; Trail of Bits [audited 2.3.0](https://github.com/paulmillr/noble-curves#security).
- **Wallet SDK.** `sdk.keys.generate()` takes an optional key type, Ed25519 by default. Party creation, onboarding, signing and execute use the type of the given key.
- **Signing API and User API.** Keys and wallets get an optional `keySpec` in both APIs. Each signing driver declares its key types, Ed25519 by default. The Gateway refuses a key whose bytes do not match its `keySpec`.
- **Wallet Gateway.** Allocation, execute and wallet sync use the key type. The internal signing driver supports the new key types, and other drivers get them by declaring them. The Gateway refuses dApp `signMessage` for non-Ed25519 wallets until the [wallet#2655](https://github.com/canton-network/wallet/issues/2655) descriptors are agreed.
- **Self-issued login.** P-256 and P-384 wallets sign their own login tokens, which Canton accepts when party JWT authentication is enabled. The Gateway refuses self-issued login for secp256k1 and ML-DSA-65 keys, whose JWT algorithms Canton lacks.

![Party keys in the Canton wallet stack](./crypto-agile-party-keys-flow.png)

**How we deliver.** Seven upstream PRs to `canton-network/wallet`, in this order:
1. key types and fingerprints;
2. sign and verify;
3. wallet SDK;
4. Signing API, internal driver and signing store;
5. Wallet Gateway, with the browser extensions refusing non-Ed25519 keys;
6. Gateway UI: key-type choice at wallet creation;
7. self-issued login.

- Before the first PR, we agree the API changes with the maintainers, including DA's planned [User API `createKey`](https://github.com/canton-network/wallet/issues/2991).
- Our PRs rebase on DA's open work on the same files.
- Until the maintainers release the packages, we publish their endorsed code under `@ftptech` on npm.

### 3. Architectural Alignment

- [RFP 26](https://github.com/canton-foundation/canton-dev-fund/blob/4ab42adda65951574c96a86097b278ce57a80a1d/2026-2028-strategic-roadmap.md?plain=1#L258) asks for tooling for "key custody" and "hardware security modules".
- DA's [Ledger Client Standard](https://github.com/canton-network/cf-docs/blob/77aab52d5c4b7232a6cbb02bdfaf041cd048b6ca/docs-main/sdks-tools/language-bindings/client-standard.mdx?plain=1#L41) marks signing with "all algorithms supported by Canton" as Required. Once released, the wallet SDK signs with every algorithm the Ledger API accepts from external parties.
- The approved mobile signer [#574](https://github.com/canton-foundation/canton-dev-fund/blob/4ab42adda65951574c96a86097b278ce57a80a1d/rfps/developer-experience-tooling-education/2026-07-VertexPoint-canton-mobile-sdk.md?plain=1#L241) tests a P-256 party key on DevNet "to scope a later Gateway change". This proposal adds P-256 party keys to the Gateway.

### 4. Backward Compatibility

- Ed25519 stays the default, with byte-identical keys, fingerprints and signatures.
- New API fields are optional, and existing signing drivers work unchanged.
- Stored keys and external-party wallets without a key type read as Ed25519. Participant-hosted wallets are unchanged. Migrations only add nullable columns.

---

## Milestones and Deliverables

FTP forfeits payment for any milestone not reported by its committed date, unless the Committee agrees an extension. Milestones 2 and 3 run to month 18, past the 9-month default, because they wait on maintainer, integrator and Canton releases.

### Milestone 1 (BUILD): P-256, P-384 and secp256k1 in the official wallet stack

**Committed Date:** week 26 from approval (estimated week 20).

**Focus:** the seven PRs, endorsed by the wallet maintainers.

**Deliverables / Value Metrics:**
- The seven PRs, with documentation of the key types and of what an ECDSA signing driver signs.
- Tests in existing CI jobs:
  - for each new key type, the wallet SDK creates a party on LocalNet and transfers Canton Coin (`wallet-sdk-scripts-e2e`);
  - for each new key type, the Gateway creates a party with the internal driver and executes a transaction (`ping-e2e`);
  - in these runs, our fingerprint equals the one in the party ID Canton returns;
  - self-issued login works with a P-256 and a P-384 wallet (`ping-e2e`);
  - unit tests for malformed DER and for each refusal in the specification.

**Acceptance:**
- Each PR passes the required checks, including its new tests. No existing Ed25519 test assertion changes.
- A `canton-network/wallet` core maintainer has reviewed each PR and endorsed it in a review or comment. Merge is not required.
- If the maintainers decline the Gateway UI PR (6) or the self-issued login PR (7) in writing, or say DA's work covers it, that PR drops out of Milestone 1 and Route A. Milestone 1 then pays 11,850 CC less for each dropped PR.

### Milestone 2 (ADOPT): key-type adoption

**Committed Date:** month 18 from approval.

**Focus:** official release or independent production use. Route A or Route B qualifies, and the payments are not cumulative.

**Deliverables / Value Metrics:**
- **Route A, official adoption.** The maintainers merge the endorsed PRs and release them in new npm versions of the wallet SDK and the Wallet Gateway. In those releases, the SDK and Gateway create parties and sign through the new packages for Ed25519, P-256, P-384 and secp256k1.
- **Route B, independent integrators.** Each integrator:
  - is a Featured App;
  - runs a P-256, P-384 or secp256k1 party in production through `core-canton-crypto` from `@canton-network` or `@ftptech`, directly or through the wallet SDK;
  - signs MainNet transactions with that party in at least 4 different weeks;
  - shares no ownership or control with FTP or another counted integrator, and gets no payment from FTP or this grant for the integration.

**Acceptance:**
- Route A: the releases above, with the Milestone 1 tests passing at their tags.
- Route B: the integrator posts on the milestone issue its party ID, public key, one update ID from each of the 4 weeks, and the dependency in its public manifest or lockfile. For private code, an attestation that the Foundation confirms replaces the dependency. The Foundation verifies independence and the updates.

### Milestone 3 (ML-DSA-65): post-quantum key type

This milestone starts only if a stable Canton release by month 16 accepts ML-DSA-65 signatures from external parties, with or without Canton's experimental crypto flag. Otherwise it is not paid. Canton 3.8.0 still rejects them.

DA's Splice milestone ["Security: PQC Support"](https://github.com/canton-network/splice/milestone/67) covers synchronizer parameters, Splice tests and LocalNet, not wallets. If DA adds ML-DSA-65 to the official wallet stack before we open our first PR, this milestone lapses.

**Committed Date:** month 18 from approval.

**Focus:** ML-DSA-65 in the official SDK and Gateway.

**Deliverables / Value Metrics:** PRs adding ML-DSA-65 to the crypto packages, SDK and Gateway, with a library agreed with the maintainers.

**Acceptance:**
- The maintainers merge the PRs and release them in new npm versions of the wallet SDK and the Wallet Gateway.
- A public CI run at those tags, upstream or on FTP's fork, shows the SDK and Gateway each creating an ML-DSA-65 party and executing a transaction on a stable Canton release.

---

## Acceptance Criteria

Detailed acceptance criteria are listed under each milestone.

---

## Funding

We ask for up to 950,000 CC.

### Payment Breakdown by Milestone

- Milestone 1 (BUILD): up to 405,000 CC upon Committee acceptance.
- Milestone 2 (ADOPT), Route A: 480,000 CC upon Committee acceptance, less any Route B payments already made.
- Milestone 2 (ADOPT), Route B: 120,000 CC upon Committee acceptance of each independent integrator, up to four.
- Milestone 3 (ML-DSA-65): 65,000 CC upon Committee acceptance.

Milestone 2 pays at most 480,000 CC across both routes, 50.5% of the request. Including Milestone 3, up to 545,000 CC, 57.4% of the request, is paid only after adoption. Without adoption, the Fund pays up to 405,000 CC.

Milestone 1 is estimated at 341 engineering hours:
- crypto packages 80, wallet SDK 45, Wallet Gateway and Signing API 77, Gateway UI 10, self-issued login 10;
- tests 31, API agreement and upstream review 48, documentation 15, rework after DA's concurrent changes 25.

Milestone 3 is estimated at 55 hours. Both come to about 1,185 CC (about $84) an hour.

### Maintenance

We maintain the code we add for 12 months after the milestone that adds it, or until month 18, whichever is later, at no additional cost. DA then maintains merged code with the rest of the repository under [#50](https://github.com/canton-foundation/canton-dev-fund/blob/4ab42adda65951574c96a86097b278ce57a80a1d/proposals/2026-03-DA-splice-wallet-kernel-open-source.md?plain=1#L20). Unmerged code stays public under Apache-2.0. Before we stop maintaining the `@ftptech` copy, we give 90 days notice and offer the packages to the Foundation.

### External Security Review

If the Committee asks, we arrange an independent review of the two crypto packages after Milestone 1, with scope and cost agreed separately.

### Volatility Stipulation

The grant is denominated in fixed Canton Coin and will require a re-evaluation at the 9-month mark.

---

## Co-Marketing

FTP will coordinate the release announcement with the Foundation.

---

## Motivation

- **Phones.** Apple's [Secure Enclave](https://developer.apple.com/documentation/cryptokit/secureenclave) holds P-256 keys, and ML-DSA-65 keys from iOS 26, but not Ed25519. Android StrongBox supports ECDSA on P-256. The approved mobile signer [#574](https://github.com/canton-foundation/canton-dev-fund/blob/4ab42adda65951574c96a86097b278ce57a80a1d/rfps/developer-experience-tooling-education/2026-07-VertexPoint-canton-mobile-sdk.md?plain=1#L148) keeps its party key in software.
- **PCs.** Windows 11 requires a TPM security chip. The [TCG standard](https://cdn.trustedcomputinggroup.org/production/PC_Client_Specific_Platform_TPM_Profile_for_TPM_2p0_v1p07_Pub_5643562943.pdf#page=19) for these chips has P-256 and P-384 but no Ed25519.
- **Cloud KMS.** Canton's [setup guide](https://www.canton.network/hubfs/Connecting_to_Canton_setup_guide_and_considerations_Final.pdf#page=28) names Azure as a cloud KMS for Gateway wallets. [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys), including its HSM-backed keys, offers P-256, P-384 and secp256k1 but not Ed25519. Oracle's [OCI Vault](https://www.oracle.com/security/cloud-security/key-management/faq/) offers P-256 and P-384 but not Ed25519. After this work, SDK callers and Gateway signing drivers can use such keys.
- **Post-quantum migration.** DA's [blog](https://blog.digitalasset.com/blog/what-if-elliptic-curves-fell-tomorrow) says: "We are encouraging wallet providers to give their users a choice of underlying cryptography".

Portion of the ecosystem that benefits: wallets on `@canton-network/wallet-sdk` or the Wallet Gateway that need a party key other than Ed25519. The SDK had 427,568 npm downloads in the month to 2026-12-01. Six of the 11 wallets in the Foundation's [Wallet Directory](https://github.com/canton-foundation/wallets/blob/7197813d8ab28f87b5dafd2b1293c9752e00ebf6/WALLET_DIRECTORY.md) list mobile among their form factors.

---

## Rationale

- **Why a grant.** wallet#641 and wallet#559 have been open and unassigned since 2025. DA's [wallet maintenance grant](https://github.com/canton-foundation/canton-dev-fund/blob/4ab42adda65951574c96a86097b278ce57a80a1d/proposals/2026-03-DA-splice-wallet-kernel-open-source.md?plain=1#L22) puts "new feature development" out of scope.
- **Why Route A counts as adoption.** It needs a release in which the official SDK and Gateway use the packages for all four key types, not only a merge. The Committee [accepted](https://github.com/canton-foundation/canton-dev-fund/issues/940) #617's Route A on similar terms.

---

## Team

- **Code in the official wallet stack.** FTP built the hashing package `@canton-network/core-tx-hashing` in `canton-network/wallet`: [V2 and V3](https://github.com/canton-network/wallet/pull/2814) under #617 and [V4](https://github.com/canton-network/wallet/pull/3006). DA has since [built on it](https://github.com/canton-network/wallet/pull/3020).
- **Delivery.** Both #617 milestones passed their Committee votes, as did the first two milestones of FTP's x402 grant [#78](https://github.com/canton-foundation/canton-dev-fund/pull/78).
- **Production.** FTP's x402 facilitator from #78 runs on Canton MainNet as a Featured App.
