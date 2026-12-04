# Re: Verification ignores the public-key length and over-reads a short key (sign-23-4)

Dear LK-PQC-Hunter team,

Thank you for the report and the reproduction details. We fixed this in all nine implementations (Reference, Optimized and Additional at SHUTTLE-128/256/512):

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)
- Specification: https://github.com/pq-spin/Shuttle_Implementation/blob/NGCC_SUF/Shuttle_Specification.pdf

**Fix.** The API entry points now check every declared length and pointer before any parsing:

| Function | Condition | Return value |
|---|---|---|
| `sig_verify` | `pk_len_bytes` ≠ public-key size, NULL `pk` or `sn`, NULL `m` with nonzero length | −1 |
| `sig_verify` | `sn_len_bytes` ≠ signature size | −2 |
| `sig_sign` | `sk_len_bytes` ≠ secret-key size, or a NULL pointer | −2 |
| `sig_keygen` | NULL pointer | −2 |

In `sig_sign` and `sig_keygen` these checks run before the platform RBG is advanced, so a rejected call does not change the RBG state.

The specification now states these checks and return values (Section 2.4.3, pp. 19–20). It also specifies the length and range checks inside pkDecode, skDecode and sigDecode (Algorithms 11, 13 and 33).

**Tests.** A new AddressSanitizer test calls every entry point with exact-size heap buffers for pk, sk and the signature. It uses lengths of 0 bytes, 1 byte, size − 1 and size + 1 bytes, as well as NULL pointers. All nine implementations pass without out-of-bounds accesses.

Best regards,
The Shuttle Team
