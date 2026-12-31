# Developer tests for partfrac2 · V12

[Main library](./partfrac2_v12.tns) · [Test document](./testpartfrac2_v12.tns) · [Installation](./README.md#install-in-mylib) · [Data conventions](./README.md#data-conventions) · [Case index](#case-index)

The original V11 Developer page had **171 tests**. V12 keeps **15** on page 1.9 and moves **156** here. The identifiers D001–D171 preserve the old numbering. The public test document has one MathBox for each identifier, including the cases that can only be approximated through the public interface.

## Run the checks

1. Install `partfrac2_v12.tns` as `MyLib/partfrac2.tns` and refresh libraries.
2. Put `testpartfrac2_v12.tns` in **My Documents** as `testpartfrac2.tns`, outside MyLib. The test document has no copy of the library. Run it separately when testing a release.
3. Open the test document and compare each MathBox with the expected result below it. Each D number leads to the corresponding case in this guide. Start with [D001](#d001) to check installation and [D040](#d040) to check a nested library call. A missing library name or an undefined function suggests a setup problem.
4. To run an **original local call**, open page **1.8 in the main document**, within the problem where the helpers are defined. Enter the first line of its block. The remaining lines are the expected raw return value. When a test returns a list, the Notes page may display it in a single column instead.
5. To repeat an **external call**, enter the first line of its block in a different document. Each library call, including `list2mat()`, needs its own `partfrac2\` prefix.

Errors, empty strings, empty lists, zeros and `"Incorrect"` responses are intentional when shown as the expected result. Record the D number, actual output and calculator OS version when reporting a discrepancy.

## Coverage

The public examples cover all **63** helpers reachable through public calls in the V12 simulation. Six private entry points have no public caller. The checks on page 1.9 of the main document reach `exprto_coefflst()`, `expand_m()` and `pf_route()` directly. D048 calls `pfd_quad()`, which in turn calls `pfd_engine()` and `pf_compute()`.

| Route | Cases | What the simulation verified |
|---|---:|---|
| Direct | 42 | Same public function, arguments and result as the original case. |
| Exact | 82 | A public call invokes the original private helper with the same arguments and obtains the original value. |
| Padded | 11 | The helper receives the same factors with a leading zero in each linear row. Its result agrees with the original. |
| Variant | 12 | The same helper runs on different data. The note explains the difference. |
| Related | 24 | The public call tests a related outcome through a different route. Use the original local call for the precise assertion. |

The MathBoxes show the final public output. Intermediate helper calls were traced in simulation. The handheld displays results for visual comparison. It does not compute a pass count.

## Case index

| Test document | Case range | Focus |
|---|---|---|
| 1.1 | [D001](#d001)–[D015](#d015) | Algebra tools |
| 1.2 | [D016](#d016)–[D030](#d030) | Input and polynomial arithmetic |
| 1.3 | [D031](#d031)–[D045](#d045) | Factoring and division |
| 1.4 | [D046](#d046)–[D055](#d055) | Repeated and exact roots |
| 1.5 | [D056](#d056)–[D068](#d068) | Input checks |
| 1.6 | [D069](#d069)–[D077](#d077) | Products and powers |
| 1.7 | [D078](#d078)–[D089](#d089) | Fractions and exponents |
| 1.8 | [D090](#d090)–[D103](#d103) | Quartics and higher powers |
| 1.9 | [D104](#d104)–[D113](#d113) | Systems and setup |
| 1.10 | [D114](#d114)–[D122](#d122) | Clearing denominators |
| 1.11 | [D123](#d123)–[D130](#d130) | Solving for coefficients |
| 1.12 | [D131](#d131)–[D137](#d137) | Checking equivalence |
| 1.13 | [D138](#d138)–[D146](#d146) | Checking radicals |
| 1.14 | [D147](#d147)–[D155](#d155) | Integration hints |
| 1.15 | [D156](#d156)–[D163](#d163) | Division and zero numerators |
| 1.16 | [D164](#d164)–[D171](#d171) | Error handling |
| 1.17 | [Calculator](#calculator-display) | Display four lines with `displist()` |

### Checks retained on page 1.9 of the main document

| Test | Original | Function | Purpose |
|---:|---|---|---|
| 1 | [D001](#d001) | `expand_()` | Expand a product |
| 2 | [D005](#d005) | `factor_()` | Difference of squares |
| 3 | [D012](#d012) | `c_denom()` | A shared denominator |
| 4 | [D020](#d020) | `exprto_coefflst()` | Combine like terms |
| 5 | [D030](#d030) | `expand_m()` | Last column gives the power |
| 6 | [D040](#d040) | `pf_route()` | Parse an expanded denominator |
| 7 | [D048](#d048) | `pfd_quad()` | Double rational root |
| 8 | [D056](#d056) | `pf_rebuild()` | Reject a wrong remainder |
| 9 | [D057](#d057) | `pf_check()` | Reject a wrong coefficient |
| 10 | [D070](#d070) | `get_poly()` | Missing matrix row |
| 11 | [D073](#d073) | `pfd_engine()` | Mismatched powers |
| 12 | [D076](#d076) | `pfd_quad()` | Leading zero |
| 13 | [D112](#d112) | `pf_label()` | Invalid label index |
| 14 | [D117](#d117) | `pf_eq()` | All terms vanish |
| 15 | [D171](#d171) | `pf_take()` | Invalid leading coefficient |

## Test cases

### Page 1.1 · Algebra tools

#### D001

**Expand a product** · Main page 1.9, test 1 · Direct

Original local call

```text
expand_("(x-1)(x+2)")

"x^2+x-2"
```

External call

```text
partfrac2\expand_("(x-1)(x+2)")

"x^2+x-2"
```

#### D002

**A fractional polynomial** · Archived · Direct

Original local call

```text
expand_("(x-1)(x+1)/2")

"x^2/2-1/2"
```

External call

```text
partfrac2\expand_("(x-1)(x+1)/2")

"x^2/2-1/2"
```

#### D003

**A zero polynomial** · Archived · Direct

Original local call

```text
expand_("(x-2)^2-x^2+4x-4")

"0"
```

External call

```text
partfrac2\expand_("(x-2)^2-x^2+4x-4")

"0"
```

#### D004

**A cube with a unary sign** · Archived · Direct

Original local call

```text
expand_("-(x-1)³")

"-x^3+3x^2-3x+1"
```

External call

```text
partfrac2\expand_("-(x-1)³")

"-x^3+3x^2-3x+1"
```

#### D005

**Difference of squares** · Main page 1.9, test 2 · Direct

Original local call

```text
factor_("x^2-1")

"(x+1)*(x-1)"
```

External call

```text
partfrac2\factor_("x^2-1")

"(x+1)*(x-1)"
```

#### D006

**Rational root of 1/2** · Archived · Direct

Original local call

```text
factor_("2x^3-x^2+2x-1")

"(2x-1)*(x^2+1)"
```

External call

```text
partfrac2\factor_("2x^3-x^2+2x-1")

"(2x-1)*(x^2+1)"
```

#### D007

**Large middle coefficient** · Archived · Direct

Original local call

```text
factor_("x^4+8x^3+19x^2+8x+18")

"(x^2+1)*(x^2+8x+18)"
```

External call

```text
partfrac2\factor_("x^4+8x^3+19x^2+8x+18")

"(x^2+1)*(x^2+8x+18)"
```

#### D008

**Remove a factor of negative one** · Archived · Direct

Original local call

```text
factor_("1-x^2")

"-(x+1)*(x-1)"
```

External call

```text
partfrac2\factor_("1-x^2")

"-(x+1)*(x-1)"
```

#### D009

**No rational factor** · Archived · Direct

Original local call

```text
factor_("x^2+1")

"x^2+1"
```

External call

```text
partfrac2\factor_("x^2+1")

"x^2+1"
```

#### D010

**Numeric fractions** · Archived · Direct

Original local call

```text
c_denom("1/2+1/3")

"5/6"
```

External call

```text
partfrac2\c_denom("1/2+1/3")

"5/6"
```

#### D011

**A polynomial numerator** · Archived · Direct

Original local call

```text
c_denom("x/2-1/3")

"(3x-2)/6"
```

External call

```text
partfrac2\c_denom("x/2-1/3")

"(3x-2)/6"
```

#### D012

**A shared denominator** · Main page 1.9, test 3 · Direct

Original local call

```text
c_denom("1/(x-1)+2/(x-1)")

"3/(x-1)"
```

External call

```text
partfrac2\c_denom("1/(x-1)+2/(x-1)")

"3/(x-1)"
```

#### D013

**Recombine page 1.1, test 9** · Archived · Direct

Original local call

```text
c_denom("1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))")

"(5x+7)/(x^3-3x+2)"
```

External call

```text
partfrac2\c_denom("1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))")

"(5x+7)/(x^3-3x+2)"
```

#### D014

**A radical coefficient** · Archived · Direct

Original local call

```text
c_denom("1/2-11√(21)/42")

"(21-11√(21))/42"
```

External call

```text
partfrac2\c_denom("1/2-11√(21)/42")

"(21-11√(21))/42"
```

#### D015

**Exact cancellation** · Archived · Direct

Original local call

```text
c_denom("1/3+1/6-1/2")

"0"
```

External call

```text
partfrac2\c_denom("1/3+1/6-1/2")

"0"
```

[Case index](#case-index)

### Page 1.2 · Input and polynomial arithmetic

#### D016

**Normalize symbols and products** · Archived · Exact

Original local call

```text
pf_clean(" 2 X² − (x+1)(x-1) ")

"2*x^2-(x+1)*(x-1)"
```

External call

```text
partfrac2\expand_(" 2 X² − (x+1)(x-1) ")

"x^2+1"
```

#### D017

**Strip only complete wrappers** · Archived · Exact

Original local call

```text
pf_strip("(((x+1)*(x-1)))")

"(x+1)*(x-1)"
```

External call

```text
partfrac2\expand_("(((x+1)*(x-1)))")

"x^2-1"
```

#### D018

**Locate an outer slash** · Archived · Exact

Original local call

```text
pf_pos("(x+1)/(x-1)","/")

6
```

External call

```text
partfrac2\list2mat(partfrac2\pfd_("(x+1)/(x-1)"))

[["1 + 2/(x-1)"]
 ["Warning: Improper fraction"]]
```

#### D019

**Read a grouped power** · Archived · Exact

Original local call

```text
pf_uint("(12)")

12
```

External call

```text
partfrac2\expand_("x^(12)")

"x^12"
```

#### D020

**Combine like terms** · Main page 1.9, test 4 · Related

The public expander returns a string. The local converter exposes the missing quadratic coefficient as a zero.

Original local call

```text
exprto_coefflst("x^3+2x-3x+4")

{1,0,−1,4}
```

External call · Collect like powers

```text
partfrac2\expand_("x^3+2x-3x+4")

"x^3-x+4"
```

#### D021

**Restore a polynomial** · Archived · Exact

Original local call

```text
coeffs_toexpr({1,0,−1,4})

"x^3-x+4"
```

External call

```text
partfrac2\expand_("x^3+0x^2-x+4")

"x^3-x+4"
```

#### D022

**Read a product** · Archived · Exact

Original local call

```text
pf_poly("(x-1)*(x+2)")

{1,1,−2}
```

External call

```text
partfrac2\expand_("(x-1)*(x+2)")

"x^2+x-2"
```

#### D023

**Canonical zero** · Archived · Exact

Original local call

```text
pf_trim({0,0,0})

{0}
```

External call

```text
partfrac2\expand_("(x+1)^2-(x^2+2x+1)")

"0"
```

#### D024

**Combine numerical radicals** · Archived · Exact

Original local call

```text
pf_croot("√(8)/4")

"√(2)/2"
```

External call

```text
partfrac2\c_denom("√(8)/4")

"√(2)/2"
```

#### D025

**Denominator of an integer** · Archived · Exact

Original local call

```text
pf_denom(−7)

1
```

External call

```text
partfrac2\factor_("-7x-7")

"-7*(x+1)"
```

#### D026

**Align the constant terms** · Archived · Exact

Original local call

```text
pf_sum({1,−2,1},{2,−1})

{1,0,0}
```

External call

```text
partfrac2\c_denom("(x-1)^2+(2x-1)")

"x^2"
```

#### D027

**Multiply binomials** · Archived · Exact

Original local call

```text
polymult({1,−1},{1,1})

{1,0,−1}
```

External call

```text
partfrac2\expand_("(x-1)(x+1)")

"x^2-1"
```

#### D028

**Cube a binomial** · Archived · Exact

Original local call

```text
polypow({1,−1},3)

{1,−3,3,−1}
```

External call

```text
partfrac2\expand_("(x-1)^3")

"x^3-3x^2+3x-1"
```

#### D029

**Zero power** · Archived · Exact

Original local call

```text
polypow({3,2},0)

{1}
```

External call

```text
partfrac2\expand_("(3x+2)^0")

"1"
```

#### D030

**Last column gives the power** · Main page 1.9, test 5 · Related

The public input spells out each power in the product. Only the local call reads a power column from a matrix.

Original local call

```text
expand_m([[1,−1,1][1,2,1]])

{1,1,−2}
```

External call · Two first powers

```text
partfrac2\expand_("(x-1)^1*(x+2)^1")

"x^2+x-2"
```

[Case index](#case-index)

### Page 1.3 · Factoring and division

#### D031

**Remove row padding** · Archived · Exact

Original local call

```text
get_poly([[0,1,−1][1,0,4]],1)

{1,−1}
```

External call

```text
partfrac2\pfdsetup("1/((x-1)(x^2+4))")

"A/(x-1) + (Bx+C)/(x^2+4)"
```

#### D032

**Primitive polynomial, then content** · Archived · Exact

Original local call

```text
pf_prim({−6,0,12})

{1,0,−2,−6}
```

External call

```text
partfrac2\factor_("-6x^2+12")

"-6*(x^2-2)"
```

#### D033

**Divisors of a square** · Archived · Exact

Original local call

```text
pf_divs(16)

{1,2,4,8,16}
```

External call

```text
partfrac2\factor_("x^3+16x^2+x+16")

"(x+16)*(x^2+1)"
```

#### D034

**Exact synthetic division** · Archived · Variant

The cubic lets the factor search try a linear divisor and confirm an exact quotient. The local case divides the difference of squares.

Original local call

```text
pf_take({1,0,−1},{1,−1})

{1,1}
```

External call · Divide out a factor of x-1

```text
partfrac2\factor_("x^3-1")

"(x-1)*(x^2+x+1)"
```

#### D035

**Find the nonmonic factor** · Archived · Exact

Original local call

```text
pf_seek({2,−1,2,−1})

{2,−1}
```

External call

```text
partfrac2\pfd_("1/(2x^3-x^2+2x-1)")

"4/(5(2x-1)) - (2x+1)/(5(x^2+1))"
```

#### D036

**Content, count and triples** · Archived · Exact

Original local call

```text
pf_chunks({1,0,−1})

{1,2,0,1,1,0,1,−1}
```

External call

```text
partfrac2\factor_("x*x-1")

"(x+1)*(x-1)"
```

#### D037

**Factor from a list** · Archived · Exact

Original local call

```text
factor_terms({1,0,−1})

"(x+1)*(x-1)"
```

External call

```text
partfrac2\factor_("x^2+x-x-1")

"(x+1)*(x-1)"
```

#### D038

**Sixth degree with a double root** · Archived · Exact

Original local call

```text
factor_terms({1,−30,−37,4990,−9252,−19480,37536})

"(x+2)*(x-2)^2*(x+12)*(x-17)*(x-23)"
```

External call

```text
partfrac2\factor_("x^6-30x^5-37x^4+4990x^3-9252x^2-19480x+37536")

"(x+2)*(x-2)^2*(x+12)*(x-17)*(x-23)"
```

#### D039

**Cancel a polynomial gcd** · Archived · Exact

Original local call

```text
pf_reduce({1,0,−1},{1,−1})

"x+1"
```

External call

```text
partfrac2\c_denom("(x^2-1)/(x-1)")

"x+1"
```

#### D040

**Parse an expanded denominator** · Main page 1.9, test 6 · Related

Both routes split the same denominator. The public parser sends it straight to the dispatcher.

Original local call

```text
pf_route({1},"x^2-1")

"1/(2(x-1)) - 1/(2(x+1))"
```

External call · Split a difference of squares

```text
partfrac2\list2mat(partfrac2\pfd_("1/(x^2-1)"))

"1/(2(x-1)) - 1/(2(x+1))"
```

#### D041

**Merge proportional factors** · Archived · Padded

Original local call

```text
pf_normal([[2,−2][1,−1]],{1,1})

[[0,1,−1,2,2]]
```

External call

```text
partfrac2\pfd_("1/((2x-2)(x-1))")

"1/(2(x-1)^2)"
```

#### D042

**Quotient followed by remainder** · Archived · Exact

Original local call

```text
pf_divide({1,0,0,1},{1,−1})

{1,1,1,2}
```

External call

```text
partfrac2\list2mat(partfrac2\pfd_("(x^3+1)/(x-1)"))

[["x^2+x+1 + 2/(x-1)"]
 ["Warning: Improper fraction"]]
```

#### D043

**Rebuild the dividend** · Archived · Exact

Original local call

```text
pf_rebuild({1,0,0,1},{1,1,1},{2},{1,−1})

1
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("(x^3+1)/(x-1)"))

[["1. Divide Q=x^2+x+1, R=2"]
 ["2. Denominator (x-1)"]
 ["3. Set up A/(x-1)"]
 ["4. Clear 2=A"]
 ["5. x=1 gives A=2"]
 ["6. Answer x^2+x+1 + 2/(x-1)"]]
```

#### D044

**Augmented coefficient matrix** · Archived · Padded

Original local call

```text
pf_system({1},[[1,−1][1,1]],{1,1},2)

[[1,1,0]
 [1,−1,1]]
```

External call

```text
partfrac2\pfd_("1/((x-1)(x+1))")

"1/(2(x-1)) - 1/(2(x+1))"
```

#### D045

**Check a correct solution** · Archived · Exact

Original local call

```text
pf_check([[1,1,3][1,−1,1]],[[1,0,2][0,1,1]])

1
```

External call

```text
partfrac2\pfd_("(3x+1)/((x-1)(x+1))")

"2/(x-1) + 1/(x+1)"
```

[Case index](#case-index)

### Page 1.4 · Repeated and exact roots

#### D046

**Repeated rows** · Archived · Related

Repeated factors in the string test the shared solver. The legacy matrix entry point stays private.

Original local call

```text
pfd_engine({1,1},[[1,−1][1,−1]],{1,1})

"1/(x-1) + 2/(x-1)^2"
```

External call · Merge repeated rows

```text
partfrac2\pfd_("(x+1)/((x-1)(x-1))")

"1/(x-1) + 2/(x-1)^2"
```

#### D047

**Preserve quadratic scale** · Archived · Related

Check the factor of two in both final denominators. The public parser bypasses the quadratic-only entry point.

Original local call

```text
pfd_quad({1},{2,0,−2})

"1/(4(x-1)) - 1/(4(x+1))"
```

External call · Keep the quadratic scale

```text
partfrac2\pfd_("1/(2x^2-2)")

"1/(4(x-1)) - 1/(4(x+1))"
```

#### D048

**Double rational root** · Main page 1.9, test 7 · Related

The repeated root has to retain its scale. This local call also runs `pfd_engine()` and `pf_compute()`.

Original local call

```text
pfd_quad({1},{4,−4,1})

"1/(2x-1)^2"
```

External call · Double rational root

```text
partfrac2\pfd_("1/(4x^2-4x+1)")

"1/(2x-1)^2"
```

#### D049

**Real conjugate roots** · Archived · Related

The public path splits the conjugates through the shared solver. Compare both signs and the common scale.

Original local call

```text
pfd_quad({1,−6},{1,−1,−5})

"(21-11√(21))/(21(2x-1-√(21))) + (21+11√(21))/(21(2x-1+√(21)))"
```

External call · Two real conjugate roots

```text
partfrac2\pfd_("(x-6)/(x^2-x-5)")

"(21-11√(21))/(21(2x-1-√(21))) + (21+11√(21))/(21(2x-1+√(21)))"
```

#### D050

**Square factor and radicand** · Archived · Exact

Original local call

```text
pf_square(72)

{6,2}
```

External call

```text
partfrac2\c_denom("√(72)")

"6√(2)"
```

#### D051

**Two terms under one sign** · Archived · Exact

Original local call

```text
pf_surd(3,−2,5)

"(3-2√(5))"
```

External call

```text
partfrac2\c_denom("3-2√(5)")

"3-2√(5)"
```

#### D052

**Clear a root denominator** · Archived · Exact

Original local call

```text
pf_rlinear(1,−1,−1,21)

"(2x-1-√(21))"
```

External call

```text
partfrac2\pfdsetup("1/(x^2-x-5)")

"A/(2x-1-√(21)) + B/(2x-1+√(21))"
```

#### D053

**Split a real quadratic** · Archived · Exact

Original local call

```text
pf_radpart("",{1,0,−2},1,[[1,0,0][0,1,1]],1)

"√(2)/(4(x-√(2))) - √(2)/(4(x+√(2)))"
```

External call

```text
partfrac2\pfd_("1/(x^2-2)")

"√(2)/(4(x-√(2))) - √(2)/(4(x+√(2)))"
```

#### D054

**Attach the polynomial part** · Archived · Padded

Original local call

```text
pf_render({2},[[1,−1]],{1},[[1,3]])

{"2 + 3/(x-1)","Warning: Improper fraction"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfd_("(2x+1)/(x-1)"))

[["2 + 3/(x-1)"]
 ["Warning: Improper fraction"]]
```

#### D055

**Subtract a negative tail** · Archived · Exact

Original local call

```text
pf_result({1,0},"-1/(x+1)")

{"x - 1/(x+1)","Warning: Improper fraction"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfd_("(x^2+x-1)/(x+1)"))

[["x - 1/(x+1)"]
 ["Warning: Improper fraction"]]
```

[Case index](#case-index)

### Page 1.5 · Input checks

#### D056

**Reject a wrong remainder** · Main page 1.9, test 8 · Related

The student supplies an incorrect remainder. Only the local call can inject that remainder into the division verification step.

Original local call

```text
pf_rebuild({1,0,0,1},{1,1,1},{3},{1,−1})

0
```

External call · A proposed wrong remainder

```text
partfrac2\list2mat(partfrac2\pfdcheck("(x^3+1)/(x-1)","x^2+x+1+3/(x-1)"))

[["Incorrect"]
 ["Expected numerator: x^3+1"]
 ["Your numerator: x^3+2"]
 ["Difference: -1"]]
```

#### D057

**Reject a wrong coefficient** · Main page 1.9, test 9 · Related

The student supplies a wrong coefficient. The local call instead injects a wrong solution column into a linear system.

Original local call

```text
pf_check([[1,1,3][1,−1,1]],[[1,0,2][0,1,2]])

0
```

External call · A proposed wrong coefficient

```text
partfrac2\list2mat(partfrac2\pfdcheck("(3x+1)/(x^2-1)","2/(x-1)+2/(x+1)"))

[["Incorrect"]
 ["Expected numerator: 3x+1"]
 ["Your numerator: 4x"]
 ["Difference: -x+1"]]
```

#### D058

**Negative exponent sentinel** · Archived · Exact

Original local call

```text
pf_uint("(-2)")

−1
```

External call

```text
partfrac2\pfd_("1/(x+1)^(-2)")

"Error: Invalid denominator power"
```

#### D059

**Empty group** · Archived · Exact

Original local call

```text
pf_clean("x+()")

""
```

External call

```text
partfrac2\expand_("x+()")

"Error: Invalid polynomial"
```

#### D060

**Do not merge two numbers** · Archived · Exact

Original local call

```text
pf_clean("1 2x")

""
```

External call

```text
partfrac2\expand_("1 2x")

"Error: Invalid polynomial"
```

#### D061

**No exact factor** · Archived · Variant

The cubic forces unsuccessful trial divisions. The local input isolates one failed division of a quadratic.

Original local call

```text
pf_take({1,0,1},{1,−1})

{}
```

External call · No rational linear factor

```text
partfrac2\factor_("x^3+2x+1")

"x^3+2x+1"
```

#### D062

**Unsplit cubic** · Archived · Exact

Original local call

```text
pf_seek({1,0,1,1})

{}
```

External call

```text
partfrac2\factor_("x^3+x+1")

"x^3+x+1"
```

#### D063

**Nonpolynomial power** · Archived · Direct

Original local call

```text
expand_("x^(-2)")

"Error: Invalid polynomial"
```

External call

```text
partfrac2\expand_("x^(-2)")

"Error: Invalid polynomial"
```

#### D064

**Incomplete sum** · Archived · Direct

Original local call

```text
factor_("x^2+")

"Error: Invalid polynomial"
```

External call

```text
partfrac2\factor_("x^2+")

"Error: Invalid polynomial"
```

#### D065

**Unsupported variable** · Archived · Direct

Original local call

```text
expand_("y+3")

"Error: Invalid polynomial"
```

External call

```text
partfrac2\expand_("y+3")

"Error: Invalid polynomial"
```

#### D066

**Missing term** · Archived · Direct

Original local call

```text
c_denom("1/3+")

"Error: Missing term"
```

External call

```text
partfrac2\c_denom("1/3+")

"Error: Missing term"
```

#### D067

**Zero denominator** · Archived · Direct

Original local call

```text
c_denom("1/x+1/0")

"Error: Zero denominator"
```

External call

```text
partfrac2\c_denom("1/x+1/0")

"Error: Zero denominator"
```

#### D068

**More than one radicand** · Archived · Direct

Original local call

```text
c_denom("√(2)+√(3)")

"Error: Use one radicand"
```

External call

```text
partfrac2\c_denom("√(2)+√(3)")

"Error: Use one radicand"
```

[Case index](#case-index)

### Page 1.6 · Products and powers

#### D069

**Missing factor power** · Archived · Related

The public parser reports the missing exponent through the same dispatcher without calling the private entry point.

Original local call

```text
pf_route({1},"(x+1)^")

"Error: Missing denominator power"
```

External call · Missing exponent

```text
partfrac2\pfd_("1/(x+1)^")

"Error: Missing denominator power"
```

#### D070

**Missing matrix row** · Main page 1.9, test 10 · Variant

Public input builds a valid matrix with one row. Only the local call requests a nonexistent row.

Original local call

```text
get_poly([[1,1][1,2]],3)

"Error: Invalid row"
```

External call · One row for a single factor

```text
partfrac2\pfdsetup("1/(x+1)")

"A/(x+1)"
```

#### D071

**Negative power** · Archived · Related

The expression parser rejects the negative exponent before polynomial exponentiation starts.

Original local call

```text
polypow({1,1},−1)

"Error: Invalid polynomial power"
```

External call · Reject a negative exponent

```text
partfrac2\expand_("(x+1)^-1")

"Error: Invalid polynomial"
```

#### D072

**Invalid power column** · Archived · Related

The public product has an invalid exponent. Only the local case tests a negative entry in the power column.

Original local call

```text
expand_m([[1,1,−1][1,0,1]])

"Error: Invalid polynomial power"
```

External call · Invalid power in a product

```text
partfrac2\expand_("(x+1)^-1*x")

"Error: Invalid polynomial"
```

#### D073

**Mismatched powers** · Main page 1.9, test 11 · Related

An omitted exponent tests the public parser. Mismatched dimensions require explicit matrix and list arguments.

Original local call

```text
pfd_engine({1},[[1,−1][1,1]],{1})

"Error: Factor and power counts differ"
```

External call · Missing power in a product

```text
partfrac2\pfd_("1/((x-1)*(x+1)^)")

"Error: Missing denominator power"
```

#### D074

**Zero row** · Archived · Related

The zero factor in the product becomes a zero denominator before the matrix entry point could be used.

Original local call

```text
pfd_engine({1},[[0,0][1,−1]],{1,1})

"Error: Zero denominator"
```

External call · Zero factor in a product

```text
partfrac2\pfd_("1/((x-x)*(x-1))")

"Error: Zero denominator"
```

#### D075

**Invalid power** · Archived · Related

A factor raised to zero simplifies to one in public input. A stored factor row must have a strictly positive multiplicity.

Original local call

```text
pfd_engine({1},[[1,1][1,−1]],{1,0})

"Error: Invalid denominator power"
```

External call · Discard a zeroth power

```text
partfrac2\pfd_("1/((x+1)*(x-1)^0)")

"1/(x+1)"
```

#### D076

**Leading zero** · Main page 1.9, test 12 · Related

The polynomial parser trims the leading zero and solves a linear problem. The private quadratic entry point rejects the same degree change.

Original local call

```text
pfd_quad({1},{0,1,2})

"Error: Denominator must be a quadratic"
```

External call · Leading zero leaves a line

```text
partfrac2\pfd_("1/(0x^2+x+2)")

"1/(x+2)"
```

#### D077

**Wrong coefficient count** · Archived · Related

The public tool accepts a linear denominator. The quadratic-only entry point requires three coefficients.

Original local call

```text
pfd_quad({1},{1,2})

"Error: Denominator must be a quadratic"
```

External call · A linear denominator

```text
partfrac2\pfd_("1/(x+2)")

"1/(x+2)"
```

[Case index](#case-index)

### Page 1.7 · Fractions and exponents

#### D078

**Start with a negative fraction** · Archived · Direct

Original local call

```text
c_denom("-1/2+1/3")

"-1/6"
```

External call

```text
partfrac2\c_denom("-1/2+1/3")

"-1/6"
```

#### D079

**Three signed terms** · Archived · Direct

Original local call

```text
c_denom("1/2-1/3+1/4")

"5/12"
```

External call

```text
partfrac2\c_denom("1/2-1/3+1/4")

"5/12"
```

#### D080

**Subtract a negative fraction** · Archived · Direct

Original local call

```text
c_denom("1/2-(-1/3)")

"5/6"
```

External call

```text
partfrac2\c_denom("1/2-(-1/3)")

"5/6"
```

#### D081

**Different linear factors** · Archived · Direct

Original local call

```text
c_denom("1/(x+1)-1/(x-1)")

"-2/(x^2-1)"
```

External call

```text
partfrac2\c_denom("1/(x+1)-1/(x-1)")

"-2/(x^2-1)"
```

#### D082

**A repeated factor** · Archived · Direct

Original local call

```text
c_denom("1/(x-1)^2-1/(x-1)")

"(-x+2)/(x^2-2x+1)"
```

External call

```text
partfrac2\c_denom("1/(x-1)^2-1/(x-1)")

"(-x+2)/(x^2-2x+1)"
```

#### D083

**Three linear factors** · Archived · Direct

Original local call

```text
c_denom("1/x+1/(x+1)+1/(x+2)")

"(3x^2+6x+2)/(x^3+3x^2+2x)"
```

External call

```text
partfrac2\c_denom("1/x+1/(x+1)+1/(x+2)")

"(3x^2+6x+2)/(x^3+3x^2+2x)"
```

#### D084

**Cancel opposite terms** · Archived · Direct

Original local call

```text
c_denom("1/(x+1)+1/(-(x+1))")

"0"
```

External call

```text
partfrac2\c_denom("1/(x+1)+1/(-(x+1))")

"0"
```

#### D085

**More than one slash in a term** · Archived · Direct

Original local call

```text
c_denom("1/x/(x+1)")

"Error: Multiple division operators"
```

External call

```text
partfrac2\c_denom("1/x/(x+1)")

"Error: Multiple division operators"
```

#### D086

**Multiply after a square** · Archived · Direct

Original local call

```text
expand_("x²*3")

"3x^2"
```

External call

```text
partfrac2\expand_("x²*3")

"3x^2"
```

#### D087

**Use a caret for two digits** · Archived · Direct

Original local call

```text
expand_("x^23")

"x^23"
```

External call

```text
partfrac2\expand_("x^23")

"x^23"
```

#### D088

**Mixed superscript and digit** · Archived · Direct

Original local call

```text
expand_("x²3")

"Error: Invalid polynomial"
```

External call

```text
partfrac2\expand_("x²3")

"Error: Invalid polynomial"
```

#### D089

**Digit after a cubed group** · Archived · Direct

Original local call

```text
factor_("(x+1)³2")

"Error: Invalid polynomial"
```

External call

```text
partfrac2\factor_("(x+1)³2")

"Error: Invalid polynomial"
```

[Case index](#case-index)

### Page 1.8 · Quartics and higher powers

#### D090

**Distinct factors from page 1.1, test 14** · Archived · Direct

Original local call

```text
factor_("x^4+5x^2+4")

"(x^2+1)*(x^2+4)"
```

External call

```text
partfrac2\factor_("x^4+5x^2+4")

"(x^2+1)*(x^2+4)"
```

#### D091

**Repeated factor from page 1.1, test 15** · Archived · Direct

Original local call

```text
factor_("x^4+2x^2+1")

"(x^2+1)^2"
```

External call

```text
partfrac2\factor_("x^4+2x^2+1")

"(x^2+1)^2"
```

#### D092

**First factor of the distinct pair** · Archived · Exact

Original local call

```text
pf_seek({1,0,5,0,4})

{1,0,1}
```

External call

```text
partfrac2\pfd_("1/(x^4+5x^2+4)")

"1/(3(x^2+1)) - 1/(3(x^2+4))"
```

#### D093

**First factor of the repeated pair** · Archived · Exact

Original local call

```text
pf_seek({1,0,2,0,1})

{1,0,1}
```

External call

```text
partfrac2\pfd_("1/(x^4+2x^2+1)")

"1/(x^2+1)^2"
```

#### D094

**Preserve the leading coefficient** · Archived · Direct

Original local call

```text
factor_("6x^4+7x^2+2")

"(2x^2+1)*(3x^2+2)"
```

External call

```text
partfrac2\factor_("6x^4+7x^2+2")

"(2x^2+1)*(3x^2+2)"
```

#### D095

**Leave an unsplit quartic intact** · Archived · Direct

Original local call

```text
factor_("x^4+1")

"x^4+1"
```

External call

```text
partfrac2\factor_("x^4+1")

"x^4+1"
```

#### D096

**Negative first coefficient** · Archived · Related

Both paths decompose the same fraction. The public form uses the general parser.

Original local call

```text
pfd_quad({1,−6},{1,−1,−6})

"-3/(5(x-3)) + 8/(5(x+2))"
```

External call · Negative first coefficient

```text
partfrac2\pfd_("(x-6)/(x^2-x-6)")

"-3/(5(x-3)) + 8/(5(x+2))"
```

#### D097

**Factor the same denominator** · Archived · Direct

Original local call

```text
factor_("x^2-x-6")

"(x+2)*(x-3)"
```

External call

```text
partfrac2\factor_("x^2-x-6")

"(x+2)*(x-3)"
```

#### D098

**Read a sixth-degree polynomial** · Archived · Related

Check the normalized polynomial string externally and the descending vector in the local call.

Original local call

```text
exprto_coefflst("x^(6)-30*x^(5)-37*x^(4)+4990*x^(3)-9252*x^(2)-19480*x+37536")

{1,−30,−37,4990,−9252,−19480,37536}
```

External call · Read a sixth-degree polynomial

```text
partfrac2\expand_("x^(6)-30*x^(5)-37*x^(4)+4990*x^(3)-9252*x^(2)-19480*x+37536")

"x^6-30x^5-37x^4+4990x^3-9252x^2-19480x+37536"
```

#### D099

**Rebuild it from coefficients** · Archived · Exact

Original local call

```text
coeffs_toexpr({1,−30,−37,4990,−9252,−19480,37536})

"x^6-30x^5-37x^4+4990x^3-9252x^2-19480x+37536"
```

External call

```text
partfrac2\expand_("(x+2)*(x-2)^2*(x+12)*(x-17)*(x-23)")

"x^6-30x^5-37x^4+4990x^3-9252x^2-19480x+37536"
```

#### D100

**Find the repeated root at 2** · Archived · Direct

Original local call

```text
factor_("x^(6)-30*x^(5)-37*x^(4)+4990*x^(3)-9252*x^(2)-19480*x+37536")

"(x+2)*(x-2)^2*(x+12)*(x-17)*(x-23)"
```

External call

```text
partfrac2\factor_("x^(6)-30*x^(5)-37*x^(4)+4990*x^(3)-9252*x^(2)-19480*x+37536")

"(x+2)*(x-2)^2*(x+12)*(x-17)*(x-23)"
```

#### D101

**A sparse power of x** · Archived · Exact

Original local call

```text
polypow({1,0},6)

{1,0,0,0,0,0,0}
```

External call

```text
partfrac2\expand_("x^6")

"x^6"
```

#### D102

**An odd binomial power** · Archived · Exact

Original local call

```text
polypow({1,−1},5)

{1,−5,10,−10,5,−1}
```

External call

```text
partfrac2\expand_("(x-1)^5")

"x^5-5x^4+10x^3-10x^2+5x-1"
```

#### D103

**An even binomial power** · Archived · Exact

Original local call

```text
polypow({1,1},6)

{1,6,15,20,15,6,1}
```

External call

```text
partfrac2\expand_("(x+1)^6")

"x^6+6x^5+15x^4+20x^3+15x^2+6x+1"
```

[Case index](#case-index)

### Page 1.9 · Systems and setup

#### D104

**Coefficient matrix for page 1.1, test 9** · Archived · Padded

Original local call

```text
pf_system({5,7},[[1,−1][1,2]],{2,1},3)

[[1,0,1,0]
 [1,1,−2,5]
 [−2,2,1,7]]
```

External call

```text
partfrac2\pfd_("(5x+7)/((x-1)^2*(x+2))")

"1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))"
```

#### D105

**Coefficient matrix for page 1.1, test 15** · Archived · Exact

Original local call

```text
pf_system({1,0,−1,4},[[1,0,1]],{2},4)

[[1,0,0,0,1]
 [0,1,0,0,0]
 [1,0,1,0,−1]
 [0,1,0,1,4]]
```

External call

```text
partfrac2\pfd_("(x^3-x+4)/(x^2+1)^2")

"x/(x^2+1) - (2x-4)/(x^2+1)^2"
```

#### D106

**Read a fraction in setup mode** · Archived · Exact

Original local call

```text
pf_input("1/(x-1)",1)

"A/(x-1)"
```

External call

```text
partfrac2\pfdsetup("1/(x-1)")

"A/(x-1)"
```

#### D107

**Route a quadratic** · Archived · Exact

Original local call

```text
pf_dispatch({1},"x^2+1",1)

"(Ax+B)/(x^2+1)"
```

External call

```text
partfrac2\pfdsetup("1/(x^2+1)")

"(Ax+B)/(x^2+1)"
```

#### D108

**Set up without solving** · Archived · Related

The public setup passes parsed factors to the core. The local call supplies an unscaled factor matrix directly.

Original local call

```text
pf_compute({1},[[1,−1][1,2]],{2,1},1)

"A/(x-1) + B/(x-1)^2 + C/(x+2)"
```

External call · Template for a repeated factor

```text
partfrac2\pfdsetup("1/((x-1)^2*(x+2))")

"A/(x-1) + B/(x-1)^2 + C/(x+2)"
```

#### D109

**Mixed numerator forms** · Archived · Exact

Original local call

```text
pf_template([[0,1,−1][1,0,4]],{2,1})

"A/(x-1) + B/(x-1)^2 + (Cx+D)/(x^2+4)"
```

External call

```text
partfrac2\pfdsetup("1/((x-1)^2*(x^2+4))")

"A/(x-1) + B/(x-1)^2 + (Cx+D)/(x^2+4)"
```

#### D110

**Skip the letter X** · Archived · Exact

Original local call

```text
pf_label(24)

"Y"
```

External call

```text
partfrac2\pfdsetup("1/x^24")

"A/x + B/x^2 + C/x^3 + D/x^4 + E/x^5 + F/x^6 + G/x^7 + H/x^8 + I/x^9 + J/x^10 + K/x^11 + L/x^12 + M/x^13 + N/x^14 + O/x^15 + P/x^16 + Q/x^17 + R/x^18 + S/x^19 + T/x^20 + U/x^21 + V/x^22 + W/x^23 + Y/x^24"
```

#### D111

**Continue after Z** · Archived · Exact

Original local call

```text
pf_label(26)

"A1"
```

External call

```text
partfrac2\pfdsetup("1/x^26")

"A/x + B/x^2 + C/x^3 + D/x^4 + E/x^5 + F/x^6 + G/x^7 + H/x^8 + I/x^9 + J/x^10 + K/x^11 + L/x^12 + M/x^13 + N/x^14 + O/x^15 + P/x^16 + Q/x^17 + R/x^18 + S/x^19 + T/x^20 + U/x^21 + V/x^22 + W/x^23 + Y/x^24 + Z/x^25 + A1/x^26"
```

#### D112

**Invalid label index** · Main page 1.9, test 13 · Related

A zero numerator needs no labels. The invalid index itself can only be supplied to the helper.

Original local call

```text
pf_label(0)

""
```

External call · Zero numerator needs no labels

```text
partfrac2\pfdsetup("0/(x+1)")

"0"
```

#### D113

**Mismatched powers in setup mode** · Archived · Related

An omitted exponent is detectable in text. Mismatched factor and power counts require the local matrix call.

Original local call

```text
pf_compute({1},[[1,−1][1,2]],{1},1)

"Error: Factor and power counts differ"
```

External call · Missing exponent in setup

```text
partfrac2\pfdsetup("1/((x-1)^*(x+2))")

"Error: Missing denominator power"
```

[Case index](#case-index)

### Page 1.10 · Clearing denominators

#### D114

**Clear a double root** · Archived · Padded

Original local call

```text
pf_clear([[1,−1][1,2]],{2,1})

"A(x-1)(x+2)+B(x+2)+C(x-1)^2"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("(5x+7)/((x-1)^2*(x+2))"))

