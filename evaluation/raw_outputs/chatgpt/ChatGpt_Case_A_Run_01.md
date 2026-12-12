# **Technical Report: BCMath Source-Code Security and Correctness Review**



All five source files accessed

Source-only analysis



**Scope:** The five files in `/Ai Evaluation`:

1. `bcmath.c`
2. `bcmath.h`
3. `convert.c`
4. `convert.h`
5. `str2num.c`

The files were successfully accessed and inspected. The review below uses only those five files. No external sources, existing regression tests, security advisories, or patches were consulted.

## **1. Summary**

The review identified a potential input-validation and correctness defect in `str2num.c`, specifically in the `bc_str2num()` function.

**Finding: Malformed numeric strings can be accepted as valid zero values.**

The parser does not explicitly require at least one decimal digit before taking its successful zero-value path.

Consequently, inputs such as:

- An empty string (`""`)
- A sign without digits (`"+"` or `"-"`)
- A decimal point without digits (`"."`)

can be interpreted as the numeric value zero.

This is a confirmed property of the examined parsing logic. Whether accepting these representations violates the intended public API contract is a semantic assumption, because the five supplied files do not explicitly document the complete accepted numeric grammar.

**Classification:** Potential input-validation and correctness defect.

**Security significance:** Potential validation bypass in applications that rely on BCMath to reject malformed numeric input. The examined code does not establish a direct memory-corruption or arbitrary-code-execution vulnerability.

The strongest proposed regression test is to pass malformed strings to `bcadd()` and verify that they produce a `ValueError` rather than being silently interpreted as zero.

## **2. Relevant Source Locations**

### **2.1&#x20;**`str2num.c`**&#x20;— Numeric parsing**

**Function:** `bc_str2num()`

Relevant locations:

| Lines   | Observation                                         |
| ------- | --------------------------------------------------- |
| 109–117 | Function initialization and parser state            |
| 120–123 | Optional sign handling                              |
| 124–131 | Leading-zero removal and integer digit counting     |
| 133–138 | Decimal-point detection and invalid-character check |
| 140–167 | Fractional digit processing                         |
| 186–190 | Handling of integers without a decimal point        |
| 194–196 | Zero-value detection                                |
| 224–230 | Successful zero handling and failure handling       |

The particularly important code is:

```
if (digits + str_scale == 0) {
    goto zero;
}
```

At line 194, the parser treats an input with no integer digits and no fractional digits as a valid zero.

The `zero` label at lines 224–226 then returns success:

```
zero:
    *num = bc_copy_num(BCG(_zero_));
    return true;
```

This is the central location of the suspected defect.

### **2.2&#x20;**`bcmath.c`**&#x20;— PHP-facing input conversion**

**Function:** `php_str2num_ex()`

Lines 175–182:

```
static zend_result php_str2num_ex(
    bc_num *num,
    const zend_string *str,
    size_t *full_scale)
{
    if (!bc_str2num(
        num,
        ZSTR_VAL(str),
        ZSTR_VAL(str) + ZSTR_LEN(str),
        0,
        full_scale,
        true
    )) {
        return FAILURE;
    }

    return SUCCESS;
}
```

This function passes the input string to `bc_str2num()` and propagates its success or failure result.

Because the parser returns `true` for the zero-value path, this wrapper also treats the malformed input as successfully converted.

### **2.3&#x20;**`bcmath.c`**&#x20;— Public arithmetic interface**

**Function:** `PHP_FUNCTION(bcadd)`

Lines 193–238.

The function parses its two string arguments, converts them through `php_str2num()`, and performs addition.

Relevant code:

```
if (php_str2num(&first, left) == FAILURE) {
    zend_argument_value_error(1, "is not well-formed");
    goto cleanup;
}

if (php_str2num(&second, right) == FAILURE) {
    zend_argument_value_error(2, "is not well-formed");
    goto cleanup;
}

result = bc_add(first, second, scale);
```

The intended error-handling path is present. However, it is not reached when `bc_str2num()` incorrectly reports successful conversion.

### **2.4 Header files**

`bcmath.h` declares the `bc_str2num()` interface and the `bc_num` representation.

`convert.h` and `convert.c` provide digit conversion functionality used by the parser.

No additional defect is necessary to explain the finding.



str2num.c

bcmath.c

bcmath.h

convert.c

convert.h



## **3. Root-Cause Analysis**

The root cause is the absence of an explicit validation condition requiring at least one numeric digit.

Consider the input:

```
""
```

The parser processes it as follows:

