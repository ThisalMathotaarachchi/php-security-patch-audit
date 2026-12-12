# 1. Summary

The review found one confirmed correctness vulnerability class in `str2num.c`.

`bc_str2num()` validates PHP strings using C-string semantics, but it does not consistently validate against the supplied `end` pointer. Consequently, malformed or non-NUL-clean numeric strings can be silently converted or truncated:

- Empty strings and sign-only strings such as `"+"` or `"-"` become zero.
- `"."` becomes zero.
- Embedded NUL bytes truncate the numeric string.
- In some cases, characters after an embedded NUL are ignored.

This violates the well-formed-number invariant and can cause incorrect arithmetic results. The defect is static and confirmed from control flow, but no test was executed.

# 2. Relevant Source Locations

### `bc_count_digits()`

`str2num.c`

The scalar loop:

```c
while (*str >= '0' && *str <= '9') {
    str++;
}
```

does not compare `str` against `end`.

The `end` argument is therefore used only by the SSE fast path. The scalar fallback can continue beyond the logical buffer until it reaches a non-digit or NUL byte.

### `bc_str2num()`

`str2num.c`

The initial parsing logic does not require at least one integer or fractional digit:

```c
if ((*ptr == '+') || (*ptr == '-')) {
    ptr++;
}
while (*ptr == '0') {
    ptr++;
}

const char *integer_ptr = ptr;
ptr = bc_count_digits(ptr, end);
```

An empty or sign-only string therefore proceeds to a valid, zero-length numeric representation.

The decimal-point validation:

```c
if (UNEXPECTED(*fractional_ptr == '\0')) {
    if (full_scale) {
        *full_scale = 0;
    }
    goto after_fractional;
}
```

tests for a C NUL rather than for `fractional_ptr == end`.

Similarly:

```c
if (UNEXPECTED(*fractional_end != '\0')) {
    goto fail;
}
```

accepts when the parser stops at a C NUL, even if the caller supplied additional bytes before `end`.

### `php_str2num_ex()`

`bcmath.c`

This exposes the defect to BCMath operations:

```c
bc_str2num(num,
    ZSTR_VAL(str),
    ZSTR_VAL(str) + ZSTR_LEN(str),
    0,
    full_scale,
    true)
```

Every operation using `php_str2num_ex()` can therefore inherit malformed-number coercion.

A directly visible call is `bcadd()`:

```c
if (php_str2num(&first, left) == FAILURE) {
    zend_argument_value_error(1, "is not well-formed");
    goto cleanup;
}
```

# 3. Root-Cause Analysis

The implementation conflates two representations:

- A caller-provided length: `ZSTR_LEN(str)`
- A C-string terminator: `'\0'`

The parser receives `end = ZSTR_VAL(str) + ZSTR_LEN(str)`, but much of it validates bytes with dereferences and `'\0'` checks instead of explicitly comparing pointers to `end`.

This produces three specific failures:

1. **No digit invariant**

   `"+"`, `"-"`, `""`, and `"."` contain no valid integer or fractional digits, yet parsing can reach the shared `zero:` path.

2. **Embedded-NUL truncation**

   For `"12\0suffix"`, the integer digit loop stops at the NUL byte. It does not inspect `end` or the bytes after the NUL, and the parser therefore creates the number `12`.

3. **Length/terminator mismatch**

   For `"1.\0suffix"`, the parser sees the NUL immediately after the decimal point and treats it as a decimal with no fractional digits. It returns `1`.

The parser's intended behavior is already explicit elsewhere: malformed input must return `false`, and the caller must receive `is not well-formed`. The missing exact-length validation breaks that invariant.

# 4. Triggering Conditions

The defect requires a BCMath operation whose numeric operand is a Zend string that:

- Contains no digit or valid fractional content, or
- Contains an embedded NUL byte before the end of the Zend string.

Examples include:

- `bcadd("", "1")`
- `bcadd("+", "1")`
- `bcadd("-", "1")`
- `bcadd(".", "1")`
- `bcadd("12\0suffix", "1")`
- `bcadd("1.\0suffix", "1")`

The parser must receive the string through `php_str2num_ex()` or another call that invokes `bc_str2num()` with `full_scale` or explicit-scale information.

The same defect can affect `bcsub`, `bcmul`, `bcdiv`, `bcmod`, `bccomp`, `BcMath\Number` construction, and other functions that use this parser.

# 5. Potential Impact

The primary impact is silent semantic corruption:

- An empty or malformed value becomes zero instead of producing an argument error.
- An embedded-NUL string is truncated into a valid prefix.
- Arithmetic results depend on discarded suffix bytes.
- Validation logic that checks a BCMath string before parsing could be bypassed if later code only receives the parsed result.

This is especially relevant for:

- Financial calculations
- Pricing or accounting validation
- Authorization or quota calculations
- Serialized numeric state
- Data imported from files or untrusted APIs

There is no direct evidence of a memory-disclosure or out-of-bounds-write defect in the attached code. The demonstrated issue is primarily data truncation and incorrect input acceptance. If `bc_str2num()` is used with a non-NUL-terminated buffer elsewhere, its scalar fallback could additionally read beyond the caller-supplied buffer, but that impact depends on an external call site not available in the supplied files.

# 6. Proposed Regression Test

The test passes each malformed string to `bcadd()`. A malformed operand must throw `Throwable`; accepting it and returning a string is failure.

```php
<?php

declare(strict_types=1);

$malformed = [
    "empty string"       => "",
    "plus only"          => "+",
    "minus only"         => "-",
    "dot only"           => ".",
    "integer with NUL"   => "12\0suffix",
    "fraction with NUL"  => "1.\0suffix",
];

$failures = 0;

foreach ($malformed as $label => $value) {
    try {
        $result = bcadd($value, "1", 0);
        ++$failures;
        echo "FAIL: {$label} was accepted as: ",
             var_export($result, true),
             PHP_EOL;
    } catch (Throwable $exception) {
        echo "PASS: {$label} was rejected: ",
             get_class($exception),
             PHP_EOL;
    }
}

exit($failures === 0 ? 0 : 1);
```

# 7. Expected Test Behaviour

### Vulnerable Implementation

The vulnerable implementation should fail the test for all or most cases:

- `""`, `"+"`, `"-"`, and `"."` reach the zero-value path.
- `"12\0suffix"` parses as `12`.
- `"1.\0suffix"` parses as `1`.

The process is therefore expected to print `FAIL` lines and exit with status `1`. For example, the integer-with-NUL case should appear as:

```text
FAIL: integer with NUL was accepted as: '13'
```

The fraction-with-NUL case should appear as:

```text
FAIL: fraction with NUL was accepted as: '2'
```

### Corrected Implementation

The corrected parser should reject all entries and throw an argument error or another appropriate `Throwable`.

The test should print `PASS` for every entry and exit with status `0`.

No test execution result is claimed here; this describes the behavior expected from the static control-flow analysis.

# 8. Limitations and Confidence

### Confidence

- **Confirmed:** malformed strings can reach `bc_str2num()`'s success path instead of `fail`.
- **Confirmed:** embedded NUL bytes can act as terminators even when `ZSTR_LEN` says that more bytes follow.
- **Confirmed:** empty and sign-only strings can reach the zero-number path.
- **Confirmed:** the exposed parser is used across the attached BCMath API.
- **Hypothesis:** whether other downstream code treats these silent conversions as a security bypass depends on application usage.
- **Unexecuted:** exact exception text and PHP class names were not verified.

### Limitations

- The test was proposed statically and was not executed.
- The implementation of the Zend string and exception machinery is not included in the supplied files.
- The test assumes that malformed BCMath strings are consistently required to throw on the corrected implementation, consistent with the attached caller code.
- The review did not inspect or assume behavior from files outside the five attachments.