# Logic & Number Problems — Drill Bank

Warm-up problems: read the **Task**, cover the rest, say the **Say first** part aloud, type the TypeScript, then the Java, then check edge cases. TypeScript is first; Java snippets are `static` methods inside any class (imports shown where needed). Every "You see" is a hand-traced result, not a recorded run.

## Problems

### 1. FizzBuzz (configurable)

**Task:** Print 1..n; multiples of 3 give "Fizz", of 5 give "Buzz", of both "FizzBuzz". Then: make the divisors and words configurable. Example: n=5 gives 1, 2, Fizz, 4, Buzz.

**Say first:** Ask: 1-based? Return a list or print? Are the rules ordered (matters for "FizzBuzz" vs "BuzzFizz")? Approach: per number, append each matching word to a string, fall back to the number if the string is empty — no nested if/else, so a new rule is one more entry. O(n * rules).

**TypeScript**
```typescript
function fizzBuzz(
  n: number,
  rules: Array<[number, string]> = [[3, 'Fizz'], [5, 'Buzz']],
): string[] {
  const out: string[] = [];
  for (let i = 1; i <= n; i++) {
    let s = '';
    for (const [divisor, word] of rules) {
      if (i % divisor === 0) s += word;
    }
    out.push(s || String(i));
  }
  return out;
}
```
**Does:** builds the answer per number from the rule list. **You see:** `fizzBuzz(5)` gives `['1','2','Fizz','4','Buzz']`; at i=15 both rules match and the entry is `'FizzBuzz'`.

**Java**
```java
import java.util.*;

static List<String> fizzBuzz(int n, Map<Integer, String> rules) {
    List<String> out = new ArrayList<>();
    for (int i = 1; i <= n; i++) {
        StringBuilder s = new StringBuilder();
        for (Map.Entry<Integer, String> e : rules.entrySet()) {
            if (i % e.getKey() == 0) s.append(e.getValue());
        }
        out.add(s.length() == 0 ? String.valueOf(i) : s.toString());
    }
    return out;
}
// Map<Integer,String> rules = new LinkedHashMap<>();  // LinkedHashMap keeps rule order
// rules.put(3, "Fizz"); rules.put(5, "Buzz");
```
**Does:** same logic; `LinkedHashMap` keeps the word order stable. **You see:** `fizzBuzz(15, rules)` ends with `..., 13, 14, FizzBuzz]`, and index 2 (i=3) is `Fizz`.

**Edge cases:** n = 0 gives an empty list; divisor 0 throws `ArithmeticException` in Java (TS gives `NaN`, never matches) — validate it.

**What they check / common mistakes:** the nested `if (i%15==0) ... else if` version works but does not survive the twist. Checking `%3 && %5` before the single cases is the usual ordering bug.

### 2. Check if a number is prime

**Task:** Return true if n is prime. `isPrime(7)` true, `isPrime(9)` false.

**Say first:** Ask: range of n? Negative or 0/1? Approach: n < 2 is not prime, then test divisors from 2 while `i*i <= n` — a factor above sqrt(n) has a partner below it. O(sqrt n) time, O(1) space.

**TypeScript**
```typescript
function isPrime(n: number): boolean {
  if (!Number.isInteger(n) || n < 2) return false;
  for (let i = 2; i * i <= n; i++) {
    if (n % i === 0) return false;
  }
  return true;
}
```
**Does:** trial division up to the square root. **You see:** `isPrime(9)`: i=2 no, i=3 `9 % 3 === 0` so false; `isPrime(7)`: i=2 no, i=3 gives 9 > 7 so the loop stops and returns true.

**Java**
```java
static boolean isPrime(int n) {
    if (n < 2) return false;
    for (long i = 2; i * i <= n; i++) {   // long: i*i must not overflow int
        if (n % i == 0) return false;
    }
    return true;
}
```
**Does:** same, with `long i`. **You see:** `isPrime(Integer.MAX_VALUE)` returns true (it is the prime 2^31-1); the loop ends at i=46341 because 46341*46341 = 2147488281 > n.

**Edge cases:** 0, 1, negatives (false), 2 (true, the only even prime), a perfect square like 49 (i reaches 7 because `<=`).