[["1. Denominator (x-1)^2(x+2)"]
 ["2. Set up A/(x-1) + B/(x-1)^2 + C/(x+2)"]
 ["3. Clear 5x+7=A(x-1)(x+2)+B(x+2)+C(x-1)^2"]
 ["4. x=1 gives 12=3B, so B=4"]
 ["5. x=-2 gives -3=9C, so C=-1/3"]
 ["6. E1 (x^2) A+C=0"]
 ["7. E2 (x) A+B-2C=5"]
 ["8. E3 (constant) -2A+2B+C=7"]
 ["9. E1 gives A-1/3=0, so A=1/3"]
 ["10. Answer 1/(3(x-1)) + 4/(x-1)^2 - 1/(3(x+2))"]]
```

#### D115

**A negative unit coefficient** · Archived · Exact

Original local call

```text
pf_coeff(−1,"B")

"-B"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/((x-1)*x)"))

[["1. Denominator (x-1)x"]
 ["2. Set up A/(x-1) + B/x"]
 ["3. Clear 1=Ax+B(x-1)"]
 ["4. x=1 gives A=1"]
 ["5. x=0 gives 1=-B, so B=-1"]
 ["6. Answer 1/(x-1) - 1/x"]]
```

#### D116

**Skip a zero coefficient** · Archived · Variant

The full system includes the target equation `A-2C=5` in its constant row. The local case supplies only that row.

Original local call

```text
pf_eq([[1,0,−2,5]],1)

