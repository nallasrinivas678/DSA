# Important Notes

## Canonical key pattern

A canonical key is a standard fingerprint: equivalent items produce exactly the same key, non-equivalent items produce different keys.

Design questions:

1. What makes two items equivalent?
2. What differences should be ignored?
3. How can the important information be represented in a fixed format?

Then: normalize first, hash second. Group or deduplicate by the key in a `Map`/`Set`.

Recognition signals: "group equivalent...", anagrams, same pattern, shifted versions, duplicate structures, "items are considered the same if...".

Gotchas:

- Key loses important information -> different items incorrectly merge.
- Key keeps irrelevant information -> equivalent items incorrectly split.
- Ambiguous serialization: `[1,11]` and `[11,1]` both become `"111"` without a separator. Use `"1#11"` and `"11#1"`.
- JavaScript `Map` identity: two different arrays with the same contents are different keys. Serialize to a string/number first.
- Insertion-order trap: a frequency `Map` for `"eat"` has order e,a,t; `"tea"` has t,e,a. Canonicalize order before making the key.
- Character-set assumption: `charCodeAt(0) - 97` only works for lowercase a-z.
- Only normalize case if the problem says case should be ignored.
- Sign/zero normalization for fractions, slopes, direction vectors.
- Include length when keys are based only on differences/patterns.
- Create a fresh count array per word; reusing it contaminates the next key.
- Equivalence must be transitive for grouping; otherwise consider union-find/graph.

## Group Anagrams: frequency count as canonical key

Anagrams have identical character frequencies; order does not matter. Frequency count removes order while preserving which characters exist and how many times each appears.

```js
function groupAnagrams(strs) {
  const groups = new Map();

  for (const word of strs) {
    const counts = new Array(26).fill(0);
    for (const ch of word) {
      counts[ch.charCodeAt(0) - 97]++;
    }
    const key = counts.join("#");
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(word);
  }

  return [...groups.values()];
}
```

The key is the bucket label; the value is the list of original words. Sorting each word also works as a key but costs O(k log k) per word; frequency counting is O(k) for lowercase English.

Other canonical-key problems: Valid Anagram, Find All Anagrams, Group Shifted Strings, Isomorphic Strings, Word Pattern, Find and Replace Pattern, Unique Morse Code Words, Equivalent Domino Pairs, Find Duplicate Subtrees, Max Points on a Line.

## Group Shifted Strings: modulo logic

Alphabet is a cycle of 26. Starting letter does not matter; gaps between consecutive letters do.

```js
const diff = (curr - prev + 26) % 26;
```

Modulo forces differences into 0..25. `"az"` diff is 25; `"ba"` diff is -1, and `(-1 + 26) % 26 = 25`. Same circular gap, same key.

Why it works: shifting every character by `s` gives `(curr + s) - (prev + s) = curr - prev`; the shift cancels, modulo handles wraparound past z.

```js
function shiftedKey(word) {
  const diffs = [];
  for (let i = 1; i < word.length; i++) {
    const curr = word.charCodeAt(i) - 97;
    const prev = word.charCodeAt(i - 1) - 97;
    diffs.push((curr - prev + 26) % 26);
  }
  return `${word.length}:${diffs.join(",")}`;
}
```

Include length so `""` and `"a"` do not collide. All single letters share key `"1:"`.

## Two Pointers gotchas

- Check equality before moving pointers. If sum is too big move right, else-if too small move left, else return. Checking equality last can skip the answer.
- Two Sum II answers are 1-indexed.
- Sorted order is what makes pointer moves provable: too small means only left can raise the sum; too big means only right can lower it.
- 3Sum: skip duplicates at the fixed index and at left/right after a hit; break early when `nums[i] > 0` after sorting.
- JavaScript default sort is lexicographic; use `nums.sort((a, b) => a - b)` for numbers.

## Dry-run exercises (canonical key)