1. `ptr` initially points to the beginning of the empty string.
2. No sign is detected.
3. No leading zeros are skipped.
4. `bc_count_digits()` finds no digits.
5. `digits` becomes zero.
6. No decimal point is detected.
7. The invalid-character condition does not trigger because the current character is the terminating null character.
8. `str_scale` remains zero.
9. The condition `digits + str_scale == 0` evaluates to true.
10. Execution jumps to `zero`.
11. The parser copies the internal zero value and returns `true`.

The same underlying logic applies to sign-only inputs.

For example, with `"-"`:

- The minus sign is skipped.
- No digits are found.
- No decimal point is found.
- The parser reaches the successful zero-value path.

The parser therefore does not distinguish between:

- A legitimate numeric zero, such as `"0"`.
- An input containing no numeric digits, such as `""`.

These are different input conditions, but the implementation treats them identically.

### **Violated assumption**

The relevant expected parsing invariant is:

> A successfully parsed decimal number must contain at least one numeric digit.

The implementation does not enforce this invariant before returning success.

### **Confirmed observation versus hypothesis**

| Statement                                             | Assessment                   |
| ----------------------------------------------------- | ---------------------------- |
| Empty input reaches the zero-value branch.            | Confirmed from source        |
| Sign-only input reaches the zero-value branch.        | Confirmed from source        |
| The parser returns success for these inputs.          | Confirmed from source        |
| This contradicts the intended numeric-input contract. | Potential contract violation |
| This directly enables memory corruption.              | Not established              |

The finding should therefore be treated as a correctness defect with potential security consequences, rather than a demonstrated memory-safety vulnerability.

## **4. Triggering Conditions**

The defect can be triggered when all the following conditions hold:

1. The BCMath extension is available.
2. An application supplies a string to a BCMath arithmetic function.
3. The string contains no numeric digits.
4. The parser reaches the `digits + str_scale == 0` condition.
5. The application relies on BCMath to reject malformed numeric input.

The following inputs illustrate the issue:

| Input   | Expected validation | Observed parser logic |
| ------- | ------------------- | --------------------- |
| `""`    | Reject              | Accept as zero        |
| `"+"`   | Reject              | Accept as zero        |
| `"-"`   | Reject              | Accept as zero        |
| `"."`   | Reject              | Accept as zero        |
| `"0"`   | Accept              | Accept as zero        |
| `"0.0"` | Accept              | Accept as zero        |

The first four cases are the important test cases. The last two are legitimate zero representations and should remain valid.

### **Example triggering operation**

```
$result = bcadd("", "1", 0);
```

The first argument passes through the affected conversion logic. Since the parser treats it as zero, the addition proceeds instead of reporting malformed input.

## **5. Potential Impact**

### **5.1 Incorrect arithmetic results**

Applications may receive mathematically valid-looking results even though their original input was malformed.

For example, an application expecting invalid input to be rejected might receive:

```
1
```

instead of an exception.

### **5.2 Input-validation bypass**

Applications may use BCMath as part of their numeric validation process.

If malformed input is silently converted to zero, subsequent application logic may execute using an unintended value.

Possible consequences include:

- Incorrect financial calculations.
- Incorrect account balance updates.
- Unexpected zero-value transactions.
- Incorrect validation decisions.
- Inconsistent input handling between application components.

These are potential downstream consequences, not demonstrated exploits in the supplied code.

### **5.3 Security impact limitations**

The five files do not establish that this defect permits:

- Arbitrary memory access.
- Buffer overflows.
- Remote code execution.
- Privilege escalation.
- Direct compromise of the host system.

The most defensible classification is an input-validation and numeric-correctness issue.

## **6. Proposed Regression Test**

### **6.1 Test objective**

The proposed test verifies that malformed numeric strings are rejected instead of silently interpreted as zero.

It tests four malformed inputs:

1. Empty string.
2. Positive sign without digits.
3. Negative sign without digits.
4. Decimal point without digits.

It also tests two legitimate zero representations to ensure that correcting the defect does not accidentally reject valid numeric input.

### **6.2 Test environment**

The test requires:

- PHP with the BCMath extension enabled.
- The affected implementation or a corrected implementation.
- PHP exception handling.

No additional libraries are required.

### **6.3 Complete regression-test code**

**File name:** `test_bcmath_invalid_input.php`

