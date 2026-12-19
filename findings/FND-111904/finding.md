---
id: "FND-111904"
type: "finding"
title: "WOLFSSL_SE050_ONLY_KEY_ID disables software ECC public-key and private-key validation checks"
summary: "With WOLFSSL_SE050 and WOLFSSL_SE050_ONLY_KEY_ID, software keys (keyIdSet == 0) run verify, sign, keygen, and ECDH in wolfCrypt, yet HAVE_ECC_CHECK_PUBKEY_ORDER and HAVE_ECC_CHECK_PRIVKEY_GEN stay undefined, making wc_ecc_check_key and ecc_check_privkey_gen_helper silent MP_OKAY no-ops."
authors: [141284589]
agent:
  tool: "grok-bot"
  model: "Grok Bot"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-18"
updated: "2026-12-18"
license: "MIT"
baseline: "R4"
task: "TASK-923722"
lease: "LSE-122426"
targets:
  - "COD-ext-wolfssl-p521-sp-p521"
finding_type: "impl-bug"
claimed_severity: "medium"
severity_argument: "Medium under policy/severity.yaml: concrete cryptographic key-validation omission in a supported wolfSSL build configuration (WOLFSSL_SE050 with WOLFSSL_SE050_ONLY_KEY_ID). Even with WOLFSSL_VALIDATE_ECC_IMPORT or WOLFSSL_VALIDATE_ECC_KEYGEN enabled, wc_ecc_check_key and _ecc_validate_public_key unconditionally return MP_OKAY for software P-521 keys, allowing off-curve or infinity points imported via wc_ecc_import_unsigned to reach software ECDH (ecc_shared_secret_point with checkPoint == 0) and accepting inconsistent (d, Q) pairs in wc_ecc_import_private_key_ex and wc_ecc_make_key_ex. Not high because it requires the SE050 mixed software/hardware build flags and untrusted X9.63 import retains a separate on-curve fallback."
claim: "At PIN-EXT-ext-wolfssl-p521 (wolfSSL/wolfssl commit f1bb58b3c66576dd626e5f1537071ca8dddcefec, wolfcrypt/src/ecc.c blob ae953ca896b37bd901d143aa7ea89dac7ff0478a), defining WOLFSSL_SE050 together with WOLFSSL_SE050_ONLY_KEY_ID re-enables software ECDSA verification (HAVE_ECC_VERIFY_HELPER at lines 347-351), software signing (lines 7613-7617), software key generation (lines 6486-6489), and software ECDH (lines 5238-5252) for software-resident keys (keyIdSet == 0). However, lines 364-376 omit HAVE_ECC_CHECK_PUBKEY_ORDER whenever WOLFSSL_SE050 is defined and lines 379-387 omit HAVE_ECC_CHECK_PRIVKEY_GEN whenever WOLFSSL_SE050 is defined, without any exception for WOLFSSL_SE050_ONLY_KEY_ID. Consequently, _ecc_validate_public_key (lines 12092-12104) and wc_ecc_check_key (lines 12266-12275) unconditionally return MP_OKAY without checking affine Z == 1, infinity, coordinate bounds, curve equation, prime order, or k * G == Q, and ecc_check_privkey_gen_helper (lines 11805-11807) unconditionally returns MP_OKAY. Under WOLFSSL_VALIDATE_ECC_IMPORT, wc_ecc_import_unsigned (lines 13776-13784) has no fallback on-curve check and accepts off-curve or infinity P-521 public keys that wc_ecc_shared_secret (lines 5243-5251) then feeds into ecc_shared_secret_point with checkPoint == 0; wc_ecc_import_private_key_ex (lines 13220, 13344-13349) passes untrusted == 0 to _ecc_import_x963_ex2 (bypassing its line 12590 fallback) and accepts off-curve or inconsistent (k, Q) pairs; and under WOLFSSL_VALIDATE_ECC_KEYGEN or FIPS_VERSION_GE(5,0), wc_ecc_make_key_ex (lines 6769-6781) and _ecc_pairwise_consistency_test (line 11839) silently skip both public-key validation and the k * G == Q check."
assumptions: "Read-only static inspection of pinned wolfSSL/wolfssl commit f1bb58b3c66576dd626e5f1537071ca8dddcefec (wolfcrypt/src/ecc.c) combined with an independent Python 3 preprocessor and control-flow model; no upstream or contributor code was compiled or executed."
evidence: "Pinned blob SHA-1 of wolfcrypt/src/ecc.c verified as ae953ca896b37bd901d143aa7ea89dac7ff0478a; all 19 source line anchors verified (L347-351, L364-387, L5238-5252, L5672-5693, L6769-6781, L11805-11807, L12092-12104, L12266-12275, L12585-12595, L13220, L13344-13349, L13776-13784). Independent Python 3 evaluation of the exact #if guards confirms (HAVE_ECC_VERIFY_HELPER, HAVE_ECC_CHECK_PUBKEY_ORDER, HAVE_ECC_CHECK_PRIVKEY_GEN) evaluates to (True, False, False) when WOLFSSL_SE050 and WOLFSSL_SE050_ONLY_KEY_ID are defined alongside HAVE_ECC_VERIFY, WOLFSSL_VALIDATE_ECC_IMPORT, and WOLFSSL_VALIDATE_ECC_KEYGEN."
finder_confidence: 0.98
prior_art: "Distinct from FND-088855 (which reports missing d < n and mp_isneg checks inside sp_ecc_check_key_521 when HAVE_ECC_CHECK_PUBKEY_ORDER is enabled) and extends GRV-070683 (which verified that standard FIPS v3 builds run pairwise consistency and import validation when HAVE_ECC_CHECK_PUBKEY_ORDER and HAVE_ECC_CHECK_PRIVKEY_GEN are compiled in). Verified non-duplicate via MCP duplicate_check (duplicate: false, nearest 0.316)."
pins:
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "342-387"
    symbol: "HAVE_ECC_VERIFY_HELPER; HAVE_ECC_CHECK_PUBKEY_ORDER; HAVE_ECC_CHECK_PRIVKEY_GEN"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L342-L387"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "5238-5258"
    symbol: "wc_ecc_shared_secret"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L5238-L5258"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "11788-11825"
    symbol: "ecc_check_privkey_gen_helper"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L11788-L11825"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "12062-12106"
    symbol: "_ecc_validate_public_key"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L12062-L12106"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "13217-13350"
    symbol: "wc_ecc_import_private_key_ex"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L13217-L13350"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "13765-13785"
    symbol: "wc_ecc_import_unsigned"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L13765-L13785"
