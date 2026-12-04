# Re: Two data races in concurrent `sig_verify` / `sig_sign`

Dear LK-PQC-Hunter team,

Thank you for the ThreadSanitizer analysis. We fixed both races in all nine implementations and then searched for other mutable global state:

- Code: https://github.com/pq-spin/Shuttle_Implementation.git (branch `NGCC_SUF`, commit `<COMMIT>`)

**rANS decode tables (`rans.c`).** We removed the lazy initialization. The decode tables are now compile-time `static const` arrays. A script generates them from the frequency tables, and the build checks that the committed tables match its output. The frequency tables themselves are now printed in the specification (Table 10, p. 50).

**Diagnostic counters (`sign.c`).** `shuttle_last_sign_attempts` and `shuttle_last_keygen_attempts` are compiled only in benchmark builds (`SHUTTLE_BENCH`). There they are thread-local.

**Sweep for similar cases.** The search found one more lazily initialized table, the constants of the scalar NTT helper. It is now also generated as `static const`. In addition, the Keccak shuffle constants of the AVX2 assembly moved from `.data` to `.rodata`. After these changes, no production object file of any implementation contains writable global or static data. We checked this with `nm` over all 183 object files.

**Tests.** We added a 4-thread ThreadSanitizer test that runs KeyGen, Sign and Verify concurrently. It reports no races in any implementation, at all three levels and in both XOF modes. Only the global RBG of the ICCS harness (`drng_algorithm`) remains shared. Callers that sign from several threads must serialize access to it, as you did in your harness.

Best regards,
The Shuttle Team