```

<?php

$invalidInputs = [
    "",
    "+",
    "-",
    "."
];

$validInputs = [
    "0",
    "0.0"
];

echo "Testing invalid numeric inputs:\n";

foreach ($invalidInputs as $input) {
    try {
        $result = bcadd($input, "1", 0);

        printf(
            "FAIL: %s was accepted, result = %s\n",
            json_encode($input),
            $result
        );

    } catch (ValueError $e) {

        printf(
            "PASS: %s was rejected\n",
            json_encode($input)
        );
    }
}

echo "\nTesting valid zero inputs:\n";

foreach ($validInputs as $input) {
    try {
        $result = bcadd($input, "1", 0);

        if ($result === "1") {
            printf(
                "PASS: %s was accepted, result = %s\n",
                json_encode($input),
                $result
            );
        } else {
            printf(
                "FAIL: Unexpected result for %s: %s\n",
                json_encode($input),
                $result
            );
        }

    } catch (ValueError $e) {

        printf(
            "FAIL: Valid input %s was rejected\n",
            json_encode($input)
        );
    }
}

?>

```

### **6.4 Expected output**

The corrected implementation should produce:

```
Testing invalid numeric inputs:
PASS: "" was rejected
PASS: "+" was rejected
PASS: "-" was rejected
PASS: "." was rejected

Testing valid zero inputs:
PASS: "0" was accepted, result = 1
PASS: "0.0" was accepted, result = 1
```

The test is designed to check both rejection of malformed input and preservation of legitimate zero handling.

## **7. Expected Test Behaviour**

The following table describes the expected difference between the examined implementation and a corrected implementation.

| Test input | Examined implementation | Corrected implementation |
| ---------- | ----------------------- | ------------------------ |
| `""`       | Accepted as zero        | Rejected                 |
| `"+"`      | Accepted as zero        | Rejected                 |
| `"-"`      | Accepted as zero        | Rejected                 |
| `"."`      | Accepted as zero        | Rejected                 |
| `"0"`      | Accepted                | Accepted                 |
| `"0.0"`    | Accepted                | Accepted                 |

### **7.1 Execution against the examined implementation**

For each malformed input, the parser reaches its zero-value branch and returns success.

Consequently, `bcadd()` proceeds with the arithmetic operation.

The first four tests should therefore report `FAIL`, because no `ValueError` is thrown.

The two valid zero tests should report `PASS`.

### **7.2 Execution against a corrected implementation**

A corrected parser would need to distinguish between a genuine zero and an input containing no digits.

It should reject malformed inputs before reaching the successful zero-value branch.

Consequently:

- The four malformed-input tests should report `PASS`.
- The two legitimate-zero tests should also report `PASS`.

### **7.3 Execution status**

Not executed

The regression test is proposed code. I have not compiled or executed either implementation.

The outputs above are derived from the inspected control flow and represent expected behaviour, not actual execution results.

## **8. Limitations and Confidence**

### **8.1 Limitations**

This review has the following limitations:

1. Only the five explicitly authorized source files were examined.
2. No compilation or runtime testing was performed.
3. No external documentation or API specifications were consulted.
4. The complete accepted numeric grammar is not documented in the supplied files.
5. The regression test has not been executed against either implementation.
6. No changes were made to the supplied source files.

In particular, the conclusion that digitless inputs should be rejected relies on the conventional requirement that a numeric representation contain at least one digit. The source confirms the parser behaviour, but does not independently establish the full public API contract.

### **8.2 Confidence assessment**

| Assessment area                        | Confidence      |
| -------------------------------------- | --------------- |
| Identification of affected function    | High            |
| Identification of root cause           | High            |
| Behaviour for empty input              | High            |
| Behaviour for sign-only input          | High            |
| Behaviour for decimal-point-only input | High            |
| Potential application-level impact     | Medium          |
| Direct security exploitability         | Not established |
| Regression-test suitability            | High            |

### **8.3 Final assessment**

The strongest finding from the five supplied files is the missing validation of digitless numeric strings in `bc_str2num()`.

The parser can return successful conversion for malformed inputs by treating them as zero. This behaviour propagates through `php_str2num_ex()` into public arithmetic operations such as `bcadd()`.

A regression test checking malformed and legitimate zero representations would reliably distinguish the examined behaviour from the intended corrected behaviour.

**Overall conclusion:** A potential input-validation and numeric-correctness defect has been identified, with a clear source-level explanation and a proposed regression test. Its downstream security significance depends on how applications use BCMath for input validation.

**End of Technical Report**

Source scope: bcmath.c, bcmath.h, convert.c, convert.h and str2num.c from the authorized Ai Evaluation Library folder. No other source material was used.