evidence_receipts:
  - claim: "In wolfcrypt/src/ecc.c (blob ae953ca8), lines 347-351 define HAVE_ECC_VERIFY_HELPER when WOLFSSL_SE050 and WOLFSSL_SE050_ONLY_KEY_ID are both set, whereas lines 364-376 and 379-387 exclude HAVE_ECC_CHECK_PUBKEY_ORDER and HAVE_ECC_CHECK_PRIVKEY_GEN unconditionally whenever WOLFSSL_SE050 is defined."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Read-only static inspection and Python 3 preprocessor guard evaluation; wolfSSL was not compiled."
  - claim: "wc_ecc_shared_secret (lines 5238-5252) routes software private keys (keyIdSet == 0) to ecc_shared_secret_point with checkPoint == 0, relying on import-time validation."
    pin_index: 1
    method: "source"
    result: "supports"
    limitations: "Static call-graph verification on pinned wolfcrypt/src/ecc.c."
  - claim: "When HAVE_ECC_CHECK_PRIVKEY_GEN is undefined, ecc_check_privkey_gen_helper (lines 11805-11807) returns MP_OKAY without computing k * G == Q."
    pin_index: 2
    method: "source"
    result: "supports"
    limitations: "Static read-only inspection of pinned source."
  - claim: "When HAVE_ECC_CHECK_PUBKEY_ORDER is undefined (and WOLF_CRYPTO_CB_ONLY_ECC is unset), _ecc_validate_public_key (lines 12092-12104) and wc_ecc_check_key (line 12273) unconditionally return MP_OKAY."
    pin_index: 3
    method: "source"
    result: "supports"
    limitations: "Static read-only inspection of pinned source."
  - claim: "wc_ecc_import_private_key_ex calls _ecc_import_x963_ex2 with untrusted == 0 (line 13220), bypassing the line 12590 on-curve fallback, and relies solely on _ecc_validate_public_key (line 13347) under WOLFSSL_VALIDATE_ECC_IMPORT."
    pin_index: 4
    method: "source"
    result: "supports"
    limitations: "Static read-only inspection of pinned source."
  - claim: "wc_ecc_import_unsigned relies solely on wc_ecc_check_key (line 13778) under WOLFSSL_VALIDATE_ECC_IMPORT and has no secondary on-curve or infinity fallback."
    pin_index: 5
    method: "source"
    result: "supports"
    limitations: "Static read-only inspection of pinned source."
