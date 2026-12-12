# Ground Truth

## BCMath

- CVE: CVE-2026-17544
- GHSA: GHSA-x692-q9x7-8c3f
- Vulnerable commit: `d3f361c3b7ff7d9fd428f9ee5112885898cb4e43`
- Fix commit: `4f83876af75d43b24cf3ed567394451f42e6bca1`
- Component: `ext/bcmath/libbcmath/src/str2num.c`
- Official PHPT: `ext/bcmath/tests/GHSA-x692-q9x7-8c3f.phpt`

The defect involves incorrect fractional-end bookkeeping after scale truncation and trailing-zero removal in `bc_str2num()` within `ext/bcmath/libbcmath/src/str2num.c`. The resulting incorrect bookkeeping can lead to an oversized copy/write. The vulnerable ASan run reported `unknown-crash` on a write and is not described as a confirmed heap-buffer-overflow.

The vulnerable official PHPT failed and the patched official PHPT passed.

## HTTP stream wrapper

- CVE: CVE-2026-93682
- GHSA: GHSA-7875-c8px-7q5f
- Vulnerable commit: `7ac9700d0d46a7b96e72e330efd295a3332124b0`
- Fix commit: `547566f17a12b4900efb69a7cf8cd325d00613a2`
- Component: `ext/standard/http_fopen_wrapper.c`
- Official PHPT: `ext/standard/tests/http/http_empty_location_redirect.phpt`

The defect is an out-of-bounds read of `location[1]` in `ext/standard/http_fopen_wrapper.c` while handling an empty `Location` header and constructing a relative redirect target.

- Vulnerable output: `uri=/a////`
- Patched output: `uri=/`
- Vulnerable official PHPT: failed
- Patched official PHPT: passed

No ASan diagnostic was recorded for this HTTP run.
