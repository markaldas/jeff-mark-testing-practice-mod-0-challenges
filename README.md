Warm-ups (loops & numbers)

tenToOneFifty
Console-log all numbers from 10 to 150 (inclusive).
Edge: make sure 150 prints.

multiplesOfFour
Log all positive multiples of 4 up to 120.
Example: 4, 8, 12, …, 120.

multiplesOfSevenOrEleven
Log numbers ≤ 200 that are multiples of 7 or 11.
Example: 7, 11, 14, 21, 22, …, 198.

countdownFrom(n)
Console-log from n down to 1. Ignore/return if n < 1.
Example: countdownFrom(5) → 5,4,3,2,1

sumRange(a, b)
Return the sum of all integers from a to b inclusive (works if a > b too).
Examples: sumRange(1, 5) → 15; sumRange(5, 1) → 15.

Basic math & conditionals

divide(a, b)
Return a / b. If b === 0, return Infinity (or null, your choice—document it).
Example: divide(10, 2) → 5

addOrQuadruple(x, y)
Return x + y, but if x === y, return four times their sum.
Examples: addOrQuadruple(3, 3) → 24; addOrQuadruple(2, 5) → 7.

isNonPositive(n)
Return true if n ≤ 0, else false.
Examples: isNonPositive(0) → true; isNonPositive(-3) → true; isNonPositive(2) → false.

rectangleArea(w, h)
Return the area. If any side ≤ 0, return 0.
Example: rectangleArea(5, 4) → 20.

inInclusiveRange(n, min, max)
Return true if n is in [min, max] inclusive.
Examples: inInclusiveRange(20, 20, 40) → true; inInclusiveRange(40, 20, 40) → true.

maxOfFour(a, b, c, d)
Return the largest of four values.
Example: maxOfFour(4, 9, 2, 9) → 9.

Arrays & iteration

evensTo(n)
Return an array of all even numbers from 2 up to n inclusive.
Example: evensTo(10) → [2,4,6,8,10].

countMultiples(arr, k)
Return how many numbers in arr are multiples of k.
Example: countMultiples([3, 6, 8, 9, 12], 3) → 4.

productExceptSelf(arr)
Return a new array where each index is the product of all other elements (no division).
Example: [1,2,3,4] → [24,12,8,6].
Edge: zeros.

uniqueSorted(arr)
Return a sorted ascending array with duplicates removed (numbers only).
Example: [3,1,2,3,2] → [1,2,3].

Strings

firstLastSwap(str)
Swap first and last chars; if length < 2, return unchanged.
Examples: "code"→"eodc", "a"→"a", ""→"".

titleCase(sentence)
Return the sentence with each word capitalized (keep internal punctuation).
Example: "hello world!" → "Hello World!"

countVowels(str)
Return the number of vowels (a,e,i,o,u) in the string, case-insensitive.
Example: "HEllo" → 2.

rotN(str, n)
Shift each letter forward by n in the alphabet (wrap), preserve case; leave non-letters as-is.
Example: rotN("Abz-9", 2) → "Cdb-9".

camelToSnake(str)
Convert camelCase to snake_case.
Example: "helloWorldAgain" → "hello_world_again".

Dates & time (Bonus-lite)

printISOTime()
Print current time in 24h HH:MM:SS (from new Date()).
Example: "08:05:09".
Edge: zero-pad.

isLeapYearGregorian(year)
Return true/false using Gregorian rules (divisible by 4, but centuries must be divisible by 400).
Examples: 2000→true; 1900→false; 2020→true; 1999→false.

Files/strings practicals

getExtension(filename)
Return the extension including the dot; if none, return empty string.
Examples: "hello.txt"→".txt"; "archive.tar.gz"→".gz"; "README"→"".

absoluteTen(n)
Return |n - 10|; if n > 10, return double that absolute difference.
Examples: 7→3; 15→10 (because |15-10|=5, doubled=10).

mirrorEnds(str)
Return a new string where the first half appears at the end (mirrored) if length is even; if odd, keep middle char.
Examples: "abcd"→"abdc"; "abcde"→"abced".

Geometry & numbers

triangleType(a, b, c)
Return "equilateral" / "isosceles" / "scalene" or "invalid" if sides can’t form a triangle.
Edge: triangle inequality.

sumOfMultiples(limit, a, b)
Return the sum of all numbers < limit that are multiples of a or b (classic FizzBuzz sum).
Example: sumOfMultiples(10, 3, 5) → 23 (3+5+6+9).

clamp(n, min, max)
Return n constrained to [min, max].
Example: clamp(15, 0, 10) → 10.

Higher-order & objects

mapAndFilter(arr, mapFn, predFn)
Return arr.map(mapFn).filter(predFn) but implement the loop logic yourself (no built-ins).
Example: with mapFn: x=>x*x, predFn: x=>x%2===0, input [1,2,3,4] → [4,16].

groupBy(arr, keyFn)
Return an object mapping keyFn(item) → array of items.
Example: groupBy(["ant","bear","cat","boa"], s=>s.length) → {3:["ant","cat"],4:["bear","boa"]}.

Bonus (stretch yourself)

formatCurrency(n)
Return a USD string with commas and 2 decimals, e.g., 1234567.5 → "1,234,567.50".
No Intl.NumberFormat; do it by hand.

parseQuery(queryString)
Turn "name=mark&role=admin&role=owner" into { name:"mark", role:["admin","owner"] }.
Handle decoding (%20 → space).

validatePassword(str)
Return true if it has ≥8 chars, at least one lowercase, uppercase, digit, and special char from !@#$%^&*.
Do with regex and without regex.

debounce(fn, delayMs)** (conceptual)
Implement a debounced function (use setTimeout).
Test by logging calls.

once(fn)
Return a function that calls fn only on the first invocation and returns the first result thereafter.

memoize(fn)
Cache results based on JSON-stringified args.
Example: memoize(expensiveFib)(40) should be much faster on repeated calls.

flatten(arr)
Flatten nested arrays to a single level (any depth).
Example: [1,[2,[3,[4]]]] → [1,2,3,4].

deepEqual(a, b)
Return true if two values are deeply equal (arrays/objects/primitives).
Ignore functions and prototypes.

asyncWait(ms)** and retry(fn, attempts)**
asyncWait returns a Promise that resolves after ms.
retry calls async fn up to attempts times with exponential backoff.

EventEmitter class
Implement on(event, handler), off(event, handler), emit(event, ...args).