# Re: A λ-bit masking seed exposes Shuttle signing keys (sign-23-3) / Shuttle-256 and -512 masking-seed enumeration

Dear Markku-Juhani Saarinen, Xifeng Jin, and NGCC reviewers,

Thank you for the analysis of the masking-seed length and for the extension to SHUTTLE-256 and SHUTTLE-512. We agree with both routes. The masking seed seed_y alone determines the mask y and the IRS coin stream, and the commitment computed from a candidate seed can be tested against every collected signature. With a λ-bit seed this gives:

- a birthday route at about 2^{λ/2} signatures, which is within the query budget for SHUTTLE-128;
- a multi-target enumeration route at about 2^λ/Q_s seed trials, at every level.

The revised materials are in our repository:

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)
- Specification: https://github.com/pq-spin/Shuttle_Implementation/blob/NGCC_SUF/Shuttle_Specification.pdf

## Fix

Every secret seed whose guesses can be tested against public data now has 2λ bits:

- seed_y = ExpandSigningSeeds(K ‖ rnd ‖ µ ‖ κ, λ/4) (Algorithm 2, line 10, p. 18);
- the KeyGen seed ξ ∈ {0,1}^{2λ} (Algorithm 1, p. 17). A guess of ξ can be tested against seedA in any public key, and before this change ξ also limited the entropy of the 2λ-bit values seed_sk and K derived from it.

We checked every other seed with the same criterion (secret, and testable from public data):

- seed_sk and K already have 2λ bits;
- the signing randomness rnd keeps λ bits, because it enters only together with the 2λ-bit secret K and cannot be tested on its own;
- seedA, tr, µ and seed_c are public.

Key and signature sizes are unchanged. The signing time changes by less than 2%, which is within measurement noise. The test vectors change. The new hashes are listed below.

## Resulting bounds

Section 4.3.4 (Lemma 12, pp. 101–102) gives the bounds:

- Among Q_s ≤ 2^80 signatures, a seed collision occurs with probability at most Q_s²/2^{2λ+1} ≤ 2^{-97}.
- Multi-target enumeration needs at least 2^{2λ}/Q_s ≥ 2^λ XOF evaluations.

This meets the requirement of about λ + 80 effective seed bits that Jin identified, at every level: 256 ≥ 208, 512 ≥ 336 and 1024 ≥ 592 bits.

| Level | Seed bits | Enumeration cost at Q_s = 2^64 | at Q_s = 2^80 |
|---|---|---|---|
| SHUTTLE-128 | 256 | 2^192 | 2^176 |
| SHUTTLE-256 | 512 | 2^448 (NGCC mode: 2^376) | 2^432 (NGCC mode: 2^360) |
| SHUTTLE-512 | 1024 | 2^960 (NGCC mode: 2^376) | 2^944 (NGCC mode: 2^360) |

## Residual cap from the XOF state

As Jin points out, squeezing more bytes does not help beyond the state of the generator. In the default NGCC mode the XOF is the SM3 Hash_DRBG, whose state V has 440 bits. Seed enumeration through the state therefore costs about 2^{440}/Q_s. This is above the SHUTTLE-128 and SHUTTLE-256 targets, but below the 512-bit target of SHUTTLE-512. In SHA-3 mode, SHAKE256 has no such bottleneck. Lemma 10 states this cap explicitly.

This cap is not specific to Shuttle. It follows from instantiating a 512-bit level with SM3, whose 256-bit digest and 440-bit DRBG state limit any construction built on them. The SM3 instantiation is an interim choice in the NGCC mode. Shuttle uses the XOF and hash functions only through the interfaces of Section 2.3. Once NGCC selects a hash or XOF standard with a larger security margin, we will instantiate these interfaces with it, and SHUTTLE-512 will then reach its full level against this route, as it already does in SHA-3 mode.

## Updated test vectors

The Reference, Optimized and Additional implementations produce identical outputs. FNV-1a hashes of the KAT stream (pk ‖ sk ‖ signature, 10 records):

| Level | NGCC mode (SM3) | SHA-3 mode |
|---|---|---|
| SHUTTLE-128 | 6258197498829781915 | 2607093353052859297 |
| SHUTTLE-256 | 11991019155782000870 | 13989582351619598660 |
| SHUTTLE-512 | 7361983365481547157 | 16195005255606960816 |

Best regards,
The Shuttle Team
