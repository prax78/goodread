Here is an upgraded **v3** designed so someone staring at a blank editor can immediately build a mental model, spot the trigger in the prompt, and *then* grab the Python template—ready to drop straight into your repo.

---

```markdown
# Python Coding Interview Patterns & Coordinate Math Cheatsheet (v3)

A practical quick-reference guide that pairs **mental models** (how to think through the problem) with **clean Python templates** (how to code it fast).

> **How to use this sheet:** Read the **Trigger** and **Mental Model** first when starting a problem. Only look at the code snippet once the picture clicks in your head.

---

## Quick Pattern Finder (Prompt Clues → Pattern)

| What the problem says... | Reach for... |
| --- | --- |
| *"Find two items that add up to target"* / duplicates / counts | **Hash Map ("Waiting Room")** |
| *"Sorted array"* / *"palindrome"* / *"pairs from both ends"* | **Two Pointers ("Bookends")** |
| *"Longest / shortest contiguous subarray or substring"* | **Sliding Window ("Rubber Band")** |
| *"Sum of range [L, R]"* / *"subarrays with sum == k"* | **Prefix Sum ("Odometer")** |
| *"Sorted"* / *"find minimum valid capacity / speed"* | **Binary Search ("Guess the Number")** |
| *"Overlapping meetings / ranges / bookings"* | **Intervals ("Timeline Merge")** |
| *"Next greater / smaller element"* / *"days until warmer"* | **Monotonic Stack ("Waiting Line")** |
| *"Grid, board, diagonal, checkerboard, spiral"* | **Coordinate Math & `dirs_4`** |
| *"Repeating, cycling, rotating, alternating"* | **Modulo `%` ("Clock Face")** |
| *"Every element appears twice except one"* | **XOR (`^`) ("Pair Canceler")** |

---

## 1. Hash Map & Complement Lookup ("The Waiting Room")

* **Trigger:** Nested loops checking *"have I seen a matching partner before?"*, pairs summing to a target, duplicates, or frequency counts.
* **Complexity:** Turns $O(n^2)$ brute force into $O(n)$ time and $O(n)$ space.
* **Mental Model:** Imagine a **waiting room** where unmatched numbers sit and wait for their partner.
  1. Walk through the array once, left to right.
  2. Calculate the exact partner the current number needs (`target - num`).
  3. **If the partner is already waiting:** Match them! Record the result and **remove** the partner so it can't be reused.
  4. **If not:** Put the current number (and its index) into the waiting room.
* **Edge Case:** If duplicate values are allowed to pair with different partners later, store a **list/queue of indices** per value instead of a single index.

```python
# Pairwise / Two Sum (with index removal to prevent reuse)
def find_pairs_index_sum(arr, target):
    total = 0
    seen = {}  # number -> index (waiting room)
    for i, num in enumerate(arr):
        needs = target - num
        if needs in seen:
            total += seen.pop(needs) + i
        else:
            seen[num] = i
    return total

# Frequency counting
counts = {}
for x in arr:
    counts[x] = counts.get(x, 0) + 1

```

---

## 2. Two Pointers & Fast/Slow ("Bookends & Runners")

* **Opposite Ends ("Bookends")**
* **Trigger:** Sorted array pair search, palindromes, container with most water, reversing in place.
* **Mental Model:** Put one finger at the start (`left`) and one at the end (`right`). At each step, compare what they point to and move the side that brings you closer to the goal (e.g., sum too small → move `left` right; sum too big → move `right` left).


* **Slow & Fast ("Two-Speed Runners")**
* **Trigger:** In-place deduplication, moving zeros to the end, removing elements without extra memory, or cycle detection.
* **Mental Model:** `fast` is the **scout** reading every item; `slow` is the **writer** marking where the next valid item goes. For cycle detection (Floyd's Tortoise & Hare), `fast` moves 2 steps for every 1 step of `slow`—if there's a loop, they will eventually collide.



```python
# Opposite ends
left, right = 0, len(arr) - 1
while left < right:
    if condition:
        left += 1
    else:
        right -= 1

# Same direction (in-place filter)
slow = 0
for fast in range(len(arr)):
    if keep(arr[fast]):
        arr[slow] = arr[fast]
        slow += 1

```

---

## 3. Sliding Window ("The Rubber Band")

* **Trigger:** *"Longest / shortest contiguous subarray or substring"* or *"sum/average of every `k` consecutive items"*.
* **Mental Model:** Stretch a **rubber band** across the array between `left` and `right`:
1. Expand the right edge (`right`) to pull a new item inside.
2. While the window breaks a rule (too big, duplicate found, sum too high), shrink the left edge (`left`) until it's valid again.
3. Update your best answer using the current window size (`right - left + 1`).


* **Fixed-size shortcut:** If the window size `k` never changes, add `arr[right]` and subtract `arr[right - k]` once `right >= k`.

```python
left = 0
best = 0
for right in range(len(arr)):
    # 1. Expand window with arr[right]
    while window_invalid():
        # 2. Shrink window from arr[left]
        left += 1
    # 3. Record best valid window
    best = max(best, right - left + 1)