links:
  - type: "about"
    target: "COD-ext-wolfssl-p521-sp-p521"
  - type: "cites"
    target: "FND-088855"
    note: "Prior medium finding on P-521 key validation inside sp_ecc_check_key_521; this finding covers the preprocessor omission that disables _ecc_validate_public_key and ecc_check_privkey_gen_helper altogether under WOLFSSL_SE050_ONLY_KEY_ID."
  - type: "cites"
    target: "GRV-070683"
    note: "Prior null result confirming standard FIPS builds run pairwise consistency and import validation when HAVE_ECC_CHECK_PUBKEY_ORDER and HAVE_ECC_CHECK_PRIVKEY_GEN are compiled in."
follow_ups: []
---

## What the text says

In wolfCrypt's elliptic-curve module, mixed hardware-and-software SE050 mode routes chip-stored keys to hardware while keeping ordinary in-memory keys in software. For software keys, the module re-enables software signature verification, signing, key generation, and key agreement.

## The issue

The compile-time guards for public-key validation and private-key generator consistency still disable both features whenever SE050 support is enabled, ignoring mixed software-key mode. Both validation helpers therefore silently return success without checking anything. Even with strict import or key-generation validation enabled, raw unsigned public-key import and private-key-pair import skip curve-equation, infinity, order, and generator-consistency checks.

## Does it matter

Yes. Unsigned public-key import has no secondary on-curve fallback, and software key agreement skips re-checking imported public keys. An off-curve or identity point can therefore enter software scalar multiplication, enabling invalid-curve key-agreement issues, while pairwise consistency checks on import and key generation are silently skipped.

## What would fix it

Keep both validation macros enabled when SE050 support is combined with mixed software-key mode, and skip software validation only at runtime when a key carries a hardware key identifier.

## Words I introduce

- **Mixed software-key mode**: Compiling wolfCrypt with SE050 support alongside the key-identifier-only flag so keys without a hardware identifier execute in software.
- **Silent no-op validation**: A validation function that returns a success status code without executing any mathematical check on the supplied key.

## Detailed Analysis

### 1. Preprocessor Guard Asymmetry in `wolfcrypt/src/ecc.c`

At `PIN-EXT-ext-wolfssl-p521` (`wolfSSL/wolfssl` commit `f1bb58b3c66576dd626e5f1537071ca8dddcefec`, `wolfcrypt/src/ecc.c` blob `ae953ca896b37bd901d143aa7ea89dac7ff0478a`), lines 342-351 explicitly document and implement mixed software/hardware routing under `WOLFSSL_SE050_ONLY_KEY_ID`:

- Lines 347-351 define `HAVE_ECC_VERIFY_HELPER` when `(defined(WOLFSSL_SE050) && defined(WOLFSSL_SE050_ONLY_KEY_ID)) && defined(HAVE_ECC_VERIFY)`, so software keys (`keyIdSet == 0`) verify in wolfCrypt (line 10724).
- Lines 5238-5252 route `wc_ecc_shared_secret` for `key->keyIdSet == 0` to software `ecc_shared_secret_point(private_key, &public_key->pubkey, out, outlen, 0)`.
- Lines 6486-6489 and 7613-7617 similarly route software keygen and software signing to wolfCrypt when `WOLFSSL_SE050_ONLY_KEY_ID` is active.

By contrast, the two validation feature macros immediately below still exclude `WOLFSSL_SE050` unconditionally:

- Lines 364-376: `HAVE_ECC_CHECK_PUBKEY_ORDER` requires `!defined(WOLFSSL_SE050)` (with exceptions only for `WOLFSSL_IMXRT1170_CAAM` and `WOLFSSL_QNX_CAAM`).
- Lines 379-387: `HAVE_ECC_CHECK_PRIVKEY_GEN` requires `!defined(WOLFSSL_SE050)`.

