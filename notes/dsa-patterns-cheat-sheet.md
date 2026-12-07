# FAANG FAQ Patterns Cheat Sheet

**Senior Software Engineer • JavaScript**



Gotchas, core logic, and *why* the optimal approach works - for every major pattern. A revision sheet, not a solution bank: no full solutions to memorise, just the invariant to hold in your head and the trap that costs the round.

`All templates in JavaScript` `Deep dives: Linked Lists / Trees / Graphs` `Brute force first, always`

> **Why it works:**
>
> **The Alvin-style method - use it on every problem.**
>
> 1. **Draw the structure.** Boxes and arrows for lists/trees/graphs; a number line for arrays. Do not code what you cannot draw.
>
> 2. **Say the brute force out loud.** Interviewers reward hearing it - and it sets the baseline.
>
> 3. **Name the repeated work.** "I re-scan the same window / re-walk the same subtree / re-check the same pair." The optimal pattern is exactly the thing that deletes that repetition.
>
> 4. **State the invariant before you code.** One sentence: what is always true at the top of the loop / entry to the recursive call.
>
> 5. **Code, then dry-run the smallest edge case by hand.**

### How to use this sheet with what you already pay for

**Structy (intuition)**

First pass on linked lists, trees and graphs. Visualise traversal order and the call stack until the shape feels obvious. Then close it and re-derive.

**NeetCode Pro (volume)**

Use the FAQ lists at the end of each pattern, in order. Do the easy anchor first, then the two mediums that actually get asked, then one hard variant.

**Hello Interview (pressure)**

Timed mocks and system design. Use it after a pattern feels easy untimed - speed under pressure is a separate skill.

### How each pattern page is laid out

**Signals** = how you recognise it in 30 seconds. **Core logic** = the invariant. **Why optimal** = the repeated work it removes. **Template** = the smallest JS skeleton worth memorising. **Gotchas** = where candidates actually lose marks. **FAQ** = practice in order.

> **New in this update - Warm-ups before every FAQ list.** Each pattern now has a gold **Easy / brainstorming warm-ups** page right after it: 2-4 tiny problems that teach the pattern's first move. Do them untimed, by hand first. Trees and Graphs get extra toolkit pages: reusable traversal code, adjacency-list building, grid neighbours, and where that same code reappears in FAQ problems. If a FAQ problem feels hard, drop back one warm-up - the missing move is almost always there.

Companion to your Two Pointers cheat sheet and the interview prep guide. Complexity is stated as time / space for the template as written. **Visual companions:** each pattern page now includes a "Visualize - Byte Sized Algorithms" box with linked lessons to watch the pattern move - some lessons may require Byte Sized Algorithms access.

## Pick the pattern in 30 seconds

Ask two questions: **What shape is the input?** and **What shape is the question?** The pair almost always names the pattern.

| If you see... | Try first | Tell-tale phrase / clue |
| --- | --- | --- |
| Unsorted array, pair / duplicate / frequency question | **Hash map / set** | "Have I seen the complement before?" |
| Sorted array, pair sum, palindromes, in-place dedupe | **Two pointers** | Sorting already done for you - do not waste it |
| Contiguous subarray / substring, longest / shortest / at most K | **Sliding window** | The word "contiguous" is the giveaway |
| Matching brackets, "previous smaller/greater", undo, evaluate expression | **Stack / monotonic stack** | Nearest greater/smaller on either side |
| Sorted input + "find first/last", or answer itself is searchable | **Binary search on answer** | "Minimum capacity / speed / days to..." |
| Reorder, reverse, merge, cycle, middle, nth from end | **Linked list: dummy + fast/slow** | No random access - pointers are all you have |
| Tree: path, depth, subtree property, LCA | **DFS (return value up)** | "What does each subtree tell its parent?" |
| Tree/graph: levels, shortest steps in unweighted graph | **BFS with a queue** | Level = distance. First visit = shortest |
| K largest/smallest, top K, merge K, running median | **Heap** | You only need the extreme, not a full sort |
| "All combinations / permutations / subsets", build a path | **Backtracking** | Choose, explore, undo the choice |
| Grid / connections / prerequisites / cheapest route | **Graph: DFS, BFS, topo, union-find, Dijkstra** | Model nodes + edges first, algorithm second |
| Optimal value built from smaller subproblems, counting ways | **Dynamic programming** | Same subproblem solved many times over |
| Intervals that overlap, merge, insert, rooms needed | **Sort by start + sweep** | Sorting makes overlaps neighbours |

> **Watch out:**
>
> **The 2-minute rule.** If you have named no pattern after 2 minutes, fall back: state the brute force, code it cleanly, then ask "what am I recomputing?" A working brute force plus a clear optimisation idea beats a half-finished optimal attempt.

### Complexity anchors - say these without hesitating

Hash lookup O(1) average • Sorting O(n log n) • Binary search O(log n) • Heap push/pop O(log n), peek O(1) • BFS/DFS on graph O(V + E) • Backtracking is exponential by nature - prune, do not apologise • Two pointers / sliding window O(n) only if each pointer moves in one direction overall.

## 1. Arrays & Hashing - trade space to delete the inner loop