```

---

## 4. Prefix Sum ("The Car Odometer")

* **Trigger:** Repeated range-sum queries `[l, r]` or counting subarrays whose sum equals `k`.
* **Mental Model:** Like a car's **odometer**, store the total distance traveled from index `0` up to every stop. To find the distance between two stops, just subtract the two odometer readings—no re-counting the loop!
* **Combo Trick (Prefix Sum + Waiting Room):** At each step, ask *"have I seen an earlier odometer reading equal to `current_sum - k`?"*

```python
# O(1) Range sum query [l, r]
prefix = [0]
for x in nums:
    prefix.append(prefix[-1] + x)
# sum(nums[l:r+1]) == prefix[r + 1] - prefix[l]

# Count subarrays with sum == k
seen = {0: 1}  # odometer reading -> how many times seen
cur = ans = 0
for x in nums:
    cur += x
    ans += seen.get(cur - k, 0)
    seen[cur] = seen.get(cur, 0) + 1

```

---

## 5. Binary Search ("Guess the Number")

* **Trigger:** Sorted array, rotated sorted array, or *"find the minimum/maximum value that satisfies X"*.
* **Mental Model:** Open a phone book straight in the middle. If the answer isn't there, you immediately throw away **half** the remaining pages. Repeat until the search space collapses.
* **Binary Search on Answer:** You don't need an input array to be sorted—you only need a monotonic yes/no question (`can_do(mid)`). Search between `min_possible` and `max_possible`.

```python
# Closed-interval template (avoids off-by-one bugs)
left, right = 0, len(arr) - 1
while left <= right:
    mid = left + (right - left) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid + 1
    else:
        right = mid - 1

```

---

## 6. Intervals ("Timeline Merge")

* **Trigger:** Overlapping meetings, calendars, busy times, or merging ranges `[start, end]`.
* **Mental Model:** Lay all appointments flat on a **timeline sorted by start time**. Walk left to right: if the next meeting starts before the current one ends, stretch the end time to cover both; otherwise, start a new block.
* **Overlap Check:** `[s1, e1]` and `[s2, e2]` overlap if `s1 <= e2 and s2 <= e1`.

```python
intervals.sort(key=lambda x: x[0])
merged = []
for s, e in intervals:
    if not merged or s > merged[-1][1]:
        merged.append([s, e])
    else:
        merged[-1][1] = max(merged[-1][1], e)

```

---

## 7. Monotonic Stack ("The Waiting Line")

* **Trigger:** *"Next greater element"*, *"next smaller element"*, *"days until a warmer temperature"*.
* **Mental Model:** A line of people waiting for someone **taller** to show up. As each new person arrives, anyone at the front of the line who is shorter immediately gets their answer and steps out of line. Everyone else joins the stack to wait.

```python
stack = []  # stores indices waiting for a bigger value
ans = [-1] * len(nums)
for i, x in enumerate(nums):
    while stack and nums[stack[-1]] < x:
        ans[stack.pop()] = x
    stack.append(i)

```

---

## 8. Alternating & Cycling (Modulo `%` — "The Clock Face")

Use `%` whenever values repeat, alternate, or wrap around a boundary—like numbers on a clock wrapping back to 12.

| Pattern | Expression | Notes |
| --- | --- | --- |
| Even / Odd toggle | `i % 2 == 0` | `True` on `0, 2, 4...` |
| Checkerboard / Alternating grid | `(r + c) % 2 == 0` | Alternates horizontally and vertically |
| Wrap forward in array of length `N` | `arr[i % N]` | Loops cleanly back to index `0` |
| Wrap backward / step left | `arr[(i - 1) % N]` | Python handles negative modulo cleanly |
| Every `k`-th item | `i % k == 0` | Triggers on `0, k, 2k...` |
| Rotate list left by `k` | `k %= len(arr); arr[k:] + arr[:k]` | Works even when `k >= len(arr)` |
| Rotate list right by `k` | `k %= len(arr); arr[-k:] + arr[:-k]` | Safe when `k > 0` |

```python
def create_board(dimensions):
    rows, cols = dimensions
    return [
        ["X" if (r + c) % 2 == 0 else "O" for c in range(cols)]
        for r in range(rows)
    ]

