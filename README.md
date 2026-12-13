# Shor's Algorithm & Post-Quantum Cryptography — Simulation

An interactive, browser-based simulation of **Shor's quantum algorithm breaking ECDSA** on a toy elliptic curve, and of the **post-quantum signatures** (ML-DSA, SLH-DSA, Falcon) that replace it. Open `index.html` in any browser; no build step or dependencies.

## What it does

1. **Setup** – finds a small curve `y² = x³ + ax + b (mod p)` with prime group order *n*, and generates a key pair. The private key *d* is hidden; only `Q = d·G` is public.
2. **Superpose** – simulates the full state vector: two registers in equal superposition over every pair `(a, b)` (n² amplitudes, ~11k–44k).
3. **Oracle** – computes `aG + bQ` and measures it. Only pairs on the hidden line `a + d·b ≡ s (mod n)` survive.
4. **Quantum Fourier transform** – a 2D QFT over ℤₙ concentrates all probability on `v ≡ d·u (mod n)`; the heatmap shows stripes whose slope is the private key.
5. **Measure & solve** – sample `(u, v)` and compute `d = v · u⁻¹ mod n` (fails only if `u = 0`, probability 1/n).
6. **Forge** – sign an attacker's message with the recovered key; it verifies against the owner's public key.

## Scale: why real keys are still safe today

| Attack on a 256-bit curve (secp256k1, P-256) | Work |
|---|---|
| Brute force | 2²⁵⁶ |
| Pollard's rho (best classical) | ~2¹²⁸ |
| Shor's algorithm (Roetteler et al., 2017) | ~1.3 × 10¹¹ Toffoli gates, ~2,330 logical qubits |

Running Shor at that scale needs millions of physical qubits once error correction is included — far beyond current hardware.

## Simplifications

- Exact QFT over ℤₙ (real circuits approximate it with ⌈log₂ n⌉-qubit registers).
- The oracle is evaluated as a lookup, not a reversible quantum circuit.
- No noise or decoherence.
- Toy message hashes are reduced mod *n*, so collisions are common.

The attack's mathematics is the real one.

## Classical attacks (no quantum computer required)

Shor's algorithm has never broken a real key. ECDSA keys are stolen anyway — not by breaking the curve, but by breaking the signing process. Both attacks run live on the page:

- **Pollard's rho** — the best known classical method. Needs ~√n steps instead of n, which is a huge saving that still leaves 2^128 steps for a 256-bit key: about 10^22 years at a billion steps per second.
- **Nonce reuse** — every signature needs a secret random `k`, used once. Sign twice with the same `k` and the key falls out of two linear equations in microseconds. **Key size does not matter.**

Real-world losses to nonce bugs:

| Case | What went wrong |
|---|---|
| PlayStation 3 (2010) | Sony used one fixed `k` for every firmware signature; the master signing key was recovered at 27C3. |
| Android Bitcoin wallets (2013) | A flawed random number generator repeated `k`; attackers scanned the blockchain for repeats and drained wallets (~55 BTC). |
| Biased nonces (ongoing) | `k` need not repeat — a few predictable bits let a lattice attack recover the key from a few hundred signatures. Hence deterministic nonces (RFC 6979, EdDSA). |

## Post-quantum signatures

Shor's algorithm finds hidden periods in groups. Post-quantum schemes rest on problems with no such structure, so the best known quantum attacks give only a small speed-up.

| Scheme | Basis | Signature (bytes) | Public key (bytes) |
|---|---|---|---|
| ECDSA P-256 (broken by Shor) | Elliptic curves | 64 | 64 |
| FN-DSA-512 / Falcon (FIPS 206, in progress) | NTRU lattices | 666 | 897 |
| ML-DSA-44 (FIPS 204) | Module lattices (MLWE) | 2,420 | 1,312 |
| ML-DSA-65 (FIPS 204) | Module lattices (MLWE) | 3,309 | 1,952 |
| SLH-DSA-SHA2-128s (FIPS 205) | Hash functions | 7,856 | 32 |
| SLH-DSA-SHA2-128f (FIPS 205) | Hash functions | 17,088 | 32 |

For key exchange, ML-KEM (FIPS 203) replaces elliptic-curve Diffie-Hellman.

The page includes two working demos:

- **Lamport one-time signature** (the idea under SLH-DSA), using a real SHA-256. Sign with a fresh key and forgery is hopeless; reuse the key a few times and the leaked secrets let an attacker forge a valid signature. This is why SLH-DSA builds a tree of one-time and few-time keys.
- **Learning With Errors** (the idea under ML-DSA and ML-KEM). With the noise off, Gaussian elimination recovers the secret instantly; with small noise added, the same algebra returns garbage.