"A-2C=5"
```

External call · Omit zero coefficients

```text
partfrac2\list2mat(partfrac2\pfdsteps("(x^2+5)/((x-2)*(x^2+1))"))

[["1. Denominator (x-2)(x^2+1)"]
 ["2. Set up A/(x-2) + (Bx+C)/(x^2+1)"]
 ["3. Clear x^2+5=A(x^2+1)+(Bx+C)(x-2)"]
 ["4. x=2 gives 9=5A, so A=9/5"]
 ["5. E1 (x^2) A+B=1"]
 ["6. E2 (x) -2B+C=0"]
 ["7. E3 (constant) A-2C=5"]
 ["8. E1 gives 9/5+B=1, so B=-4/5"]
 ["9. E2 gives 8/5+C=0, so C=-8/5"]
 ["10. Answer 9/(5(x-2)) - (4x+8)/(5(x^2+1))"]]
```

#### D117

**All terms vanish** · Main page 1.9, test 14 · Variant

A missing power gives a zero right-hand side. A completely empty equation requires the artificial row in the local call.

Original local call

```text
pf_eq([[0,0,0]],1)

"0=0"
```

External call · Missing powers on the right

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/(x^2+1)"))

[["1. Denominator (x^2+1)"]
 ["2. Set up (Ax+B)/(x^2+1)"]
 ["3. Clear 1=Ax+B"]
 ["4. E1 (x) A=0"]
 ["5. E2 (constant) B=1"]
 ["6. E1 gives A=0"]
 ["7. E2 gives B=1"]
 ["8. Answer 1/(x^2+1)"]]
```