```

---

## 9. Grids & Diagonals (2D Matrix `rows x cols`)

| Pattern | Condition / Formula |
| --- | --- |
| Main diagonal (top-left → bottom-right) | `r == c` (constant `r - c`) |
| Anti-diagonal (top-right → bottom-left) | `r + c == n - 1` (constant `r + c`) |
| Border / Edge cells | `r == 0 or r == rows - 1 or c == 0 or c == cols - 1` |
| Interior cells | `0 < r < rows - 1 and 0 < c < cols - 1` |
| Upper triangle (above diagonal) | `c > r` (`c >= r` to include diagonal) |
| Lower triangle (below diagonal) | `r > c` (`r >= c` to include diagonal) |
| Flatten 2D `(r, c)` → 1D index `i` | `i = r * cols + c` |
| Unflatten 1D index `i` → 2D `(r, c)` | `r, c = divmod(i, cols)` |
| Group diagonals by key | `r - c` (main) / `r + c` (anti) |

---

## 10. Mirroring, Flipping & Rotation

For a list of length `n` or a grid of size `rows x cols` (`n x n` for in-place rotations):

| Transformation | Formula / Trick |
| --- | --- |
| Mirror index from the end | `n - 1 - i` |
| Horizontal flip (left ↔ right) | `(r, c) → (r, cols - 1 - c)` |
| Vertical flip (top ↔ bottom) | `(r, c) → (rows - 1 - r, c)` |
| Transpose (swap rows and columns) | `(r, c) → (c, r)` |
| Rotate 90° clockwise (`n x n`) | `(r, c) → (c, n - 1 - r)` or **Transpose + reverse each row** |
| Rotate 90° counter-clockwise (`n x n`) | `(r, c) → (n - 1 - c, r)` or **Transpose + reverse each col** |
| Rotate 180° | `(r, c) → (rows - 1 - r, cols - 1 - c)` |

```python
# Rotate n x n matrix 90° clockwise in-place
n = len(matrix)
for r in range(n):
    for c in range(r + 1, n):
        matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
for row in matrix:
    row.reverse()

```

---

## 11. Neighbors & Matrix Traversal

```python
# 4-direction (up, down, left, right)
dirs_4 = [(-1, 0), (1, 0), (0, -1), (0, 1)]

# 8-direction (includes diagonals)
dirs_8 = [
    (-1, -1), (-1, 0), (-1, 1),
    (0, -1),           (0, 1),
    (1, -1),  (1, 0),  (1, 1),
]

for dr, dc in dirs_4:
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols:
        pass  # Process valid neighbor grid[nr][nc]

```

**Spiral / Boundary Shrinking:** Track `top, bottom, left, right = 0, rows - 1, 0, cols - 1` and shrink each edge after traversing it while `top <= bottom and left <= right`.

---

## 12. Number, Digit & Range Shortcuts

| Pattern | Formula | Example |
| --- | --- | --- |
| Ceiling division (no `math.ceil`) | `(a + b - 1) // b` | `(7 + 3 - 1) // 3 == 3` |
| Sum of `1` to `n` | `n * (n + 1) // 2` | `n=5 → 15` |
| Sum of arithmetic progression | `k * (first + last) // 2` | `k` terms |
| Last digit / Drop last digit | `n % 10` / `n // 10` | `123 → 3`, `12` |
| Clamp `x` between `lo` and `hi` | `max(lo, min(x, hi))` | `max(0, min(12, 10)) == 10` |
| Manhattan distance (no diagonals) | `abs(r1 - r2) + abs(c1 - c2)` | Grid steps |
| Chebyshev distance (with diagonals) | `max(abs(r1 - r2), abs(c1 - c2))` | King moves on chessboard |
| Divisors check loop bound | `i * i <= n` | `O(sqrt(n))` |

---

## 13. Bit Manipulation & XOR Tricks

| Pattern | Expression | Why it works |
| --- | --- | --- |
| Check odd / even | `n & 1` | `1` if odd, `0` if even |
| Check power of 2 | `n > 0 and (n & (n - 1)) == 0` | Only one bit set |
| Clear lowest set bit | `n &= (n - 1)` | Counts set bits fast (Brian Kernighan) |
| Isolate lowest set bit | `n & -n` | Used in Fenwick trees |
| Multiply / Divide by `2^k` | `n << k` / `n >> k` | Bit shift |
| Find single non-duplicate | `res ^= x` | `a ^ a == 0`, `a ^ 0 == a` |
| Check if `k`-th bit is set | `(n >> k) & 1` | `0`-indexed from right |
| Set / Clear / Toggle `k`-th bit | `n | (1 << k)`/`n & ~(1 << k)`/`n ^ (1 << k)` |

---

## 14. The 3-Step Habit for Spotting Patterns

1. **Start with brute force out loud.** It's completely fine! Translate the English prompt into the simplest working loop first.
2. **Ask how to delete the inner loop.** Almost every interview pattern exists to avoid re-scanning data you already walked past:
* *Need to know if I saw a specific value?* → Hash Map ("Waiting Room")
* *Need a sum of a range?* → Prefix Sum ("Odometer")
* *Need to track a consecutive chunk?* → Sliding Window ("Rubber Band")
* *Array already sorted?* → Two Pointers or Binary Search


3. **Write down the pattern name after solving.** Your brain builds a lookup cache over time—naming the pattern is what turns a one-off solution into an instinct.

```

```