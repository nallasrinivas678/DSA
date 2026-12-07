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

## Study method

Patterns first, not random problems. For each problem: struggle 15 minutes max, read the solution, close everything and re-solve from scratch, revisit on day 3 and day 7. Talk out loud: brute force, repeated work, invariant, complexity, edge cases.