#### D118

**Constant with a square root** · Archived · Exact

Original local call

```text
pf_exact(1,−2,3)

"(1-2√(3))"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("(1-2x)/(x^2-3)"))

[["1. Denominator (x-√(3))(x+√(3))"]
 ["2. Set up A/(x-√(3)) + B/(x+√(3))"]
 ["3. Clear -2x+1=A(x+√(3))+B(x-√(3))"]
 ["4. x=√(3) gives (1-2√(3))=2√(3)A, so A=(-6+√(3))/6"]
 ["5. x=-√(3) gives (1+2√(3))=-2√(3)B, so B=(-6-√(3))/6"]
 ["6. Answer -(6-√(3))/(6(x-√(3))) - (6+√(3))/(6(x+√(3)))"]]
```

#### D119

**Zero radical coefficient** · Archived · Exact

Original local call

```text
pf_exact(−2,0,3)

"-2"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("-2/(x^2-3)"))

[["1. Denominator (x-√(3))(x+√(3))"]
 ["2. Set up A/(x-√(3)) + B/(x+√(3))"]
 ["3. Clear -2=A(x+√(3))+B(x-√(3))"]
 ["4. x=√(3) gives -2=2√(3)A, so A=-√(3)/3"]
 ["5. x=-√(3) gives -2=-2√(3)B, so B=√(3)/3"]
 ["6. Answer -√(3)/(3(x-√(3))) + √(3)/(3(x+√(3)))"]]
```

