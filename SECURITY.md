# Security Policy

## Reporting vulnerabilities

Report security vulnerabilities to **security@certified-coach.com**. We will acknowledge receipt within 48 hours and provide an initial assessment within 5 business days.

Do not open public issues for security vulnerabilities.

## Scope of this repository

This repository contains **only public audit data**: Merkle root hashes, verification instructions, and documentation. It does not contain secrets, private keys, credential contents, or personally identifiable information.

## Platform signing key

The platform's ML-DSA-65 signing key is held in AWS KMS using FIPS 140-3 Level 3 hardware security modules (HSMs). The private key material is non-exportable and never leaves the HSM boundary.

The corresponding public key is published in the platform's DID Document at:
https://certified-coach.com/.well-known/did.json

## Supported versions

This repository follows a continuous publication model. Only the latest state of the `main` branch is considered current.
