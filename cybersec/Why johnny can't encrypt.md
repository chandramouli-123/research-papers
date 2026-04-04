# Why Johnny can't Encrypt 

**Authors:** Alma Whitten, J.D Tygar
**Year:** 2005
**Book:** Security and usability by L.Cranor and G.Simson

## Overview

This review evaluates usability of PGP (Pretty Good Privacy) Protocol

---

## Problem

The design interface is clumsy and is not abstracted properly, making it hard for users to operate the product. Security should be hardened to rotate keys once they are compromised, regardless of the duration of exposure. Since security is only as strong as the weakest link in the entire network, vulnerabilities should be identified and rectified.

---

## Motivation

Instead of building security as the primary goal, the product should be built to assist users in their daily tasks, with security as a secondary consideration rather than focusing on security comprehension. The product should reduce friction between difficult-to-understand topics and user tasks.

---

## Key Idea

**Visual Design:** Icons should be detailed to help users understand keys and signatures in a metaphorical way.

**Algorithm Changes:** As standards upgraded, PGP changed its encryption algorithm from RSA to Diffie-Hellman/DSS. However, it did not clarify which encryption algorithm was used for messages or mail, which confused users.

**Keyserver Tab:** The design could include a separate tab for keyserver access so users become aware of this option.

### Trust and Validity

Before understanding major flaws, we define trust and validity:
- **Trust:** The ability to certify others
- **Validity:** The ability to identify correctness

Each criterion has three levels:
- Complete
- Marginal
- Invalid

**Issues:**
- Users may confuse validity with trust and trust the wrong keys.
- PGP automatically marks keys based on the number of trusted signatures. However, if users trust the wrong person or confuse validity and trust, they may trust unsafe keys.
- Private keys are not backed up securely. If deleted, users cannot decode messages encoded with the corresponding public key.
- Uploading to a key server is a permanent, irreversible action. Users have only two options:
  - Revoke the key
  - Wait until expiry
  
  However, novice users may still encrypt messages using revoked keys.
- Revoking is irreversible; once done, the key is revoked forever with no room for mistakes.
- Key directories display too much information about users.