> Visualize - Byte Sized Algorithms
>
> **Hash Tables** - [Open lesson](https://bytesizedalgorithms.com/?lesson=hash-tables&step=1)
>
> **Sets & Maps** - [Open lesson](https://bytesizedalgorithms.com/?lesson=sets-and-maps&step=1)
>
> **Arrays** - [Open lesson](https://bytesizedalgorithms.com/?lesson=arrays&step=1)

**Signals:** duplicates, frequencies, anagrams, pair that sums to target, "first non-repeating", grouping by a key.

**Core logic / invariant:** As you scan left to right, the map holds everything you have *already seen*, in exactly the form the question needs (count, index, or canonical key). For Two Sum the stored form is the value; you look up the *complement* `target - x`, not x itself.

> **Why it works:**
>
> **Why optimal:** Brute force checks every pair - O(n^2). A hash map turns "search the past" from a scan into an O(1) lookup, so one pass suffices: O(n) time for O(n) space. There is no O(n) time / O(1) space pair-finder on unsorted data - say so if pushed; sorting + two pointers is the space-saving alternative at O(n log n).

```js
const seen = new Map(); // value -> index
for (let i = 0; i < nums.length; i++) {
  const need = target - nums[i];
  if (seen.has(need)) return [seen.get(need), i];
  seen.set(nums[i], i); // set AFTER lookup: never pair an element with itself
}
```

### Gotchas

- **Set after you check** in Two Sum, or an element can match itself when target = 2x.
- Anagrams: counting array of 26 works only for lowercase a-z. For general strings, sort the string or build a frequency map - and say which assumption you made.
- JS objects coerce keys to strings: `obj[1]` and `obj['1']` collide. Use `Map` when keys are numbers or mixed.
- `Map` preserves insertion order; plain objects order integer-like keys numerically. Matters for "first" questions.
- Longest Consecutive Sequence is O(n) only because you start counting *only at sequence starts* (x where x-1 is absent). Starting everywhere degrades to O(n^2).

**Complexity:** O(n) time / O(n) space for the template.

**FAQ in order:** 1. Contains Duplicate 2. Valid Anagram 3. Two Sum 4. Group Anagrams 5. Top K Frequent Elements (bucket or heap) 6. Product of Array Except Self (prefix/suffix, no division) 7. Longest Consecutive Sequence 8. Encode/Decode Strings

Easy / brainstorming warm-ups

## 1W. Arrays & Hashing - warm-ups

Goal: make "store what you have seen" automatic before Two Sum asks you to store it with a purpose.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Count frequencies** - given [1,2,2,3,1], return a map of value to count. | `map.set(x, (map.get(x)\|\|0)+1)` - one pass, no sorting. | Did I use Map, not an object, so numeric keys stay numeric? |
| **First duplicate** - return the first value you see for the second time, or -1. | A Set answers "have I seen this?" in O(1). Check before you add. | Check-then-add vs add-then-check changes the answer - which order does "first duplicate" need? |
| **Complement lookup** - for target 9 and x = 2, what single value would finish the pair? | `need = target - x`. You never search for x; you search for its complement. | Am I looking up the complement, or wastefully re-scanning for pairs? |
| **Group by first letter** - group words by their first character. | Same pattern, different stored form: the key is a canonical form of the item (here: first letter; in Group Anagrams: sorted letters / counts). | What canonical key makes "same group" become "same key"? |

```js
// The one habit to build: scan once, store in lookup form
const freq = new Map();
for (const x of nums) freq.set(x, (freq.get(x) || 0) + 1);
```

> **Brainstorm aloud:** "What form should the past be stored in - count, index, or key - so the current element can finish the question in one lookup?" That sentence *is* the Arrays/Hashing pattern.

## 2. Two Pointers - let sorted order do the searching

> Visualize - Byte Sized Algorithms
>
> **Two Pointers** - [Open lesson](https://bytesizedalgorithms.com/?lesson=two-pointers&step=1)

**Signals:** sorted array, pair/triple sums, palindrome check, removing duplicates in place, merging two sorted lists, container/area problems.

**Core logic / invariant:** The two pointers fence off the region that can still contain the answer. Every move discards provably dead candidates: if `nums[l] + nums[r]` is too small, *no* partner for `nums[l]` inside the fence can fix it, so l must advance.

> **Why it works:**
>
> **Why optimal:** Brute force re-tests pairs that sorted order has already ruled out. Because each pointer only moves inward, at most n moves happen total - O(n) after sorting. The proof you should verbalise: "moving this pointer cannot skip a valid pair, because..." If you cannot say that sentence, the two-pointer move is a guess.

```js
let l = 0, r = nums.length - 1;
while (l < r) {
  const sum = nums[l] + nums[r];
  if (sum === target) return [l, r];
  else if (sum < target) l++; // sum too small: only l can raise it
  else r--;
}
```

### Gotchas

- **3Sum:** fix one value, two-pointer the rest - and skip duplicates at *all three* positions, or you return duplicate triplets. Sort first; unsorted 3Sum has no clean O(n^2).
- Two Sum II is 1-indexed in the classic statement - return `[l+1, r+1]`. You solved this correctly before; keep the habit of checking indexing in the statement.
- Container With Most Water: move the *shorter* side. Moving the taller side can only shrink or keep the limiting height while width falls.
- Same-direction pointers (slow/fast write index) are a different sub-pattern: slow marks where the next kept element goes. Use for in-place dedupe and Move Zeroes.
- Trapping Rain Water with two pointers needs leftMax/rightMax maintained separately - the side with the smaller max is the side whose water level is already decided.

**Complexity:** O(n) time / O(1) extra space once sorted; O(n log n) if you must sort.

**FAQ in order:** 1. Valid Palindrome 2. Two Sum II 3. 3Sum 4. Container With Most Water 5. Trapping Rain Water 6. Remove Duplicates from Sorted Array

Easy / brainstorming warm-ups

## 2W. Two Pointers - warm-ups

Goal: feel the two pointer shapes - opposite ends moving in, and same-direction slow/fast - on problems too easy to get wrong.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Reverse an array / string in place** - swap ends, move inward. | Opposite pointers: `l=0, r=n-1`, swap, `l++, r--`, stop when they cross. | Loop condition `l < r`, not `l <= r` - what happens to the middle element otherwise? |
| **Remove duplicates from a sorted array in place** - return the new length. | Same-direction: slow = write position, fast = reader. Copy only when `nums[fast] !== nums[slow]`. | Does slow mean "last kept" or "next write slot"? Pick one and stay consistent. |
| **Pair sum in a sorted array** - do [2,7,11,15] and 9 have a pair? | Sum too small: only moving l can raise it. Sum too big: only moving r can lower it. | Can I say, for each move, why it cannot skip a valid pair? If not, I am guessing. |
| **Is palindrome?** - check "racecar", then "A man, a plan..." as a stretch. | Compare ends, move inward; the stretch adds skip-non-alphanumeric + case folding at the pointers. | Do I skip invalid characters on both sides before comparing? |

```js
// Same-direction skeleton (dedupe / Move Zeroes family)
let slow = 0;
for (let fast = 0; fast < nums.length; fast++)
  if (keep(nums[fast])) { nums[slow] = nums[fast]; slow++; }
return slow; // new length = write pointer
```

> **Brainstorm aloud:** "Which pointer shape is this - opposite ends, or slow/fast in the same direction?" Naming the shape first prevents most two-pointer bugs.

## 3. Sliding Window - a window that only grows forward

> Visualize - Byte Sized Algorithms
>
> **Sliding Window** - [Open lesson](https://bytesizedalgorithms.com/?lesson=sliding-window&step=1)
>
> **Monotonic Queue** - [Open lesson](https://bytesizedalgorithms.com/?lesson=monotonic-queue&step=1)

**Signals:** "contiguous subarray/substring" plus longest, shortest, maximum, or "at most / at least K distinct". Fixed-size windows (max sum of k) are the warm-up; variable windows are the interview.

**Core logic / invariant:** Expand `right` one step at a time. While the window violates the condition, shrink from `left` until it is valid again. At every moment the window is the best candidate ending at `right` - record the answer at the right moment for the question type (after shrinking for "longest valid", during shrinking for "shortest satisfying").

> **Why it works:**
>
> **Why optimal:** Brute force enumerates O(n^2) windows. Both pointers move only forward, so each element enters and leaves the window once: O(n) total work. This only holds if validity is *monotonic* - adding elements cannot make an invalid window valid again in the "at most" family. If the condition is not monotonic (e.g. exact sums with negative numbers), sliding window is wrong - reach for prefix sums + hash map and say why.

```js
let left = 0; const count = new Map();
for (let right = 0; right < s.length; right++) {
  add(s[right]);
  while (windowInvalid()) { remove(s[left]); left++; }
  ans = Math.max(ans, right - left + 1); // window is valid here
}
```

### Gotchas

- Window length is `right - left + 1`. Off-by-one here is the single most common sliding-window bug.
- "At least K" problems (Minimum Window Substring) invert the recording point: update the answer *while* the window satisfies the condition, inside the shrink loop.
- Character replacement / longest repeating: window never needs to shrink by more than needed - many solutions only move left when forced, because a smaller window can never beat the best found.
- Negative numbers break the classic product/sum window. Name it before the interviewer does.

**Complexity:** O(n) time / O(k) space, k = alphabet or distinct elements.

**FAQ in order:** 1. Best Time to Buy and Sell Stock (degenerate window) 2. Longest Substring Without Repeating Characters 3. Longest Repeating Character Replacement 4. Permutation in String 5. Minimum Window Substring 6. Sliding Window Maximum (needs monotonic deque - see Stack page)

Easy / brainstorming warm-ups

## 3W. Sliding Window - warm-ups

Goal: master fixed-size windows first - they have no shrink decision - then add the shrink loop.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Max sum of any k consecutive numbers** - k = 3 in [2,1,5,1,3,2]. | Fixed window: add the entering element, subtract the leaving one. Never re-sum k elements. | Did I build the first window once, then slide - instead of summing from scratch each time (O(nk))? |
| **Count subarrays with sum at most K** (all numbers positive). | Variable window: expand right, shrink left while sum > K; every left position gives valid subarrays ending at right. | Why does this break if negatives appear? (Shrinking no longer monotonically fixes the sum.) |
| **Longest substring without repeats** - stretch goal: "abcabcbb". | Shrink until the duplicate leaves: move left past the previous index of s[right], using a last-seen map. | Length is `right - left + 1`. Did I jump left to `lastSeen+1` without ever moving left backwards? |
| **Average of every window of size k** - return all averages. | Same slide as warm-up 1; only what you record per window changes. | What is recorded per window here vs in max-sum? (All values vs only the best.) |

```js
// Fixed window: the slide in three lines
let sum = 0;
for (let i = 0; i < k; i++) sum += nums[i];
let best = sum;
for (let r = k; r < nums.length; r++) {
  sum += nums[r] - nums[r - k]; best = Math.max(best, sum);
}
```

> **Brainstorm aloud:** "Is the window size fixed by the problem, or does a condition decide it?" Fixed = slide and record. Variable = expand, shrink while invalid, record at the right moment.

## 4. Stack & Monotonic Stack - remember what is still waiting

> Visualize - Byte Sized Algorithms
>
> **Stacks** - [Open lesson](https://bytesizedalgorithms.com/?lesson=stacks&step=1)
>
> **Monotonic Stack** - [Open lesson](https://bytesizedalgorithms.com/?lesson=monotonic-stack&step=1)
>
> **Balanced Brackets** - [Open lesson](https://bytesizedalgorithms.com/?lesson=balanced-brackets&step=1)

**Signals:** balanced brackets, expression evaluation, asteroid collisions, "next greater/smaller element", largest rectangle in a histogram, daily temperatures, sliding window maximum (deque variant).

**Core logic / invariant:** A plain stack holds items whose answer depends on something not yet seen. A *monotonic* stack keeps candidates in sorted order: when a new element breaks the order, every popped element has just met its "next greater/smaller" - that meeting *is* its answer.

> **Why it works:**
>
> **Why optimal:** Brute-force "next greater" rescans to the right for every element - O(n^2). In a monotonic stack each element is pushed and popped at most once, so the total work is O(n) even though the code has a loop inside a loop. Be ready to defend that: the inner while is amortised, not quadratic.

```js
const res = new Array(n).fill(0), st = []; // indices, decreasing stack
for (let i = 0; i < n; i++) {
  while (st.length && temps[st[st.length-1]] < temps[i]) {
    const j = st.pop(); res[j] = i - j; // i is j's next warmer day
  }
  st.push(i); // store INDICES, not values - you need distances
}
```

### Gotchas

- Store **indices**, not values, whenever the answer involves distance, width, or position.
- Strict vs non-strict comparison (`<` vs `<=`) decides which side owns equal elements. Pick deliberately in histograms or you double-count or miss rectangles.
- Histogram problems need a sentinel pass (a 0-height bar at the end) to flush the stack, or handle leftovers separately.
- Valid Parentheses: push the *expected closing* bracket, or map closing to opening - either is fine, mixing them is not. Empty-stack pop on a closing bracket means invalid, not a crash.
- Min Stack: the trick is storing the running minimum *with each element* (pairs, or a second stack) so pop restores the previous minimum in O(1).

**Complexity:** O(n) time / O(n) space.

**FAQ in order:** 1. Valid Parentheses 2. Min Stack 3. Evaluate Reverse Polish Notation 4. Daily Temperatures 5. Car Fleet 6. Largest Rectangle in Histogram 7. Generate Parentheses (also backtracking)

Easy / brainstorming warm-ups

## 4W. Stack & Monotonic Stack - warm-ups

Goal: first trust a plain stack ("last opened, first closed"), then see why keeping it sorted answers "next greater" for free.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Valid parentheses** - is "(()())" balanced? | Push openers; on a closer, the top must match - otherwise invalid. Empty stack at the end = valid. | What if a closer arrives with an empty stack? (Invalid - guard before pop.) |
| **Next greater element (brute force first)** - for [2,1,2,4,3], find each element's next greater to the right. | Write the O(n^2) scan first and feel the repeated work: every element re-scans the same suffix. | What information from a previous scan could I have kept? (That question invents the monotonic stack.) |
| **Next greater, monotonic way** - redo the same array with a decreasing stack of indices. | When a bigger element arrives, it is the answer for every smaller waiting index it pops. | Am I storing indices or values? Distances need indices. |
| **Daily Temperatures intuition** - "how many days until warmer?" on [73,74,75,71]. | Identical to next-greater, except the answer is a distance: `i - poppedIndex`, not a value. | If I can do next-greater, what one line changes to get days? (Record distance, not value.) |

```js
// Monotonic warm-up in words, then code:
// stack holds indices still WAITING for a bigger element.
// A new big element resolves everyone smaller on top of it.
```

> **Brainstorm aloud:** "Who is still waiting for an answer, and does the new element resolve any of them?" If yes - stack. If the waiting items must stay sorted - monotonic stack.

## 5. Binary Search - halve a space you can prove is ordered

> Visualize - Byte Sized Algorithms
>
> **Binary Search** - [Open lesson](https://bytesizedalgorithms.com/?lesson=binary-search&step=1)
>
> **Binary Search on the Answer** - [Open lesson](https://bytesizedalgorithms.com/?lesson=binary-search-on-answer&step=1)

**Signals:** sorted array, "find first/last occurrence", rotated sorted array, peak element - and the senior-level form: "minimum X such that Y is possible" (capacity, speed, days).

**Core logic / invariant:** The answer is always inside `[lo, hi]`, and everything outside is provably excluded. For search-on-answer, the predicate "can we do it with mid?" is monotonic: if mid works, every larger value works too. That monotonicity - not sorted data - is what licenses binary search.

> **Why it works:**
>
> **Why optimal:** Each comparison discards half the remaining space, so O(log n) probes. For search-on-answer it replaces trying every capacity/speed (O(range x check)) with O(log(range) x check). Verbalise the predicate and its monotonicity before coding - that is the part interviewers grade.

```js
let lo = 0, hi = n - 1, ans = -1;
while (lo <= hi) {
  const mid = lo + Math.floor((hi - lo) / 2); // overflow-safe form
  if (pred(mid)) { ans = mid; hi = mid - 1; } // works: try smaller
  else lo = mid + 1;
}
```

### Gotchas

- Pick **one** template style - `lo <= hi` with inclusive bounds, or `lo < hi` half-open - and never mix update rules between them mid-problem.
- "First occurrence": do not return on equality. Record mid as a candidate and keep searching left.
- Rotated array: one half is always sorted. Identify the sorted half, test whether target lies inside it, discard the other half.
- Search-on-answer bounds: lo = smallest plausible (e.g. max single item), hi = trivially sufficient (e.g. total sum). Wrong bounds, wrong answer.
- Koko / capacity check function must be O(n) and greedy - if the check itself needs search, the decomposition is wrong.
- 2D matrix search: treat as flat array with `row = Math.floor(mid / cols)`, `col = mid % cols` - only valid when each row starts after the previous row ends.

**Complexity:** O(log n) time / O(1) space; search-on-answer O(n log range).

**FAQ in order:** 1. Binary Search 2. Search a 2D Matrix 3. Koko Eating Bananas 4. Find Minimum in Rotated Sorted Array 5. Search in Rotated Sorted Array 6. Time Based Key-Value Store 7. Median of Two Sorted Arrays (hard - partition logic)

Easy / brainstorming warm-ups

## 5W. Binary Search - warm-ups

Goal: get the bounds boringly correct on easy searches before search-on-answer hides them.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Find target in a sorted array** - 7 in [1,3,5,7,9]. | Compare mid; discard the half that cannot contain the target. Invariant: "target, if present, is in [lo, hi]." | Do lo/hi updates match my loop condition (`lo <= hi` means `mid +/- 1`)? Mixing templates is the classic infinite loop. |
| **First and last position** - where does 8 start and end in [5,7,7,8,8,10]? | On equality, do not return: record mid, keep searching one side (left for first, right for last). Run the search twice. | Am I returning early on a match? That gives *a* position, not the first. |
| **Guess Number / sqrt(x)** - find the picked number with higher/lower hints; or floor of sqrt(28). | No array needed - the *answer space* itself is ordered. Search the range of answers, not data. | What are my lo/hi for an answer-space search? (Smallest plausible to trivially sufficient.) |
| **Search-on-answer brainstorm** - "minimum ship capacity to deliver in D days": if capacity C works, does C+1 work? | If the predicate is monotonic (works, works, works after a point), binary search the capacity and greedily check each mid. | Can I state the predicate and why it is monotonic before coding? That statement is the graded part. |

```js
// First-occurrence variant: record, then keep going left
if (nums[mid] === target) { ans = mid; hi = mid - 1; }
```

> **Brainstorm aloud:** "What is ordered here - the data, or the answers?" Data = classic search. Answers = define `can(mid)`, prove monotonicity, search the range.

## 6. Linked Lists I - draw it, use a dummy, never lose the next node

> Visualize - Byte Sized Algorithms
>
> **Singly Linked Lists** - [Open lesson](https://bytesizedalgorithms.com/?lesson=linked-lists&step=1)
>
> **Reversing a List** - [Open lesson](https://bytesizedalgorithms.com/?lesson=reversing-a-list&step=1)
>
> **Merging Sorted Lists** - [Open lesson](https://bytesizedalgorithms.com/?lesson=merge-sorted-lists&step=1)

**Signals:** reverse, merge, remove nth, reorder, partition, add numbers stored digit-by-digit.

**Core logic / invariant (Alvin-style: draw boxes and arrows first):** You never "move" nodes by value - you rewire `next` pointers. Before any rewiring, the node you are about to orphan must already be saved in a variable. A **dummy head** makes the real head behave like every other node, deleting all head special-cases.

> **Why it works:**
>
> **Why these tricks are optimal:** A list gives you O(1) rewiring but no random access, so every optimal list algorithm is a single pass with O(1) extra pointers. Reversal is iterative O(n)/O(1) versus recursive O(n) stack - both correct, but state the trade-off. The dummy node is not an optimisation; it is a bug-removal device, and saying so shows craft.

```js
// Reverse iteratively: prev / curr / next, in that order, every time
let prev = null, curr = head;
while (curr) {
  const next = curr.next; // 1. SAVE
  curr.next = prev;       // 2. REWIRE
  prev = curr;            // 3. ADVANCE prev
  curr = next;            // 4. ADVANCE curr
}
return prev; // prev, not curr, is the new head
```

```js
// Dummy head pattern (merge / remove / partition)
const dummy = { val: 0, next: head };
let tail = dummy;
// ... always attach to tail.next, advance tail ...
return dummy.next; // never return dummy
```

### Gotchas

- Forgetting to save `next` before rewiring loses the rest of the list. This is the linked-list equivalent of swapping without a temp.
- Remove Nth From End: dummy + gap of n between fast and slow handles "remove the head" (n = length) with no special case.
- Merge Two Sorted Lists: attach the *remainder* of the non-empty list in one line after the loop - do not keep looping.
- Reorder List is three problems glued: find middle, reverse second half, interleave. Name the three parts before coding.

**Complexity:** O(n) time / O(1) extra space iterative.

**FAQ in order:** 1. Reverse Linked List 2. Merge Two Sorted Lists 3. Remove Nth Node From End 4. Reorder List 5. Add Two Numbers

## 7. Linked Lists II - fast/slow pointers and the hard variants

> Visualize - Byte Sized Algorithms
>
> **Fast & Slow Pointers** - [Open lesson](https://bytesizedalgorithms.com/?lesson=fast-slow&step=1)

**Core logic:** Fast moves 2 steps, slow moves 1. When fast reaches the end, slow is at the middle. If the list has a cycle, fast gains one step per iteration inside the loop, so they *must* meet - relative speed 1 guarantees it, no visited-set needed.

> **Why it works:**
>
> **Why Floyd's cycle detection is optimal:** A hash set of visited nodes is O(n) space. Floyd's is O(n) time / O(1) space, and the second phase (reset one pointer to head, move both by 1) finds the cycle *entry*: the distance from head to entry equals the distance from the meeting point to entry, because fast travelled exactly twice slow's distance. Be able to sketch that argument - it is a favourite follow-up.

```js
// Cycle entry (Floyd, phase 2)
let a = head, b = meet;
while (a !== b) { a = a.next; b = b.next; }
return a; // cycle entry node
```

### Gotchas - the ones that actually fail people

- **Even vs odd length middle:** with fast starting at head, slow stops at the *second* middle for even lists. Starting fast at head.next shifts it. Know which your problem wants (Reorder and Palindrome need the end of the first half).
- Always guard `fast && fast.next` before `fast.next.next` - null dereference on a 1-node list is the classic crash.
- **Copy List With Random Pointer:** the clean O(1)-space method interleaves copies (A-A'-B-B'), sets random pointers via `orig.next`, then unweaves. The hash-map method is O(n) space but far less error-prone - in an interview, take the map unless O(1) is demanded.
- **Reverse Nodes in K-Group:** count k nodes *before* reversing any of them; a short final group stays untouched. Recursing per group is acceptable if you state stack depth O(n/k).
- **LRU / list surgery in JS:** JS has no built-in doubly linked list. Build node objects with prev/next, or use Map's insertion order (see capstone, page 18).
- Merge K Lists: pairwise merging or a min-heap of current heads is O(n log k). Merging one-by-one into an accumulator is O(nk) - name the difference.

**Complexity:** Floyd O(n)/O(1); Merge K O(n log k) time.

**FAQ in order:** 1. Linked List Cycle 2. Find the Duplicate Number (array as implicit list + Floyd) 3. Copy List With Random Pointer 4. Merge K Sorted Lists 5. Reverse Nodes in K-Group 6. LFU/LRU design (capstone)

> **Watch out:**
>
> **Alvin habit for lists:** test on 0, 1, and 2 nodes out loud before submitting. Almost every list bug lives at those lengths.

Easy / brainstorming warm-ups

## 6W-7W. Linked Lists - warm-ups (draw every one)

Goal: traversal fluency. Every hard list problem is these four moves glued together - practise them until your hand draws them without thinking.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Traverse and print** - walk 1 -> 2 -> 3 -> null, printing each value. | `let cur = head; while (cur) { use(cur.val); cur = cur.next; }` - never advance head itself. | Did I move a separate pointer, or destroy head for the caller? |
| **Count nodes / sum values** - how long is the list? What is the total? | Same walk, one accumulator. This is the list version of a for-loop over an array. | Does my loop handle head = null (answer 0) without a special case? |
| **Find the middle** - return the middle node of a 5-node, then a 4-node list. | Slow/fast: fast moves 2, slow moves 1; when fast ends, slow is mid. Trace both lengths by hand. | For even length, do I land on the first or second middle - and which does the problem want? |
| **Reverse a 3-node list by hand** - 1 -> 2 -> 3, on paper, arrow by arrow. | Per node: save next, rewire to prev, advance both. Say the 4 steps aloud per node. | Before rewiring, is the rest of the list saved somewhere? If not, it is lost. |

```js
// The two walks to memorise cold:
while (cur) { /* visit */ cur = cur.next; }              // traverse
let slow = head, fast = head;
while (fast && fast.next) { slow = slow.next; fast = fast.next.next; }
// slow is now the middle (second middle for even lengths)
```

> **Brainstorm aloud:** test every list idea on **0, 1, and 2 nodes** before coding it. Reorder List = middle + reverse + interleave: if the warm-ups are easy, the FAQ problem is just assembly.

## 8. Trees I - DFS: decide what the recursive call returns

> Visualize - Byte Sized Algorithms
>
> **Binary Trees** - [Open lesson](https://bytesizedalgorithms.com/?lesson=binary-trees&step=1)
>
> **Tree Traversals** - [Open lesson](https://bytesizedalgorithms.com/?lesson=tree-traversals&step=1)

**Signals:** depth, diameter, path sums, "is this subtree balanced / symmetric / a valid BST", lowest common ancestor, serialise.

**Core logic / invariant (draw the tree, then the call stack):** Every tree DFS answer comes from one decision: *what does dfs(node) return to its parent?* Height problems return height. Diameter returns height but updates a global with left+right. Path-sum returns the best downward path. If you cannot finish the sentence "dfs returns ___", you are not ready to code.

> **Why it works:**
>
> **Why recursion is optimal here:** A tree problem is defined on subtrees, so one visit per node - O(n) - is the floor, and post-order DFS achieves it by combining two child answers in O(1). The repeated work it removes versus naive approaches: e.g. balanced-check from the top recomputes heights per node (O(n^2)); returning height *and* failure upward in one pass is O(n). That contrast is a standard interview probe.

```js
let diameter = 0;
function dfs(node) {           // returns HEIGHT of this subtree
  if (!node) return 0;         // base case: null contributes 0
  const L = dfs(node.left), R = dfs(node.right);
  diameter = Math.max(diameter, L + R); // path THROUGH node
  return 1 + Math.max(L, R);   // path UPWARD can take only one side
}
dfs(root); return diameter;
```

### Gotchas

- **Return value vs global:** diameter / max path sum need a side-channel (global) because the best path through a node is not what the parent needs. Mixing the two is the #1 tree bug.
- Max Path Sum: a child contribution can be negative - clamp with `Math.max(0, child)` when passing upward.
- Null base case differs by problem: height of null = 0 (or -1 for edge-counting), sum of null = 0, but "is null a valid subtree?" is usually true. State it.
- Same Tree / Subtree checks: serialising with null markers also works and is worth mentioning as the alternative.

**Complexity:** O(n) time / O(h) stack space, h = height (O(n) worst case on a skewed tree - say it).

**FAQ in order:** 1. Invert Binary Tree 2. Maximum Depth 3. Same Tree 4. Subtree of Another Tree 5. Balanced Binary Tree 6. Diameter of Binary Tree 7. Binary Tree Maximum Path Sum

## 9. Trees II - BFS levels, BST rules, and LCA

> Visualize - Byte Sized Algorithms
>
> **Tree Traversals (level-order, step 5)** - [Open lesson](https://bytesizedalgorithms.com/?lesson=tree-traversals&step=5)
>
> **Binary Search Trees** - [Open lesson](https://bytesizedalgorithms.com/?lesson=binary-search-trees&step=1)
>
> **Lowest Common Ancestor** - [Open lesson](https://bytesizedalgorithms.com/?lesson=lowest-common-ancestor&step=1)

**BFS core logic:** Snapshot the queue length *before* processing a level - that snapshot is what separates levels. In JS, use an index pointer or a second array instead of `Array.shift()`, which is O(n) per call and quietly makes BFS O(n^2).

```js
const q = [root]; let head = 0; const out = [];
while (head < q.length) {
  const size = q.length - head, level = []; // snapshot FIRST
  for (let i = 0; i < size; i++) {
    const n = q[head++]; level.push(n.val);
    if (n.left) q.push(n.left); if (n.right) q.push(n.right);
  }
  out.push(level);
}
```

**BST core logic:** An inorder traversal of a valid BST is strictly increasing. Equivalently, every node must lie inside an inherited `(low, high)` range from its ancestors - not just beat its parent.

> **Watch out:**
>
> **The BST trap:** checking only `left < node < right` locally is wrong. A node deep in the right subtree can be smaller than the root and still pass every local check. Carry the range down, or do inorder and check sortedness. Kth Smallest = inorder, stop at k - do not build the whole array if you can early-exit.

### LCA - two versions, know which tree you have

- **BST LCA:** walk down - if both targets are smaller, go left; both larger, go right; otherwise the current node is the split point and the answer. O(h).
- **General tree LCA:** recurse; if a subtree reports both targets, its caller is the LCA. Return the non-null child when only one side found anything.

### Gotchas

- Build Tree from Preorder + Inorder: inorder position map gives O(n); searching inorder per node is O(n^2). Preorder supplies roots left-to-right via a shared index.
- Right Side View is BFS taking the *last* node of each level (or DFS right-first at first visit per depth).
- Count Good Nodes: carry the max-so-far down the path - state is inherited downward, unlike subtree problems where answers flow upward. Naming the direction of information flow is half the tree interview.
- Serialise/Deserialise: any self-delimiting scheme with null markers works; agree the format, then code both sides symmetrically.

**Complexity:** BFS O(n) time / O(width) space. BST ops O(h).

**FAQ in order:** 1. Level Order Traversal 2. Right Side View 3. Count Good Nodes 4. Validate BST 5. Kth Smallest in BST 6. LCA (BST, then general) 7. Build Tree from Preorder/Inorder 8. Serialize and Deserialize

Easy / brainstorming warm-ups + toolkit

## 8W-9W. Trees - warm-ups & traversal toolkit

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Traverse a small tree three ways** - preorder, inorder, postorder on a 7-node tree, by hand. | Only the position of the "process node" line moves. Everything else is identical recursion. | Can I predict each order from the drawing before running code? |
| **Count nodes / sum values** - total nodes; total of all values. | DFS returns a subtotal upward: `1 + count(L) + count(R)` / `val + sum(L) + sum(R)`. | What does dfs return, in one sentence? What is the null base case (0 here)? |
| **Max depth** - height of the same tree. | `1 + max(depth(L), depth(R))` - first problem where children combine with max, not sum. | Is depth counted in nodes or edges? State the convention; null = 0 vs -1 changes it. |
| **Level-order traversal** - print level by level. | BFS: snapshot level size first, process exactly that many nodes. | Did I snapshot size before pushing children? If not, levels bleed together. |

```js
// 1) Tree DFS: ONE skeleton, three orders - move the marked line
function dfs(node, out = []) {
  if (!node) return out;
  // out.push(node.val);   // PREORDER: process before children
  dfs(node.left, out);
  // out.push(node.val);   // INORDER: process between children (BST = sorted)
  dfs(node.right, out);
  // out.push(node.val);   // POSTORDER: process after children (subtree answers)
  return out;
}
```

**Rule of thumb:** preorder = copy/serialise the tree as you meet it. Inorder = BST sorted order. Postorder = anything where a parent needs finished child answers first (height, diameter, delete, evaluate).

Toolkit - BFS vs DFS

## 9T. Tree BFS done right - and when to pick BFS or DFS

```js
// 2) Tree BFS level-order: queue + index pointer (never shift())
function levelOrder(root) {
  if (!root) return [];
  const q = [root]; let head = 0; const out = [];
  while (head < q.length) {
    const size = q.length - head;      // snapshot level size FIRST
    const level = [];
    for (let i = 0; i < size; i++) {
      const n = q[head++];              // O(1) dequeue via pointer
      level.push(n.val);
      if (n.left) q.push(n.left);
      if (n.right) q.push(n.right);
    }
    out.push(level);
  }
  return out;
}
```

**Why not `shift()`?** `Array.shift()` re-indexes the whole array - O(n) per dequeue, O(n^2) per BFS. An index pointer (or a linked queue) keeps dequeue O(1). Same warning applies to every graph BFS in this sheet.

| Pick BFS when... | Pick DFS when... |
| --- | --- |
| Answer is about **levels or fewest steps**: level order, right-side view, minimum depth, shortest path in an unweighted tree/graph. First visit = closest, because BFS expands in distance order. | Answer is a **path or a subtree aggregate**: max depth, diameter, path sum, balanced check, LCA, anything where a parent combines finished child answers (postorder). |
| Tree/graph is wide and shallow, or the target is likely near the root. | Tree is deep/narrow, memory matters (DFS stack = height; BFS queue = width), or you need backtracking along one path. |

> **Brainstorm aloud:** "Does information flow **down** (inherited state: max-so-far, range, path) or **up** (returned subtree answers), or **outward by distance** (levels)?" Down/up = DFS. Outward = BFS. Naming the direction picks the traversal.

## 10. Heap / Priority Queue - keep only the extreme you need

> Visualize - Byte Sized Algorithms
>
> **Binary Heaps** - [Open lesson](https://bytesizedalgorithms.com/?lesson=binary-heaps&step=1)
>
> **Priority Queues** - [Open lesson](https://bytesizedalgorithms.com/?lesson=priority-queues&step=1)
>
> **Top-K Problems** - [Open lesson](https://bytesizedalgorithms.com/?lesson=top-k&step=1)
>
> **Median of a Stream** - [Open lesson](https://bytesizedalgorithms.com/?lesson=median-of-a-stream&step=1)

**Signals:** K largest / smallest / closest / most frequent, merge K sorted things, running median, scheduling by next-available time, "top K" anything.

**Core logic / invariant:** For Top K largest, keep a **min-heap of size K**: its root is the weakest member of the current top-K, so any newcomer only needs to beat the root to earn a place. The heap never holds more than K - that bound is the whole point.

> **Why it works:**
>
> **Why optimal:** Sorting everything is O(n log n) and computes order you will throw away. A size-K heap is O(n log k) time and O(k) space - strictly better when k << n, and the only option that works on a stream. Two heaps (max-heap low half, min-heap high half, sizes within 1) give a running median in O(log n) per insert because the median always sits at a heap root.

```js
// JS has NO built-in heap. Know this skeleton cold:
// array-based binary heap: parent = (i-1)>>1, children = 2i+1, 2i+2
// push: append, bubble UP while child outranks parent
// pop: take root, move last to root, bubble DOWN to the larger/smaller child
// State your comparator once: min-heap by default below.
```

### Gotchas

- **JS has no PriorityQueue in most interview environments** (LeetCode now ships one; HackerRank/CoderPad often do not). Practise writing the array heap once, slowly, until bubble up/down is muscle memory.
- Kth Largest in a Stream vs in an Array: stream version keeps the heap across calls - the heap *is* the state.
- Top K Frequent: heap by count, or bucket sort by frequency for true O(n). Offer the bucket version as the follow-up optimisation.
- Task Scheduler / Last Stone Weight: simulation with a heap - re-push with a cooldown or reduced weight, and handle the empty-heap idle case explicitly.
- Comparing pairs in a heap: compare on element [0] (priority) only; tie-breaking bugs come from comparing whole arrays.

**Complexity:** push/pop O(log n), peek O(1); Top-K O(n log k).

**FAQ in order:** 1. Kth Largest Element in a Stream 2. Last Stone Weight 3. K Closest Points to Origin 4. Kth Largest Element in an Array 5. Task Scheduler 6. Design Twitter (heap on read vs fan-out on write - good design discussion) 7. Find Median from Data Stream

Easy / brainstorming warm-ups

## 10W. Heap - warm-ups

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Kth largest in a small array** - 2nd largest of [3,2,1,5,6,4], by hand with a size-2 min-heap. | Heap holds only the current top-k; its root is the weakest member - the answer when the scan ends. | Min-heap for k *largest*, max-heap for k *smallest* - did I flip it? Say it aloud. |
| **Merge two sorted lists intuition** - repeatedly take the smaller head of [1,4,7] and [2,3,6]. | Choosing the smallest among k heads is exactly a min-heap of heads - that is Merge K Lists. | With 2 lists pointers suffice; what breaks at k lists? (Comparing all k heads each time = O(k) per element.) |
| **Top-k frequent (small)** - most frequent 2 values in [1,1,1,2,2,3]. | Count with a Map first, then heap by count, size k. Two patterns chained: hashing, then heap. | Does the heap compare values or counts? (Counts - store [value, count] pairs, compare [1].) |

> **Brainstorm aloud:** "Do I need a full sort, or only the extreme / top-k?" Only the extreme = heap, size bounded by k. If k is close to n, just sort - say so.

## 11. Backtracking - choose, explore, undo

> Visualize - Byte Sized Algorithms
>
> **Subsets** - [Open lesson](https://bytesizedalgorithms.com/?lesson=subsets&step=1)
>
> **Permutations** - [Open lesson](https://bytesizedalgorithms.com/?lesson=permutations&step=1)
>
> **N-Queens** - [Open lesson](https://bytesizedalgorithms.com/?lesson=n-queens&step=1)

**Signals:** "return *all* subsets / combinations / permutations", word search on a grid, N-Queens, partition into valid pieces, generate parentheses.

**Core logic / invariant:** One shared `path` array represents the partial answer. At each step: **choose** (push), **explore** (recurse), **undo** (pop). The undo is not cleanup - it is what makes the next branch start from the same state. When you record an answer, push a *copy* (`[...path]`), because path keeps mutating.

> **Why it works:**
>
> **Why this shape is optimal:** The output itself is exponential (2^n subsets exist), so no algorithm can beat enumerating them. Backtracking wins by *pruning*: constraints checked at choose-time (remaining sum, valid bracket balance, board conflicts) cut whole subtrees of the search tree before exploring them. Always name your pruning condition - it is the difference between backtracking and brute force.

```js
function backtrack(start) {
  results.push([...path]); // copy!
  for (let i = start; i < nums.length; i++) {
    if (i > start && nums[i] === nums[i-1]) continue; // dedupe (sorted input)
    path.push(nums[i]);
    backtrack(i + 1);       // i+1: each element once | i: reuse allowed
    path.pop();             // undo
  }
}
```

### Gotchas

- **start index vs used[]:** combinations/subsets advance a start index (order does not matter); permutations need a used-set (order does). Swapping them is the classic wrong-answer.
- Combination Sum: recurse with `i` (reuse same element) vs `i+1` (use once). One character decides the problem.
- Duplicate inputs (Subsets II, Combination Sum II): sort first, skip equal neighbours at the *same level* only (`i > start` guard).
- Word Search: mark visited in place (temporarily overwrite the cell) and restore on undo - forgetting the restore corrupts sibling branches.
- Palindrome Partitioning: precompute or check on the fly, but the cut decision is "is s[start..i] a palindrome" before recursing from i+1.

**Complexity:** state it as O(branching^depth x copy cost) for the specific problem; subsets O(n x 2^n).

**FAQ in order:** 1. Subsets 2. Combination Sum 3. Permutations 4. Subsets II 5. Combination Sum II 6. Word Search 7. Palindrome Partitioning 8. Letter Combinations of a Phone Number 9. N-Queens

Easy / brainstorming warm-ups

## 11W. Backtracking - warm-ups

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **All subsets of [1,2,3]** - list all 8 by hand as a decision tree (take / skip each element). | Each level decides one element. Record a *copy* of path at every node. | Did I push `[...path]` or the live array? A reference records 8 copies of the final state. |
| **Permutations of [1,2,3]** - all 6 orderings. | Order matters, so no start index: use a `used[]` set; every unused element can go next. | Start-index (combinations) or used-set (permutations)? Swapping them is the classic wrong answer. |
| **Generate parentheses, n = 2** - only "(())" and "()()". | Prune at choose-time: add "(" if open < n, ")" if close < open. Invalid branches are never explored. | What is my pruning condition, stated before coding? No prune = brute force, not backtracking. |

```js
// Decision-tree habit: draw depth = position, branches = choices.
// choose -> explore -> undo (pop). The undo restores the shared path
// so the next branch starts from the same state.
```

> **Brainstorm aloud:** "What is one decision? What state does it change? How do I undo it?" Answer those three and the template writes itself.

## 12. Graphs I - model first: nodes, edges, visited

> Visualize - Byte Sized Algorithms
>
> **Graph Representation** - [Open lesson](https://bytesizedalgorithms.com/?lesson=graph-representation&step=1)
>
> **Breadth-First Search** - [Open lesson](https://bytesizedalgorithms.com/?lesson=breadth-first-search&step=1)
>
> **Depth-First Search** - [Open lesson](https://bytesizedalgorithms.com/?lesson=depth-first-search&step=1)
>
> **Connected Components** - [Open lesson](https://bytesizedalgorithms.com/?lesson=connected-components&step=1)

**Signals:** grids (islands), connections, prerequisites, clones, "can you reach", components, bipartite checks.

**Core logic / invariant (draw it, Alvin-style):** Before any algorithm: what is a node, what is an edge, is it directed, is it weighted? Then traversal is one idea in two costumes - DFS goes deep (recursion/stack), BFS goes level by level (queue). **Visited is marked when a node enters the stack/queue, not when it leaves** - that single rule prevents duplicate enqueues and infinite loops.

> **Why it works:**
>
> **Why O(V + E):** visited guarantees each node is processed once and each edge examined once per endpoint. Every graph traversal you write is a variation on this accounting. BFS additionally guarantees first-visit = fewest edges, because nodes are processed in distance order - that is why BFS, never DFS, answers unweighted shortest path.

```js
// Grid DFS (Number of Islands): sink or mark on ENTRY
function dfs(r, c) {
  if (outOfBounds(r,c) || grid[r][c] !== '1') return;
  grid[r][c] = '0'; // mark visited by sinking
  dfs(r+1,c); dfs(r-1,c); dfs(r,c+1); dfs(r,c-1);
}
// count islands = number of times dfs is launched from an unvisited '1'
```

### Gotchas

- Grid problems: bounds check + visited check in one guard. Decide whether mutating the grid is allowed - if not, use a visited set with `r + ',' + c` keys.
- Clone Graph: the map from old node to clone must be filled *before* recursing into neighbours, or a cycle recurses forever.
- Pacific Atlantic / Surrounded Regions: invert the problem - start DFS from the borders/ocean and mark what *can* reach it, instead of testing every cell forward.
- Rotting Oranges is multi-source BFS: seed the queue with *all* rotten cells at time 0. Single-source thinking gives wrong minutes.
- Course Schedule detection: a plain visited set is not enough for cycle detection in a directed graph - you need the current *path* set (nodes on the recursion stack) as well. Path = cycle evidence; visited-only = already proven safe.

**Complexity:** O(V + E) time / O(V) space.

**FAQ in order:** 1. Number of Islands 2. Max Area of Island 3. Clone Graph 4. Walls and Gates 5. Rotting Oranges 6. Pacific Atlantic Water Flow 7. Surrounded Regions 8. Course Schedule I

## 13. Graphs II - topological sort, union-find, Dijkstra

> Visualize - Byte Sized Algorithms
>
> **Topological Sort** - [Open lesson](https://bytesizedalgorithms.com/?lesson=topological-sort&step=1)
>
> **Union-Find** - [Open lesson](https://bytesizedalgorithms.com/?lesson=union-find&step=1)
>
> **Shortest Paths (Dijkstra)** - [Open lesson](https://bytesizedalgorithms.com/?lesson=shortest-paths&step=1)

### Topological sort - prerequisites have an order

**Core logic:** Kahn's algorithm: repeatedly emit a node with indegree 0, decrement its neighbours. If you emit fewer than V nodes, the leftover nodes form a cycle. DFS alternative: post-order append, then reverse; a node on the current path revisited = cycle.

### Union-Find - "are these already connected?"

**Core logic:** Each set is a tree whose root is its name. `find(x)` follows parents (and compresses the path flat); `union(a,b)` attaches the smaller tree under the larger. With both optimisations, operations are effectively O(1) amortised (inverse Ackermann).

> **Why it works:**
>
> **Why union-find beats repeated DFS:** answering many connectivity questions by re-traversing the graph costs O(V+E) *per question*. Union-find pays near-O(1) per question after near-linear building - and it works online, as edges arrive, where precomputed components do not. Redundant Connection and counting components as you union are the canonical uses.

### Dijkstra - cheapest path in a non-negative weighted graph

**Core logic:** Min-heap of `[dist, node]`. Pop the smallest tentative distance: with non-negative weights it can never improve later, so it is final. Relax neighbours; stale heap entries (worse than the recorded best) are skipped, not removed.

> **Watch out:**
>
> **Negative weights break Dijkstra** - a "finalised" node could still improve via a negative edge. That is Bellman-Ford territory; naming this boundary unprompted is a senior signal. BFS = Dijkstra where every edge weighs 1; use a plain queue there.

### Gotchas

- Union-Find: forget path compression and deep chains degrade finds to O(n). Always union by size/rank, compress in find.
- Topo sort: build indegree from the *edge direction as given* ([a,b] meaning b before a in Course Schedule) - reversed edges are the #1 silent bug. Read the statement's direction aloud.
- Dijkstra in JS needs your heap from page 12 - push pairs, compare on distance.
- Network Delay Time: answer is the *max* of shortest distances (last node reached), and unreachable = -1.
- Cheapest Flights Within K Stops: the stop limit breaks plain Dijkstra - track stops in state or use Bellman-Ford-style relaxation for K+1 rounds.

**Complexity:** Topo O(V+E); Union-Find ~O(1) amortised per op; Dijkstra O(E log V).

**FAQ in order:** 1. Course Schedule I & II 2. Number of Connected Components 3. Redundant Connection 4. Graph Valid Tree 5. Network Delay Time 6. Min Cost to Connect All Points (Prim/Kruskal) 7. Cheapest Flights Within K Stops 8. Word Ladder (BFS on implicit graph)

Easy / brainstorming warm-ups + toolkit

## 12W-13W. Graphs - warm-ups: build the graph first

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Build an adjacency list** from edges [[0,1],[0,2],[1,2],[2,3]] and print each node's neighbours. | Undirected: every edge is stored twice - a->b and b->a. That double-add is the whole move. | Did I add the reverse edge? Forgetting it makes an undirected graph behave directed. |
| **DFS and BFS by hand** on that same graph from node 0. | DFS dives along one neighbour first; BFS visits all neighbours before going deeper. Same graph, different frontier structure (stack vs queue). | When did I mark visited - on entry to the structure, or on removal? (On entry - see toolkit.) |
| **Count connected components** - add an isolated edge [4,5]; how many components now? | Outer loop over all nodes: launch a traversal from every unvisited node; each launch = one component. | Did my traversal start only from node 0? Disconnected graphs need the outer loop. |
| **Shortest path, unweighted** - fewest edges from 0 to 3. | BFS layers = distance. Record distance when a node is first discovered - that first discovery is shortest. | Would DFS ever guarantee fewest edges? (No - it can find a long path first.) |

```js
// 3) Building adjacency lists - the reusable builder
function buildGraph(n, edges, { directed = false, weighted = false } = {}) {
  const adj = new Map(); // Map: any key type, keeps isolated nodes
  for (let i = 0; i < n; i++) adj.set(i, []);
  for (const e of edges) {
    const [u, v, w] = e;
    adj.get(u).push(weighted ? [v, w] : v);
    if (!directed) adj.get(v).push(weighted ? [u, w] : u);
  }
  return adj;
}
// Directed + indegree (for Kahn topological sort):
//   adj.get(u).push(v); indeg[v]++   // NO reverse edge
// Weighted: store [neighbour, weight] pairs; Dijkstra reads the weight.
// Array-of-arrays vs Map: array is fine when nodes are 0..n-1 dense
// integers. Use Map/Set when labels are strings, sparse, or nodes
// arrive only inside edges. JS objects coerce keys to strings -
// node 1 and "1" collide in {} but stay distinct in a Map.
```

Toolkit - graph traversal

## 12T. Graph DFS / BFS + grid traversal - reusable code

```js
// 4a) Graph DFS - recursive
const seen = new Set();
function dfs(u) {
  seen.add(u);                       // mark on ENTRY
  for (const v of adj.get(u) || [])
    if (!seen.has(v)) dfs(v);
}
// 4b) Graph DFS - iterative (explicit stack, same idea)
const stack = [start]; seen.add(start);
while (stack.length) {
  const u = stack.pop();
  for (const v of adj.get(u) || [])
    if (!seen.has(v)) { seen.add(v); stack.push(v); }
}
// 4c) Graph BFS - distance + parent (shortest path in unweighted graph)
const dist = new Map([[start, 0]]), parent = new Map([[start, null]]);
const q = [start]; let head = 0;     // index pointer, never shift()
while (head < q.length) {
  const u = q[head++];
  for (const v of adj.get(u) || []) if (!dist.has(v)) {
    dist.set(v, dist.get(u) + 1);    // mark visited ON ENQUEUE
    parent.set(v, u); q.push(v);     // parent lets you rebuild the path
  }
}
// Disconnected graphs: wrap any traversal in an outer loop -
// for (const node of adj.keys()) if (!seen.has(node)) { dfs(node); count++; }
```

### 5) Grid traversal - neighbours, bounds, visited

```js
const DIRS = [[1,0],[-1,0],[0,1],[0,-1]]; // 4-direction; add diagonals only if asked
const inBounds = (r,c) => r>=0 && r<rows && c>=0 && c<cols;
// visited: prefer a Set of "r,c" keys or a boolean grid.
// Mutating the input (e.g. sinking islands) is O(1) space but only
// if the interviewer allows it - ask, and restore if you marked in place.
```

> **Watch out:**
>
> **Visited timing is the graph bug:** mark when a node *enters* the queue/stack, not when it leaves. Marking on dequeue lets the same node be enqueued many times - duplicate work, wrong distances, and on cyclic graphs, non-termination in naive code.

Toolkit - reuse map + gotchas

## 13T. One builder, many problems - where adjacency code reappears

| FAQ problem | How the same builder / traversal is reused |
| --- | --- |
| Number of Provinces / Components | Build adjacency (or use the matrix directly), outer loop + DFS/BFS, count launches. |
| Course Schedule I / II | Directed builder + indegree array; Kahn BFS. Direction is the whole problem - read "[a,b] means b before a" aloud. |
| Clone Graph | DFS/BFS with a Map old->clone; create the clone *before* recursing into neighbours. |
| Rotting Oranges / Walls and Gates | Grid BFS, multi-source: seed the queue with *all* starting cells at distance 0. |
| Word Ladder | Implicit graph: neighbours are generated (one-letter changes), never built explicitly; BFS for fewest steps. |
| Network Delay Time | Weighted builder ([neighbour, weight] pairs) + Dijkstra min-heap; answer = max shortest distance. |
| Tree-as-graph (LCA / distance / centre) | Treat parent as just another neighbour but track `parent` and never go back through it - that replaces a visited set on trees. |

### 7) Gotchas checklist - run it before submitting any graph code

- Undirected edge added only one way; directed edge given a reverse it should not have.
- Isolated nodes missing because the map was built only from edges - initialise every node first.
- Duplicate edges and self-loops: visited handles them, but indegree counts duplicates - dedupe or use Sets if counts matter.
- String vs number keys: `{}` coerces, `Map` does not. Pick Map for mixed/sparse labels.
- Recursion depth: JS DFS on a 10^4-deep graph/tree can overflow the stack - offer the iterative version.
- `shift()` queues (O(n) each) and visited marked too late (duplicate queue entries).

## 14. Dynamic Programming - store the answer to the subproblem you keep re-solving

> Visualize - Byte Sized Algorithms
>
> **Memoization** - [Open lesson](https://bytesizedalgorithms.com/?lesson=memoization&step=1)
>
> **Tabulation** - [Open lesson](https://bytesizedalgorithms.com/?lesson=tabulation&step=1)
>
> **Knapsack** - [Open lesson](https://bytesizedalgorithms.com/?lesson=knapsack&step=1)
>
> **Coin Change** - [Open lesson](https://bytesizedalgorithms.com/?lesson=coin-change&step=1)

**Signals:** "maximum/minimum achievable", "how many ways", "can you reach", choices at each step, and brute-force recursion that explodes.

**Core logic:** Define `dp[i]` (or `dp[i][j]`) *in a full English sentence* before writing any recurrence: "dp[i] = the most I can rob from the first i houses." The recurrence is then just: what was the last decision, and what subproblem remains after making it? Fill order follows dependency: 1D usually left-to-right; 2D grid from top-left; LCS/edit-distance by increasing lengths.

> **Why it works:**
>
> **Why optimal:** Naive recursion re-solves the same subproblem exponentially often (fib is the demo: O(2^n) calls, only n distinct subproblems). Memoisation / tabulation solves each distinct subproblem once: time = (#subproblems) x (work per subproblem). If you cannot count the distinct subproblems, you do not yet have a DP - you have recursion.

```js
// House Robber: dp over first i houses, decide rob-or-skip on house i
let prev2 = 0, prev1 = 0;
for (const x of nums) {
  const cur = Math.max(prev1, prev2 + x); // skip x | rob x
  prev2 = prev1; prev1 = cur;
}
return prev1; // O(n) time, O(1) space - dp only needs the last two
```

### Gotchas

- **Coin Change:** loop order decides combinations vs permutations in counting variants. Coins-outer = combinations; amount-outer = permutations. Unbounded min-coins: initialise with Infinity, answer may stay Infinity = impossible = -1.
- LIS: the O(n log n) patience method's dp array is *not* the actual subsequence - it stores smallest possible tails. Claiming it reconstructs the LIS is a known trap.
- 2D: Unique Paths / Min Path Sum - first row and column are forced paths; fill them before the interior recurrence.
- LCS / Edit Distance: dp dimensions are (m+1) x (n+1) with an empty-string row/column. Off-by-one in indices (`s[i-1]` vs dp[i]) is where these die.
- Space optimisation (rolling two rows / two variables) is a follow-up, not a starting point. Get the table right first, then compress.
- Word Break: dp[i] = "prefix of length i is segmentable" - transition checks every split / every word ending at i.

**Complexity:** 1D typically O(n) or O(n x amount); 2D O(m x n).

**FAQ in order:** 1. Climbing Stairs 2. House Robber I & II (circular: run twice, exclude first or last) 3. Coin Change 4. Longest Increasing Subsequence 5. Word Break 6. Partition Equal Subset Sum 7. Unique Paths 8. Longest Common Subsequence 9. Edit Distance 10. Longest Palindromic Substring (expand-around-centre also acceptable)

Easy / brainstorming warm-ups

## 14W. Dynamic Programming - warm-ups

Goal: practise the only DP skill that matters at first - writing the definition sentence and the last-decision recurrence - on tiny inputs.

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Climbing Stairs** - ways to climb 4 stairs taking 1 or 2 steps. | `dp[i] = dp[i-1] + dp[i-2]`: the last step was size 1 or 2. It is Fibonacci with a story. | Can I define dp[i] in a full sentence before writing the recurrence? |
| **Min Cost Climbing Stairs** - same stairs, each step has a cost. | Same shape, min instead of count: `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`. | Counting = add the options; optimising = min/max the options. Which is this problem? |
| **House Robber (4 houses)** - [2,7,9,3]: rob or skip each house, never adjacent. | Last decision: skip house i (keep dp[i-1]) or rob it (dp[i-2] + value). Take the max. | Did I consider *both* branches of the last decision? One-branch recurrences are greedy in disguise. |
| **Coin Change intuition** - fewest coins for 11 from [1,2,5], by hand. | `dp[amount] = 1 + min over coins of dp[amount - coin]`. Build up from 0; greedy (biggest first) fails on other coin sets. | What is my base case (dp[0] = 0) and my "impossible" marker (Infinity -> -1)? |

> **Brainstorm aloud:** "dp[i] means ___. The last decision is ___, which leaves subproblem ___." If either blank is hard, draw the recursion tree and count repeated subproblems - the repeats are the table.

## 15. Greedy & Intervals - sort, then make the locally obvious move

> Visualize - Byte Sized Algorithms
>
> **Merge Intervals** - [Open lesson](https://bytesizedalgorithms.com/?lesson=merge-intervals&step=1)
>
> **Interval Scheduling** - [Open lesson](https://bytesizedalgorithms.com/?lesson=interval-scheduling&step=1)
>
> **When Greedy Fails** - [Open lesson](https://bytesizedalgorithms.com/?lesson=when-greedy-fails&step=1)

**Greedy core logic:** Sort by the dimension that orders decisions (usually end time or start time), then take each item if it does not conflict with the last taken. Greedy is only correct with an exchange argument: "swapping any optimal solution's first choice for mine cannot make it worse." Be ready to give that one-liner for Jump Game / activity selection, and to admit when greedy fails - coin change with arbitrary denominations is the standard counterexample where DP wins.

- **Jump Game:** track maxReach; if your index ever exceeds maxReach you are stuck. You never need DP - reachability only cares about the frontier.
- **Gas Station:** if total gas < total cost, answer is -1. Otherwise the start is just after the largest cumulative deficit - one pass, no retries.
- **Jump Game II:** greedy as BFS layers: current jump's reach vs next jump's farthest.

### Intervals core logic

Sort by **start**. Sweep once, keeping the current merged interval: overlap iff `next.start <= cur.end` (decide < vs <= from whether touching intervals count as overlapping - read the statement). Merge extends `cur.end = max(cur.end, next.end)` - the max matters for nested intervals like [1,10] and [2,3].

```js
intervals.sort((a,b) => a[0]-b[0]);
const out = [intervals[0]];
for (let i = 1; i < intervals.length; i++) {
  const last = out[out.length-1], [s,e] = intervals[i];
  if (s <= last[1]) last[1] = Math.max(last[1], e);
  else out.push(intervals[i]);
}
```

### Gotchas

- Meeting Rooms II = min-heap of end times (or two sorted arrays of starts/ends). Rooms needed = max simultaneous overlaps.
- Insert Interval: three phases - copy intervals ending before new starts, merge all overlapping, copy the rest. Trying to do it in one tangled loop is where bugs breed.
- Non-overlapping Intervals: sort by *end* for removal-counting (earliest finish leaves most room) - different sort key than merging. Naming why is the interview point.
- JS sort is lexicographic by default on arrays-as-strings and unstable-looking on numbers without a comparator: always pass `(a,b) => a[0]-b[0]`.

**Complexity:** O(n log n) dominated by the sort; sweep O(n).

**FAQ in order:** 1. Merge Intervals 2. Insert Interval 3. Non-overlapping Intervals 4. Meeting Rooms I & II 5. Jump Game 6. Jump Game II 7. Gas Station 8. Partition Labels

Easy / brainstorming warm-ups

## 15W-16W. Greedy & Intervals - warm-ups

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Assign Cookies** - greed factors [1,2,3], cookie sizes [1,1]: how many children are content? | Sort both; give the smallest cookie that satisfies the least-greedy child (two pointers after sorting). | Why smallest-sufficient, not biggest first? (Save big cookies for greedier children - the exchange argument in miniature.) |
| **Jump Game reachability** - can you reach the end of [2,3,1,1,4]? Of [3,2,1,0,4]? | Track only maxReach; walk while `i <= maxReach`. No DP table needed for a yes/no reach question. | Did I stop the moment i passed maxReach? That gap is the "stuck" proof. |
| **Gas Station intuition** - if total gas < total cost on a small loop, what is the answer? | Impossible overall = -1 immediately. Otherwise one pass: restart after any stretch where the tank goes negative. | Am I retrying every start (O(n^2))? The deficit argument removes the retries. |
| **Merge two overlapping intervals** - merge [1,4] and [3,6]; then [1,10] and [2,3]. | Overlap iff `next.start <= cur.end`; merged end = `max(cur.end, next.end)`. | Why max, not next.end? (Nested intervals: [1,10] must survive [2,3].) |
| **Insert interval + meeting-room check** - insert [4,8] into a sorted list; do two given meetings overlap? | Insert = copy-before, merge-overlapping, copy-after. Overlap check after sorting by start is the same comparison as merging. | Do touching intervals ([1,4],[4,5]) count as overlapping here? Read the statement - it decides < vs <=. |

> **Brainstorm aloud:** Greedy: "What is the sort key, and what is my one-line exchange argument?" Intervals: "Sorted by start or by end - and why does this problem want that one?"

## 16. Bit Manipulation + Capstone: LRU Cache

> Visualize - Byte Sized Algorithms
>
> **Bits & Masks** - [Open lesson](https://bytesizedalgorithms.com/?lesson=bits-and-masks&step=1)
>
> **Bit Tricks** - [Open lesson](https://bytesizedalgorithms.com/?lesson=bit-tricks&step=1)
>
> **LRU Cache** - [Open lesson](https://bytesizedalgorithms.com/?lesson=lru-cache&step=1)

### Bits - signals and core logic

**Signals:** "appears twice except one", O(1)-space counting, subsets by mask, power of two. Core facts: `x ^ x = 0`, `x ^ 0 = x`, so XOR-ing an array cancels every paired value and leaves the single one. `n & (n-1)` deletes the lowest set bit - count iterations to count bits. `n & -n` isolates the lowest set bit.

- Single Number II / counting bits per position: XOR no longer works in triples - count set bits per position mod 3, or use two state variables. Know why plain XOR fails.
- JS bitwise ops are **32-bit signed**. Values above 2^31 wrap; use BigInt or arithmetic if the problem allows large numbers. Reverse Bits needs `>>> 0` to stay unsigned.
- Missing Number: XOR all indices and values, or n(n+1)/2 sum - mention overflow as the reason XOR is safer in fixed-width languages.

**FAQ in order:** 1. Single Number 2. Number of 1 Bits 3. Counting Bits 4. Reverse Bits 5. Missing Number 6. Sum of Two Integers (XOR = sum without carry, AND << 1 = carry)

### Capstone: LRU Cache - the design problem that tests lists + hashing together

**Requirement:** get and put in O(1), evicting the least recently used key at capacity. **Why both structures:** a hash map alone finds the value but cannot find the LRU victim in O(1); a list alone orders recency but cannot find a node in O(1). Map (key to node) + doubly linked list (recency order, head = most recent) gives both - every access splices its node to the head in O(1) because a doubly linked node can detach itself without a search.

```js
// JS shortcut worth knowing - and its limits:
class LRUCache { // Map preserves insertion order
  get(k){ if(!this.m.has(k)) return -1;
    const v=this.m.get(k); this.m.delete(k); this.m.set(k,v); return v; }
  put(k,v){ if(this.m.has(k)) this.m.delete(k); this.m.set(k,v);
    if(this.m.size>this.cap) this.m.delete(this.m.keys().next().value); }
}
```

> **Watch out:**
>
> **Say this out loud:** "In production I'd implement the explicit doubly linked list with dummy head/tail sentinels - the Map-order trick relies on JS insertion-order semantics." Interviewers at senior level want the real structure; dummy sentinels remove all empty-list special cases, same lesson as page 8. LFU is the follow-up: frequency buckets, each itself an LRU list, plus a tracked min-frequency.

Easy / brainstorming warm-ups

## 17W. Bits & LRU / Design - warm-ups

### Bits - feel the cancellations by hand

| Warm-up prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **Count set bits** - how many 1s in 11 (1011)? | `n & (n-1)` deletes the lowest set bit; count the deletions (3 here). | Am I looping over all 32 bits, or only over set bits? The trick is the second. |
| **Single Number** - find the unpaired value in [4,1,2,1,2]. | XOR everything: pairs cancel (`x^x=0`), order does not matter, the single survives (4). | Why does XOR fail when values appear 3 times? (Bits do not cancel mod 3.) |
| **Power of two?** - is 16 a power of two? Is 18? | A power of two has exactly one set bit: `n > 0 && (n & (n-1)) === 0`. | Did I guard n = 0 / negatives? The bit trick alone says yes for 0. |

### LRU / Design - brainstorm before code

| Brainstorm prompt | Core move to notice | Ask yourself / gotcha |
| --- | --- | --- |
| **List the operations** - what must get(k) and put(k,v) each do, step by step, at capacity? | get = find value + mark most-recent. put = insert/update + mark most-recent + maybe evict least-recent. | Which step is slow in a map-only design? In a list-only design? (Each structure fails a different step.) |
| **Match structure to operation** - find-by-key in O(1)? Reorder-by-recency in O(1)? Evict-oldest in O(1)? | Map gives find-by-key. Doubly linked list gives splice-to-front and evict-from-tail - but only if the map points at the node. | Why doubly, not singly? (A node must detach itself without searching for its predecessor.) |
| **Trace capacity 2** - put(1), put(2), get(1), put(3): who is evicted, and why not 1? | get(1) refreshed 1, so 2 became least-recent and is evicted. Recency is updated on reads, not just writes. | Did my get update recency? Forgetting that is the most common LRU bug. |

> **Brainstorm aloud (any design problem):** "What operations must be O(1), and which single structure gives each one?" Design the contract first; the code is the last step.

## Before you submit - and how to study this week

### Pre-submit checklist (run it on every problem, out loud)

- **Empty / null:** empty array, empty string, null root, 0-node and 1-node list.
- **Single element** and **two elements** - most pointer code fails here first.
- **Duplicates:** all equal values; does the answer dedupe? Did sort-based dedupe skip correctly?
- **Already sorted / reverse sorted** input - does the logic still terminate?
- **Negative numbers and zero** - do they break a window, a product, or a sum assumption?
- **Indices:** 0- vs 1-indexed return? Window length right-left+1? dp index shifted by one?
- **Mutation:** did I sort or sink the input in place - was that allowed? Did I push a reference where a copy was needed?
- **Termination:** every while loop moves something; every recursion shrinks toward a base case I actually wrote.
- **Complexity stated:** time AND space, including recursion stack and output size.
- **Dry-run:** trace the smallest failing-shaped case by hand before saying "done".

### Study order - one pattern at a time, in dependency order

| Block | Patterns | How |
| --- | --- | --- |
| **1. Foundations** | Arrays/Hashing, Two Pointers, Sliding Window, Stack, Binary Search | Do each pattern's gold warm-up page first (untimed), then the NeetCode FAQ list in order. Finish Two Pointers first - your cheat sheet is already built for it. |
| **2. Structures** | Linked Lists, Trees, Heap | Structy-style first: draw every list/tree problem before coding. Heap: write the JS heap skeleton from memory once a day until it is automatic. |
| **3. Search** | Backtracking, Graphs I + II | Structy for graph intuition, then NeetCode volume. Say "nodes, edges, directed?" before every graph problem. |
| **4. Optimisation** | DP, Greedy, Intervals, Bits, LRU | DP last - it borrows from every pattern above. Write the dp definition sentence before any code. |
| **5. Pressure** | Full mixed sets + mocks | Hello Interview timed mocks. Mixed sets only - pattern-labelled practice stops testing recognition, which is the real exam. |

> **Why it works:**
>
> **The interview sentence that ties it together:** "The brute force is X because it recomputes Y. If I store / order / prune Y, I get Z - and here is the invariant that proves I never skip a valid answer." Practise saying that shape for every pattern on this sheet, and the patterns stop being memorised code and become reasoning you can rebuild live - which is exactly what a senior loop is testing.

Prepared for Senior software engineer interview preparation. All templates in JavaScript. This sheet is an original revision aid; practise the linked problem types on NeetCode Pro, Structy, and Hello Interview Premium.