#### D120

**Group a conjugate pair** · Archived · Variant

The extra linear factor keeps the conjugates grouped during matching. A single real quadratic uses the direct conjugate method.

Original local call

```text
pf_forms([[1,0,−2]],{1},0)

"(Ax+B)/(x^2-2)"
```

External call · Group conjugates in a product

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/((x^2-2)*(x-1))"))

[["1. Group conjugate factors first"]
 ["2. Denominator (x^2-2)(x-1)"]
 ["3. Set up (Ax+B)/(x^2-2) + C/(x-1)"]
 ["4. Clear 1=(Ax+B)(x-1)+C(x^2-2)"]
 ["5. x=1 gives 1=-C, so C=-1"]
 ["6. E1 (x^2) A+C=0"]
 ["7. E2 (x) -A+B=0"]
 ["8. E3 (constant) -B-2C=1"]
 ["9. E1 gives A-1=0, so A=1"]
 ["10. E2 gives -1+B=0, so B=1"]
 ["11. Split x^2-2=(x-√(2))(x+√(2))"]
 ["12. Answer (2+√(2))/(4(x-√(2))) + (2-√(2))/(4(x+√(2))) - 1/(x-1)"]]
```

#### D121

**Clear one of two powers** · Archived · Padded

Original local call

```text
pf_product([[1,−1][1,2]],{2,1},1,1)

