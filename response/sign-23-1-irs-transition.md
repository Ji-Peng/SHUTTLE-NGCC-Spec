# Re: Reversed IRS transition leaks Shuttle's signing key (sign-23-1)

Dear Martin Feussner and NGCC reviewers,

Thank you again for the report. This note updates the status of the correction we announced on 12 October.

The corrected materials are in our repository:

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)
- Specification: https://github.com/pq-spin/Shuttle_Implementation/blob/NGCC_SUF/Shuttle_Specification.pdf

**Correction.** Algorithm 22 now returns y − flag·v (line 14, p. 35). This matches the definition of the transition T_v, under which p_v(y) is the probability of returning y − v. The Reference, Optimized and Additional implementations at all three levels follow it. We also corrected the zero fold in SampleY: each candidate now uses an independent fold bit (Algorithms 17 and 28, pp. 31 and 42).

**Check.** We repeated the covariance analysis on the corrected implementation over 5.5 million signatures. It found no secret-dependent covariance: the largest normalized correlation was below 3·10^{-3}, consistent with sampling noise.

**Prevention.** We cross-checked every algorithm of the revised specification against the code. In addition, an independent party audited the revised design and code for further key-recovery and forgery routes, including other sign or branch inconsistencies in the rejection sampler.

Best regards,
The Shuttle Team