**What they check / common mistakes:** looping to n instead of sqrt(n). In Java the `int i*i` overflows for n near `Integer.MAX_VALUE` and goes negative, so the loop keeps running — use `long` (bug fixed from the old note). Use `i*i <= n`, not `i <= Math.sqrt(n)`.

### 3. Factorial

**Task:** Return n!. `factorial(5)` is 120, `factorial(0)` is 1.

**Say first:** Ask: max n? What should happen on negative input and on overflow? Approach: iterative product (no stack overflow); mention recursion is cleaner but deep n risks StackOverflowError. O(n). Overflow: Java `long` holds up to 20!, TS `number` is exact only below 2^53 (18!), so use `bigint` or `BigInteger`.

**TypeScript**
```typescript
function factorial(n: number): bigint {   // BigInt literals need target ES2020+
  if (!Number.isInteger(n) || n < 0) {
    throw new RangeError('n must be a non-negative integer');
  }
  let result = 1n;
  for (let i = 2n; i <= BigInt(n); i++) result *= i;
  return result;
}
```
**Does:** multiplies 2..n using `bigint`, so no precision loss. **You see:** `factorial(5)` gives `120n`; `factorial(0)` skips the loop and gives `1n`; `factorial(-1)` throws `RangeError`.

**Java**
```java
static long factorial(int n) {
    if (n < 0) throw new IllegalArgumentException("n must be >= 0");
    long r = 1;
    for (int i = 2; i <= n; i++) {
        r = Math.multiplyExact(r, (long) i);   // throws instead of wrapping silently
    }
    return r;
}
```
**Does:** iterative product with overflow detection. **You see:** `factorial(5)` is 120; `factorial(20)` is 2432902008176640000; `factorial(21)` throws `ArithmeticException: long overflow` instead of returning a wrong number.

**Edge cases:** 0! = 1, 1! = 1, negative input, the first n that overflows (21 for `long`).

**What they check / common mistakes:** silent overflow with plain `r *= i`; returning 0 for 0! because the product starts at 0; naming `BigInteger`/`bigint` unprompted.

### 4. Fibonacci

**Task:** Return the nth Fibonacci number (0, 1, 1, 2, 3, 5...). `fib(5)` is 5.

**Say first:** Ask: is F(0)=0 and F(1)=1? Max n? Approach: iterate with two variables, O(n) time, O(1) space. Naive recursion is O(2^n) because it recomputes subproblems; if they want recursion, add memoisation (O(n)).

**TypeScript**
```typescript
function fib(n: number): number {
  if (n < 2) return n;
  let a = 0;
  let b = 1;
  for (let i = 2; i <= n; i++) {
    [a, b] = [b, a + b];
  }
  return b;
}
```
**Does:** rolls two values forward n-1 times. **You see:** `fib(5)`: after i=2 (a=1,b=1), i=3 (1,2), i=4 (2,3), i=5 (3,5) it returns 5; `fib(0)` is 0, `fib(1)` is 1.

**Java**
```java
static long fib(int n) {
    if (n < 2) return n;
    long a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        long t = a + b;
        a = b;
        b = t;
    }
    return b;
}
```
**Does:** same rolling pair. **You see:** `fib(5)` is 5; `fib(10)` is 55; `fib(92)` is the last value that fits a `long`.

**Edge cases:** n = 0 and 1; negative n (reject); large n — TS `number` loses exactness after fib(78), Java `long` overflows after fib(92); say "bigint / BigInteger".

**What they check / common mistakes:** defending iterative over recursive with the complexity numbers; off-by-one returning `a` instead of `b`; starting the loop at 1 instead of 2.

### 5. Reverse an integer

**Task:** Reverse the digits of an integer. 123 gives 321, -120 gives -21; return 0 if the result does not fit in 32 bits.

**Say first:** Ask: negatives? Trailing zeros? What to return on overflow? Approach: peel the last digit with `% 10`, push it with `r*10 + digit`, drop it with integer division. O(digits). Do the arithmetic in a wider type, then range-check.