1. Anagrams with duplicates: `["ab","ba","abc","cab","ab"]` -> `[["ab","ba","ab"],["abc","cab"]]`
2. Shifted strings: `["abc","bcd","az","ba","acef","bdfg"]` -> `[["abc","bcd"],["az","ba"],["acef","bdfg"]]`
3. Pattern encoding: `["egg","add","foo","bar","paper","title"]` -> `[["egg","add","foo"],["bar"],["paper","title"]]`
4. Domino pairs: `[[1,2],[2,1],[1,1],[1,2],[2,2]]` -> 3 equivalent pairs.
5. Direction vectors: `[[2,2],[3,3],[-1,-1],[2,4],[1,2],[0,5],[0,-2]]` -> groups by reduced direction `(1,1)`, `(1,2)`, `(0,1)`.

## Sliding Window pattern

Core problem: find/count/check **contiguous** subarrays or substrings satisfying a condition, without recomputing overlapping windows from scratch. Maintain a window `[left, right]` plus its state (sum, frequency map, distinct count, max frequency). Expand `right` and add the new element; shrink `left` and remove elements when validity breaks. Each index enters and leaves at most once, so O(n).

It works when validity is monotonic: expanding can break the condition in a predictable way and shrinking can restore it. It does not directly work for exact-sum subarrays with negative numbers (use prefix sum + hash map) or non-contiguous subsequences.

### Variations

1. **Fixed-size window (size k):** Maximum Average Subarray, Permutation in String, Find All Anagrams. Add right, remove `right - k`.
2. **Variable window, longest valid:** Longest Substring Without Repeating Characters, Longest Repeating Character Replacement, Fruit Into Baskets, Max Consecutive Ones III. Shrink while invalid, then update answer.
3. **Variable window, shortest valid:** Minimum Size Subarray Sum (positive numbers), Minimum Window Substring. While valid, update answer, then shrink.
4. **Counting windows:** subarrays with at most K distinct / sum <= K (non-negative). After making window valid, add `right - left + 1`. Exactly K = atMost(K) - atMost(K - 1).
5. **Frequency-match window:** need/have/formed counts for Permutation in String, Find All Anagrams, Minimum Window Substring.
6. **Monotonic deque window:** Sliding Window Maximum/Minimum. Deque stores indices in decreasing/increasing value order; front is the answer.
7. **Boundary cases:** exact sum with negatives -> prefix sum + hash map; window median -> two heaps / ordered multiset.

### Common template generalized from Longest Substring

Longest Substring Without Repeating Characters is the anchor example:

- **State:** `seen`, the set of characters currently in the window.
- **Expand:** move `right` and add `s[right]`.
- **Invalid condition:** the character being added is already in `seen` (duplicate).
- **Shrink:** remove `s[left]` and advance `left` until the duplicate is gone.
- **Update:** after shrinking, `[left, right]` is valid, so answer candidate is `right - left + 1`.

Canonical form (shrink-before-add version of the same logic):