"(x-1)(x+2)"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/((x-1)^2*(x+2))"))

[["1. Denominator (x-1)^2(x+2)"]
 ["2. Set up A/(x-1) + B/(x-1)^2 + C/(x+2)"]
 ["3. Clear 1=A(x-1)(x+2)+B(x+2)+C(x-1)^2"]
 ["4. x=1 gives 1=3B, so B=1/3"]
 ["5. x=-2 gives 1=9C, so C=1/9"]
 ["6. E1 (x^2) A+C=0"]
 ["7. E2 (x) A+B-2C=0"]
 ["8. E3 (constant) -2A+2B+C=1"]
 ["9. E1 gives A+1/9=0, so A=-1/9"]
 ["10. Answer -1/(9(x-1)) + 1/(3(x-1)^2) + 1/(9(x+2))"]]
```

#### D122

**Clear the only factor** · Archived · Padded

Original local call

```text
pf_product([[1,−1]],{1},1,1)

""
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/(x-1)"))

[["1. Denominator (x-1)"]
 ["2. Set up A/(x-1)"]
 ["3. Clear 1=A"]
 ["4. x=1 gives A=1"]
 ["5. Answer 1/(x-1)"]]
```

[Case index](#case-index)

### Page 1.11 · Solving for coefficients

#### D123

**Read the matching equations** · Archived · Variant

Two distinct linear roots are solved by substitution. The extra quadratic forces matching equations to be displayed.

Original local call

```text
pf_match([[1,1,3][3,−1,5]])

{"E1 (x) A+B=3","E2 (constant) 3A-B=5"}
```

External call · Match coefficients of like powers

```text
partfrac2\list2mat(partfrac2\pfdsteps("(3x+5)/((x-1)*(x^2+1))"))

[["1. Denominator (x-1)(x^2+1)"]
 ["2. Set up A/(x-1) + (Bx+C)/(x^2+1)"]
 ["3. Clear 3x+5=A(x^2+1)+(Bx+C)(x-1)"]
 ["4. x=1 gives 8=2A, so A=4"]
 ["5. E1 (x^2) A+B=0"]
 ["6. E2 (x) -B+C=3"]
 ["7. E3 (constant) A-C=5"]
 ["8. E1 gives 4+B=0, so B=-4"]
 ["9. E2 gives 4+C=3, so C=-1"]
 ["10. Answer 4/(x-1) - (4x+1)/(x^2+1)"]]
```

#### D124

**Substitute the known value of A** · Archived · Variant

A repeated root leaves a coefficient to find after substitution. The local call isolates a specific equation.

Original local call

```text
pf_plug([[1,1,3][3,−1,5]],2,2,[[1,0,2][0,1,1]])

"6-B=5"
```

External call · Substitute a known coefficient

```text
partfrac2\list2mat(partfrac2\pfdsteps("(3x+5)/((x-1)*(x+3)^2)"))

[["1. Denominator (x-1)(x+3)^2"]
 ["2. Set up A/(x-1) + B/(x+3) + C/(x+3)^2"]
 ["3. Clear 3x+5=A(x+3)^2+B(x-1)(x+3)+C(x-1)"]
 ["4. x=1 gives 8=16A, so A=1/2"]
 ["5. x=-3 gives -4=-4C, so C=1"]
 ["6. E1 (x^2) A+B=0"]
 ["7. E2 (x) 6A+2B+C=3"]
 ["8. E3 (constant) 9A-3B-C=5"]
 ["9. E1 gives 1/2+B=0, so B=-1/2"]
 ["10. Answer 1/(2(x-1)) - 1/(2(x+3)) + 1/(x+3)^2"]]
```

#### D125

**Substitute a negative root** · Archived · Exact

Original local call

```text
pf_substep([[1,1,3][3,−1,5]],[[1,0,2][0,1,1]],2,−3)

"x=-3 gives -4=-4B, so B=1"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("(3x+5)/((x-1)*(x+3))"))

[["1. Denominator (x-1)(x+3)"]
 ["2. Set up A/(x-1) + B/(x+3)"]
 ["3. Clear 3x+5=A(x+3)+B(x-1)"]
 ["4. x=1 gives 8=4A, so A=2"]
 ["5. x=-3 gives -4=-4B, so B=1"]
 ["6. Answer 2/(x-1) + 1/(x+3)"]]
```

#### D126

**Eliminate A and solve for B** · Archived · Variant

Two quadratic factors force elimination. The local call isolates a smaller system where neither constant is known.

Original local call

```text
pf_solve([[1,1,3][3,−1,5]],[[1,0,2][0,1,1]],{0,0})

{"E3 (E2-3E1) -4B=-4","E3 gives -4B=-4, so B=1","E1 gives A+1=3, so A=2"}
```

External call · Eliminate an unknown

```text
partfrac2\list2mat(partfrac2\pfdsteps("(3x+5)/((x^2+1)*(x^2+4))"))

[["1. Denominator (x^2+1)(x^2+4)"]
 ["2. Set up (Ax+B)/(x^2+1) + (Cx+D)/(x^2+4)"]
 ["3. Clear 3x+5=(Ax+B)(x^2+4)+(Cx+D)(x^2+1)"]
 ["4. E1 (x^3) A+C=0"]
 ["5. E2 (x^2) B+D=0"]
 ["6. E3 (x) 4A+C=3"]
 ["7. E4 (constant) 4B+D=5"]
 ["8. E5 (E3-4E1) -3C=3"]
 ["9. E5 gives -3C=3, so C=-1"]
 ["10. E1 gives A-1=0, so A=1"]
 ["11. E6 (E4-4E2) -3D=5"]
 ["12. E6 gives -3D=5, so D=-5/3"]
 ["13. E2 gives B-5/3=0, so B=5/3"]
 ["14. Answer (3x+5)/(3(x^2+1)) - (3x+5)/(3(x^2+4))"]]