**TypeScript**
```typescript
function reverse(n: number): number {
  const sign = n < 0 ? -1 : 1;
  let x = Math.abs(n);
  let r = 0;
  while (x > 0) {
    r = r * 10 + (x % 10);
    x = Math.floor(x / 10);
  }
  const result = sign * r;
  return result > 2 ** 31 - 1 || result < -(2 ** 31) ? 0 : result;
}
```
**Does:** reverses the magnitude, restores the sign, range-checks. **You see:** `reverse(-120)`: x=120 gives r=0, then 2, then 21, so `-21`; `reverse(1534236469)` reverses to 9646324351 which is above 2^31-1, so `0`.

**Java**
```java
static int reverse(int n) {
    long r = 0;                      // long: 10 digits can't overflow it
    while (n != 0) {
        r = r * 10 + n % 10;         // n % 10 keeps the sign for negatives
        n /= 10;
    }
    return (r > Integer.MAX_VALUE || r < Integer.MIN_VALUE) ? 0 : (int) r;
}
```
**Does:** accumulates in `long`, narrows only if it fits. **You see:** `reverse(123)` is 321; `reverse(-120)`: digits 0, -2, -1 give 0, -2, -21 so -21; `reverse(1534236469)` is 0.

**Edge cases:** 0, negatives, trailing zeros (120 gives 21), `Integer.MIN_VALUE` (no `Math.abs` here, so no trap), overflow.

**What they check / common mistakes:** the old version accumulated in `int` and overflowed silently — that is the bug to name. `Math.abs(Integer.MIN_VALUE)` stays negative. In TS, `x /= 10` leaves fractions; use `Math.floor`/`Math.trunc`.

### 6. Palindrome number (no string conversion)

**Task:** Is an integer a palindrome without converting it to a string? 121 true, -121 false, 10 false.

**Say first:** Ask: negatives? Approach: negatives and numbers ending in 0 (except 0) are not palindromes; otherwise reverse only the second half and compare with the first half — avoids overflow and does half the work. O(digits).

**TypeScript**
```typescript
function isPalindrome(x: number): boolean {
  if (x < 0 || (x % 10 === 0 && x !== 0)) return false;
  let rev = 0;
  while (x > rev) {
    rev = rev * 10 + (x % 10);
    x = Math.floor(x / 10);
  }
  return x === rev || x === Math.floor(rev / 10);   // second test drops the middle digit
}
```
**Does:** moves digits from x to rev until rev catches up. **You see:** `121`: rev=1,x=12 then rev=12,x=1; `x === floor(12/10)` so true. `1221` ends rev=12,x=12 so true. `12`: rev=2,x=1; no match so false.

**Java**
```java
static boolean isPalindrome(int x) {
    if (x < 0 || (x % 10 == 0 && x != 0)) return false;
    int rev = 0;
    while (x > rev) {
        rev = rev * 10 + x % 10;
        x /= 10;
    }
    return x == rev || x == rev / 10;
}
```
**Does:** same half-reverse (it cannot overflow because rev never exceeds the original). **You see:** `isPalindrome(121)` true, `isPalindrome(10)` false, `isPalindrome(0)` true.

**Edge cases:** 0 (true), single digits (true), negatives, multiples of 10, even vs odd digit count.

**What they check / common mistakes:** forgetting the trailing-zero case (10 would reverse to 1 and wrongly match); the full-reverse version works but can overflow on large ints.

### 7. Sum and count of digits

**Task:** Return the sum of the digits and the number of digits of an integer. -1234 gives sum 10, count 4.

**Say first:** Ask: negatives? Is 0 one digit? Approach: work on the absolute value, peel digits with `% 10` and `/ 10`. O(digits).

**TypeScript**
```typescript
function digitSum(n: number): number {
  let x = Math.abs(Math.trunc(n));
  let sum = 0;
  while (x > 0) {
    sum += x % 10;
    x = Math.floor(x / 10);
  }
  return sum;
}

function digitCount(n: number): number {
  let x = Math.abs(Math.trunc(n));
  let count = 1;                    // 0 has one digit
  while (x >= 10) {
    x = Math.floor(x / 10);
    count++;
  }
  return count;
}
```
**Does:** sums and counts digits of the magnitude. **You see:** `digitSum(-1234)`: 4, 7, 9, 10 so 10; `digitCount(0)` is 1; `digitCount(999)` is 3.

