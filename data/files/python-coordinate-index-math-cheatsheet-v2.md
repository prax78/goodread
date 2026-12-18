# Python Coding Interview Patterns & Coordinate Math Cheatsheet (v2)

A comprehensive quick-reference guide to the recurring index, coordinate math, and algorithmic patterns that turn long simulations into clean, interview-ready Python solutions.

---

## 1. Alternating & Cycling (Modulo `%`)

Use `%` whenever values repeat, alternate, or wrap around a boundary.

| Pattern | Expression | Notes |
| --- | --- | --- |
| Even / Odd toggle | `i % 2 == 0` | `True` on `0, 2, 4...` |
| Checkerboard / Alternating grid | `(r + c) % 2 == 0` | Alternates both horizontally and vertically |
| Wrap forward in array of length `N` | `arr[i % N]` | Loops cleanly back to index `0` |
| Wrap backward / step left | `arr[(i - 1) % N]` | Python handles negative modulo cleanly |
| Every `k`-th item | `i % k == 0` | Triggers on `0, k, 2k...` |
| Rotate list left by `k` | `k %= len(arr); arr[k:] + arr[:k]` | Works even when `k >= len(arr)` |
| Rotate list right by `k` | `k %= len(arr); arr[-k:] + arr[:-k]` | Safe when `k > 0` |

### Quick Example: Checkerboard Grid
```python
def create_board(dimensions):
    rows, cols = dimensions
    return [
        ["X" if (r + c) % 2 == 0 else "O" for c in range(cols)]
        for r in range(rows)
    ]
```

---

## 2. Grids & Diagonals (2D Matrix `rows x cols`)

| Pattern | Condition / Formula |
| --- | --- |
| Main diagonal (top-left → bottom-right) | `r == c` (constant `r - c`) |
| Anti-diagonal (top-right → bottom-left) | `r + c == n - 1` (constant `r + c`) |
| Border / Edge cells | `r == 0 or r == rows - 1 or c == 0 or c == cols - 1` |
| Interior cells | `0 < r < rows - 1 and 0 < c < cols - 1` |
| Upper triangle (above diagonal) | `c > r` (use `c >= r` to include diagonal) |
| Lower triangle (below diagonal) | `r > c` (use `r >= c` to include diagonal) |
| Flatten 2D `(r, c)` → 1D index `i` | `i = r * cols + c` |
| Unflatten 1D index `i` → 2D `(r, c)` | `r, c = divmod(i, cols)` |
| Group diagonals by key | `r - c` (main) / `r + c` (anti) |

---

## 3. Mirroring, Flipping & Rotation

For a list of length `n` or a grid of size `rows x cols` (square `n x n` for in-place rotations):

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

## 4. Neighbors & Matrix Traversal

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

**Spiral / Boundary Shrinking Pattern:**
Track `top, bottom, left, right = 0, rows - 1, 0, cols - 1` and shrink each edge after traversing it while `top <= bottom and left <= right`.

---

## 5. Number, Digit & Range Shortcuts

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

## 6. Bit Manipulation & XOR Tricks

| Pattern | Expression | Why it works |
| --- | --- | --- |
| Check odd / even | `n & 1` | `1` if odd, `0` if even |
| Check power of 2 | `n > 0 and (n & (n - 1)) == 0` | Only one bit set |
| Clear lowest set bit | `n &= (n - 1)` | Great for counting set bits (Brian Kernighan) |
| Isolate lowest set bit | `n & -n` | Used in Fenwick trees |
| Multiply / Divide by `2^k` | `n << k` / `n >> k` | Bit shift |
| Find single non-duplicate element | `res ^= x` | `a ^ a == 0`, `a ^ 0 == a` |
| Check if `k`-th bit is set | `(n >> k) & 1` | `0`-indexed from right |
| Set / Clear / Toggle `k`-th bit | `n | (1 << k)` / `n & ~(1 << k)` / `n ^ (1 << k)` | Direct bit masks |

---

## 7. Two Pointers & Fast/Slow Pointers

* **Opposite ends (sorted arrays, palindromes, container area):**
```python
left, right = 0, len(arr) - 1
while left < right:
    if condition:
        left += 1
    else:
        right -= 1
```
* **Same direction / Slow & Fast (in-place deduplication, remove element):**
```python
slow = 0
for fast in range(len(arr)):
    if keep(arr[fast]):
        arr[slow] = arr[fast]
        slow += 1
```
* **Cycle detection (linked lists / implicit sequences — Floyd's Tortoise & Hare):**
  Move `slow` by 1 step and `fast` by 2 steps; if they meet, there is a cycle.

---

## 8. Sliding Window (Subarrays & Substrings)

* **Fixed-size window `k`:** Add `arr[right]`, subtract `arr[right - k]` once `right >= k`.
* **Variable-size window (longest/shortest valid subarray):**
```python
left = 0
for right in range(len(arr)):
    # expand window with arr[right]
    while window_invalid():
        # shrink window from arr[left]
        left += 1
    ans = max(ans, right - left + 1)
```

---

## 9. Prefix Sum & Hash Map Tricks

* **Range sum query `[l, r]` in `O(1)`:** Build `prefix = [0]` with cumulative sums; `sum(l..r) = prefix[r + 1] - prefix[l]`.
* **Count subarrays with sum == `k`:**
```python
seen = {0: 1}
cur = ans = 0
for x in nums:
    cur += x
    ans += seen.get(cur - k, 0)
    seen[cur] = seen.get(cur, 0) + 1
```
* **Frequency counting:** `counts = {}; counts[x] = counts.get(x, 0) + 1` (or `collections.Counter`).
* **Complement lookup (Two Sum style):** Store `seen[target - x] = i` or check `if target - x in seen:`.

---

## 10. Binary Search Template

Use the standard closed-interval template to avoid off-by-one bugs:

```python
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

* **Binary search on answer (monotonic condition):** Set `left, right = min_possible, max_possible` and search for the smallest valid value where `can_do(mid)` is `True`.

---

## 11. Intervals (Merge / Overlap)

* **Overlap check** for `[s1, e1]` and `[s2, e2]`: `s1 <= e2 and s2 <= e1` (or `max(s1, s2) <= min(e1, e2)`).
* **Merge overlapping intervals:**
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

## 12. Monotonic Stack (Next Greater / Smaller Element)

```python
stack = []  # stores indices
ans = [-1] * len(nums)
for i, x in enumerate(nums):
    while stack and nums[stack[-1]] < x:
        ans[stack.pop()] = x
    stack.append(i)
```

---

## 13. Quick Habit for Spotting Patterns in Interviews

1. **Write down small examples / indices** — list `(0, 0)`, `(0, 1)`, `(1, 0)` and look for what stays constant (`r + c`, `r - c`, `arr[i]`).
2. **Identify the constraint clue:**
   * Sorted array → Two Pointers or Binary Search
   * Contiguous subarray / substring → Sliding Window or Prefix Sum
   * "Next greater/smaller" → Monotonic Stack
   * Pair/duplicate/missing number → Hash Map or XOR
   * Grid / connected components → BFS/DFS with `dirs_4`
   * Overlapping times/ranges → Sort by start time + Merge
3. **Name the pattern** after solving a challenge so it jumps out immediately next time.