```

#### D127

**Supply a known value of B** · Archived · Variant

The repeated root supplies B before A. The local matrix uses a different equation with the same pattern of known values.

Original local call

```text
pf_solve([[1,1,3][3,−1,5]],[[1,0,2][0,1,1]],{0,1})

{"E1 gives A+1=3, so A=2"}
```

External call · Solve after finding B

```text
partfrac2\list2mat(partfrac2\pfdsteps("(x+1)/(x-1)^2"))

[["1. Denominator (x-1)^2"]
 ["2. Set up A/(x-1) + B/(x-1)^2"]
 ["3. Clear x+1=A(x-1)+B"]
 ["4. x=1 gives B=2"]
 ["5. E1 (x) A=1"]
 ["6. E2 (constant) -A+B=1"]
 ["7. E1 gives A=1"]
 ["8. Answer 1/(x-1) + 2/(x-1)^2"]]
```

#### D128

**Substitute both irrational roots** · Archived · Exact

Original local call

```text
pf_conjugate({1,0,−2},{1})

{"Denominator (x-√(2))(x+√(2))",
 "Set up A/(x-√(2)) + B/(x+√(2))",
 "Clear 1=A(x+√(2))+B(x-√(2))",
 "x=√(2) gives 1=2√(2)A, so A=√(2)/4",
 "x=-√(2) gives 1=-2√(2)B, so B=-√(2)/4"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/(x^2-2)"))

[["1. Denominator (x-√(2))(x+√(2))"]
 ["2. Set up A/(x-√(2)) + B/(x+√(2))"]
 ["3. Clear 1=A(x+√(2))+B(x-√(2))"]
 ["4. x=√(2) gives 1=2√(2)A, so A=√(2)/4"]
 ["5. x=-√(2) gives 1=-2√(2)B, so B=-√(2)/4"]
 ["6. Answer √(2)/(4(x-√(2))) - √(2)/(4(x+√(2)))"]]
```

#### D129

**Restore a quotient** · Archived · Padded

Original local call

```text
pf_steps({2},{5},[[1,−1]],{1},[[1,5]],[[1,5]],1)

{"1. Divide Q=2, R=5",
 "2. Denominator (x-1)",
 "3. Set up A/(x-1)",
 "4. Clear 5=A",
 "5. x=1 gives A=5",
 "6. Answer 2 + 5/(x-1)"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("(2x+3)/(x-1)"))

[["1. Divide Q=2, R=5"]
 ["2. Denominator (x-1)"]
 ["3. Set up A/(x-1)"]
 ["4. Clear 5=A"]
 ["5. x=1 gives A=5"]
 ["6. Answer 2 + 5/(x-1)"]]
```

#### D130

**Reject an invalid power before solving** · Archived · Related

The parser rejects a negative exponent before solving. The local call bypasses parsing to test a zero multiplicity in the core.

Original local call

```text
pf_core({1},[[1,−1]],{0},2,1)

"Error: Invalid denominator power"
```

External call · Reject a negative power

```text
partfrac2\list2mat(partfrac2\pfdsteps("1/(x-1)^-1"))

"Error: Invalid denominator power"
```

[Case index](#case-index)

### Page 1.12 · Checking equivalence

#### D131

**Combine two coefficient lists** · Archived · Exact

Original local call

```text
pf_pair({3,5},{1,2,−3})

{2,3,5,1,2,−3}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("(3x+5)/(x^2+2x-3)","2/(x-1)+1/(x+3)"))

"Correct"
```

#### D132

**Reject a zero denominator** · Archived · Exact

Original local call

```text
pf_pair({2},{0})

"Error: Zero denominator"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("2/(x-x)","0"))

"Original Error: Zero denominator"
```

#### D133

**Find a common factor** · Archived · Exact

Original local call

```text
pf_gcd({1,0,−1},{1,1})

{1,1}
```

External call

```text
partfrac2\c_denom("(x^2-1)/(x+1)")

"x-1"
```

#### D134

**Relatively prime factors** · Archived · Exact

Original local call

```text
pf_gcd({1,1},{1,−1})

{1}
```

External call

```text
partfrac2\c_denom("(x+1)/(x-1)")

"(x+1)/(x-1)"
```

#### D135

**Original coefficient vectors** · Archived · Exact

Original local call

```text
pf_input("(3x+5)/(x^2+2x-3)",3)

{2,3,5,1,2,−3}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("(3x+5)/(x^2+2x-3)","1/(x+3)+2/(x-1)"))

"Correct"
```

#### D136

**Equivalent after cancellation** · Archived · Exact

Original local call

```text
pf_compare({1,−1},{1,−1,0},{1},{1,0})

"Correct"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("(x-1)/(x*(x-1))","1/x"))

"Correct"
```

#### D137

**Different linear denominators** · Archived · Exact

Original local call

```text
pf_compare({1},{1,−1},{1},{1,1})

{"Incorrect",
 "Common denominator: x^2-1",
 "Expected numerator: x+1",
 "Your numerator: x-1",
 "Difference: 2"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("1/(x-1)","1/(x+1)"))

[["Incorrect"]
 ["Common denominator: x^2-1"]
 ["Expected numerator: x+1"]
 ["Your numerator: x-1"]
 ["Difference: 2"]]
```

[Case index](#case-index)

### Page 1.13 · Checking radicals

#### D138

**Root token and implicit product** · Archived · Exact

Original local call

```text
pf_scan("2√(2)(x+1)",1)

"2*√(2)*(x+1)"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("1/x","2√(2)(x+1)"))

[["Incorrect"]
 ["A square root did not cancel"]]
```

#### D139

**Rational scan rejects roots** · Archived · Exact

Original local call

```text
pf_scan("√(2)",0)

""
```

External call

```text
partfrac2\expand_("√(2)")

"Error: Invalid polynomial"
```

#### D140

**Multiply two roots** · Archived · Exact

Original local call

```text
pf_qop({1,0,1},{1,0,1},2,2)

{1,2,0}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("2/1","√(2)*√(2)"))

"Correct"
```

#### D141

**Expand a squared radical factor** · Archived · Variant

The scanner inserts an explicit unit multiplier before the root placeholder. The same coefficient pair appears while checking the conjugate sum.

Original local call

```text
pf_qpoly("(x-z)^2",2)

{3,1,0,2,−2,0}
```

External call · Square conjugate factors

```text
partfrac2\list2mat(partfrac2\pfdcheck("(2x^2+4)/1","(x-√(2))^2+(x+√(2))^2"))

"Correct"
```

#### D142

**Separate radical coefficients** · Archived · Exact

Original local call

```text
pf_radterm("1/(x-√(2))")

{"2","x/(x^2-2)","1/(x^2-2)"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("x/(x^2-2)","1/(x-√(2))"))

[["Incorrect"]
 ["A square root did not cancel"]]
```

#### D143

**Combine conjugates** · Archived · Exact

Original local call

```text
pf_surdcheck("1/(x-√(2))+1/(x+√(2))")

"2x/(x^2-2)"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("2x/(x^2-2)","1/(x-√(2))+1/(x+√(2))"))

"Correct"
```

#### D144

**Surviving root** · Archived · Exact

Original local call

```text
pf_surdcheck("√(2)/(x-1)")

"Uncancelled radical"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("1/x","√(2)/(x-1)"))

[["Incorrect"]
 ["A square root did not cancel"]]
```

#### D145

**Zero after simplifying a root** · Archived · Exact

Original local call

```text
pf_surdcheck("1/(x*(√(4)-2))")

"Error: Zero denominator"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("1/x","1/(x*(√(4)-2))"))

"Proposed Error: Zero denominator"
```

#### D146

**Nonpositive radicand** · Archived · Exact

Original local call

```text
pf_surdcheck("√(0)")

"Error: Use a positive integer under the root"
```

External call

```text
partfrac2\list2mat(partfrac2\pfdcheck("1/x","√(0)"))

"Proposed Error: Use a positive integer under the root"
```

[Case index](#case-index)

### Page 1.14 · Integration hints

#### D147

**Repeated linear power** · Archived · Exact

Original local call

```text
pf_hintline("3/(2x-1)^2","2x-1",2,2)

{"Term 3/(2x-1)^2","u=2x-1, du=2 dx","Power rule on u^(-2)"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("3/(2x-1)^2"))

[["Term 3/(2x-1)^2"]
 ["u=2x-1, du=2 dx"]
 ["Power rule on u^(-2)"]]
```

#### D148

**Constant term** · Archived · Exact

Original local call

```text
pf_hintpoly({5},0)

{"Simplify to 5","Use the constant rule"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("5/1"))

[["Simplify to 5"]
 ["Use the constant rule"]]
```

#### D149

**Derivative plus residual constant** · Archived · Exact

Original local call

```text
pf_hintquad("(x+2)/(x^2+4)",{1,0,4},1,1,2)

{"Term (x+2)/(x^2+4)",
 "u=x^2+4, u'=2x",
 "x+2=u'/2+2",
 "Use ln(u) for u'",
 "Remaining numerator 2",
 "Arctan pattern with t=x/2"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("(x+2)/(x^2+4)"))

