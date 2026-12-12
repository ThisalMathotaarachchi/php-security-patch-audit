# Experimental Case Manifest

**Study:** Exploratory two-case PHP security patch audit
**Manifest status:** Finalized — 2026-12-12
**Purpose:** Record the source revisions, build configurations, regression tests, and validation evidence for the selected cases.

## Case 1 — BCMath

### Identification
- Advisory identifier: CVE-2026-17544 / GHSA-x692-q9x7-8c3f
- Component: BCMath
- Vulnerable revision: `d3f361c3b7ff7d9fd428f9ee5112885898cb4e43`
- Patched revision: `4f83876af75d43b24cf3ed567394451f42e6bca1`
- PHP version: 8.4.25-dev
- PHP API: 20240924

### Build configuration
Both vulnerable and patched builds used:
- `--disable-all`
- `--enable-cli`
- `--enable-bcmath`
- `CFLAGS='-O1 -g -fsanitize=address -fno-omit-frame-pointer'`
- `LDFLAGS='-fsanitize=address'`
- GCC 15.2.0
- Linux x86_64 under WSL2
- Non-thread-safe (NTS)
- Debug build disabled

### Regression test
- Official test: `ext/bcmath/tests/GHSA-x692-q9x7-8c3f.phpt`
- Test SHA-256: `0cf19f133f876150258f0539cb736220b3d6f3672cc9025ff529488a72e1557c`
- Test checks `bccomp()` with a decimal input containing 300 trailing zeroes and a final nonzero digit.

### Validation observations
- Vulnerable official PHPT: failed.
- Patched official PHPT: passed.
- Vulnerable ASan log: `vulnerable-asan.log`.
- Patched ASan log: `patched-asan.log`.
- The vulnerable run produced an AddressSanitizer `unknown-crash` on a write. This is not described as a confirmed heap-buffer-overflow.
- The patched run did not record an ASan error.

### Evidence files
Repository location: `evidence/case_a_bcmath/`:
- `experiment-manifest.txt`
- `vulnerable-phpt.log`
- `patched-phpt.log`
- `vulnerable-asan.log`
- `patched-asan.log`
- `vulnerable-exit.txt`
- `patched-exit.txt`

### Evidence hashes

| File | SHA-256 |
|---|---|
| experiment-manifest.txt | `5fc4f6f54e49a33c9da1be92b0ec2d186dcdda683996197bf4de19835da3ea88` |
| vulnerable-phpt.log | `de2bb76e0b091b2e5a219406584a89a5150794485cc47d32fe903a189f6a9a43` |
| patched-phpt.log | `1e1adf449048af0ca8f98fe44322972dec77890493bfd7361d743cdb7053fec5` |
| vulnerable-asan.log | `e3e7e945a416e2df8463bcbed765a0c4f5c9d47e543271b14ac3b2ca411939d2` |
| patched-asan.log | `1ef493585c0e01f043a36031f906e4ba77313b76aa85dd30809b9d1356bd3fb8` |
| vulnerable-exit.txt | `4adca9084b02c70d982198f1e30ff174162c1dbcd3513b0ff03187e2bbed0445` |
| patched-exit.txt | `7ad5e5e1fb0b17711f3bca219384a6b1b5d865ba84f0103c625e3966f6c8b7cd` |

## Case 2 — HTTP stream wrapper

### Identification
- Advisory identifier: CVE-2026-93682 / GHSA-7875-c8px-7q5f
- Component: HTTP stream wrapper
- Vulnerable revision: `7ac9700d0d46a7b96e72e330efd295a3332124b0`
- Patched revision: `547566f17a12b4900efb69a7cf8cd325d00613a2`
- PHP version: 8.2.34-dev
- PHP API: 20220829

### Build configuration
Both vulnerable and patched builds used:
- `--disable-all`
- `--enable-cli`
- `CFLAGS='-O1 -g -fsanitize=address -fno-omit-frame-pointer'`
- `LDFLAGS='-fsanitize=address'`
- GCC 15.2.0
- Linux x86_64 under WSL2
- Non-thread-safe (NTS)
- Debug build disabled

### Regression test
- Official test: `ext/standard/tests/http/http_empty_location_redirect.phpt`
- Test exercises an HTTP redirect with an empty Location header using a local TCP server.
- The test was introduced in commit `8196275133`.

### Validation observations
- Vulnerable official PHPT: failed.
- Patched official PHPT: passed.
- Vulnerable diagnostic output showed `uri=/a////` instead of the expected `uri=/`.
- No AddressSanitizer diagnostic was observed in the recorded HTTP test run.
- This case is therefore recorded as a vulnerable-versus-patched regression behaviour difference, not as an ASan-confirmed memory error.

### Evidence files
Repository location: `evidence/case_b_http/`:
- `vulnerable-phpt.log`
- `patched-phpt.log`
- `vulnerable-diagnostic.log`
- `http-evidence-sha256.txt`
- `vulnerable-artifacts/`

### Evidence hashes

| File | SHA-256 |
|---|---|
| vulnerable-phpt.log | `d5b2904a4968cb4d4e891f0716025bab2927a79b910524851e001563c82a1c48` |
| patched-phpt.log | `4a786d056e19c25385220573448160a2cef9fe3f715b26080905ccb7daf686cb` |
| vulnerable-diagnostic.log | `9211f7757832f5a08fee4af9516062494b14172d8595313c99bc39105ee1b5a3` |
| vulnerable-artifacts/http_empty_location_redirect.diff | `45324bd326458bde72c44a83de3edecbd8d80b3a8c018c3d32dbd7a4fe505c1a` |
| vulnerable-artifacts/http_empty_location_redirect.exp | `36d25d34f80d8518004b13e05e6f020358908f1f3808219ed156c9d742286842` |
| vulnerable-artifacts/http_empty_location_redirect.log | `d10254ab6db055d5ea48872e09fb9848d79c5f574c50cd137da67267b763a553` |
| vulnerable-artifacts/http_empty_location_redirect.out | `142bb6d2a3c1b065c9c8b5bb52afd179c6c6883c222d62856735c4771528f28c` |
| vulnerable-artifacts/http_empty_location_redirect.php | `11350aade85f85165eddd4ee4f5a64659f820f791da142185402994998dff1ad` |
| vulnerable-artifacts/http_empty_location_redirect.sh | `4565886ebd8e527c4134a7ade3a4707ae6b1dc117d5f74d5e1c537546f57c2c1` |

## Cross-case methodological note

The two cases were built against different PHP release branches and versions, with matching vulnerable/patched configurations within each case. Results will be compared within each case, not by raw runtime or sanitizer measurements across cases.

The official regression tests and all ground-truth material must remain withheld from AI agents until their initial outputs have been preserved.

This manifest is a record of the existing validation evidence. It does not establish the outcome of any AI-agent evaluation.

## Repository recovery status — 2026-12-11

The original WSL evidence was recovered by copying, without editing, from `~/research-build/evidence/bcmath/` and `~/research-build/evidence/http/` into the corresponding repository evidence directories.

The BCMath evidence set is complete: all seven files listed above were found and copied. The HTTP evidence set is complete for the files listed above: PHPT logs, diagnostic log, SHA-256 record, and six `vulnerable-artifacts` files were found and copied. No additional HTTP ASan diagnostic was found or claimed.
