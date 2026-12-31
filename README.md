# Partial Fraction Decomposition Version 2 for the TI-Nspire CX II NON-CAS and CAS

**Calculus 2 · Non-CAS & CAS · TI-BASIC · V12**

This suite is designed for **Calculus 2 students**. Use `partfrac2` to check the algebra in a rational integral. You can see the required fractions **before** solving for the constants, check your own answer, or ask for a hint about the next integration step.

[Download partfrac2_v12.tns](./partfrac2_v12.tns) · [Install in MyLib](#install-in-mylib) · [Worked example](#worked-example) · [Public tools](#public-tools) · [72 extra examples](#extra-practice) · [Errors and limits](#errors-and-limits) · [Developer reference](#developer-reference)

## Install in MyLib

NOTE: Opening the document on the calculator can take up to 25 seconds! All the MathBox equations must be evaluated before the document is opened.

The main `.tns` file contains the library, Notes examples, and a Calculator page. No separate source files are needed. To try the examples without installing the library, open the document and use its built-in pages.

**For class, you only need [partfrac2_v12.tns](./partfrac2_v12.tns).** The separate [regression document](./testpartfrac2_v12.tns) and [developer test guide](./TESTS_DEV.md) are optional. Keeping the test document separate leaves 87 active MathBoxes in the main document, down from 315.

### On the handheld

1. Download `partfrac2_v12.tns`. Keep that versioned copy on your computer and rename the copy for the calculator to **`partfrac2.tns`**. If your computer hides file extensions, change only the base name.
2. Connect the calculator by USB. Transfer the file using either method below.
   - **[TI-Nspire CX II Connect](https://nspireconnect.ti.com/nsc/)** — Choose **Connect to Calculator**, then **File Transfer → To Calculator → From Computer**. Select the file. On the handheld, choose **Go To** or open **Home → My Documents**. Highlight the transferred file, press **Ctrl+C**, select the **MyLib** folder, and press **Ctrl+V**.
   - **TI-Nspire Student Software** — In the Documents workspace, use **File → Save to Handheld** and select the connected handheld’s **MyLib** folder.
3. Verify that **My Documents → MyLib → partfrac2.tns** is the installed copy. When upgrading, back up any edits first. Check for a numbered duplicate if an older file already existed.
4. On the handheld, open the **doc** menu and select **Refresh Libraries**. Repeat this after installing an update.
5. In a **different document**, add a Calculator page and run this installation check.

```text
partfrac2\pfd_("1/(x^2-1)")

"1/(2(x-1)) - 1/(2(x+1))"
```

If the two fractions appear, the library is available outside the example document. You can also insert the public tools from **Catalog → Libraries → partfrac2**.

### Short and long names

In the problem where the library is defined, use short names such as `pfd_()`. In another document, prefix **each** library call with `partfrac2\`. On the handheld, **Shift+÷** enters the backslash. The forward slash inside a quoted fraction means division.

```text
partfrac2\displist(partfrac2\pfdsteps("1/(x^2-1)"))

1. Denominator (x-1)(x+1)
2. Set up A/(x-1) + B/(x+1)
3. Clear 1=A(x+1)+B(x-1)
4. x=1 gives 1=2A, so A=1/2
5. x=-1 gives 1=-2B, so B=-1/2
6. Answer 1/(2(x-1)) - 1/(2(x+1))
```

To use the library on your computer, put `partfrac2.tns` in the TI-Nspire software’s configured **MyLib** folder and choose **Tools → Refresh Libraries**. The desktop and handheld maintain separate library copies.

If the installation check fails, confirm the exact file name, location, and backslash. A file named `partfrac2_v12.tns` or `partfrac2(1).tns` will not provide the expected `partfrac2\` prefix.

TI documentation — [CX II Connect file transfers](https://education.ti.com/-/media/TI-Nspire_CXII_Connect_Guidebook_EN.pdf#page=9) · [Handheld document management](https://education.ti.com/-/media/TI-Nspire_CXII-HH_Guidebook_EN.pdf#page=53) · [TI-Nspire libraries and naming](https://education.ti.com/-/media/ti/education/files/resources/getting-started-on-ti-technology/ti-nspire-cx-ii/TI-Nspire_CX_Prem_TS_Guidebook_EN.pdf#page=543)

### Optional regression tests

Install the main library first. Transfer `testpartfrac2_v12.tns` as `testpartfrac2.tns` to **My Documents**, outside **MyLib**. Open it only when testing the installed library. It contains 171 public checks and a Calculator example. With many more MathBoxes to evaluate, this document may take longer to open. See [TESTS_DEV.md](./TESTS_DEV.md) for the case numbers, expected results and coverage limits.

## Worked example

Suppose you need to evaluate

$$
\int \frac{3x+5}{(x-1)(x+3)}\,dx.
$$

All examples below use short names. The calculator input comes first, followed by the expected result. Quotation marks around a returned expression indicate a string.

### 1. Check the setup

```text
pfdsetup("(3x+5)/((x-1)(x+3))")

"A/(x-1) + B/(x+3)"
```

The denominator has two distinct linear factors. Assign a constant to each.

$$
\frac{3x+5}{(x-1)(x+3)}=\frac{A}{x-1}+\frac{B}{x+3}
$$

### 2. Solve for the constants

Clear denominators **before** substituting a root. This gives the polynomial identity

$$
3x+5=A(x+3)+B(x-1).
$$

- At $x=1$, the $B$ term vanishes. Then $8=4A$, so $A=2$.
- At $x=-3$, the $A$ term vanishes. Then $-4=-4B$, so $B=1$.

These substitutions work in the cleared identity. The original fraction is undefined at both values.

### 3. Check your work

You can enter the terms in either order.

```text
pfdcheck("(3x+5)/((x-1)(x+3))","1/(x+3)+2/(x-1)")

"Correct"
```

### 4. Integrate by hand

The terms have the form $1/u$ after a linear substitution. On an interval that avoids both poles,

$$
\int \left(\frac{2}{x-1}+\frac{1}{x+3}\right)\,dx
=2\ln|x-1|+\ln|x+3|+C.
$$

This last line is the hand calculation. The suite suggests integration methods and leaves the antiderivative to you.

## Public tools

| What you want to do | Call | Result |
|---|---|---|
| See the answer | `pfd_("fraction")` | Decomposition string, or a result and warning |
| Check the form | `pfdsetup("fraction")` | Template with unknowns, or a quotient with a warning |
| Find a missed algebra step | `pfdsteps("fraction")` | Numbered list of strings |
| Test a proposed sum | `pfdcheck("original","answer")` | `"Correct"` or feedback explaining a mismatch |
| Choose an integration method | `pfdhint("fraction")` | List of hints for the nonzero terms |
| Multiply out a polynomial | `expand_("product")` | Polynomial string |
| Factor a polynomial | `factor_("polynomial")` | Factorization string |
| Recombine a sum | `c_denom("sum")` | Reduced expression string |
| Print results in Calculator | `displist(lst)` | One displayed item per line |
| Read results vertically in Notes | `list2mat(lst)` | One-column matrix for a nonempty list |

### Entering expressions

- Use straight double quotes and the variable `x`. Enter only the fraction, without an integral sign, `dx`, an equals sign, or `+C`.
- Put parentheses around sums and around the **entire** denominator product. Use `(x+1)/((x-1)(x+2))`. Without that grouping, the calculator cannot tell which terms belong in the fraction.
- Write powers as `^2`, `^3`, or `^(3)`. Adjacent factors and explicit multiplication both work. The parser also recognizes `X`, `²`, `³`, `×`, `·`, `÷`, and the calculator minus sign.
- Use rational coefficients. For a fractional coefficient, enter `(1/2)` or a terminating decimal such as `0.5`. Keep each fraction bar at its own grouping level, for example `(1/2)/(x-1)` or `1/(2(x-1))`.
- The trailing underscores in `pfd_`, `expand_`, and `factor_` are part of their names. You can pass a string result to another tool that accepts that type of expression.

### `pfd_()` — Decompose

```text
pfd_("(3x+5)/((x-1)(x+3))")

"2/(x-1) + 1/(x+3)"
```

For an improper fraction, the first item contains the quotient and any remaining fractions. The second item explains why division came first.

```text
pfd_("(x^3+1)/(x-1)")

{"x^2+x+1 + 2/(x-1)","Warning: Improper fraction"}
```

If you use that result in another calculation, take the first item of the list. An exact division still carries the warning.

For a denominator with two irreducible quadratics, try the following example from page 1.1.

```text
pfd_("1/(x^4+5x^2+4)")

"1/(3(x^2+1)) - 1/(3(x^2+4))"
```

The substitution $y=x^2$ gives $y^2+5y+4=(y+1)(y+4)$. In ordinary math notation the result is

$$
\frac{1}{3(x^2+1)}-\frac{1}{3(x^2+4)}.
$$

### `pfdsetup()` — Check the form before solving

```text
pfdsetup("(3x+5)/((x-1)^2*(x^2+4))")

"A/(x-1) + B/(x-1)^2 + (Cx+D)/(x^2+4)"
```

A repeated factor requires every power up to its multiplicity. Each power of an irreducible quadratic needs a fresh linear numerator.

$$
\frac{A}{x-1}+\frac{B}{(x-1)^2}+\frac{Cx+D}{x^2+4}
$$

A coefficient can turn out to be zero. A different letter order in your work is fine. When division leaves no remainder, there are no unknowns to set up.

### `pfdsteps()` — Follow the algebra

```text
pfdsteps("(3x+5)/((x-1)(x+3))")

{"1. Denominator (x-1)(x+3)",
 "2. Set up A/(x-1) + B/(x+3)",
 "3. Clear 3x+5=A(x+3)+B(x-1)",
 "4. x=1 gives 8=4A, so A=2",
 "5. x=-3 gives -4=-4B, so B=1",
 "6. Answer 2/(x-1) + 1/(x+3)"}
```

With a repeated root, substituting the root isolates the coefficient of its **highest** power. The remaining equations match coefficients of like powers of $x$. The labels `E1`, `E2`, and so on identify equations. For example, `E3-4E1` subtracts four times equation 1 from equation 3.

```text
displist(pfdsteps("(5x+1)/(x*(x+1)^2)"))

1. Denominator x(x+1)^2
2. Set up A/x + B/(x+1) + C/(x+1)^2
3. Clear 5x+1=A(x+1)^2+Bx(x+1)+Cx
4. x=0 gives A=1
5. x=-1 gives -4=-C, so C=4
6. E1 (x^2) A+B=0
7. E2 (x) 2A+B+C=5
8. E3 (constant) A=1
9. E1 gives 1+B=0, so B=-1
10. Answer 1/x - 1/(x+1) + 4/(x+1)^2
```

### `pfdcheck()` — Find a mistake

For the worked example, changing one sign gives this feedback.

```text
pfdcheck("(3x+5)/((x-1)(x+3))","2/(x-1)-1/(x+3)")

{"Incorrect",
 "Expected numerator: 3x+5",
 "Your numerator: x+7",
 "Difference: 2x-2"}
```

The difference is **expected minus proposed** after clearing denominators. Here $(3x+5)-(x+7)=2x-2$. When the proposed answer needs an extra denominator factor, the feedback also shows the common denominator.

> **What “Correct” means**  
> The expressions agree wherever both are defined. The checker compares polynomial identities. It does not grade whether a fraction is fully decomposed or whether both expressions have the same excluded points. Even the unchanged original fraction can pass. Use `pfdsetup()` to check the form.

```text
pfdcheck("(x-1)/(x*(x-1))","1/x")

"Correct"
```

The original still excludes $x=1$ as well as $x=0$. Check the original denominator before evaluating a definite integral.

### `pfdhint()` — Choose the next integration step

```text
pfdhint("(x+2)/(x^2+4)")

{"Term (x+2)/(x^2+4)",
 "u=x^2+4, u'=2x",
 "x+2=u'/2+2",
 "Use ln(u) for u'",
 "Remaining numerator 2",
 "Arctan pattern with t=x/2"}
```

For $u=x^2+4$, the numerator is $\frac12 u'+2$. Split the integral into

$$
\frac12\int\frac{2x}{x^2+4}\,dx
+\int\frac{2}{x^2+4}\,dx.
$$

The first term suggests a logarithm. In the second, $t=x/2$ and $dx=2\,dt$ give the arctangent pattern.

| Term after decomposition | Method to try |
|---|---|
| $A/(ax+b)$ | Substitute $u=ax+b$ and use the logarithm rule. Keep the absolute value. |
| $A/(ax+b)^k$, $k>1$ | Substitute $u=ax+b$ and apply the power rule to $u^{-k}$. |
| $Q'(x)/Q(x)^k$ | Use $u=Q(x)$. Choose the logarithm for $k=1$ and the power rule otherwise. |
| Constant over a positive quadratic | Complete the square, then scale to the arctangent pattern. |
| Constant over a repeated positive quadratic | After shifting and scaling, try $t=\tan\theta$. |
| Polynomial quotient | Integrate the quotient term by term and handle the proper fraction separately. |

Each `Term` line starts a new hint. Carry the sign and any outside factor with that term. A factor that cancels completely gets no hint.

### `expand_()`, `factor_()` and `c_denom()` — Check the algebra

Expand the denominator, factor it again, then recombine your proposed fractions.

```text
expand_("(x-1)(x+3)")

"x^2+2x-3"
```

```text
factor_("x^2+2x-3")

"(x+3)*(x-1)"
```

```text
c_denom("2/(x-1)+1/(x+3)")

"(3x+5)/(x^2+2x-3)"
```

`factor_()` groups repeated rational factors. An unsplit polynomial can remain in its output. `c_denom()` can also simplify a numerical expression involving a single square root.

```text
c_denom("√(8)/4")

"√(2)/2"
```

### `displist()` and `list2mat()` — Read long results

Use `displist()` in **Calculator**. It is the suite’s one program. It prints each item with `Disp` and has no return value.

```text
displist(pfdcheck("1/x","2/x"))

Incorrect
Expected numerator: 1
Your numerator: 2
Difference: -1
```

In a **Notes MathBox**, use `list2mat()`. It returns a matrix with one item in each row. An empty list or a single message passes through unchanged.

```text
list2mat({2,4,6})

[[2]
 [4]
 [6]]
```

```text
list2mat(pfdhint("1/x"))

[["Term 1/x"]
 ["Use ln|x|"]]
```

## Inside the document

All pages are in Problem 1. Run a numbered MathBox and compare its output with the expected result underneath. For a quick regression check, try page 1.1 tests **14** and **15** for two distinct quadratics and a repeated quadratic.

| Page | Purpose | MathBoxes |
|---|---|---:|
| 1.1 | Partial Fraction Decomposition | 28 |
| 1.2 | Decomposition Setup | 10 |
| 1.3 | Step-by-Step Decomposition | 10 |
| 1.4 | Check Your Work | 10 |
| 1.5 | Integration Hints | 10 |
| 1.6 | Lists in Notes | 4 |
| 1.7 | Lists in Calculator, with four examples to run on the next page | — |
| 1.8 | Calculator with the first `displist()` call ready to run | — |
| 1.9 | Developer | 15 |
| 1.10–1.19 | Program Editor pages for the ten public tools | — |

On page **1.1**, `pfd_()` returns its result directly. Tests 17 and 18 show the unmodified two-item list for improper fractions. Pages 1.2–1.5 retain every input error from V11. Page 1.4 also includes two worked examples of incorrect answers.

## Extra practice

These **72 examples** were moved out of the main calculator document to reduce startup work. Each heading keeps its V11 page and test number. Any page references in the descriptions use V12 numbering.

On page **1.8** of `partfrac2.tns`, enter just the first line of a block. The remaining lines show the expected return value. In another document, prefix the function with `partfrac2\`. Use `displist()` in Calculator or `list2mat()` in Notes for a vertical display. The examples below show the original list values so you can also check their order.

<details>
<summary><strong>pfd_() · Decompose the fraction · 18 examples</strong></summary>

#### V11 · 1.1 · 4. Explicit multiplication

```text
pfd_("(3x-1)/(x*(x-1))")

"1/x + 2/(x-1)"
```

#### V11 · 1.1 · 5. A negative coefficient

```text
pfd_("(2x+3)/((x-3)(x+1))")

"9/(4(x-3)) - 1/(4(x+1))"
```

#### V11 · 1.1 · 6. A factor of x

```text
pfd_("1/(x^2+2x)")

"1/(2x) - 1/(2(x+2))"
```

#### V11 · 1.1 · 9. A decimal coefficient

```text
pfd_("1/(0.5x^2-0.5)")

"1/(x-1) - 1/(x+1)"
```

#### V11 · 1.1 · 13. A repeated root at zero

Write a term for each power of $x$ up to the repeated factor.

```text
pfd_("(x+2)/(x^2*(x+1))")

"-1/x + 2/x^2 + 1/(x+1)"
```

#### V11 · 1.1 · 15. Expanded form of page 1.1, test 9

Compare the result with the factored denominator on page 1.1, test 9.

```text
pfd_("(5x+7)/(x^3-3x+2)")

"1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))"
```

#### V11 · 1.1 · 16. Proportional factors

```text
pfd_("1/((2x-2)*(x-1))")

"1/(2(x-1)^2)"
```

#### V11 · 1.1 · 17. A scaled double root

```text
pfd_("1/(4x^2-4x+1)")

"1/(2x-1)^2"
```

#### V11 · 1.1 · 18. Negate the square

Compare this case with the next one. The minus sign is outside the square here.

```text
pfd_("1/(-x^2)")

"-1/x^2"
```

#### V11 · 1.1 · 19. Square the negative base

Here the minus sign is part of the squared base.

```text
pfd_("1/(-x)^2")

"1/x^2"
```

#### V11 · 1.1 · 20. Opposite factors

```text
pfd_("1/((x-1)*(1-x))")

"-1/(x-1)^2"
```

#### V11 · 1.1 · 25. A rational root and a quadratic

```text
pfd_("1/(2x^3-x^2+2x-1)")

"4/(5(2x-1)) - (2x+1)/(5(x^2+1))"
```

#### V11 · 1.1 · 27. Proportional quadratics

```text
pfd_("1/((x^2+1)(3x^2+3))")

"1/(3(x^2+1)^2)"
```

#### V11 · 1.1 · 29. A mixed denominator

```text
pfd_("(3x^2+5x+2)/((x-1)(x^2+1)^2)")

"5/(2(x-1)) - (5x+5)/(2(x^2+1)) - (2x-3)/(x^2+1)^2"
```

#### V11 · 1.1 · 30. Simplify the square root

```text
pfd_("1/(x^2-8)")

"√(2)/(8(x-2√(2))) - √(2)/(8(x+2√(2)))"
```

#### V11 · 1.1 · 32. Repeated irrational roots

Each real root occurs twice, so each needs both a first-power and a second-power term.

```text
pfd_("1/(x^2-2)^2")

"-√(2)/(16(x-√(2))) + √(2)/(16(x+√(2))) + 1/(8(x-√(2))^2) + 1/(8(x+√(2))^2)"
```

#### V11 · 1.1 · 33. A constant quotient

```text
pfd_("(2x+3)/(x-1)")

{"2 + 5/(x-1)","Warning: Improper fraction"}
```

#### V11 · 1.1 · 36. A constant denominator

```text
pfd_("(x^2+1)/2")

{"x^2/2+1/2","Warning: Improper fraction"}
```

</details>

<details>
<summary><strong>pfdsetup() · Set up the unknowns · 11 examples</strong></summary>

#### V11 · 1.2 · 2. Factor the denominator first

```text
pfdsetup("1/(x^2-5x+6)")

"A/(x-3) + B/(x-2)"
```

#### V11 · 1.2 · 3. A factor of x

```text
pfdsetup("1/(x(x+2))")

"A/x + B/(x+2)"
```

#### V11 · 1.2 · 4. Leading coefficients above 1

```text
pfdsetup("(x+1)/((2x-1)(3x+1))")

"A/(2x-1) + B/(3x+1)"
```

#### V11 · 1.2 · 6. Proportional factors combine

```text
pfdsetup("1/((2x-2)(x-1))")

"A/(x-1) + B/(x-1)^2"
```

#### V11 · 1.2 · 7. Two irrational roots

```text
pfdsetup("1/(x^2-2)")

"A/(x-√(2)) + B/(x+√(2))"
```

#### V11 · 1.2 · 8. Start with both unknowns

Start with $Ax+B$ even if one coefficient eventually vanishes.

```text
pfdsetup("1/(x^2+4)")

"(Ax+B)/(x^2+4)"
```

#### V11 · 1.2 · 10. Two quadratics from page 1.1, test 14

```text
pfdsetup("1/(x^4+5x^2+4)")

"(Ax+B)/(x^2+1) + (Cx+D)/(x^2+4)"
```

#### V11 · 1.2 · 12. Both factors repeated

```text
pfdsetup("1/(x^2*(x^2+1)^2)")

"A/x + B/x^2 + (Cx+D)/(x^2+1) + (Ex+F)/(x^2+1)^2"
```

#### V11 · 1.2 · 13. A coefficient can be zero

Keep the original domain restriction $x\ne -1$ if you cancel $x+1$.

```text
pfdsetup("(x+1)/((x-1)*(x+1))")

"A/(x-1) + B/(x+1)"
```

#### V11 · 1.2 · 14. Zero numerator

```text
pfdsetup("0/(x-3)")

"0"
```

#### V11 · 1.2 · 16. Division with no remainder

A zero remainder leaves no unknowns to solve for.

```text
pfdsetup("(x^2-1)/(x-1)")

{"x+1","Warning: Improper fraction"}
```

</details>

<details>
<summary><strong>pfdsteps() · Follow the algebra · 10 examples</strong></summary>

#### V11 · 1.3 · 2. Start from an expanded denominator

```text
pfdsteps("1/(x^2-5x+6)")

{"1. Denominator (x-3)(x-2)",
 "2. Set up A/(x-3) + B/(x-2)",
 "3. Clear 1=A(x-2)+B(x-3)",
 "4. x=3 gives A=1",
 "5. x=2 gives 1=-B, so B=-1",
 "6. Answer 1/(x-3) - 1/(x-2)"}
```

#### V11 · 1.3 · 3. A fractional root

```text
pfdsteps("(x+1)/(2x^2-3x+1)")

{"1. Denominator (x-1)(2x-1)",
 "2. Set up A/(x-1) + B/(2x-1)",
 "3. Clear x+1=A(2x-1)+B(x-1)",
 "4. x=1 gives A=2",
 "5. x=1/2 gives 3/2=-B/2, so B=-3",
 "6. Answer 2/(x-1) - 3/(2x-1)"}
```

#### V11 · 1.3 · 4. Remove a common scale

```text
pfdsteps("1/(2x^2-2)")

{"1. Divide top and bottom by 2",
 "2. Denominator (x-1)(x+1)",
 "3. Set up A/(x-1) + B/(x+1)",
 "4. Clear 1/2=A(x+1)+B(x-1)",
 "5. x=1 gives 1/2=2A, so A=1/4",
 "6. x=-1 gives 1/2=-2B, so B=-1/4",
 "7. Answer 1/(4(x-1)) - 1/(4(x+1))"}
```

#### V11 · 1.3 · 6. Repeated factor from page 1.1, test 9

```text
pfdsteps("(5x+7)/((x-1)^2*(x+2))")

{"1. Denominator (x-1)^2(x+2)",
 "2. Set up A/(x-1) + B/(x-1)^2 + C/(x+2)",
 "3. Clear 5x+7=A(x-1)(x+2)+B(x+2)+C(x-1)^2",
 "4. x=1 gives 12=3B, so B=4",
 "5. x=-2 gives -3=9C, so C=-1/3",
 "6. E1 (x^2) A+C=0",
 "7. E2 (x) A+B-2C=5",
 "8. E3 (constant) -2A+2B+C=7",
 "9. E1 gives A-1/3=0, so A=1/3",
 "10. Answer 1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))"}
```

#### V11 · 1.3 · 9. Repeated quadratic from page 1.1, test 15

```text
pfdsteps("(x^3-x+4)/(x^4+2x^2+1)")

{"1. Denominator (x^2+1)^2",
 "2. Set up (Ax+B)/(x^2+1) + (Cx+D)/(x^2+1)^2",
 "3. Clear x^3-x+4=(Ax+B)(x^2+1)+Cx+D",
 "4. E1 (x^3) A=1",
 "5. E2 (x^2) B=0",
 "6. E3 (x) A+C=-1",
 "7. E4 (constant) B+D=4",
 "8. E1 gives A=1",
 "9. E2 gives B=0",
 "10. E3 gives 1+C=-1, so C=-2",
 "11. E4 gives D=4",
 "12. Answer x/(x^2+1) - (2x-4)/(x^2+1)^2"}
```

#### V11 · 1.3 · 11. Division with no remainder

```text
pfdsteps("(x^2-1)/(x-1)")

{"1. Divide Q=x+1, R=0",
 "2. Answer x+1"}
```

#### V11 · 1.3 · 12. A constant denominator

```text
pfdsteps("(x^2+1)/2")

{"1. Divide by 2",
 "2. Answer x^2/2+1/2"}
```

#### V11 · 1.3 · 13. A factor cancels

The result still excludes $x=0$ and $x=1$ on the original domain.

```text
pfdsteps("(x-1)/(x*(x-1))")

{"1. Denominator x(x-1)",
 "2. Set up A/x + B/(x-1)",
 "3. Clear x-1=A(x-1)+Bx",
 "4. x=0 gives -1=-A, so A=1",
 "5. x=1 gives B=0",
 "6. Answer 1/x"}
```

#### V11 · 1.3 · 14. Zero numerator

```text
pfdsteps("0/(x-2)")

{"1. Zero numerator",
 "2. Answer 0"}
```

#### V11 · 1.3 · 15. Two irrational roots

```text
pfdsteps("1/(x^2-2)")

{"1. Denominator (x-√(2))(x+√(2))",
 "2. Set up A/(x-√(2)) + B/(x+√(2))",
 "3. Clear 1=A(x+√(2))+B(x-√(2))",
 "4. x=√(2) gives 1=2√(2)A, so A=√(2)/4",
 "5. x=-√(2) gives 1=-2√(2)B, so B=-√(2)/4",
 "6. Answer √(2)/(4(x-√(2))) - √(2)/(4(x+√(2)))"}
```

</details>

<details>
<summary><strong>pfdcheck() · Check an answer · 13 examples</strong></summary>

#### V11 · 1.4 · 2. Reverse the term order

```text
pfdcheck("(3x+5)/((x-1)(x+3))","1/(x+3)+2/(x-1)")

"Correct"
```

#### V11 · 1.4 · 3. Decimal coefficients

```text
pfdcheck("1/(x^2-1)","0.5/(x-1)-0.5/(x+1)")

"Correct"
```

#### V11 · 1.4 · 4. Move the scale to the denominator

```text
pfdcheck("1/(x^2-1)","1/(2(x-1))-1/(2(x+1))")

"Correct"
```

#### V11 · 1.4 · 6. Include the quotient

```text
pfdcheck("(x^3+1)/(x-1)","x^2+x+1+2/(x-1)")

"Correct"
```

#### V11 · 1.4 · 7. Two quadratics from page 1.1, test 14

```text
pfdcheck("1/(x^4+5x^2+4)","1/(3(x^2+1))-1/(3(x^2+4))")

"Correct"
```

#### V11 · 1.4 · 8. Repeated quadratic from page 1.1, test 15

```text
pfdcheck("(x^3-x+4)/(x^4+2x^2+1)","(-2x+4)/(x^2+1)^2+x/(x^2+1)")

"Correct"
```

#### V11 · 1.4 · 9. Cancellation

Compare algebraic equality and domain restrictions separately.

```text
pfdcheck("(x-1)/(x*(x-1))","1/x")

"Correct"
```

#### V11 · 1.4 · 10. Zero numerator

```text
pfdcheck("0/(x-3)","0")

"Correct"
```

#### V11 · 1.4 · 11. Irrational roots

```text
pfdcheck("1/(x^2-2)","√(2)/(4(x-√(2)))-√(2)/(4(x+√(2)))")

"Correct"
```

#### V11 · 1.4 · 13. Right x term, wrong constant

The difference shows what is missing after you clear the denominators.

```text
pfdcheck("(3x+5)/((x-1)(x+3))","(3/2)/(x-1)+(3/2)/(x+3)")

{"Incorrect",
 "Expected numerator: 3x+5",
 "Your numerator: 3x+3",
 "Difference: 2"}
```

#### V11 · 1.4 · 15. Forgot the quotient

```text
pfdcheck("(x^3+1)/(x-1)","2/(x-1)")

{"Incorrect",
 "Expected numerator: x^3+1",
 "Your numerator: 2",
 "Difference: x^3-1"}
```

#### V11 · 1.4 · 16. A different denominator

```text
pfdcheck("1/(x-1)","1/(x+1)")

{"Incorrect",
 "Common denominator: x^2-1",
 "Expected numerator: x+1",
 "Your numerator: x-1",
 "Difference: 2"}
```

#### V11 · 1.4 · 17. A radical survives

Check the sign between the conjugate fractions.

```text
pfdcheck("1/(x^2-2)","√(2)/(4(x-√(2)))+√(2)/(4(x+√(2)))")

{"Incorrect","A square root did not cancel"}
```

</details>

<details>
<summary><strong>pfdhint() · Choose an integration method · 20 examples</strong></summary>

#### V11 · 1.5 · 1. The reciprocal

```text
pfdhint("1/x")

{"Term 1/x","Use ln|x|"}
```

#### V11 · 1.5 · 3. Two simple factors

```text
pfdhint("(3x+5)/(x^2+2x-3)")

{"Term 2/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|",
 "Term 1/(x+3)",
 "u=x+3, du=dx",
 "Use ln|u|"}
```

#### V11 · 1.5 · 5. A third power with a slope

```text
pfdhint("1/(3x+2)^3")

{"Term 1/(3x+2)^3","u=3x+2, du=3 dx","Power rule on u^(-3)"}
```

#### V11 · 1.5 · 6. Cancellation removes a term

A cancelled factor can still mark an excluded point in a definite integral.

```text
pfdhint("(x-1)/(x*(x-1))")

{"Term 1/x","Use ln|x|"}
```

#### V11 · 1.5 · 7. Exact derivative

```text
pfdhint("(2x+4)/(x^2+4x+8)")

{"Term (2x+4)/(x^2+4x+8)","u=x^2+4x+8, u'=2x+4","Use ln(u)"}
```

#### V11 · 1.5 · 8. Half the derivative

Account for the factor of two in $du=2x\,dx$.

```text
pfdhint("x/(x^2+9)")

{"Term x/(x^2+9)","u=x^2+9, u'=2x","x=u'/2","Use ln(u)"}
```

#### V11 · 1.5 · 10. A derivative over a square

```text
pfdhint("(2x+2)/(x^2+2x+3)^2")

{"Term (2x+2)/(x^2+2x+3)^2","u=x^2+2x+3, u'=2x+2","Power rule on u^(-2)"}
```

#### V11 · 1.5 · 11. Basic arctan

```text
pfdhint("1/(x^2+1)")

{"Term 1/(x^2+1)","Use the arctan pattern"}
```

#### V11 · 1.5 · 12. Scale by 3

```text
pfdhint("5/(x^2+9)")

{"Term 5/(x^2+9)","Arctan pattern with t=x/3"}
```

#### V11 · 1.5 · 14. Leading coefficient of 2

```text
pfdhint("1/(2x^2+2x+1)")

{"Term 1/(2x^2+2x+1)",
 "Complete the square",
 "2x^2+2x+1=2(x+1/2)^2+1/2",
 "Arctan pattern with t=2x+1"}
```

#### V11 · 1.5 · 15. Split, then complete the square

```text
pfdhint("(3x+5)/(x^2+4x+8)")

{"Term (3x+5)/(x^2+4x+8)",
 "u=x^2+4x+8, u'=2x+4",
 "3x+5=3u'/2-1",
 "Use ln(u) for u'",
 "Remaining numerator -1",
 "Complete the square",
 "x^2+4x+8=(x+2)^2+4",
 "Arctan pattern with t=(x+2)/2"}
```

#### V11 · 1.5 · 16. One linear factor and one quadratic

```text
pfdhint("(2x^2-x+4)/((x-1)(x^2+4))")

{"Term 1/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|",
 "Term x/(x^2+4)",
 "u=x^2+4, u'=2x",
 "x=u'/2",
 "Use ln(u)"}
```

#### V11 · 1.5 · 17. Two quadratics from page 1.1, test 14

```text
pfdhint("1/(x^4+5x^2+4)")

{"Term 1/(3(x^2+1))",
 "Use the arctan pattern",
 "Term -1/(3(x^2+4))",
 "Arctan pattern with t=x/2"}
```

#### V11 · 1.5 · 19. Repeated quadratic from page 1.1, test 15

Keep the negative sign when you split the second numerator.

```text
pfdhint("(x^3-x+4)/(x^4+2x^2+1)")

{"Term x/(x^2+1)",
 "u=x^2+1, u'=2x",
 "x=u'/2",
 "Use ln(u)",
 "Term -(2x-4)/(x^2+1)^2",
 "u=x^2+1, u'=2x",
 "2x-4=u'-4",
 "Power rule on u^(-2) for u'",
 "Remaining numerator -4",
 "Set x=tan(theta)",
 "Reduce cos(theta)^2"}
```

#### V11 · 1.5 · 20. Real roots give logarithms

```text
pfdhint("1/(x^2-2)")

{"Term √(2)/(4(x-√(2)))",
 "u=x-√(2), du=dx",
 "Use ln|u|",
 "Term -√(2)/(4(x+√(2)))",
 "u=x+√(2), du=dx",
 "Use ln|u|"}
```

#### V11 · 1.5 · 21. A polynomial and a fraction

Integrate the polynomial quotient first, then use a logarithm for the remaining linear factor.

```text
pfdhint("(x^3+1)/(x-1)")

{"Divide first. Quotient x^2+x+1",
 "Power rule term by term",
 "Term 2/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|"}
```

#### V11 · 1.5 · 22. Constant quotient

```text
pfdhint("(2x+3)/(x-1)")

{"Divide first. Quotient 2",
 "Use the constant rule",
 "Term 5/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|"}
```

#### V11 · 1.5 · 23. No remainder

```text
pfdhint("(x^2-1)/(x-1)")

{"Divide first. Quotient x+1","Power rule term by term"}
```

#### V11 · 1.5 · 24. Constant denominator

```text
pfdhint("(x^2+1)/2")

{"Simplify to x^2/2+1/2","Power rule term by term"}
```

#### V11 · 1.5 · 25. Zero integrand

```text
pfdhint("0/(x-2)")

{"Zero integrand. No terms to split."}
```

</details>

## Errors and limits

The suite returns most errors as strings. `pfdcheck()` uses `Original Error:` or `Proposed Error:` to identify which input needs attention. An incorrect but readable answer produces feedback beginning with `"Incorrect"`.

### Common input mistakes

| Input | Result | Correction |
|---|---|---|
| `pfd_(5)` | `Error: Enter a string` | Put a complete fraction in quotes, such as `"5/x"`. |
| `pfd_("x+1")` | `Error: Missing division operator` | Enter a fraction or use `expand_()` for a polynomial. |
| `pfd_("x+1/(x-2)")` | `Error: Group the numerator` | Use `"(x+1)/(x-2)"`. |
| `pfd_("1/(x-1)(x+2)")` | `Error: Group the denominator` | Use `"1/((x-1)(x+2))"`. |
| `pfd_("1/x/2")` | `Error: Multiple division operators` | Use `"1/(2x)"` for one half of $1/x$. |
| `pfd_("1/(x+1")` | `Error: Check input or parentheses` | Close the group and check the variable and symbols. |
| `pfd_("1/(x-x)")` | `Error: Zero denominator` | The denominator simplifies to the zero polynomial. |
| `pfd_("1/(x-1)^-2")` | `Error: Invalid denominator power` | Move negative powers across the fraction bar first. |
| `pfd_("1/(0^0)")` | `Error: Undefined zero power` | Remove the undefined expression. |
| `pfd_("1/(x^3+x+1)")` | `Error: Unsupported denominator factor` | The cubic has no rational root. The solver cannot split it into supported factors. |
| `pfdcheck("1/x",5)` | `Error: Enter two strings` | Quote both arguments separately. |
| `c_denom("1/2(x-1)")` | `Error: Group the fraction terms` | Enter `"1/(2(x-1))"` if the product is the denominator. |

### Square roots

| Input | Result | Correction |
|---|---|---|
| `pfdcheck("√(2)/x","1/x")` | `Error: Use rational coefficients in the original` | Use a rational original. Put conjugate terms in the proposed answer. |
| `pfdcheck("1/x","√(0)")` | `Proposed Error: Use a positive integer under the root` | Simplify zero separately. Enter positive integers under roots. |
| `pfdcheck("1/x","√(2)*√(3)")` | `Proposed Error: Use one radical per term` | Simplify the product to `√(6)` before checking. |
| `c_denom("√9")` | `Error: Check square root` | Enclose the radicand in parentheses, as in `√(9)`. |
| `c_denom("√(-2)")` | `Error: Use a positive radicand` | Keep the calculation real and use a positive integer. |
| `c_denom("√(2)+√(3)")` | `Error: Use one radicand` | Simplify each radical separately. |
| `c_denom("√(2)/x")` | `Error: Use numeric radical terms` | Use `pfdcheck()` to check an answer with both roots and `x`. |
| `c_denom("√(2)/0")` | `Error: Invalid radical expression` | Check for division by zero or a malformed numerical term. |

A proposed answer can contain square roots even when the original has none. For example,

```text
pfdcheck("1/(x^2-2)","√(2)/(4(x-√(2)))-√(2)/(4(x+√(2)))")

"Correct"
```

If you see `"A square root did not cancel"`, check the signs and coefficients of the conjugate terms.

### Scope and other messages

- **Improper fractions.** `Warning: Improper fraction` means the numerator degree was at least the denominator degree. The decomposition and setup tools perform division first. The steps and hints show the quotient directly.
- **Factorization.** For a nonzero numerator the solver needs linear or quadratic factors over the rationals. It can split a quadratic with irrational real roots into exact conjugate factors. An irreducible quadratic with no real roots stays together. The equivalence checker can compare rational expressions without factoring them.
- **Powers and coefficients.** Use nonnegative integer powers and rational coefficients in $x$. `Invalid polynomial`, `Invalid numerator`, `Invalid denominator`, `Invalid denominator product`, `Invalid fraction`, and `Use rational coefficients` call for checking grouping, multiplication, and powers. `Missing numerator`, `Missing denominator`, `Missing denominator power`, or `Missing term` identifies an incomplete entry.
- **Radicals.** For `pfdcheck()`, use rational coefficients in the original. In the proposed sum use `√(n)` with a positive integer and one distinct square-free radical per term. Different terms may use different roots. `c_denom()` accepts numerical radical sums with one radicand. Use `pfdcheck()` for fractions containing both $x$ and radicals.
- **Long problems.** Large coefficients and high powers can exhaust handheld memory or take a long time. Supplying factored denominators can reduce the search. Above degree six, `pfdsteps()` may summarize elimination. With mixed or repeated irrational roots, it can group conjugates first, so its temporary letters may differ from `pfdsetup()`.
- **Verification failures.** A failed factor, division, common-denominator, or coefficient check means the suite could not verify an intermediate identity. Recheck the input with exact fractions, try factored form, and keep the original call if the failure persists. An inconsistent or nonunique system points to a problem with the coefficient equations.

## Developer reference

The ten tools above are public. The other 69 functions are **`LibPriv`** helpers. They stay out of the library catalog. To reproduce a sample, use the Calculator page **1.8** in the same problem. Each example shows a call and its return value. The D numbers match the original test cases in [TESTS_DEV.md](./TESTS_DEV.md). Page **1.9** retains 15 of those checks.

### Data conventions

- **Polynomials** use descending coefficients, including zeros for missing powers. For example, $x^3-x+4$ is `{1,0,−1,4}`. The zero polynomial is `{0}`. An empty list often signals failure or an absent quotient.
- **Factors** occupy rows of `f`. For mixed degrees, pad a linear factor on the left. For example, `[[0,1,−1][1,0,4]]` with `p={2,1}` means $(x-1)^2(x^2+4)$. When every factor is linear, two columns suffice. Row and list indices start at 1.
- **Systems** use one row per descending power and a final column for the right-hand side. Columns follow factor order, then increasing denominator power. A linear factor contributes one unknown per power. A quadratic contributes the $x$ coefficient first and the constant second. The last column of `res` contains the solved values.
- **Modes** for `pf_input()` are `0` for the answer, `1` for the setup, `2` for steps, `3` to parse the original for comparison, and `4` for hints. Mode 3 returns before the solver.
- **Packed pairs** begin with the length of the first coefficient list, followed by the two lists. In a fraction the lists mean numerator and denominator. In the radical routines they mean $U$ and $V$ in $U+V\sqrt{d}$. The second list may be zero in a radical pair.

For the worked example, `pf_system()` encodes the two equations $A+B=3$ and $3A-B=5$. The augmented matrix and its reduced form are

$$
\begin{bmatrix}1&1&3\\3&-1&5\end{bmatrix}
\quad\longrightarrow\quad
\begin{bmatrix}1&0&2\\0&1&1\end{bmatrix}.
$$

`pf_check()` substitutes the values back into the original equations. `pf_compare()` performs a separate comparison of two rational expressions for `pfdcheck()`.

### Helper examples by task

Expand a group to see the signatures, calls, and expected results.

<details>
<summary><strong>1. Reading expressions</strong> (10)</summary>

#### `pf_scan(raw,allowroot)`

Standardizes symbols and inserts multiplication signs. Set `allowroot=1` when reading a proposed answer that may contain square roots. *[D138](./TESTS_DEV.md#d138).*

```text
pf_scan("2√(2)(x+1)",1)

"2*√(2)*(x+1)"
```

#### `pf_clean(raw)`

Applies the rational-input rules of `pf_scan()`. An empty string indicates an unsupported character or unbalanced grouping. *[D016](./TESTS_DEV.md#d016).*

```text
pf_clean(" 2 X² − (x+1)(x-1) ")

"2*x^2-(x+1)*(x-1)"
```

#### `pf_strip(s)`

Removes matched parentheses only when they enclose the entire expression. Parentheses needed for individual factors stay intact. *[D017](./TESTS_DEV.md#d017).*

```text
pf_strip("(((x+1)*(x-1)))")

"(x+1)*(x-1)"
```

#### `pf_pos(s,ops)`

Finds the first top-level operator in `ops`, ignoring unary signs. Returns its one-based position or zero if none is present. *[D018](./TESTS_DEV.md#d018).*

```text
pf_pos("(x+1)/(x-1)","/")

6
```

#### `pf_uint(s)`

Reads a nonnegative integer, optionally enclosed in parentheses. Returns `−1` for an invalid exponent. *[D019](./TESTS_DEV.md#d019).*

```text
pf_uint("(12)")

12
```

#### `pf_poly(s)`

Parses a normalized polynomial with explicit products and returns its coefficients. Returns `{}` on failure. *[D022](./TESTS_DEV.md#d022).*

```text
pf_poly("(x-1)*(x+2)")

{1,1,−2}
```

#### `exprto_coefflst(expr_str)`

Converts a user-entered polynomial to coefficients, including implicit multiplication and collection of like terms. *[D020](./TESTS_DEV.md#d020) · Page 1.9, test 4.*

```text
exprto_coefflst("x^3+2x-3x+4")

{1,0,−1,4}
```

#### `coeffs_toexpr(coef_lst)`

Formats coefficients as a compact polynomial string, omitting zero terms and unnecessary unit coefficients. *[D021](./TESTS_DEV.md#d021).*

```text
coeffs_toexpr({1,0,−1,4})

"x^3-x+4"
```

#### `pf_pair(u,v)`

Validates numerator and denominator lists and packs them together. A zero denominator returns an error. *[D131](./TESTS_DEV.md#d131).*

```text
pf_pair({3,5},{1,2,−3})

{2,3,5,1,2,−3}
```

#### `pf_input(expr_str,formflag)`

Separates a single fraction at its outer division sign and checks grouping. The example uses mode 3 to return the parsed pair without solving. *[D135](./TESTS_DEV.md#d135).*

```text
pf_input("(3x+5)/(x^2+2x-3)",3)

{2,3,5,1,2,−3}
```

</details>

<details>
<summary><strong>2. Polynomial arithmetic and division</strong> (11)</summary>

#### `pf_trim(v)`

Removes leading zeros while preserving a single zero for the zero polynomial. *[D023](./TESTS_DEV.md#d023).*

```text
pf_trim({0,0,0})

{0}
```

#### `pf_sum(u,v)`

Aligns coefficients by power before adding polynomials of different lengths. *[D026](./TESTS_DEV.md#d026).*

```text
pf_sum({1,−2,1},{2,−1})

{1,0,0}
```

#### `polymult(p1,p2)`

Multiplies two polynomials by convolving their coefficient lists. *[D027](./TESTS_DEV.md#d027).*

```text
polymult({1,−1},{1,1})

{1,0,−1}
```

#### `polypow(p1,pw)`

Uses repeated squaring for nonnegative integer powers. Exponent zero returns `{1}` for a nonzero base. *[D028](./TESTS_DEV.md#d028).*

```text
polypow({1,−1},3)

{1,−3,3,−1}
```

#### `get_poly(m,r)`

Extracts row `r` of a factor matrix and removes padding on the left. *[D031](./TESTS_DEV.md#d031).*

```text
get_poly([[0,1,−1][1,0,4]],1)

{1,−1}
```

#### `expand_m(in_mat)`

Multiplies the factors in the input matrix. Unlike `pf_system()`, this helper reads the exponent from the last column of each row. *[D030](./TESTS_DEV.md#d030) · Page 1.9, test 5.*

```text
expand_m([[1,−1,1][1,2,1]])

{1,1,−2}
```

#### `pf_divide(u,v)`

Divides $u$ by $v$ and returns quotient coefficients followed by exactly $\deg(v)$ remainder slots. In this sample the final `2` is the remainder. *[D042](./TESTS_DEV.md#d042).*

```text
pf_divide({1,0,0,1},{1,−1})

{1,1,1,2}
```

#### `pf_rebuild(src,q,r,denv)`

Checks $Q(x)D(x)+R(x)=P(x)$ coefficient by coefficient. Returns `1` for equality and `0` for a mismatch. *[D043](./TESTS_DEV.md#d043).*

```text
pf_rebuild({1,0,0,1},{1,1,1},{2},{1,−1})

1
```

#### `pf_take(u,v)`

Returns the quotient only when the division is exact. An empty list rejects a trial factor. *[D034](./TESTS_DEV.md#d034).*

```text
pf_take({1,0,−1},{1,−1})

{1,1}
```

#### `pf_gcd(u,v)`

Uses polynomial remainders to find a greatest common divisor up to a nonzero scalar. Coprime inputs return `{1}`. *[D133](./TESTS_DEV.md#d133).*

```text
pf_gcd({1,0,−1},{1,1})

{1,1}
```

#### `pf_reduce(num,den)`

Cancels common polynomial factors and clears fractional coefficients before formatting a rational expression. Keep any original domain restrictions separately. *[D039](./TESTS_DEV.md#d039).*

```text
pf_reduce({1,0,−1},{1,−1})

"x+1"
```

</details>

<details>
<summary><strong>3. Factoring and normalization</strong> (7)</summary>

#### `pf_denom(v)`

Finds a denominator for a rational coefficient. An integer returns `1`.

```text
pf_denom(7/12)

12
```

#### `pf_prim(v)`

Converts rational coefficients to primitive integer coefficients with positive leading term. The final entry is the signed multiplier that restores the input. *[D032](./TESTS_DEV.md#d032).*

```text
pf_prim({−6,0,12})

{1,0,−2,−6}
```

#### `pf_divs(val)`

Returns the positive divisors of an integer in ascending order for factor searches. *[D033](./TESTS_DEV.md#d033).*

```text
pf_divs(16)

{1,2,4,8,16}
```

#### `pf_seek(v)`

Finds one supported factor. It tries $y=x^2$ for suitable even quartics, then uses rational-root and quadratic-factor searches as needed. *[D035](./TESTS_DEV.md#d035).*

```text
pf_seek({2,−1,2,−1})

{2,−1}
```

#### `pf_chunks(v)`

Splits off the signed content and supported factors. Read the first two entries as content and factor count, then read that many coefficient triples. Any remaining entries form an unsplit polynomial. *[D036](./TESTS_DEV.md#d036).*

```text
pf_chunks({1,0,−1})

{1,2,0,1,1,0,1,−1}
```

#### `factor_terms(coeff_lst)`

Turns a coefficient list into a factored string, combining duplicate factors into powers. *[D037](./TESTS_DEV.md#d037).*

```text
factor_terms({1,0,−1})

"(x+1)*(x-1)"
```

#### `pf_normal(f,p)`

Splits rationally reducible quadratics and merges equivalent factors. Each output row holds three coefficients, the power, and a scale slot. Only the first row carries the overall scale. *[D041](./TESTS_DEV.md#d041).*

```text
pf_normal([[2,−2][1,−1]],{1,1})

[[0,1,−1,2,2]]
```

</details>

<details>
<summary><strong>4. Decomposition and verification</strong> (10)</summary>

#### `pf_route(num,s)`

Solves a fraction given its numerator coefficients and a normalized denominator string. *[D040](./TESTS_DEV.md#d040) · Page 1.9, test 6.*

```text
pf_route({1},"x^2-1")

"1/(2(x-1)) - 1/(2(x+1))"
```

#### `pf_dispatch(num,s,formflag)`

Reads denominator products, extracts their powers and scalar factors, and routes the result to the requested mode. It checks the whole denominator even for a zero numerator. *[D107](./TESTS_DEV.md#d107).*

```text
pf_dispatch({1},"x^2+1",1)

"(Ax+B)/(x^2+1)"
```

#### `pfd_quad(num,den)`

Accepts a numerator and exactly three denominator coefficients with nonzero leading coefficient. Repeated roots use the same solver as other factors. *[D048](./TESTS_DEV.md#d048) · Page 1.9, test 7.*

```text
pfd_quad({1},{4,−4,1})

"1/(2x-1)^2"
```

#### `pfd_engine(num_coeffs,f,p)`

Solves from numerator coefficients, a factor matrix, and a parallel list of positive integer powers. Repeated rows are allowed. *[D046](./TESTS_DEV.md#d046).*

```text
pfd_engine({1,1},[[1,−1][1,−1]],{1,1})

"1/(x-1) + 2/(x-1)^2"
```

#### `pf_compute(num_coeffs,f,p,formflag)`

Calls the shared solver with external scale `1`. The example requests a setup without solving the constants. *[D108](./TESTS_DEV.md#d108).*

```text
pf_compute({1},[[1,−1][1,2]],{2,1},1)

"A/(x-1) + B/(x-1)^2 + C/(x+2)"
```

#### `pf_core(num_coeffs,f,p,formflag,dscale)`

Validates the factors, checks their product, divides if necessary, and solves for the proper remainder. The external scale `dscale` preserves the original denominator scale for the step display.

```text
pf_core({1},[[1,−1]],{1},0,1)

"1/(x-1)"
```

#### `pf_system(num_coeffs,f,p,d_deg)`

Builds the augmented coefficient matrix from the proper numerator, factors, powers, and total denominator degree `d_deg`. *[D044](./TESTS_DEV.md#d044).*

```text
pf_system({1},[[1,−1][1,1]],{1,1},2)

[[1,1,0]
 [1,−1,1]]
```

#### `pf_matrix(num_coeffs,f,p,d_deg,full)`

Builds the same matrix using the verified denominator `full`. With four or more factor rows it tries exact division to obtain complementary products. If division fails, it multiplies the other factors. *[D156](./TESTS_DEV.md#d156).*

```text
pf_matrix({1},[[1,0][1,1][1,−1][1,2]],{1,1,1,1},4,{1,2,−1,−2,0})

[[1,1,1,1,0]
 [2,1,3,0,0]
 [−1,−2,2,−1,0]
 [−2,0,0,0,1]]
```

#### `pf_check(sysm,sol)`

Tests the last column of the solution matrix against every original equation. Returns `1` only if all equations hold. *[D045](./TESTS_DEV.md#d045).*

```text
pf_check([[1,1,3][1,−1,1]],[[1,0,2][0,1,1]])

1
```

#### `pf_compare(u,v,a,b)`

Compares $u/v$ and $a/b$ over a common denominator. A mismatch reports the two numerators and their difference. *[D136](./TESTS_DEV.md#d136).*

```text
pf_compare({1,−1},{1,−1,0},{1},{1,0})

"Correct"
```

</details>

<details>
<summary><strong>5. Setup and step-by-step explanations</strong> (13)</summary>

#### `pf_label(idx)`

Assigns a letter to each unknown, skipping X to avoid confusion with the variable. After Z, numbering begins with A1. *[D110](./TESTS_DEV.md#d110).*

```text
pf_label(24)

"Y"
```

#### `pf_template(f,p)`

Creates the public setup, with a separate numerator for every power and separate linear terms for distinct real roots. *[D109](./TESTS_DEV.md#d109).*

```text
pf_template([[0,1,−1][1,0,4]],{2,1})

"A/(x-1) + B/(x-1)^2 + (Cx+D)/(x^2+4)"
```

#### `pf_forms(f,p,splitflag)`

Builds a template with control over conjugate roots. Use `splitflag=0` to keep the quadratic together or `1` to show its real linear factors when possible. *[D120](./TESTS_DEV.md#d120).*

```text
pf_forms([[1,0,−2]],{1},0)

"(Ax+B)/(x^2-2)"
```

#### `pf_product(f,p,skipidx,skipn)`

Formats the denominator product after removing `skipn` powers of the factor in row `skipidx`. *[D121](./TESTS_DEV.md#d121).*

```text
pf_product([[1,−1][1,2]],{2,1},1,1)

"(x-1)(x+2)"
```

#### `pf_clear(f,p)`

Writes the right-hand side after clearing denominators. Each unknown multiplies the factors left after cancellation. *[D114](./TESTS_DEV.md#d114).*

```text
pf_clear([[1,−1][1,2]],{2,1})

"A(x-1)(x+2)+B(x+2)+C(x-1)^2"
```

#### `pf_coeff(c,tag)`

Joins a signed rational multiplier to an unknown or equation label, omitting a unit magnitude. *[D115](./TESTS_DEV.md#d115).*

```text
pf_coeff(−1,"B")

"-B"
```

#### `pf_eq(sysm,rowno)`

Converts one row of the augmented matrix to an equation and omits terms with zero coefficients. *[D116](./TESTS_DEV.md#d116).*

```text
pf_eq([[1,0,−2,5]],1)

"A-2C=5"
```

#### `pf_match(sysm)`

Labels all coefficient equations, starting with the highest power and ending with the constant term. *[D123](./TESTS_DEV.md#d123).*

```text
pf_match([[1,1,3][3,−1,5]])

{"E1 (x) A+B=3","E2 (constant) 3A-B=5"}
```

#### `pf_substep(sysm,res,idx,root_)`

Evaluates the cleared identity at `root_` and shows how it isolates the unknown in column `idx`. *[D125](./TESTS_DEV.md#d125).*

```text
pf_substep([[1,1,3][3,−1,5]],[[1,0,2][0,1,1]],2,−3)

"x=-3 gives -4=-4B, so B=1"
```

#### `pf_plug(sysm,i,idx,res)`

Substitutes solved values into row `i`, leaving the selected unknown `idx` visible. *[D124](./TESTS_DEV.md#d124).*

```text
pf_plug([[1,1,3][3,−1,5]],2,2,[[1,0,2][0,1,1]])

"6-B=5"
```

#### `pf_solve(sysm,res,known)`

Explains elimination and back-substitution using the verified solution. Start `known` with `1` for each value already found by substitution and `0` for each remaining unknown. *[D126](./TESTS_DEV.md#d126).*

```text
pf_solve([[1,1,3][3,−1,5]],[[1,0,2][0,1,1]],{0,0})

{"E3 (E2-3E1) -4B=-4","E3 gives -4B=-4, so B=1","E1 gives A+1=3, so A=2"}
```

#### `pf_conjugate(co,r)`

Shows how to use both exact real roots of a single quadratic to isolate the two constants. The second argument is the remainder. *[D128](./TESTS_DEV.md#d128).*

```text
pf_conjugate({1,0,−2},{1})

{"Denominator (x-√(2))(x+√(2))",
 "Set up A/(x-√(2)) + B/(x+√(2))",
 "Clear 1=A(x+√(2))+B(x-√(2))",
 "x=√(2) gives 1=2√(2)A, so A=√(2)/4",
 "x=-√(2) gives 1=-2√(2)B, so B=-√(2)/4"}
```

#### `pf_steps(q,r,f,p,sysm,res,sc)`

Assembles the numbered explanation from quotient, remainder, normalized factors, system, solution, and scale. The last line is the solved expression. *[D129](./TESTS_DEV.md#d129).*

```text
pf_steps({2},{5},[[1,−1]],{1},[[1,5]],[[1,5]],1)

{"1. Divide Q=2, R=5",
 "2. Denominator (x-1)",
 "3. Set up A/(x-1)",
 "4. Clear 5=A",
 "5. x=1 gives A=5",
 "6. Answer 2 + 5/(x-1)"}
```

</details>

<details>
<summary><strong>6. Exact roots and radical comparisons</strong> (11)</summary>

#### `pf_square(v)`

Returns `{m,d}` with $n=m^2d$ and square-free $d$. For example, $\sqrt{72}=6\sqrt{2}$. *[D050](./TESTS_DEV.md#d050).*

```text
pf_square(72)

{6,2}
```

#### `pf_surd(u,v,radic)`

Writes $u+v\sqrt{d}$ for integer coefficients, preserving signs and grouping a two-term sum. *[D051](./TESTS_DEV.md#d051).*

```text
pf_surd(3,−2,5)

"(3-2√(5))"
```

#### `pf_exact(u,v,radic)`

Combines rational coefficients of $u+v\sqrt{d}$ over a common denominator before formatting the expression. *[D118](./TESTS_DEV.md#d118).*

```text
pf_exact(1,−2,3)

"(1-2√(3))"
```

#### `pf_rlinear(a,b,m,radic)`

Forms a linear factor proportional to $2ax+b+m\sqrt{d}$ and removes any common integer multiplier. *[D052](./TESTS_DEV.md#d052).*

```text
pf_rlinear(1,−1,−1,21)

"(2x-1-√(21))"
```

#### `pf_radpart(txt,co,pw,res,idx)`

Appends the nonzero conjugate fractions for one quadratic to the existing answer string. The index points to the first of its solved coefficients. *[D053](./TESTS_DEV.md#d053).*

```text
pf_radpart("",{1,0,−2},1,[[1,0,0][0,1,1]],1)

"√(2)/(4(x-√(2))) - √(2)/(4(x+√(2)))"
```

#### `pf_radshow(txt,co,pw,res,idx,hintflag)`

Handles every power of a pair of real conjugate factors. Use `hintflag=1` for separate hints and `0` for the combined expression. *[D153](./TESTS_DEV.md#d153).*

```text
pf_radshow("",{1,0,−2},1,[[1,0,0][0,1,1]],1,1)

{"Term √(2)/(4(x-√(2)))",
 "u=x-√(2), du=dx",
 "Use ln|u|",
 "Term -√(2)/(4(x+√(2)))",
 "u=x+√(2), du=dx",
 "Use ln|u|"}
```

#### `pf_croot(raw)`

Simplifies a numerical sum with one radical by collecting the rational and square-root parts separately. *[D024](./TESTS_DEV.md#d024).*

```text
pf_croot("√(8)/4")

"√(2)/2"
```

#### `pf_qpoly(s,rd)`

Parses a polynomial with `z` standing for $\sqrt{d}$ and returns its packed rational and radical components. Here $(x-\sqrt{2})^2=x^2+2-2x\sqrt{2}$. *[D141](./TESTS_DEV.md#d141).*

```text
pf_qpoly("(x-z)^2",2)

{3,1,0,2,−2,0}
```

#### `pf_qop(p1,p2,rd,act)`

Adds two packed radical pairs for `act=1` or multiplies them for `act=2`, replacing the square of the root with `rd`. The example multiplies $\sqrt{2}$ by itself. *[D140](./TESTS_DEV.md#d140).*

```text
pf_qop({1,0,1},{1,0,1},2,2)

{1,2,0}
```

#### `pf_radterm(s)`

Rationalizes one term. Its three strings give the radicand, rational part, and multiplier of the square root, respectively. *[D142](./TESTS_DEV.md#d142).*

```text
pf_radterm("1/(x-√(2))")

{"2","x/(x^2-2)","1/(x^2-2)"}
```

#### `pf_surdcheck(raw)`

Groups terms by square-free radicand and tests cancellation separately for each group. A surviving root returns `"Uncancelled radical"`. *[D143](./TESTS_DEV.md#d143).*

```text
pf_surdcheck("1/(x-√(2))+1/(x+√(2))")

"2x/(x^2-2)"
```

</details>

<details>
<summary><strong>7. Answer strings and integration hints</strong> (7)</summary>

#### `pf_result(q,tailstr)`

Joins the polynomial quotient and proper fraction with the correct sign. A nonempty quotient produces a two-item result with the improper-fraction warning. *[D055](./TESTS_DEV.md#d055).*

```text
pf_result({1,0},"-1/(x+1)")

{"x - 1/(x+1)","Warning: Improper fraction"}
```

#### `pf_render(fq,f,p,res)`

Converts verified coefficients and an optional quotient into the final answer using the standard display rules. *[D054](./TESTS_DEV.md#d054).*

```text
pf_render({2},[[1,−1]],{1},[[1,3]])

{"2 + 3/(x-1)","Warning: Improper fraction"}
```

#### `pf_show(fq,f,p,res,hintflag)`

Walks the solved terms, omitting zeros. Mode `hintflag=0` returns the answer and `1` gives hints in the same order. *[D154](./TESTS_DEV.md#d154).*

```text
pf_show({2},[[1,−1]],{1},[[1,5]],1)

{"Divide first. Quotient 2",
 "Use the constant rule",
 "Term 5/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|"}
```

#### `pf_hintpoly(q,divflag)`

Suggests the constant rule or term-by-term integration for a polynomial. Set `divflag=1` to describe the polynomial as the quotient. *[D148](./TESTS_DEV.md#d148).*

```text
pf_hintpoly({5},0)

{"Simplify to 5","Use the constant rule"}
```

#### `pf_hintline(item,pole,slope,k)`

Identifies the linear substitution, includes its slope in the differential, and selects a logarithm or power rule according to `k`. *[D147](./TESTS_DEV.md#d147).*

```text
pf_hintline("3/(2x-1)^2","2x-1",2,2)

{"Term 3/(2x-1)^2","u=2x-1, du=2 dx","Power rule on u^(-2)"}
```

#### `pf_hintquad(item,co,k,a,b)`

Splits $ax+b$ into a multiple of the quadratic’s derivative and a constant. It gives a substitution for the derivative part and handles any remaining constant separately. *[D149](./TESTS_DEV.md#d149).*

```text
pf_hintquad("(x+2)/(x^2+4)",{1,0,4},1,1,2)

{"Term (x+2)/(x^2+4)",
 "u=x^2+4, u'=2x",
 "x+2=u'/2+2",
 "Use ln(u) for u'",
 "Remaining numerator 2",
 "Arctan pattern with t=x/2"}
```

#### `pf_hintatan(co,k)`

Completes the square when needed and rescales a positive quadratic. For `k=1` it gives the arctangent pattern. Higher powers use a tangent substitution. *[D150](./TESTS_DEV.md#d150).*

```text
pf_hintatan({1,0,8},1)

{"Arctan pattern with t=x/(2√(2))"}
```

</details>

### Developer diagnostics

Private helpers assume valid data shapes unless they explicitly check them. For raw coefficient lists and matrices, use the conventions above. The following checks help isolate failures before testing a complete expression.

| Message after `Error:` | What to check |
|---|---|
| `Missing coefficients` or `Invalid row` | Supply a nonempty coefficient list and choose an existing matrix row. |
| `Invalid polynomial power` | Use a nonnegative integer exponent in the polynomial routine. |
| `Denominator must be a quadratic` | Give `pfd_quad()` three coefficients with a nonzero leading coefficient. |
| `Factor and power counts differ` | Match each row of `f` with exactly one entry in `p`. |
| `Factor check failed` or `Division check failed` | Rebuild the original denominator with its scale or verify $P=QD+R$. |
| `Inconsistent algebraic system` or `Nonunique decomposition` | Inspect the augmented rows and remove any duplicated unknowns. Check factor normalization and column order. |
| `Coefficient check failed` | Test the solution against the original system with `pf_check()`. |
| `Common denominator check failed` | Check that each denominator divides the proposed common denominator exactly. |

## V12 changes

- The library keeps all ten public tools and 69 private helpers unchanged.
- The main document has **228 fewer MathBoxes**. All 72 displaced student examples are in [Extra practice](#extra-practice).
- [TESTS_DEV.md](./TESTS_DEV.md) preserves the 156 developer cases moved off page 1.9 and identifies the 15 retained cases.
- [testpartfrac2_v12.tns](./testpartfrac2_v12.tns) exercises the installed library through its public names.

### V11 changes

- A zero numerator returns zero even over an unsplit cubic. The denominator still gets checked for invalid powers, missing factors, and division by zero.
- The expression tools report missing quotation marks with `Error: Enter a string`. The two-input checker has its own message.
- The solver reuses a verified denominator for larger systems and skips row reduction when the coefficient matrix is already the identity. It still verifies the solved coefficients.
- V11 retained all 299 V10 MathBoxes and added 16 regression cases, bringing the V11 total to **315**.

[Back to installation](#install-in-mylib) · [Public tools](#public-tools) · [Developer reference](#developer-reference)
