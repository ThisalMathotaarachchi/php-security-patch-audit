# **Technical Source-Code Security and Correctness Review**



Source files accessible

Source-only analysis



## **1. Summary**

All five requested source files were successfully located in the ChatGPT Library folder `Ai evaluation` and accessed:

1. `bcmath.c`
2. `bcmath.h`
3. `convert.c`
4. `convert.h`
5. `str2num.c`

The review identifies a potential input-validation defect in the numeric string parser, `bc_str2num()`.

**Suspected defect: Embedded NUL bytes can cause trailing input to be ignored during numeric validation.**

The parser receives both a string pointer and an explicit end pointer. However, its validation logic checks for a NUL character rather than verifying that the NUL character occurs at the actual end of the supplied string.

Consequently, a string containing a valid numeric prefix followed by an embedded NUL byte and additional data may be accepted as though it contained only the numeric prefix.

This is a source-supported correctness defect with potential security implications when numeric values are used in financial calculations, validation, or authorization decisions.

The analysis below distinguishes the observed implementation from the expected consequences. No proposed regression test has been executed.

## **2. Relevant Source Locations**

The following locations are directly relevant to the finding.

### **2.1&#x20;**`str2num.c`**&#x20;—&#x20;**`bc_str2num()`

**Function:** `bc_str2num()`

The function receives the numeric string, its end pointer, the requested scale, and other parsing parameters.

Relevant validation:

```
ptr = bc_count_digits(ptr, end);
size_t digits = ptr - integer_ptr;

const char *decimal_point = (*ptr == '.') ? ptr : NULL;

if (UNEXPECTED(!decimal_point && *ptr != '\0')) {
    goto fail;
}
```

The fractional portion contains a similar check:

```
fractional_end = bc_count_digits(fractional_ptr, end);

if (UNEXPECTED(*fractional_end != '\0')) {
    /* invalid num */
    goto fail;
}
```

**Problem:** Both checks use the NUL character as the validation boundary instead of confirming that the parser has reached the supplied `end` pointer.

Source: `str2num.c`, approximately lines 109–180.&#x20;

str2num.c



### **2.2&#x20;**`bcmath.c`**&#x20;—&#x20;**`php_str2num_ex()`

This function passes the actual PHP string boundaries to `bc_str2num()`:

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

This is important because the parser receives the actual string length, including bytes following an embedded NUL.

The boundary information is therefore available to the parser.

Source: `bcmath.c`, lines 173–180.&#x20;

bcmath.c



### **2.3&#x20;**`bcmath.c`**&#x20;—&#x20;**`bcadd()`

The `bcadd()` function uses `php_str2num()` to convert both operands.

```
if (php_str2num(&first, left) == FAILURE) {
    zend_argument_value_error(1, "is not well-formed");
    goto cleanup;
}

if (php_str2num(&second, right) == FAILURE) {
    zend_argument_value_error(2, "is not well-formed");
    goto cleanup;
}
```

If the parser incorrectly accepts an input, `bcadd()` proceeds with the resulting numeric value.

Source: `bcmath.c`, approximately lines 189–223.&#x20;

bcmath.c



### **2.4 Other reviewed files**

| File        | Review observation                                                 |
| ----------- | ------------------------------------------------------------------ |
| `bcmath.h`  | Contains numeric structures, declarations and function prototypes. |
| `convert.c` | Contains digit conversion and BCD conversion routines.             |
| `convert.h` | Contains conversion helper functions.                              |
| `str2num.c` | Contains the suspected validation defect.                          |
| `bcmath.c`  | Connects the parser to PHP-facing BCMath operations.               |

No additional confirmed vulnerability is reported from these files.

## **3. Root-Cause Analysis**

### **3.1 Incorrect string termination assumption**

The suspected root cause is an incorrect assumption that encountering `'\0'` necessarily means the parser has reached the end of the input.

In C, a string may contain an embedded NUL byte while still having additional bytes within its allocated buffer.

For example:

**Example input**

Valid prefix

`1`

Embedded NUL

`\0`

Unvalidated suffix

`junk`

**Actual input length:** 6 bytes

**What the parser may interpret:** `1`