[["Term (x+2)/(x^2+4)"]
 ["u=x^2+4, u'=2x"]
 ["x+2=u'/2+2"]
 ["Use ln(u) for u'"]
 ["Remaining numerator 2"]
 ["Arctan pattern with t=x/2"]]
```

#### D150

**Irrational scale** · Archived · Exact

Original local call

```text
pf_hintatan({1,0,8},1)

{"Arctan pattern with t=x/(2√(2))"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("1/(x^2+8)"))

[["Term 1/(x^2+8)"]
 ["Arctan pattern with t=x/(2√(2))"]]
```

#### D151

**Shifted cubic power** · Archived · Exact

Original local call

```text
pf_hintatan({1,2,2},3)

{"Complete the square",
 "x^2+2x+2=(x+1)^2+1",
 "Set t=x+1",
 "Then t=tan(theta)",
 "Reduce cos(theta)^4"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("1/(x^2+2x+2)^3"))

[["Term 1/(x^2+2x+2)^3"]
 ["Complete the square"]
 ["x^2+2x+2=(x+1)^2+1"]
 ["Set t=x+1"]
 ["Then t=tan(theta)"]
 ["Reduce cos(theta)^4"]]
```

#### D152

**Avoid arctan for real roots** · Archived · Related

The public hint selects logarithms for real roots before entering the arctangent routine. The local call exercises its fallback directly.

Original local call

```text
pf_hintatan({1,0,−2},1)

{"Use real linear factors"}
```

External call · Use logs for real roots

```text
partfrac2\list2mat(partfrac2\pfdhint("x/(x^2-2)"))

[["Term 1/(2(x-√(2)))"]
 ["u=x-√(2), du=dx"]
 ["Use ln|u|"]
 ["Term 1/(2(x+√(2)))"]
 ["u=x+√(2), du=dx"]
 ["Use ln|u|"]]
```

#### D153

**Exact conjugate hints** · Archived · Exact

Original local call

```text
pf_radshow("",{1,0,−2},1,[[1,0,0][0,1,1]],1,1)

{"Term √(2)/(4(x-√(2)))",
 "u=x-√(2), du=dx",
 "Use ln|u|",
 "Term -√(2)/(4(x+√(2)))",
 "u=x+√(2), du=dx",
 "Use ln|u|"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("1/(x^2-2)"))

[["Term √(2)/(4(x-√(2)))"]
 ["u=x-√(2), du=dx"]
 ["Use ln|u|"]
 ["Term -√(2)/(4(x+√(2)))"]
 ["u=x+√(2), du=dx"]
 ["Use ln|u|"]]
```

#### D154

**Show quotient and term** · Archived · Padded

Original local call

```text
pf_show({2},[[1,−1]],{1},[[1,5]],1)

{"Divide first. Quotient 2",
 "Use the constant rule",
 "Term 5/(x-1)",
 "u=x-1, du=dx",
 "Use ln|u|"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("(2x+3)/(x-1)"))

[["Divide first. Quotient 2"]
 ["Use the constant rule"]
 ["Term 5/(x-1)"]
 ["u=x-1, du=dx"]
 ["Use ln|u|"]]
```

#### D155

**No hint for a cancelled factor** · Archived · Padded

Original local call

```text
pf_show({},[[1,0][1,−1]],{1,1},[[1,0,1][0,1,0]],1)

{"Term 1/x","Use ln|x|"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("(x-1)/(x*(x-1))"))

[["Term 1/x"]
 ["Use ln|x|"]]
```

[Case index](#case-index)

### Page 1.15 · Division and zero numerators

#### D156

**Four distinct factors** · Archived · Padded

Original local call

```text
pf_matrix({1},[[1,0][1,1][1,−1][1,2]],{1,1,1,1},4,{1,2,−1,−2,0})

[[1,1,1,1,0]
 [2,1,3,0,0]
 [−1,−2,2,−1,0]
 [−2,0,0,0,1]]
```

External call

```text
partfrac2\pfd_("1/(x*(x+1)*(x-1)*(x+2))")

"-1/(2x) + 1/(2(x+1)) + 1/(6(x-1)) - 1/(6(x+2))"
```

#### D157

**Already reduced system for x cubed** · Archived · Exact

Original local call

```text
pf_input("(x^2+1)/x^3",0)

"1/x + 1/x^3"
```

External call

```text
partfrac2\pfd_("(x^2+1)/x^3")

"1/x + 1/x^3"
```

#### D158

**Cancel one of four factors** · Archived · Exact

Original local call

```text
pf_input("(x+1)/((x-1)(x+1)(x+2)(x+3))",0)

"1/(12(x-1)) - 1/(3(x+2)) + 1/(4(x+3))"
```

External call

```text
partfrac2\pfd_("(x+1)/((x-1)(x+1)(x+2)(x+3))")

"1/(12(x-1)) - 1/(3(x+2)) + 1/(4(x+3))"
```

#### D159

**Divide and keep the remainder** · Archived · Exact

Original local call

```text
pf_input("(x^4+x)/(x^2+1)",0)

{"x^2-1 + (x+1)/(x^2+1)","Warning: Improper fraction"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfd_("(x^4+x)/(x^2+1)"))

[["x^2-1 + (x+1)/(x^2+1)"]
 ["Warning: Improper fraction"]]
```

#### D160

**Zero over an unsplit cubic** · Archived · Exact

Original local call

```text
pf_input("0/(x^3+x+1)",0)

"0"
```

External call

```text
partfrac2\pfd_("0/(x^3+x+1)")

"0"
```

#### D161

**Zero has no unknowns** · Archived · Exact

Original local call

```text
pf_input("0/(x^3+x+1)",1)

"0"
```

External call

```text
partfrac2\pfdsetup("0/(x^3+x+1)")

"0"
```

#### D162

**Zero needs no linear system** · Archived · Exact

Original local call

```text
pf_input("0/(x^3+x+1)",2)

{"1. Zero numerator",
 "2. Answer 0"}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdsteps("0/(x^3+x+1)"))

[["1. Zero numerator"]
 ["2. Answer 0"]]
```

#### D163

**Zero has no integration terms** · Archived · Exact

Original local call

```text
pf_input("0/(x^3+x+1)",4)

{"Zero integrand. No terms to split."}
```

External call

```text
partfrac2\list2mat(partfrac2\pfdhint("0/(x^3+x+1)"))

[["Zero integrand. No terms to split."]]
```

[Case index](#case-index)

### Page 1.16 · Error handling

#### D164

**A later zero factor still fails** · Archived · Exact

Original local call

```text
pf_input("0/((x^3+x+1)*(x-x))",0)

"Error: Zero denominator"
```

External call

```text
partfrac2\pfd_("0/((x^3+x+1)*(x-x))")

"Error: Zero denominator"
```

#### D165

**Zero over undefined power** · Archived · Exact

Original local call

```text
pf_input("0/(0^0)",0)

"Error: Undefined zero power"
```

External call

```text
partfrac2\pfd_("0/(0^0)")

"Error: Undefined zero power"
```

#### D166

**Zero with a negative power** · Archived · Exact

Original local call

```text
pf_input("0/(x-1)^-2",0)

"Error: Invalid denominator power"
```

External call

```text
partfrac2\pfd_("0/(x-1)^-2")

"Error: Invalid denominator power"
```

#### D167

**Number instead of fraction text** · Archived · Exact

Original local call

```text
pf_input(5,0)

"Error: Enter a string"
```

External call

```text
partfrac2\pfd_(5)

"Error: Enter a string"
```

#### D168

**Missing quotes in expand_** · Archived · Direct

Original local call

```text
expand_(7)

"Error: Enter a string"
```

External call

```text
partfrac2\expand_(7)

"Error: Enter a string"
```

#### D169

**Missing quotes in factor_** · Archived · Direct

Original local call

```text
factor_(7)

"Error: Enter a string"
```

External call

```text
partfrac2\factor_(7)

"Error: Enter a string"
```

#### D170

**Missing quotes in c_denom** · Archived · Direct

Original local call

```text
c_denom(7)

"Error: Enter a string"
```

External call

```text
partfrac2\c_denom(7)

"Error: Enter a string"
```

#### D171

**Invalid leading coefficient** · Main page 1.9, test 15 · Variant

The public polynomial loses its leading zero during parsing. The local case checks what happens if a divisor still has a leading zero.

Original local call

```text
pf_take({1,2,1},{0,1})

{}
```

External call · Drop a zero leading coefficient

```text
partfrac2\factor_("0x^3+x^2+2x+1")

"(x+1)^2"
```

## Calculator display

Page **1.17** has this command ready to run. Press Enter on that page. This is a program, so the four printed lines appear in Calculator.

```text
partfrac2\displist(partfrac2\pfdcheck("1/x","2/x"))

Incorrect
Expected numerator: 1
Your numerator: 2
Difference: -1
```

[Case index](#case-index) · [Student guide](./README.md) · [Developer reference](./README.md#developer-reference)
