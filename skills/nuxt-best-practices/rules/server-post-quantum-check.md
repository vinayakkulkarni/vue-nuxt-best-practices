---
title: Test Post-Quantum Support, Never Assume It
impact: MEDIUM
impactDescription: Prevents a false "quantum-safe" claim and a signing-key change that signs users out
tags: security, tls, post-quantum, ml-kem, ml-dsa, jwt, better-auth, cloudflare
---

## Test Post-Quantum Support, Never Assume It

Two separate things need post-quantum algorithms. Report them separately.

| Part         | Protects against                              | Algorithm to look for | Who changes it           |
| ------------ | --------------------------------------------- | --------------------- | ------------------------ |
| Key exchange | Traffic recorded today and decrypted later    | X25519MLKEM768        | The CDN or host          |
| Signatures   | Forged certificates and tokens, in the future | ML-DSA                | CA for TLS, you for JWTs |

**Incorrect (one TLS result becomes a claim about everything):**

```markdown
Our TLS uses X25519MLKEM768, so the app is quantum-safe.
```

**Correct (test the live host, then state only what the test shows):**

```bash
# Needs OpenSSL 3.5 or later. The LibreSSL in macOS (/usr/bin/openssl) cannot run this test.
openssl s_client -connect example.com:443 -servername example.com \
  -tls1_3 -groups X25519MLKEM768 </dev/null 2>&1 |
  grep -E 'Negotiated TLS1.3 group|Peer signature type|handshake failure'
```

- `Negotiated TLS1.3 group: X25519MLKEM768`: the host accepts the hybrid key exchange. A client without it still gets a classical connection.
- `handshake failure`: the host does not accept it. First run the command without `-groups` to rule out a network fault.
- `Peer signature type` with `ecdsa` or `rsa`: the certificate signature is still classical.

Run it for each hostname, and for each service that the server calls.

**Incorrect (one fixed key and algorithm, so a change signs everyone out):**

```typescript
const { payload } = await jwtVerify(token, ed25519PublicKey);
```

**Correct (the key set selects the key; the allowlist has old and new during the change):**

```typescript
import { createRemoteJWKSet, jwtVerify } from 'jose';

const jwks = createRemoteJWKSet(new URL('/api/auth/jwks', issuer));

const { payload } = await jwtVerify(token, jwks, {
  issuer,
  audience,
  algorithms: ['EdDSA', 'ML-DSA-65'],
});
```

Change signing keys in this order: every verifier accepts the new algorithm, the issuer signs with the new key, the last old token expires, the old key and algorithm go away.

Before you plan that change:

- Check the installed version of the auth library, not its issue tracker. Better Auth merged ML-DSA for its JWT plugin on 7 December 2026: `1.8.0-beta.13` has it, stable `1.7.32` does not.
- Sign and verify one token in the production runtime. Cloudflare Workers needs the `webcrypto_modern_algorithms` compatibility flag, and that API can still change.
- Measure the token. An ML-DSA-65 signature is 4,412 base64url characters, an Ed25519 signature is 86. That is more than one 4,096-byte cookie holds.

Never write the cryptography yourself, and never write "quantum-safe" on the strength of a TLS test.

Reference: [Cloudflare post-quantum cryptography](https://developers.cloudflare.com/ssl/post-quantum-cryptography/) · [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final) · [Better Auth #13098](https://github.com/better-auth/better-auth/pull/13098) · [Full company audit skill](https://github.com/harness/post-quantum-crypto-migration-skill)
