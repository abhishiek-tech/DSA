# Sorting Algorithms Notes - I

## What We Covered
- Selection Sort
- Bubble Sort
- Insertion Sort

---

## 1. Selection Sort

### Core Idea
Every round — scan everything remaining, find the minimum, place it at the correct position.

Real life: You have numbers on paper. You scan all of them, find the smallest, put it first. Then scan the remaining, find the next smallest, put it second. Repeat.

```
[9, 3, 7, 1, 5]

round 1 → find min (1) → place at position 0 → [1, 3, 7, 9, 5]
round 2 → find min (3) → place at position 1 → [1, 3, 7, 9, 5]
round 3 → find min (5) → place at position 2 → [1, 3, 5, 9, 7]
round 4 → find min (7) → place at position 3 → [1, 3, 5, 7, 9] ✓
```

Key points:
- Sorted side grows from the LEFT
- Exactly ONE swap per round
- `j` loop only finds the minimum, never swaps

---

### Code

```python
def selection_sort(arr):
    n = len(arr)

    for i in range(n-1):              # n-1 rounds, filling positions left to right
        min_idx = i                    # assume current position is minimum

        for j in range(i+1, n):       # scan everything to the right of i
            if arr[j] < arr[min_idx]: # found something smaller
                min_idx = j           # update minimum position

        arr[i], arr[min_idx] = arr[min_idx], arr[i]  # place minimum at position i

    return arr


arr = [9, 3, 7, 1, 5]
print(selection_sort(arr))  # [1, 3, 5, 7, 9]
```

---

### Code Breakdown

**`n = len(arr)`**
Store length to use as loop boundary.

**`for i in range(n-1):`**
- `i` controls which position we are filling this round
- `n-1` because last element fills itself automatically
- `i=0` fills position 0, `i=1` fills position 1, and so on

**`min_idx = i`**
- Assume the element at position `i` is the minimum
- `j` loop will correct this if something smaller exists
- Stores INDEX not value

**`for j in range(i+1, n):`**
- Starts from `i+1` — no point checking `i` again
- Scans all remaining elements asking: "is anything smaller than current minimum?"
- Only updates `min_idx`, never swaps

**`arr[i], arr[min_idx] = arr[min_idx], arr[i]`**
- ONE swap after full scan
- Places the found minimum at position `i`
- Happens OUTSIDE `j` loop

---

### Key Points
- Always O(n²) — no early exit possible
- In place — O(1) space
- NOT stable — swap can reorder equal elements
- Minimum swaps — at most n-1 swaps (advantage over bubble sort)

---

## 2. Bubble Sort

### Core Idea
Compare two neighbours, swap if left is bigger than right, move one step right and repeat. The largest element bubbles to the end each round.

Real life: People standing in a line. Compare two neighbours, if left is taller swap them. Tallest person keeps getting swapped right until they reach the end.

```
[5, 3, 1, 2]

round 1:
[5,3,1,2] → swap → [3,5,1,2]
[3,5,1,2] → swap → [3,1,5,2]
[3,1,5,2] → swap → [3,1,2,5]  ← 5 locked ✓

round 2:
[3,1,2,5] → swap → [1,3,2,5]
[1,3,2,5] → swap → [1,2,3,5]  ← 3 locked ✓

round 3:
[1,2,3,5] → no swap needed    ← done ✓
```

Key points:
- Sorted side grows from the RIGHT
- Multiple swaps per round
- `swapped` flag allows early exit

---

### Code

```python
def bubble_sort(arr):
    n = len(arr)

    for i in range(n-1):                    # n-1 rounds maximum
        swapped = False                      # assume sorted at start of each round

        for j in range(n-1-i):              # shrinks each round — right side sorted
            if arr[j] > arr[j+1]:           # compare neighbours
                arr[j], arr[j+1] = arr[j+1], arr[j]  # swap
                swapped = True              # a swap happened

        if not swapped:                     # zero swaps = already sorted
            break

    return arr


arr = [5, 3, 1, 2]
print(bubble_sort(arr))  # [1, 2, 3, 5]
```

---

### Code Breakdown

**`for i in range(n-1):`**
- Counts rounds/passes — NOT swaps
- `n-1` rounds because last element sorts itself
- With 4 elements → 3 rounds needed

**`swapped = False`**
- Reset at start of EVERY round — not once outside
- If any swap happens → `swapped = True`
- If full round has zero swaps → array is sorted → stop early
- Without this: always runs n-1 rounds even on sorted array

**`for j in range(n-1-i):`**
- `j` always goes forward 0, 1, 2... (never reverse)
- Range shrinks by 1 each round because right side keeps growing with locked elements
- `n-1-i` = skip the already sorted right side

```
round i=0 → range(n-1) → scan all pairs
round i=1 → range(n-2) → skip last 1 (sorted)
round i=2 → range(n-3) → skip last 2 (sorted)
```

**Why 4,3,2,1 comparisons:**
- round 1 → 4 comparisons → biggest locked
- round 2 → 3 comparisons → 2nd biggest locked
- round 3 → 2 comparisons → 3rd biggest locked
- round 4 → 1 comparison  → done
- Total = 4+3+2+1 = n(n-1)/2 = O(n²)

**`arr[j], arr[j+1] = arr[j+1], arr[j]`**
- Swap neighbours immediately (unlike selection sort)
- Left side must mirror right side

**`if not swapped: break`**
- After inner loop: if zero swaps → sorted → exit early
- Best case: O(n) on already sorted array

