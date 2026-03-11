# Certified Coach -- Cryptographic Audit Trail

[![ML-DSA-65](https://img.shields.io/badge/signing-ML--DSA--65-blue)](https://csrc.nist.gov/pubs/fips/204/final)
[![W3C VC 2.0](https://img.shields.io/badge/spec-W3C%20VC%202.0-green)](https://www.w3.org/TR/vc-data-model-2.0/)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

Public audit trail for the [Certified Coach](https://certified-coach.com) credential platform. This repository contains Merkle root hashes that allow independent verification of credential integrity without accessing private data.

---

## What this is

Certified Coach issues digitally signed credentials (coaching qualifications, certifications, licences) as [W3C Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/). Every credential is signed with the platform's private key and included in a Merkle tree.

This repository publishes the **Merkle root hashes** for each batch of issued credentials. Anyone can use these roots to verify that a specific credential was included in a signed batch, providing a tamper-evident public record without exposing credential contents.

## How it works

1. **Credential issuance** -- A credential is created, signed, and added to the current Merkle tree batch.
2. **Tree construction** -- Credentials are hashed and arranged in a binary Merkle tree.
3. **Root publication** -- The Merkle root hash is committed to this repository as a timestamped, signed record.
4. **Verification** -- Given a credential and its Merkle proof, anyone can recompute the path to the published root hash and confirm inclusion.

Root hashes are published automatically on a scheduled basis (cron job, shipping in SLICE-15b).

## Signing algorithm

| Property | Value |
|---|---|
| Algorithm | **ML-DSA-65** (NIST FIPS 204) |
| Category | Post-quantum lattice-based digital signature |
| Key storage | AWS KMS, FIPS 140-3 Level 3 HSMs |
| Key export | Disabled -- private key material never leaves the HSM |

ML-DSA-65 (formerly CRYSTALS-Dilithium) is a NIST-standardised post-quantum signature scheme. It provides security against both classical and quantum computing attacks.

## How to verify

The verification chain has three steps:

### 1. Obtain the platform's public key

Fetch the DID Document:

```
GET https://certified-coach.com/.well-known/did.json
```

The `verificationMethod` array contains the platform's ML-DSA-65 public key in JWK format.

### 2. Verify the credential signature

Using the public key from step 1, verify the credential's `proof` field against the credential payload. The proof uses the `DataIntegrityProof` type with `cryptosuite: "di-ml-dsa-65-jcs-2025"`.

### 3. Verify Merkle inclusion

Given a credential hash and its Merkle proof (provided in the credential's metadata), recompute the path up to the root. Compare the computed root against the published root hash in the [`hashes/`](hashes/) directory of this repository.

If the computed root matches, the credential was part of the signed batch and has not been tampered with.

## Public key

The platform public key is published in the DID Document and rotated according to the platform's key management policy. Always fetch the current key from:

- **DID Document:** [https://certified-coach.com/.well-known/did.json](https://certified-coach.com/.well-known/did.json)
- **Trust page:** [https://certified-coach.com/trust](https://certified-coach.com/trust)

Do not hardcode the public key. The DID Document is the canonical source.

## Repository structure

```
hashes/          # Merkle root hashes (one file per batch, timestamped)
README.md        # This file
SECURITY.md      # Security policy and reporting
LICENSE          # MIT
```

## Links

- [Certified Coach](https://certified-coach.com)
- [Trust page](https://certified-coach.com/trust)
- [DID Document](https://certified-coach.com/.well-known/did.json)
- [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [NIST FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)

## License

MIT -- see [LICENSE](LICENSE).