**Java**
```java
static int digitSum(int n) {
    long x = Math.abs((long) n);     // widen first: Math.abs(Integer.MIN_VALUE) is still negative
    int sum = 0;
    while (x > 0) {
        sum += (int) (x % 10);
        x /= 10;
    }
    return sum;
}

static int digitCount(int n) {
    long x = Math.abs((long) n);
    int count = 1;
    while (x >= 10) {
        x /= 10;
        count++;
    }
    return count;
}
```
**Does:** same with a widened copy of n. **You see:** `digitSum(-1234)` is 10; `digitSum(Integer.MIN_VALUE)` is 2+1+4+7+4+8+3+6+4+8 = 47 (the old `Math.abs(n)` on an `int` returned 0 here).

**Edge cases:** 0 (sum 0, count 1), negatives, `Integer.MIN_VALUE`.

**What they check / common mistakes:** `while (n > 0)` on a negative input returns 0; counting 0 as zero digits.

### 8. Armstrong number

**Task:** Is n an Armstrong number — equal to the sum of its digits each raised to the number of digits? 153 = 1^3 + 5^3 + 3^3 is true, 154 is false.

**Say first:** Ask: only 3-digit numbers, or any length? Approach: count digits k, peel digits, add digit^k, compare to n. Do not hard-code the exponent 3. O(digits * k).

**TypeScript**
```typescript
function isArmstrong(n: number): boolean {
  if (!Number.isInteger(n) || n < 0) return false;
  const k = String(n).length;
  let sum = 0;
  let x = n;
  while (x > 0) {
    sum += (x % 10) ** k;
    x = Math.floor(x / 10);
  }
  return sum === n;
}
```
**Does:** sums each digit to the power of the digit count. **You see:** `isArmstrong(153)`: 27 + 125 + 1 = 153 so true; `isArmstrong(154)`: 64 + 125 + 1 = 190 so false; `isArmstrong(9)` true (9^1).

**Java**
```java
static boolean isArmstrong(int n) {
    if (n < 0) return false;
    int k = String.valueOf(n).length();
    long sum = 0;
    for (int x = n; x > 0; x /= 10) {
        sum += power(x % 10, k);
    }
    return sum == n;
}

static long power(int base, int exp) {      // integer loop: Math.pow returns a double
    long r = 1;
    for (int i = 0; i < exp; i++) r *= base;
    return r;
}
```
**Does:** same, with an exact integer power. **You see:** `isArmstrong(153)` true; `isArmstrong(9474)` true (4 digits: 6561 + 256 + 2401 + 256 = 9474); `isArmstrong(100)` false.

**Edge cases:** 0 (true by definition here), single digits (all true), numbers with different digit counts.

**What they check / common mistakes:** fixing the exponent at 3; calling `Math.pow` and comparing a double to an int; mutating `n` before the final comparison.

### 9. GCD and LCM (Euclid)

**Task:** Return the greatest common divisor of two integers, then the LCM. `gcd(12, 18)` is 6, `lcm(4, 6)` is 12.

**Say first:** Ask: negatives? Zero? Approach: Euclid — replace (a, b) with (b, a % b) until b is 0; the answer is a. O(log min(a,b)). LCM = a / gcd * b (divide first to limit overflow).

**TypeScript**
```typescript
function gcd(a: number, b: number): number {
  a = Math.abs(a);
  b = Math.abs(b);
  while (b !== 0) {
    [a, b] = [b, a % b];
  }
  return a;
}

function lcm(a: number, b: number): number {
  if (a === 0 || b === 0) return 0;
  return Math.abs((a / gcd(a, b)) * b);
}
```
**Does:** Euclid loop plus LCM. **You see:** `gcd(12, 18)`: (18,12), (12,6), (6,0) so 6; `gcd(0, 5)` is 5; `lcm(4, 6)` is 4/2*6 = 12.

**Java**
```java
static int gcd(int a, int b) {
    a = Math.abs(a);
    b = Math.abs(b);
    while (b != 0) {
        int t = b;
        b = a % b;
        a = t;
    }
    return a;
}

static long lcm(int a, int b) {
    if (a == 0 || b == 0) return 0;
    return Math.abs((long) a / gcd(a, b) * b);
}
```
**Does:** same. **You see:** `gcd(12, 18)`: a=12,b=18 gives (18,12), (12,6), (6,0) so 6; `lcm(4, 6)` is 12; `gcd(7, 0)` is 7.

