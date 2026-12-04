# Re: Shuttle's ICCS build uses the external DRBG as an XOF (sign-23-2)

Dear Markku-Juhani Saarinen,

Thank you for this observation. We agree that the XOF must be defined by the scheme and must not depend on resetting the platform RBG object. The revision addresses this in both the specification and the code:

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)
- Specification: https://github.com/pq-spin/Shuttle_Implementation/blob/NGCC_SUF/Shuttle_Specification.pdf

**Specification.** The NGCC-mode XOF, XOF_SM3, is now fully specified in the scheme (Section 2.3.2, pp. 11–13). The section gives:

- instantiation by Hash_df from the input, with no nonce or personalization string;
- the Generate equations;
- exactly one Generate call per squeeze, with a pinned block schedule for every stream;
- no reseeding, and abort on any internal error;
- a test vector.

The previous wording, under which the XOF "collapses onto" the DRBG supplied by the API, is removed. The specification now states that the platform RBG supplies only the KeyGen seed ξ and the signing randomness rnd (Sections 2.3.2 and 2.4.2).

**Implementation.** All nine implementations contain their own implementation of XOF_SM3 (`sm3xof.c`). It allocates no memory, has no error path and runs in constant time. Its output is byte-identical to the previous XOF, so this change alone does not change the test vectors. The ICCS `drng.c` is unmodified and is used only for ξ and rnd. No code path re-initializes it. A unit test compares `sm3xof` with `drng.c` over 208 seed and chunk schedules.

The SHA-3 mode is unchanged.

Best regards,
The Shuttle Team