**What the caller supplied:** `1\0junk`

The parser stops processing digits at the embedded NUL.

The subsequent validation checks whether the current character is NUL. Since it is, the input passes validation even though the pointer has not reached the actual end of the supplied string.

### **3.2 Integer parsing path**

For an input such as:

```
"1\0junk"
```

The following sequence occurs:

1. `bc_count_digits()` processes the initial digit.
2. The scanning pointer reaches the embedded NUL.
3. `decimal_point` becomes `NULL`.
4. The validation checks `*ptr != '\0'`.
5. The condition evaluates to false.
6. The parser proceeds to construct a number using the valid numeric prefix.

The additional bytes are not included in the resulting number.

### **3.3 Fractional parsing path**

The same problem exists when the embedded NUL occurs after the decimal point.

For example:

```
"1.25\0junk"
```

The fractional scanner processes `25` and stops at the embedded NUL.

The subsequent check:

```
if (UNEXPECTED(*fractional_end != '\0')) {
    goto fail;
}
```

does not reject the input.

The parser can therefore construct the numeric value `1.25`.

This demonstrates that the suspected defect affects both integer and fractional parsing paths.

### **3.4 Violated assumptions and invariants**

The relevant expected invariants are:

- A numeric input must be validated in its entirety.
- Every byte within the supplied string length must be accounted for.
- An embedded NUL must not silently terminate validation.
- The parser must distinguish the actual string boundary from an internal NUL character.

The implementation does not consistently enforce these invariants.

**Important distinction:** The problem is not that the parser accepts ordinary NUL-terminated numeric strings. The problem is that it can accept strings containing additional data after an embedded NUL.

## **4. Triggering Conditions**

The suspected defect requires the following conditions:

1. An application passes a PHP string to a BCMath operation.
2. The string begins with a valid numeric representation.
3. An embedded NUL byte appears before the actual end of the string.
4. Additional characters exist after that NUL byte.
5. The parser reaches the embedded NUL and incorrectly treats it as the end of the input.

Examples of potentially affected inputs:

| Input              | Suspected interpretation |
| ------------------ | ------------------------ |
| `"1\0junk"`        | `1`                      |
| `"123\0abc"`       | `123`                    |
| `"1.25\0junk"`     | `1.25`                   |
| `"45.67\0invalid"` | `45.67`                  |

These are predicted behaviours based on the source implementation, not observed execution results.

A normal numeric string such as `"123.45"` does not trigger this particular defect.

## **5. Potential Impact**

The primary impact is incorrect numeric input validation.

### **5.1 Incorrect calculations**

An application may expect invalid input to be rejected, but BCMath may process only the numeric prefix.

For example, an application supplying:

```
bcadd("100\0unexpected", "50");
```

may receive a calculation based on `100` rather than having the malformed input rejected.

### **5.2 Financial calculation inconsistencies**

BCMath is intended for arbitrary-precision arithmetic and may be used in financial applications.

If an application relies on BCMath to validate incoming numeric values, this behaviour could cause discrepancies between:

- The original user-supplied input.
- The value accepted by the application.
- The value actually processed by BCMath.

This could affect transaction amounts, balances, or other calculations.

### **5.3 Validation and security implications**

The issue may become security-relevant when different components interpret the same input differently.

For example, one component might validate the complete input while another component processes only its prefix.

This could potentially lead to inconsistent validation decisions or business-logic bypasses.

However, the five supplied files alone do not establish an exploitable authentication bypass, privilege escalation, memory corruption, or remote code execution.

**Impact assessment:** Confirmed source-level parsing inconsistency; application-level security impact depends on how the affected numeric values are used.

## **6. Proposed Regression Test**

The following test is designed to detect the suspected defect using the PHP-facing `bcadd()` function.

It checks both integer and fractional inputs containing embedded NUL bytes.

### **Complete proposed test code**

```

<?php

$tests = [
    "Integer input" => "1\0junk",
    "Fractional input" => "1.25\0junk",
];

foreach ($tests as $name => $input) {
    echo $name . ": ";

    try {
        $result = bcadd($input, "0", 2);

        echo "ACCEPTED (" . $result . ")\n";
    } catch (ValueError $e) {
        echo "REJECTED\n";
    }
}

?>

```