**Edge cases:** one argument 0, both 0 (gcd 0), negatives, `Integer.MIN_VALUE` (its `Math.abs` stays negative — mention, don't solve).

**What they check / common mistakes:** the old recursive snippet in this note was wrong (`gcd(a, b % a == 0 ? 0 : b % a)` does not implement Euclid). The correct recursion is `b == 0 ? a : gcd(b, a % b)`. Multiplying before dividing in LCM overflows early.

### 10. Count vowels/consonants, swap case

**Task:** Count vowels and consonants in a string, and swap the case of every letter. `"Hello, World"` has 3 vowels and 7 consonants; `swapCase("aB1")` is `"Ab1"`.

**Say first:** Ask: only English letters? Is "y" a vowel? What about spaces and digits (ignored)? Approach: one pass, lower-case once, check `a..z` first, then membership in "aeiou". O(n).

**TypeScript**
```typescript
function countVowelsConsonants(s: string): { vowels: number; consonants: number } {
  let vowels = 0;
  let consonants = 0;
  for (const ch of s.toLowerCase()) {
    if (ch >= 'a' && ch <= 'z') {
      if ('aeiou'.includes(ch)) vowels++;
      else consonants++;
    }
  }
  return { vowels, consonants };
}

function swapCase(s: string): string {
  let out = '';
  for (const ch of s) {
    const upper = ch.toUpperCase();
    out += ch === upper ? ch.toLowerCase() : upper;
  }
  return out;
}
```
**Does:** counts letters by class; flips each letter's case and leaves other characters alone. **You see:** `countVowelsConsonants('Hello, World')` gives `{ vowels: 3, consonants: 7 }`; `swapCase('aB1')`: a gives A, B gives b, 1 stays, so `'Ab1'`.

**Java**
```java
static int[] countVowelsConsonants(String s) {
    int vowels = 0, consonants = 0;
    for (char ch : s.toLowerCase().toCharArray()) {
        if (ch >= 'a' && ch <= 'z') {
            if ("aeiou".indexOf(ch) >= 0) vowels++;
            else consonants++;
        }
    }
    return new int[] { vowels, consonants };
}

static String swapCase(String s) {
    StringBuilder sb = new StringBuilder();
    for (char ch : s.toCharArray()) {
        if (Character.isUpperCase(ch)) sb.append(Character.toLowerCase(ch));
        else if (Character.isLowerCase(ch)) sb.append(Character.toUpperCase(ch));
        else sb.append(ch);
    }
    return sb.toString();
}
```
**Does:** same logic with `char` checks. **You see:** `countVowelsConsonants("Hello, World")` is `{3, 7}`; `swapCase("aB1")` is `"Ab1"`.

**Edge cases:** empty string (0, 0), all non-letters, mixed case, punctuation.

**What they check / common mistakes:** counting spaces/digits as consonants (the "not a vowel" shortcut); forgetting `toLowerCase`, so "E" is missed; `+=` on a String in a Java loop instead of `StringBuilder`.

## Number gotchas to say aloud

| Gotcha | The catch |
|--------|-----------|
| Integer overflow | Java `int` maxes at about 2.1B and wraps silently; use `long`, `Math.multiplyExact`, or `BigInteger`. TS `number` is exact only to 2^53; use `bigint`. |
| Integer division | Java `5 / 2 == 2`; cast first: `(double) 5 / 2 == 2.5`. TS `5 / 2 === 2.5`, so use `Math.floor`/`Math.trunc`. |
| Modulo of negatives | `-7 % 3` is `-1` in both Java and TS (sign follows the dividend); `Math.floorMod(-7, 3)` gives 2 in Java. |
| Loop bound | `i * i <= n` beats `i <= Math.sqrt(n)` (no floating point); widen to `long` in Java. |
| Off-by-one | `<` vs `<=`: trace the first and last iteration by hand. |
| Recursion depth | Deep recursion gives StackOverflowError (Java) or RangeError (JS); prefer a loop. |

## Drill order

Redo these three first, cold, TypeScript then Java:
1. **#1 FizzBuzz (configurable)** — the filter problem; the twist is the real test.
2. **#2 Prime** — sqrt bound plus the `int` overflow trap.
3. **#5 Reverse an integer** — negatives, trailing zeros and overflow in one problem.
