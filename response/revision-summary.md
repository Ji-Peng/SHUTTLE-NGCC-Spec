# Shuttle: revised specification and implementations (2026-12-04)

Dear NGCC reviewers,

We have published a revision of the Shuttle specification and of all nine implementations:

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)
- Specification: https://github.com/pq-spin/Shuttle_Implementation/blob/NGCC_SUF/Shuttle_Specification.pdf (Appendix A lists all changes)

We replied to the individual public comments separately (sign-23-1 to sign-23-4 and the data-race report). Prompted by those comments, we also reviewed the design and the code for related weaknesses. This note summarizes the additional changes.

**Constant-time implementation.** The following are now branch-free and division-free, with compiler value barriers:

- secret-dependent selects, including the output sign in the vectorized SampleY;
- the modular arithmetic of the scalar NTT and the reduction helpers;
- the SM3 counter increment.

Two gates check this (Section 4.4.1, pp. 100–105):

- a Valgrind taint analysis that marks the key seed and the per-signature secrets and fails on any secret-dependent branch or memory address (Reference and AVX2 implementations, gcc and clang, -O2/-O3/-Os);
- a static disassembly scan with a branch check over all backends.

We also corrected the vectorized Barrett reduction for SHUTTLE-128, whose reciprocal was truncated. Inputs outside the reduced range were affected.

**Randomness failures and zeroization.**

- The scheme-defined XOF has no error path, so an allocation failure can no longer leave a fixed internal state.
- Secret intermediates (seeds, s, e, y, IRS state and XOF state) are wiped before return.
- The standalone `crypto_sign_keypair` interface draws its seed from the operating system instead of a fixed value.

**Consistency between specification and code.** The specification now states:

- the exact SampleC input (Algorithm 24, p. 36);
- the rANS frequency-quantization rule, with all nine frequency tables (Table 10, p. 50);
- the length and range checks of the decoders (Algorithms 11, 13 and 33);
- the length and default of rnd (Section 2.4.2).

An independent Python implementation reproduces KeyGen, Sign and Verify byte for byte.

**Internal audit.** `<AUDIT: one or two sentences on the outcome of the final audit>`

**Test vectors.** The test vectors changed only because of the longer secret seeds (sign-23-3). All implementations produce identical outputs. FNV-1a hashes of the KAT stream:

| Level | NGCC mode (SM3) | SHA-3 mode |
|---|---|---|
| SHUTTLE-128 | 6258197498829781915 | 2607093353052859297 |
| SHUTTLE-256 | 11991019155782000870 | 13989582351619598660 |
| SHUTTLE-512 | 7361983365481547157 | 16195005255606960816 |

We welcome further comments.

Best regards,
The Shuttle Team