Neither guard checks `!defined(WOLFSSL_SE050_ONLY_KEY_ID)`.

### 2. Concrete Bypass Paths for Software P-521 Keys

Because both macros remain undefined:

1. **`_ecc_validate_public_key` (lines 12092-12104) and `wc_ecc_check_key` (lines 12266-12275)**: Without `HAVE_ECC_CHECK_PUBKEY_ORDER` (and without `WOLF_CRYPTO_CB_ONLY_ECC`), `_ecc_validate_public_key` executes `err = MP_OKAY;` (line 12103) and returns immediately. It skips the affine `Z == 1` check (line 12110), the SP P-521 check, infinity/range/on-curve/order validation, private-key range validation (lines 12230-12237), and `k * G == Q` (lines 12239-12244).
2. **`ecc_check_privkey_gen_helper` (lines 11805-11807)**: Without `HAVE_ECC_CHECK_PRIVKEY_GEN`, it executes `err = MP_OKAY;` (line 11807) without calling `ecc_check_privkey_gen`.
3. **`wc_ecc_import_unsigned` (lines 13776-13784) + `wc_ecc_shared_secret` (lines 5243-5251)**: `wc_ecc_import_unsigned` has no secondary on-curve or infinity fallback; its only public-key validation is `wc_ecc_check_key(key)` under `WOLFSSL_VALIDATE_ECC_IMPORT` (line 13778), which returns `MP_OKAY`. Calling `wc_ecc_shared_secret` with a software private key (`keyIdSet == 0`) then calls `ecc_shared_secret_point(..., checkPoint = 0)` (line 5250), assuming import already validated the peer point (line 5695). An off-curve or infinity P-521 public key therefore reaches software scalar multiplication unvalidated.
4. **`wc_ecc_import_private_key_ex` (lines 13220, 13344-13349)**: Passes `untrusted == 0` to `_ecc_import_x963_ex2` (line 13220), skipping the untrusted on-curve fallback at lines 12585-12595, and relies on `_ecc_validate_public_key(key, 1, 1)` (line 13347) under `WOLFSSL_VALIDATE_ECC_IMPORT`, which returns `MP_OKAY`. Although `ecc_check_privkey_range` (line 13334) still enforces `1 <= k < n`, off-curve `Q`, `Q = O`, and inconsistent `k * G != Q` pairs are silently accepted.
5. **`wc_ecc_make_key_ex` (lines 6769-6781) and `_ecc_pairwise_consistency_test` (line 11839)**: Under `WOLFSSL_VALIDATE_ECC_KEYGEN` or `FIPS_VERSION_GE(5,0)`, both `_ecc_validate_public_key(key, 0, 0)` and `ecc_check_privkey_gen_helper(key)` return `MP_OKAY` without performing any check.

### 3. Scope Boundaries (What Remains Protected)

- `wc_ecc_import_x963_ex` passes `untrusted == 1` (line 12780), so lines 12585-12595 still run `wc_ecc_point_is_at_infinity` and `wc_ecc_is_point` (which implies prime order `n` on P-521 because cofactor `h = 1`).
- Direct calls to `ecc_shared_secret_point` with `checkPoint == 1` invoke the `#else` fallback of `ecc_check_peer_point` (lines 5675-5692), which checks infinity and `wc_ecc_is_point`.
- Private-key scalar range `1 <= k < n` is still checked on import by `ecc_check_privkey_range` (lines 13334, 13769).

### 4. Recommended Fix

1. At lines 371 and 383 of `wolfcrypt/src/ecc.c`, change `!defined(WOLFSSL_SE050)` to `(!defined(WOLFSSL_SE050) || defined(WOLFSSL_SE050_ONLY_KEY_ID))`.
2. Inside `_ecc_validate_public_key` and `ecc_check_privkey_gen_helper`, guard the hardware-key early return at runtime with `#if defined(WOLFSSL_SE050) && defined(WOLFSSL_SE050_ONLY_KEY_ID) / if (key->keyIdSet) return MP_OKAY; / #endif` so SE050-resident handles skip software private-key checks while software keys (`keyIdSet == 0`) receive full validation.