```js
function lengthOfLongestSubstring(s) {
  const seen = new Set();
  let left = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    while (seen.has(s[right])) {
      seen.delete(s[left]);
      left++;
    }
    seen.add(s[right]);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

Generalize by replacing only four things: **state**, **add**, **remove**, and **invalid condition**. The pointer rhythm stays the same.

```js
function slidingWindow(arr) {
  let left = 0;
  let best = 0;
  const state = new Map(); // or sum, Set, zeros, maxFreq, formed, ...

  for (let right = 0; right < arr.length; right++) {
    // 1. EXPAND: add arr[right] to state
    addToState(arr[right]);

    // 2. SHRINK: restore validity
    while (isInvalid(state)) {
      removeFromState(arr[left]);
      left++;
    }

    // 3. UPDATE: window [left, right] is valid here
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

Concrete longest-valid version (at most `k` distinct):

```js
function longestValidWindow(arr, k) {
  let left = 0;
  let best = 0;
  const counts = new Map(); // window state

  for (let right = 0; right < arr.length; right++) {
    // 1. Add arr[right] to state
    counts.set(arr[right], (counts.get(arr[right]) || 0) + 1);

    // 2. Shrink while invalid (more than k distinct)
    while (counts.size > k) {
      const out = arr[left++];
      counts.set(out, counts.get(out) - 1);
      if (counts.get(out) === 0) counts.delete(out);
    }

    // 3. Window [left, right] is valid here
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

How each variation changes the template:

| Variation | State | Shrink condition | Answer update |
|---|---|---|---|
| Longest valid | counts / Set / zeros / maxFreq | while invalid | after shrink: `max(best, right-left+1)` |
| Shortest valid | sum / need-have-formed | while valid | before each shrink: `min(best, right-left+1)` |
| Counting at-most K | counts / sum | while invalid (> K) | after shrink: `count += right-left+1` |
| Fixed size k | sum / counts | remove `arr[right-k]` when `right >= k` | when window size == k |
| Frequency match | need / have / formed | depends: fixed k or shortest valid | when `formed == need.size` |

Gotchas:

- Add/remove must be symmetric: whatever expand adds, shrink must undo exactly.
- Delete zero counts from frequency maps, or `counts.size` (distinct count) stays wrong.
- Update timing is the variation: longest updates after shrinking to valid; shortest updates while still valid, before shrinking.
- `right - left + 1` is the window length; prefer it over `seen.size`/`counts.size`, which only equal length when all elements are unique.
- The template needs monotonic validity. Exact-sum with negatives breaks it: shrinking does not reliably restore validity, so use prefix sum + hash map.
- Each index enters and leaves once, so total work is O(n) even though there is a nested `while`.

### Longest Repeating Character Replacement

Apply the common template by defining validity. Keep the most frequent character in the window and replace everything else:

```text
replacements needed = windowLength - maxFrequency
valid when replacements needed <= k
```

- **State:** frequency counts + `maxFreq` (count of the most frequent character in the window).
- **Expand:** add `s[right]`, update its count and `maxFreq`.
- **Invalid:** `(right - left + 1) - maxFreq > k`.
- **Shrink:** remove `s[left]`, advance `left`, until valid.
- **Update:** after shrinking, `best = max(best, right - left + 1)`.

```js
function characterReplacement(s, k) {
  const counts = new Map();
  let left = 0;
  let maxFreq = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    counts.set(ch, (counts.get(ch) || 0) + 1);
    maxFreq = Math.max(maxFreq, counts.get(ch));

    while ((right - left + 1) - maxFreq > k) {
      const out = s[left];
      counts.set(out, counts.get(out) - 1);
      left++;
    }

    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

Example: `"AABABBA"`, `k = 1` -> 4 (`"AABA"`, replace the B). `"ABAB"`, `k = 2` -> 4.

Gotchas:

- Do not pick the target character upfront; `maxFreq` lets the window majority emerge dynamically.
- `maxFreq` is never decreased on shrink, intentionally. A stale high `maxFreq` can make the current window look valid when it strictly is not, but that window cannot beat a valid window already found, so `best` stays correct. It only grows when a genuinely larger frequency appears, the only time a longer answer becomes possible.
- O(n) time, O(alphabet) space.

### Best Time to Buy and Sell Stock

Simple window: `left` = cheapest buy day so far, `right` = sell day. Expand right; if `prices[right] < prices[left]`, reset `left = right`; otherwise profit is `prices[right] - prices[left]`. Invariant: `prices[left]` is the minimum price before the sell day. O(n) time, O(1) space. Decreasing prices return 0.

## Study method

Patterns first, not random problems. For each problem: struggle 15 minutes max, read the solution, close everything and re-solve from scratch, revisit on day 3 and day 7. Talk out loud: brute force, repeated work, invariant, complexity, edge cases.