---

### Key Points
- Worst/Average case: O(n²)
- Best case: O(n) — with `swapped` flag on sorted array
- In place — O(1) space
- Stable — equal elements never swap (strictly `>` not `>=`)
- More swaps than selection sort

---

## 3. Insertion Sort

### Core Idea
Like sorting cards in your hand. Pick one card at a time, insert it in the correct position among already sorted cards.

Real life: Cards dealt one by one. Every new card — find its correct spot among cards already in your hand and insert it there.

```
get 9  → hand: [9]
get 3  → 3 < 9  → insert before 9   → hand: [3, 9]
get 7  → 7 between 3 and 9          → hand: [3, 7, 9]
get 1  → 1 is smallest → goes first → hand: [1, 3, 7, 9]
get 5  → 5 between 3 and 7          → hand: [1, 3, 5, 7, 9]
```

Key points:
- Left side always sorted
- No "finding minimum" like selection sort
- Shifts elements right to make space, then inserts

---

### Code

```python
def insertion_sort(arr):
    n = len(arr)

    for i in range(1, n):                    # start from 1, first element already in hand
        key = arr[i]                          # pick up the card — save before shifting
        j = i - 1                             # start comparing from left of key

        while j >= 0 and arr[j] > key:       # shift bigger elements right
            arr[j+1] = arr[j]                 # shift right to make space
            j -= 1                            # move left

        arr[j+1] = key                        # place key in correct position

    return arr


arr = [9, 3, 7, 1, 5]
print(insertion_sort(arr))  # [1, 3, 5, 7, 9]
```

---

### Code Breakdown

**`for i in range(1, n):`**
- Starts from 1 — first element already "in hand"
- Each round picks the next element to insert
- Still n-1 rounds total

**`key = arr[i]`**
- Save the element before shifting begins
- Without this: value gets overwritten during shifts and lost

**`j = i - 1`**
- Start comparing just to the left of key
- Walks left through the sorted portion

**`while j >= 0 and arr[j] > key:`**
Two stop conditions:
- `j < 0` → reached beginning of array, insert here
- `arr[j] <= key` → found element smaller than key, insert right here

**`arr[j+1] = arr[j]`**
- Shift bigger element one position right to make space
- NOT a swap — just copying value rightward

**`j -= 1`**
- Move one step left to keep checking

**`arr[j+1] = key`**
- OUTSIDE while loop — very important
- `j` stopped exactly where key belongs
- `j+1` is the correct insertion position

---

### Full Trace Example

```
arr = [9, 3, 7, 1, 5]

i=1, key=3, j=0:
  arr[0]=9 > 3 → shift → [9,9,7,1,5], j=-1
  j<0 → stop
  arr[0] = 3 → [3,9,7,1,5] ✓

i=2, key=7, j=1:
  arr[1]=9 > 7 → shift → [3,9,9,1,5], j=0
  arr[0]=3 > 7 → False → stop
  arr[1] = 7 → [3,7,9,1,5] ✓

i=3, key=1, j=2:
  arr[2]=9 > 1 → shift → [3,7,9,9,5], j=1
  arr[1]=7 > 1 → shift → [3,7,7,9,5], j=0
  arr[0]=3 > 1 → shift → [3,3,7,9,5], j=-1
  j<0 → stop
  arr[0] = 1 → [1,3,7,9,5] ✓

i=4, key=5, j=3:
  arr[3]=9 > 5 → shift → [1,3,7,9,9], j=2
  arr[2]=7 > 5 → shift → [1,3,7,7,9], j=1
  arr[1]=3 > 5 → False → stop
  arr[2] = 5 → [1,3,5,7,9] ✓
```

---

### Key Points
- Worst/Average case: O(n²)
- Best case: O(n) — on already sorted array, while loop never runs
- In place — O(1) space
- Stable — equal elements never swap
- Best for small or nearly sorted arrays

---

## Comparison Table

| | Selection Sort | Bubble Sort | Insertion Sort |
|---|---|---|---|
| Core idea | Find min, place it | Swap neighbours | Pick and insert |
| Sorted side grows | Left | Right | Left |
| Swaps per round | Exactly 1 | 0 to n-1 | 0 (shifts, not swaps) |
| Best case | O(n²) | O(n) | O(n) |
| Worst case | O(n²) | O(n²) | O(n²) |
| Stable | No | Yes | Yes |
| Early exit | No | Yes (swapped flag) | Yes (while condition) |

---

## Common Bugs to Avoid

```python
# Bug 1 — wrong swap line
arr[i], arr[j] = arr[i], arr[j]   # ❌ copies same values
arr[i], arr[j] = arr[j], arr[i]   # ✅ actually swaps

# Bug 2 — storing index vs value
key = i        # ❌ stores index number
key = arr[i]   # ✅ stores actual value

# Bug 3 — wrong comparison
while j > key:        # ❌ comparing index with value
while arr[j] > key:   # ✅ comparing actual values

# Bug 4 — place key inside while loop
while ...:
    arr[j+1] = arr[j]
    j -= 1
    arr[j+1] = key    # ❌ inside loop, wrong!
arr[j+1] = key        # ✅ outside loop
```

---

## One Line Summary

```
selection sort → scan all, find minimum, ONE swap at end
bubble sort    → swap neighbours, biggest bubbles right
insertion sort → pick element, shift bigger ones left, insert in gap
```