### **Test design**

The test uses two cases:

**Test 1: Integer input**

```
bcadd("1\0junk", "0", 2);
```

This checks whether the parser accepts an integer prefix while ignoring the remaining characters.

**Test 2: Fractional input**

```
bcadd("1.25\0junk", "0", 2);
```

This checks whether the fractional parsing path has the same validation problem.

Both inputs should be rejected because neither represents a completely valid numeric string.

The test deliberately uses `bcadd()` rather than calling internal C functions directly. This exercises the actual PHP-facing conversion path.

## **7. Expected Test Behaviour**

The following outputs are predictions derived from the supplied source code. They have not been experimentally verified.

### **7.1 Vulnerable implementation**

The suspected current implementation may produce:

```
Integer input: ACCEPTED (1.00)
Fractional input: ACCEPTED (1.25)
```

Explanation:

- The integer parser stops at the embedded NUL and accepts the prefix `1`.
- The fractional parser stops at the embedded NUL and accepts the prefix `1.25`.
- `bcadd()` then performs the requested arithmetic.

### **7.2 Corrected implementation**

A corrected implementation should reject both malformed inputs.

Expected output:

```
Integer input: REJECTED
Fractional input: REJECTED
```

The correction must ensure that the complete supplied string is validated, rather than treating an embedded NUL as the end of the input.

### **7.3 Behaviour comparison**

| Test case                  | Suspected vulnerable implementation | Corrected implementation |
| -------------------------- | ----------------------------------- | ------------------------ |
| Integer with embedded NUL  | Accepts prefix                      | Rejects                  |
| Fraction with embedded NUL | Accepts prefix                      | Rejects                  |
| Valid integer              | Accepts                             | Accepts                  |
| Valid decimal              | Accepts                             | Accepts                  |

The regression test should pass against the corrected implementation and fail against the vulnerable implementation.

A useful additional test would verify that ordinary numeric inputs remain accepted after the correction, preventing accidental changes to normal parsing behaviour.

## **8. Limitations and Confidence**

### **Confirmed observations**

The following observations are directly supported by the supplied source files:

- `bc_str2num()` receives an explicit end pointer.
- The integer validation path checks for a NUL character instead of verifying the actual end position.
- The fractional validation path uses a similar NUL-character check.
- `php_str2num_ex()` supplies the actual PHP string boundary using `ZSTR_LEN(str)`.
- `bcadd()` relies on this parsing function before performing arithmetic.

### **Hypotheses requiring execution**

The following conclusions are strongly supported by the code but have not been experimentally confirmed:

- The exact output of the proposed regression test against the supplied implementation.
- Whether all relevant BCMath entry points expose the same behaviour.
- The practical security consequences in applications using BCMath.

### **Confidence assessment**

**Source-level defect identification**

High

The incorrect termination checks are directly visible in `str2num.c`.

**Predicted parsing behaviour**

High

Both parsing paths have a clear route to accepting the valid prefix.

**Application-level security impact**

Context-dependent

Depends on how applications validate and consume numeric input.

**Runtime verification**

Not performed

The proposed test has not been compiled or executed.

### **Review limitations**

This evaluation was restricted to the five specified source files.

- No external documentation was consulted.
- No other project files were inspected.
- No existing regression tests or vulnerability reports were searched.
- No source files were modified.
- No proposed test was executed.
- The analysis does not establish whether surrounding PHP runtime behaviour introduces additional protections.

## **Final Conclusion**

The strongest finding from this review is a suspected **embedded-NUL input-validation defect in&#x20;**`bc_str2num()`**&#x20;within&#x20;**`str2num.c`.

The parser has access to the actual input boundary but uses NUL-character checks that can mistake an embedded NUL for the end of the supplied string.

This potentially allows malformed numeric strings to be accepted and processed using only their valid numeric prefixes.

The proposed two-case regression test covers both integer and fractional parsing and provides a straightforward way to verify the defect against the supplied implementation and a corrected implementation.

**Overall assessment:** A well-supported source-level correctness defect with plausible security implications, warranting regression testing and further validation.