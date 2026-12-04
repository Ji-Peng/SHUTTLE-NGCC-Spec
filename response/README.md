# Responses to public comments, 2026-12-04 round (DRAFTS for team review)

One response per issue. Each file is self-contained and can be posted on its own (PKC Forum reply or ngcc.dev GitHub issue).

| File | Issue | Reporter | Where to post |
|---|---|---|---|
| `sign-23-1-irs-transition.md` | Reversed IRS transition (status update) | Martin Feussner | PKC Forum reply to Feussner's post |
| `sign-23-2-xof.md` | External DRBG used as the XOF | M.-J. O. Saarinen | ngcc.dev issue (sign-23-2) |
| `sign-23-3-masking-seed.md` | λ-bit masking seed | M.-J. O. Saarinen; Xifeng Jin (256/512) | PKC Forum reply to Jin's post + ngcc.dev issue (sign-23-3) |
| `sign-23-4-pk-length.md` | `pk_len_bytes` not validated | LK-PQC-Hunter | PKC Forum reply to the 19 Nov post |
| `forum-1204-data-races.md` | Data races under concurrent use | LK-PQC-Hunter | PKC Forum reply to the 4 Dec post |
| `revision-summary.md` | Further hardening + new KATs | (team announcement) | PKC Forum, after the replies above |

Before posting:
1. Push `SHUTTLE-NGCC-Code` branch `NGCC_SUF` to `pq-spin` (https://github.com/pq-spin/Shuttle_Implementation.git) and replace every `<COMMIT>` with the commit id.
2. Settle the `<DECISION>` on the SHUTTLE-512 NGCC-mode cap (`sign-23-3-masking-seed.md`).
3. Fill in `<AUDIT>` in `revision-summary.md` from the final internal audit.

Page, section and algorithm numbers refer to the revised specification (`Shuttle_Specification.pdf`, 2026-12-04, 116 pages).
