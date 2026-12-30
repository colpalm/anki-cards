# Python Fundamentals Anki Cards

## Sources
- [NeetCode Python for Beginners](https://neetcode.io/problems/python-hello-world/question)
- [NeetCode Python for Coding Interviews](https://neetcode.io/problems/python-sort-ascending/question)
- [Python 3 Programming Specialization](https://www.coursera.org/specializations/python-3-programming)


## Cards

### Floor Division with Negatives
<!-- anki:1766465706077 -->
**Front:**
What is the result of `-7 // 2` in Python? Why?

**Back:**
`-4`

Floor division rounds *down* (toward negative infinity), not toward zero.
- `-7 / 2 = -3.5`
- Rounding down gives `-4`

Contrast with integer division in C/Java which truncates toward zero (would give `-3`).

---

### Boolean Operator Precedence
<!-- anki:1766465876306 -->
**Front:**
What is the order of precedence for Python's boolean operators `not`, `and`, `or`?

**Back:**
`not` → `and` → `or` (highest to lowest)

Example:
```python
not True or True and False
# Evaluates as: ((not True) or (True and False))
# = (False or False)
# = False
```

Use parentheses to make intent clear.

---

### Falsy Values
<!-- anki:1766465908292 -->
**Front:**
List all the falsy values in Python (9 listed).

**Back:**
- `False`
- `None`
- `0` (int)
- `0.0` (float)
- `""` (empty string)
- `[]` (empty list)
- `{}` (empty dict)
- `set()` (empty set)
- `()` (empty tuple)

Pythonic: `if my_list:` instead of `if len(my_list) > 0:`

---

### Mutable Default Argument Pitfall
<!-- anki:1766466036078 -->
**Front:**
What's wrong with this code?
```python
def append_to(item, lst=[]):
    lst.append(item)
    return lst
```

**Back:**
The default list `[]` is created **once** at function definition, not on each call. All calls share the same list object.

```python
append_to(1)  # [1]
append_to(2)  # [1, 2] — not [2]!
```

**Fix:** Use `None` as default:
```python
def append_to(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst
```

---

### String Reversal with Slicing
<!-- anki:1766466137793 -->
**Front:**
How do you reverse a string in Python using slicing? Explain why it works.

**Back:**
```python
s[::-1]
```

Slicing syntax: `s[start:end:step]`
- `step = -1`: traverse backward
- A negative step only changes the **defaults** for omitted bounds: `start` defaults to the last element, `end` to before the beginning. Explicit bounds are never swapped — the walk still has to reach `end` by stepping backward from `start`, or you get an empty result.

```python
"hello"[::-1]     # "olleh"
"hello"[2:5:-1]   # ""  — can't reach index 5 going backward from 2
"hello"[4:1:-1]   # "oll"
```

Works the same for lists and tuples.

---

### Negative Indexing
<!-- anki:1766466175422 -->
**Front:**
Given `lst = [10, 20, 30, 40, 50]`, what do these return?
- `lst[-1]`
- `lst[-2]`
- `lst[-3:]`

**Back:**
- `lst[-1]` → `50` (last element)
- `lst[-2]` → `40` (second to last)
- `lst[-3:]` → `[30, 40, 50]` (last three elements)

Negative indices count backward from the end, starting at `-1`.

---

### Dictionary .get() Method
<!-- anki:1766466247442 -->
**Front:**
What's the difference between `d[key]` and `d.get(key, default)`?

**Back:**
`d[key]`: Raises `KeyError` if key doesn't exist.

`d.get(key, default)`: Returns `default` if key doesn't exist (no error). If `default` is omitted, returns `None`.

```python
d = {"a": 1}
d["b"]           # KeyError
d.get("b", 0)    # 0
d.get("b")       # None
```

Useful for counting:
```python
freq[x] = freq.get(x, 0) + 1
```

---

### Empty Set Creation
<!-- anki:1766466290955 -->
**Front:**
How do you create an empty set in Python? What does `{}` create?

**Back:**
```python
empty_set = set()    # empty set
empty_dict = {}      # empty dict (NOT a set!)
```

`{}` creates an empty **dictionary**, not a set.

Non-empty sets use braces: `{1, 2, 3}`

```python
type({})      # <class 'dict'>
type(set())   # <class 'set'>
type({1})     # <class 'set'>
```

---

### Generator Expression vs List Comprehension
<!-- anki:1766466851032 -->
**Front:**
What's the difference between these two? When would you use one over the other?
```python
sum([x * x for x in range(1000000)])
sum(x * x for x in range(1000000))
```

**Back:**
First: **List comprehension** — creates entire list in memory, then passes to `sum()`.

Second: **Generator expression** — yields values one at a time, never storing the full list.

```python
[x * x for x in range(1000000)]  # Allocates ~8MB for the list
(x * x for x in range(1000000))  # Allocates almost nothing
```

**Use generator expressions when:**
- Passing directly to a function that consumes iterables (`sum`, `max`, `min`, `''.join()`)
- Processing large/infinite sequences
- You only need to iterate once

**Use list comprehensions when:**
- You need to index into results or iterate multiple times
- You need `len()` or other list methods

---

### Different Error Types
<!-- anki:1766466900410 -->
**Front:**
Describe the three types of errors:
- **Syntax Error**
- **Runtime Error**
- **Logical Error**

**Back:**
- **Syntax errors** occur when the code is not written correctly according to the rules of the programming language. It's not so different from a spelling or grammar error in a human language, except that computers are much less forgiving. e.g. a missing quote or parenthesis
- A **runtime error** is an error that occurs while the program is running. That means the syntax of the program itself is fine. It is usually caused by something that the programmer did not anticipate. Runtime errors can be difficult to debug because they may not always occur consistently. For example, if we programmed a calculator and the user tries to divide by zero, we will get a runtime error.
- A **logical error** is an error that occurs when the program runs without crashing or producing an error, but the output is not what the programmer intended. This is commonly known as a bug. Logical errors can be difficult to find because as programmers we have to identify which lines of code are causing the incorrect output. There are various techniques to debug logical errors, but in large programs, it can still be very challenging.

---

### .sort() vs sorted()
<!-- anki:1766520326473 -->
**Front:**
What's the difference between `list.sort()` and `sorted(list)`? Give the time and space complexity of each.

**Back:**
`.sort()`: Sorts **in-place**, returns `None`
- Modifies the original list
- Space: O(1)

`sorted()`: Returns a **new sorted list**
- Original list unchanged
- Space: O(n)

```python
nums = [3, 1, 2]
nums.sort()        # nums is now [1, 2, 3], returns None

nums = [3, 1, 2]
result = sorted(nums)  # result is [1, 2, 3], nums unchanged
```

Both have O(n log n) time complexity (Timsort).

---

### Reverse Sorting
<!-- anki:1766520425766 -->
**Front:**
How do you sort a list in descending order in Python? Show two approaches.

**Back:**
**Option 1:** Use `reverse=True` parameter
```python
nums = [3, 1, 2]
nums.sort(reverse=True)  # [3, 2, 1]

# Or with sorted()
sorted(nums, reverse=True)  # [3, 2, 1]
```

**Option 2:** Sort then reverse
```python
nums.sort()
nums.reverse()  # [3, 2, 1]
```

Prefer `reverse=True` — cleaner and single operation.

---

### Custom Sort with key Parameter
<!-- anki:1766521065046 -->
**Front:**
How does the `key` parameter work in Python's `sort()`/`sorted()`? 

**Back:**
The `key` parameter accepts a function that transforms each element for comparison (original values are preserved).

```python
# Using a built-in function
words = ["banana", "kiwi", "apple"]
words.sort(key=len)  # ['kiwi', 'apple', 'banana']

# Using a lambda for custom logic
pairs = [(1, 5), (3, 2), (2, 8)]
pairs.sort(key=lambda x: x[1])  # [(3, 2), (1, 5), (2, 8)]

# Other common keys
nums = [-5, 2, -3]
sorted(nums, key=abs)           # [2, -3, -5]

fruits = ["Apple", "banana"]
sorted(fruits, key=str.lower)   # ['Apple', 'banana']
```

**Lambda format:** `lambda <param>: <expression>`

---

### Lambda Functions for Sorting
<!-- anki:1766520664900 -->
**Front:**
What is a lambda function? Write a lambda to sort a list of tuples by their second element.

**Back:**
A **lambda** is an anonymous single-expression function.

Format: `lambda <params>: <expression>`

```python
pairs = [(1, 5), (3, 2), (2, 8)]
pairs.sort(key=lambda x: x[1])
# Result: [(3, 2), (1, 5), (2, 8)]
```

Equivalent named function:
```python
def get_second(x):
    return x[1]
pairs.sort(key=get_second)
```

Use lambdas for simple, one-off sort keys.

---

### Multi-Level Sorting with Tuple Keys
<!-- anki:1770777224674 -->

**Front:**
How do you sort by multiple criteria in Python (e.g., by score descending, then by name ascending for ties)?

**Back:**
Return a **tuple** from the `key` function — Python compares tuples element-by-element, so each position acts as a tiebreaker.

```python
students = [
    {'name': 'Alice', 'score': 90},
    {'name': 'Charlie', 'score': 85},
    {'name': 'Bob', 'score': 90},
]

students.sort(key=lambda s: (-s['score'], s['name']))
# [{'name': 'Alice', 'score': 90},
#  {'name': 'Bob', 'score': 90},
#  {'name': 'Charlie', 'score': 85}]
```

- **Negate numeric values** (`-score`) to reverse that field's order
- **Strings can't be negated** — if you need strings descending, use a separate `.sort()` call (Python's sort is stable, so earlier sorts are preserved as tiebreakers)

---

### String Sorting (Lexicographical)
<!-- anki:1766521609337 -->
**Front:**
How are strings sorted by default in Python? What's the result of sorting `["grape", "Apple", "banana"]`?

**Back:**
Strings sort **lexicographically** (dictionary order) based on Unicode values.

**Uppercase letters come before lowercase!**

```python
fruits = ["grape", "Apple", "banana"]
fruits.sort()
# Result: ['Apple', 'banana', 'grape']
```

For case-insensitive sort:
```python
fruits.sort(key=str.lower)
# Result: ['Apple', 'banana', 'grape']
```

---

### Unpacking
<!-- anki:1766521660839 -->
**Front:**
What is unpacking in Python? Show how to unpack a list/tuple, swap variables, and unpack in a loop.

**Back:**
**Unpacking** extracts values from an iterable into individual variables.

```python
# Basic unpacking
point = [3, 5]
x, y = point  # x = 3, y = 5

# Swap variables (no temp needed!)
a, b = b, a

# Loop unpacking
points = [[0, 0], [2, 4], [3, 6]]
for x, y in points:
    print(f"x: {x}, y: {y}")
```

Must have matching number of variables:
```python
x, y = [1, 2, 3]  # ValueError: too many values to unpack
```

---

### Starred Unpacking (`*`)
<!-- anki:1788232661563 -->
**Front:**
Plain unpacking requires an exact match of variables to values. How do you unpack a variable-length iterable?

**Back:**
Prefix one variable with `*` — it absorbs however many items are left over.

```python
first, *rest = [1, 2, 3, 4]   # first = 1,  rest = [2, 3, 4]
*init, last = [1, 2, 3, 4]    # init = [1, 2, 3],  last = 4
a, *mid, b = [1, 2, 3, 4]     # a = 1,  mid = [2, 3],  b = 4
```

- The starred name is **always a list**, even when the source is a tuple or string, and even when it absorbs nothing (`a, *rest = [1]` → `rest = []`)
- At most one `*` per assignment — otherwise the split is ambiguous
- Non-starred names still must be satisfied: `a, b, *rest = [1]` raises `ValueError`
- Useful for discards: `first, *_ = row`

---

### `*` and `**`: Collect vs Spread
<!-- anki:1788233028932 -->
**Front:**
`*` and `**` show up in function definitions, function calls, assignments, and literals. What decides whether they collect or spread?

**Back:**
Whether the starred expression is a **target** (a name being bound) or a **value** (an object being passed along).

- **Target** — parameter in a `def`, name on the left of `=` → **collects** loose values into one object
- **Value** — argument in a call, element in a literal → **spreads** one object into loose values

```python
# Targets — collect
def f(*args): ...      # f(1, 2, 3)  ->  args = (1, 2, 3)
first, *rest = xs      # [1, 2, 3]   ->  first = 1, rest = [2, 3]

# Values — spread
f(*[1, 2, 3])          # [1, 2, 3]   ->  f(1, 2, 3)
combined = [*xs, *ys]  # [1, 2, 3], [4, 5]  ->  [1, 2, 3, 4, 5]
```

Not "definition vs call" — assignment and literals obey the same rule with no function involved. The two directions are exact inverses.

---

### Spreading Arguments at a Call Site
<!-- anki:1788233124669 -->
**Front:**
Given `args = [3, 5]` and `config = {"host": "localhost", "port": 8080}`, how do you pass each into a function as individual arguments?

**Back:**
```python
dist(*args)        # same as dist(3, 5)
connect(**config)  # same as connect(host="localhost", port=8080)
```

- `*` spreads **any iterable** into positional args — tuples, sets, generators, not just lists
- `**` spreads a mapping into keyword args; keys must be strings
- Mix freely with literal arguments; position is what matters: `f(0, *a, 9, **kw)`

The same `*` works inside list/tuple/set literals, where it beats `+` because it accepts a mix of iterable types:
```python
[*some_tuple, *some_set, *some_gen]   # one flat list; `+` can't do this
```

---

### `def f(*args, **kwargs)`
<!-- anki:1788233268774 -->
**Front:**
What do `*args` and `**kwargs` do in a function definition, and what type is each?

**Back:**
They collect any arguments the named parameters didn't claim.

```python
def log(level, *args, **kwargs):
    print(level, args, kwargs)

log("INFO", 1, 2, user="ana")
# INFO (1, 2) {'user': 'ana'}
```

- `*args` → leftover positionals, always a **tuple**
- `**kwargs` → leftover keywords, always a **dict**
- Both are optional and empty (not `None`) when nothing is left over

The classic use is a wrapper that forwards arguments it doesn't need to understand:
```python
def wrapper(*args, **kwargs):
    return wrapped(*args, **kwargs)   # collect, then spread
```

---

### Enumerate
<!-- anki:1766521730847 -->
**Front:**
What does `enumerate()` do? Why use it instead of `range(len(list))`?

**Back:**
`enumerate()` returns an iterator of `(index, element)` tuples.

```python
names = ['Alice', 'Bob', 'Charlie']

# Pythonic way
for i, name in enumerate(names):
    print(i, name)

# Instead of
for i in range(len(names)):
    print(i, names[i])
```

More readable and less error-prone than manual indexing.

Optional start index:
```python
for i, name in enumerate(names, start=1):
    print(i, name)  # 1 Alice, 2 Bob, 3 Charlie
```

---

### Zip
<!-- anki:1766521854172 -->
**Front:**
What does `zip()` do? What is its time and space complexity?

**Back:**
`zip()` iterates over multiple iterables in parallel, yielding tuples.

```python
names = ['Alice', 'Bob', 'Charlie']
scores = [90, 85, 88]

for name, score in zip(names, scores):
    print(f"{name}: {score}")
# Alice: 90
# Bob: 85
# Charlie: 88
```

**Complexity:** `zip()` returns an iterator — O(1) to create, O(1) space. It doesn't build a list in memory, so it's memory-efficient for large sequences.

Stops at shortest iterable:
```python
list(zip([1, 2, 3], ['a', 'b']))  # [(1, 'a'), (2, 'b')]
```

---

### Iterable vs Iterator vs Generator
<!-- anki:1791948600759 -->
**Front:**
How do iterables, iterators, and generators relate? Why can you loop over a list twice but not a `zip()` result?

**Back:**
Each is a subset of the next: **generator ⊂ iterator ⊂ iterable**.

- **Iterable** — has `__iter__()`, which returns a **fresh** iterator each call. Holds no position, so it's re-iterable (`list`, `str`, `dict`, `range`).
- **Iterator** — has `__next__()` (returns the next value or raises `StopIteration`), and its `__iter__()` returns **itself**. Holds position, so it's one-shot (`zip`, `map`, `enumerate`, files).
- **Generator** — an iterator you write with `yield`; Python implements `__iter__`/`__next__` and saves local state between calls.

```python
nums = [1, 2]
iter(nums) is iter(nums)   # False — new iterator each time
z = zip(nums, nums)
iter(z) is z               # True — same exhausted object next loop
```

A `for` loop calls `iter()` once, then `next()` until `StopIteration` — which is why it accepts any iterable.

---

### Lazy Iterators Are One-Shot
<!-- anki:1788315319545 -->
**Front:**
What happens if you iterate twice over the result of `enumerate()`, `zip()`, `map()`, or `filter()`?

**Back:**
The second pass sees nothing. These return **one-shot iterators**, not reusable views — consuming one exhausts it permanently.

```python
e = enumerate(['a', 'b'])
list(e)   # [(0, 'a'), (1, 'b')]
list(e)   # [] — exhausted
```

This fails **silently** — you get an empty result, not an error. It bites when you pass an iterator to two functions, or loop after an early check:

```python
rows = filter(is_valid, data)
count = sum(1 for _ in rows)   # consumes rows
for r in rows:                 # never runs
    process(r)
```

**Fixes:** call `list()` once if you need multiple passes, or rebuild the iterator each time.

**Contrast:** `range` and dict views (`.keys()`, `.values()`, `.items()`) *are* re-iterable — they're views, not iterators.

---

### List pop() vs pop(index) Time Complexity
<!-- anki:1766549557241 -->
**Front:**
What's the time complexity difference between `list.pop()` and `list.pop(index)`? Why?

**Back:**
- `pop()` — O(1): Removes from the end, no shifting needed
- `pop(index)` — O(n): Must shift all elements after the removed index

```python
nums = [1, 2, 3, 4, 5]
nums.pop()      # O(1) - removes 5
nums.pop(0)     # O(n) - removes 1, shifts [2,3,4] left
```

**Implication:** When you need a LIFO structure (stack), use `append()`/`pop()`. Avoid `pop(0)` for queues — use `collections.deque` instead.

---

### List extend() vs Concatenation
<!-- anki:1766549652471 -->
**Front:**
What's the difference between `list.extend(other)` and `list + other`?

**Back:**
`extend()`: Modifies the list **in-place**, returns `None`
- Time: O(m) where m = len(other)
- Space: O(1) — no new list created

`+` concatenation: Creates a **new list**
- Time: O(n + m)
- Space: O(n + m) — allocates new list

```python
a = [1, 2]
b = [3, 4]

a.extend(b)    # a is now [1, 2, 3, 4], returns None
c = a + b      # c is new list, a unchanged
```

**Use `extend()`** when building up a list. **Use `+`** when you need the original unchanged.

---

### List Shallow Copy vs Deep Copy
<!-- anki:1766549806526 -->
**Front:**
When do you need `copy.deepcopy()` instead of `list.copy()` for lists?

**Back:**
**Shallow copy** (`list.copy()`, `list[:]`, `list(original)`): Copies the list structure but **shares references** to nested objects.

**Deep copy** (`copy.deepcopy()`): Recursively copies all nested objects.

```python
import copy

original = [[1, 2], [3, 4]]

shallow = original.copy()
shallow[0][0] = 99
print(original)  # [[99, 2], [3, 4]] — original changed!

deep = copy.deepcopy(original)
deep[0][0] = 0
print(original)  # [[99, 2], [3, 4]] — original unchanged
```

**Only mutation leaks through — rebinding doesn't.** Replacing a slot points it at a new object; the original still holds the old one.

```python
original = [[1, 2], [3, 4]]
shallow = original.copy()

shallow[0] = [9, 9]   # rebind: swaps shallow's reference
print(original)       # [[1, 2], [3, 4]] — unaffected
print(shallow)        # [[9, 9], [3, 4]]

shallow[1].append(5)  # mutate: same object both lists point to
print(original)       # [[1, 2], [3, 4, 5]] — leaked
```

**Rule:** Use `deepcopy()` when your list contains mutable objects (lists, dicts, sets, custom objects).

Notes:
- With deepcopy(), time complexity may be more than O(n) with nested sequences
- Dicts copy the same way, but the syntax hides it: `{**d}`, `dict(d)`, and `d1 | d2` are all shallow.

---

### List Membership Check is O(n)
<!-- anki:1766549911402 -->
**Front:**
What's the time complexity of `x in my_list`? If you need to do this check repeatedly, what should you use instead?

**Back:**
**O(n)** — Python must scan the list sequentially until it finds the element or reaches the end.

```python
my_list = [1, 2, 3, ..., 1000000]
999999 in my_list  # Checks up to 999,999 elements
```

**Implication:** If you need frequent membership checks, convert to a set:

```python
my_set = set(my_list)  # O(n) one-time cost
999999 in my_set       # O(1) per lookup
```

Lists are for ordered sequences. Sets are for fast membership testing.

---

### List insert() is O(n)
<!-- anki:1766550043369 -->
**Front:**
What is the time complexity of `list.insert(index, value)`? Why?

**Back:**
**O(n)**. Inserting at position `i` requires **shifting all elements from index `i` onward** one position to the right.

```python
nums = [1, 2, 3, 4, 5]
nums.insert(0, 0)  # Worst case: shifts ALL elements
# [0, 1, 2, 3, 4, 5]
```

- Insert at beginning: O(n) — shift everything
- Insert at end: O(1) — same as append
- Insert at middle: O(n) — shift half

**Prefer `append()`** when possible. If you need efficient insertion at both ends, use `collections.deque`.

---

### List Comprehension Limitations
<!-- anki:1766550176374 -->
**Front:**
What control flow statements can you NOT use inside a list comprehension?

**Back:**
You cannot use `break` or `continue` inside list comprehensions.

```python
# This won't work:
[x for x in range(10) if x == 5 break]  # SyntaxError

# Use a regular loop instead:
result = []
for x in range(10):
    if x == 5:
        break
    result.append(x)
```

List comprehensions are for **transformations and filtering**, not complex control flow. If you need `break`/`continue`, use a regular loop.

---

### List remove() — By Value, Not Index
<!-- anki:1766550250790 -->
**Front:**
How does `list.remove(...)` differ from `list.pop(...)`?

**Back:**
`remove(value)`: Deletes the **first occurrence** of a value
- Raises `ValueError` if not found
- O(n) — must search then shift

`pop(index)`: Deletes by **position** and returns the removed element
- Raises `IndexError` if out of bounds
- O(n) for arbitrary index, O(1) for last element

```python
nums = [1, 2, 3, 2, 4]

nums.remove(2)     # [1, 3, 2, 4] — removes first 2
nums.pop(1)        # [1, 2, 4] — removes element at index 1
```

**Use `remove()`** when you know the value. **Use `pop()`** when you know the position.

---

### List index() vs in Operator
<!-- anki:1766550348492 -->
**Front:**
When should you use `list.index(value)` vs `value in list`?

**Back:**
`value in list`: Returns `True`/`False` — use when you only need **existence**

`list.index(value)`: Returns the **position** — use when you need to know **where**

```python
names = ['Alice', 'Bob', 'Charlie']

# Just checking existence
if 'Bob' in names:
    print("Found!")

# Need the position
pos = names.index('Bob')  # 1
names[pos] = 'Robert'
```

**Caution:** `index()` raises `ValueError` if not found. Check with `in` first if unsure:

```python
if value in my_list:
    pos = my_list.index(value)
```

---

### Using a List as a Stack in Python
<!-- anki:1766599171292 -->
**Front:**
How do you use a list as a stack in Python? What operations (4 listed in card) do you use and what are their time complexities?

**Back:**
Python has no built-in stack—use a list with **LIFO** (Last In, First Out) semantics.

```python
stack = []
stack.append(1)      # Push
stack.append(2)
top = stack[-1]      # Peek (2)
removed = stack.pop() # Pop (2)
```

**Time Complexity:**
- `append(x)`: O(1)
- `pop()`: O(1)
- `[-1]` (peek): O(1)
- `len()`: O(1)

---

### Python Queue with collections.deque
<!-- anki:1766599236350 -->
**Front:**
How do you implement a FIFO queue in Python? Show the import and the enqueue/dequeue operations. (2 operations)

**Back:**
Use `collections.deque` for **FIFO** (First In, First Out) queues.

```python
from collections import deque

queue = deque()
queue.append(1)      # Enqueue: [1]
queue.append(2)      # Enqueue: [1, 2]
first = queue.popleft()  # Dequeue: returns 1, queue is [2]
```

- `append()` adds to the right (back of queue)
- `popleft()` removes from the left (front of queue)

Both operations are O(1).

---

### Why deque Over List for Queues
<!-- anki:1766599280861 -->
**Front:**
Why should you use `collections.deque` instead of a list for queue operations in Python?

**Back:**
**Lists are dynamic arrays**, **deques are doubly linked lists of fixed-size blocks**.

Removing from the front:
- `list.pop(0)`: **O(n)** — must shift all remaining elements left
- `deque.popleft()`: **O(1)** — just update pointers

```python
# Bad - O(n) per operation
queue = []
queue.append(1)
queue.pop(0)  # Shifts everything

# Good - O(1) per operation
from collections import deque
queue = deque()
queue.append(1)
queue.popleft()  # No shifting
```

**Note:** To pass work between threads, use `queue.Queue`. It adds locking plus blocking `get()`/`put()`, so consumers can safely wait for items.

---

### deque Operations and Time Complexity
<!-- anki:1766599354101 -->
**Front:**
What are the four `deque` operations for adding/removing from both ends, and their time complexities? What about indexing?

**Back:**
`deque` is a **double-ended queue**—efficient operations at both ends.

**Operations (all O(1)):**
- `append(x)` — add to right
- `appendleft(x)` — add to left
- `pop()` — remove from right
- `popleft()` — remove from left

**Indexing:**
- `[0]`, `[-1]` (first/last): **O(1)**
- `[i]` (arbitrary index): **O(n)**

```python
from collections import deque
d = deque([1, 2, 3])
d.appendleft(0)  # [0, 1, 2, 3]
d.pop()          # [0, 1, 2], returns 3
```

**Skippable Deep Dive — why arbitrary indexing is O(n):**

A `deque` is not a node-per-element linked list. It's a **doubly linked list of fixed-size blocks**, each holding 64 element pointers in a plain C array:

```
[ block0 ] <-> [ block1 ] <-> [ block2 ]
 64 slots       64 slots       64 slots
```

Looking up `d[i]` takes three steps:
- **Arithmetic (free)** — `i // 64` gives the block *number*, `i % 64` gives the slot
- **The walk (the O(n) part)** — hop that many `rightlink` pointers to reach the block
- **Array access (free)** — one direct offset into `block->data[slot]`

The block number is an **ordinal, not an address**. Blocks are separately allocated and scattered in memory, and the only record of where block 2 lives is the link field inside block 1 — so there is no way to jump straight there. Skipping the walk would require an array of block addresses, which adds complexity and occasional O(n) resizes. CPython chose cheap, predictable operations at the ends over fast indexing in the middle.

CPython walks from whichever end is closer, so the true cost is **O(min(i, n-i))**.

The 64-wide blocks make the walk 64x coarser than a node-per-element list, which hides the cost at small sizes — but dividing by a constant doesn't change the complexity class. Time for one `d[n//2]` lookup, compared with `list[n//2]` (flat at ~17 ns):
- n = 2,000 — ~29 ns (~2x slower)
- n = 20,000 — ~174 ns (~10x slower)
- n = 200,000 — ~9,000 ns (~540x slower)
- n = 2,000,000 — ~100,000 ns (~5,900x slower)

It degrades *worse* than linear once the block chain outgrows CPU cache: each hop is a dependent memory read that can't be prefetched, since you don't know the next address until the current read returns.

**Practical upshot:** never index into the middle of a large deque, and note that `deque` doesn't support slicing at all (`d[1:3]` raises `TypeError`) — use `itertools.islice`. If you need arbitrary indexing, you wanted a `list`.

---

### Working with 2D Lists: Indexing and Dimensions
<!-- anki:1766605446370 -->
**Front:**
How do you access elements and get dimensions (numbers of rows and columns) of a 2D list in Python?

**Back:**
**Accessing elements:** Use double indexing `grid[row][col]`

**Getting dimensions:**
- Rows: `len(grid)`
- Columns: `len(grid[0])` (assumes non-empty grid with uniform row lengths)

```python
grid = [
    [1, 2, 3],
    [4, 5, 6]
]

grid[0][2]       # 3 (row 0, column 2)
grid[1][0]       # 4 (row 1, column 0)

rows = len(grid)     # 2
cols = len(grid[0])  # 3
```

---

### The [[value] * n] * m Trap
<!-- anki:1766605499843 -->
**Front:**
Why does `[[0] * 3] * 2` cause unexpected behavior when modifying elements?

**Back:**
The `* 2` **replicates the reference** to the same inner list, not independent copies. Both rows point to the same list object in memory.

```python
grid = [[0] * 3] * 2
print(grid)       # [[0, 0, 0], [0, 0, 0]]

grid[0][0] = 1
print(grid)       # [[1, 0, 0], [1, 0, 0]] — both rows changed!
```

**Why:** `[0] * 3` creates one list. `* 2` creates a list containing two references to that same list.

This is one of the most common 2D list bugs in Python.

---

### Proper 2D Grid Initialization
<!-- anki:1766605539878 -->
**Front:**
How do you correctly initialize a 2D grid with a default value in Python? What is the time complexity?

**Back:**
Use **list comprehension** to create independent row lists:

```python
rows, cols = 2, 3

# Correct — each row is a new list
grid = [[0] * cols for _ in range(rows)]
grid[0][0] = 1
print(grid)  # [[1, 0, 0], [0, 0, 0]] — only first row changed

# Also correct (more explicit)
grid = [[0 for _ in range(cols)] for _ in range(rows)]
```

The outer comprehension runs `range(rows)` times, creating a **new** inner list each iteration.

**Time Complexity:** O(n × m) to initialize an n × m grid.

---

### Dict Deletion: del vs pop()
<!-- anki:1766607305715 -->
**Front:**
What's the difference between `del d[key]` and `d.pop(key)` for removing dictionary entries?

**Back:**
Both remove key-value pairs, but differ in return value and error handling:

**`del d[key]`**
- Removes the entry, returns nothing
- Raises `KeyError` if key doesn't exist

**`d.pop(key)`**
- Removes and **returns the value**
- Raises `KeyError` if key doesn't exist
- Can provide default: `d.pop(key, default)` — returns default instead of error

```python
d = {'a': 1, 'b': 2}

del d['a']              # d is now {'b': 2}
del d['x']              # KeyError: 'x'

value = d.pop('b')      # value = 2, d is now {}
d.pop('x')              # KeyError: 'x'
d.pop('x', 'missing')   # Returns 'missing', no error
```

**Tip:** For safe access without deletion, use `.get(key, default)`.

---

### defaultdict for Cleaner Code
<!-- anki:1766607457040 -->
**Front:**
What is `defaultdict` and what does it avoid?
- Can you provide a custom value?

**Back:**
`defaultdict` is a dict subclass that automatically creates missing keys with a default value. Avoids `KeyError` on first access.

```python
from collections import defaultdict

# With int — default is 0 (great for counting)
freq = defaultdict(int)
freq['a'] += 1          # No KeyError, 'a' starts at 0

# With list — default is [] (great for grouping)
groups = defaultdict(list)
groups['team'].append('Alice')  # No need to check if key exists

# With lambda — custom default value
scores = defaultdict(lambda: 100)
print(scores['new_player'])  # 100
```

**Common patterns:**
- `defaultdict(int)` — counting/frequency
- `defaultdict(list)` — grouping items
- `defaultdict(set)` — unique grouping
- `defaultdict(lambda: value)` — custom default

---

### Counter for Frequency Counting
<!-- anki:1766607575614 -->
**Front:**
What is `Counter` and how do you use it to count occurrences?
- What if you try to access a missing key?
- What is one useful method?

**Back:**
`Counter` is a dict subclass optimized for counting. Pass any iterable to count its elements.

```python
from collections import Counter

nums = [1, 2, 2, 3, 3, 3]
freq = Counter(nums)
print(freq)  # Counter({3: 3, 2: 2, 1: 1})

# Access counts (returns 0 for missing keys, no KeyError)
freq[3]     # 3
freq[100]   # 0

# Increment counts
freq[1] += 1  # freq[1] is now 2

# Merge counts with update()
more = [3, 4, 4]
freq.update(more)
print(freq)  # Counter({3: 4, 2: 2, 1: 2, 4: 2})
```

**When to use:**
- `Counter` — simplest for counting (pass iterable directly)
- `defaultdict(int)` — when you need more dict-like behavior
- `dict.get()` — when you can't import collections or want to stick to default classes

---

### Dict and Set Comprehension
<!-- anki:1766607825415 -->
**Front:**
What is the syntax for dict and set comprehension in Python?

**Back:**
Similar to list comprehension, but with different brackets:

**Dict comprehension** — use `{key: value for ...}`
```python
nums = [1, 2, 3]
squared = {n: n * n for n in nums}
# {1: 1, 2: 4, 3: 9}

# With condition
even_squared = {n: n * n for n in nums if n % 2 == 0}
# {2: 4}
```

**Set comprehension** — use `{value for ...}` (no colon)
```python
nums = [1, 2, 2, 3, 3, 3]
unique_doubled = {n * 2 for n in nums}
# {2, 4, 6}
```

**Comparison:**
- List: `[expr for ...]`
- Set: `{expr for ...}`
- Dict: `{key: value for ...}`
- Note: no tuple comprehension - must be explicit: `tuple(x for x in range(5))`

**if/else placement:**
```python
# Filter only — if comes AFTER for
[x for x in nums if x > 0]        # [1, 2, 3]

# Conditional expression — if/else comes BEFORE for
[x if x > 0 else 0 for x in nums] # [0, 0, 1, 2, 3]
```

---

### Iterating Over Dicts: keys(), values(), items()
<!-- anki:1766608493658 -->
**Front:**
What do `keys()`, `values()`, and `items()` return, and what are their time complexities?

**Back:**
They return reusable **view objects** (iterables)— live views into the dict, not copies. Views update automatically when the dict changes.

```python
d = {'a': 1, 'b': 2, 'c': 3}

d.keys()    # dict_keys(['a', 'b', 'c'])
d.values()  # dict_values([1, 2, 3])
d.items()   # dict_items([('a', 1), ('b', 2), ('c', 3)])

# Views are live — they reflect changes to the dict
keys = d.keys()
print(keys)     # dict_keys(['a', 'b', 'c'])
d['d'] = 4
print(keys)     # dict_keys(['a', 'b', 'c', 'd']) — updated!
```

**Time Complexity:**
- Creating the view: **O(1)** (it's just a reference)
- Iterating through: **O(n)**

**Common pattern** — use `items()` to loop over key-value pairs:
```python
for key, value in d.items():
    print(f"{key}: {value}")
```

**Note:** Since Python 3.7, dicts maintain insertion order, so these views iterate in the order keys were inserted.

Convert to list if needed: `list(d.keys())`

---

### Set Operations: add(), remove(), discard()
<!-- anki:1766608879264 -->
**Front:**
How do you add and remove elements from a set? What's the difference between the two removal methods?

**Back:**
**Adding elements:**
```python
s = set()
s.add('a')      # {'a'}
s.add('b')      # {'a', 'b'}
```

**Removing elements:**
```python
s = {'a', 'b', 'c'}

s.remove('a')   # {'b', 'c'} — raises KeyError if not found
s.discard('b')  # {'c'} — NO error if not found
s.discard('x')  # {'c'} — silent, no error
s.remove('x')   # KeyError: 'x'
```

**Key difference:**
- `remove()` — raises `KeyError` if element missing
- `discard()` — silently does nothing if element missing

**Note:** `pop()` exists but removes an arbitrary element (not random, just unspecified order). Use when you need any element from the set.

**Note:** Dicts don't have `.add()` — use `d[key] = value` for insertion.

---

### Tuple Keys in Dicts and Sets
<!-- anki:1766608946392 -->
**Front:**
Why can tuples be used as dict keys or set members, but lists cannot?

**Back:**
Dict keys and set members must be **hashable** (immutable). Tuples are immutable; lists are not.

```python
# Tuples work as keys
grid = {}
grid[(0, 0)] = 'start'
grid[(1, 2)] = 'end'

# Tuples work in sets
visited = set()
visited.add((0, 0))
visited.add((1, 2))
(0, 0) in visited  # True

# Lists do NOT work
grid[[0, 0]] = 'x'  # TypeError: unhashable type: 'list'
visited.add([0, 0]) # TypeError: unhashable type: 'list'
```

**Common pattern:** Use `(row, col)` tuples to track grid positions in BFS/DFS.

**Why?** If a list could be a key and you modified it after insertion, the hash would change and the dict/set couldn't find it anymore.

**Note:** A tuple containing mutable elements is also unhashable:
```python
hash((1, 2, [3, 4]))  # TypeError: unhashable type: 'list'
```

---

### What is a Heap / Priority Queue
<!-- anki:1767068140926 -->
**Front:**
What is a heap (priority queue)? What is the heap property? When do heaps shine compared to sorting? When should you not use them?

**Back:**
A **heap** is a data structure that efficiently maintains the minimum (or maximum) element for quick access.

- Python's `heapq` implements a **min heap** — smallest element always at top
- Implemented as a list under the hood

**Heap property:**
- **Min heap:** every parent ≤ its children
- **Max heap:** every parent ≥ its children

Unlike a BST, there's no left/right ordering — both children just need to satisfy the parent relationship.

**When heaps shine:**
- **Partial sorting** — need only the k smallest/largest elements
- **Stream processing** — data arrives continuously, need running min/max
- **Priority queues** — process items by priority, not arrival order

**When NOT to use:**
- Full sorting — just use `sorted()` which is already O(n log n) (same as popping every element off a heap)
- Need random access by index

---

### Python Heap Basics (push, peek)
<!-- anki:1767068736260 -->
**Front:**
How do you create a heap, add elements, and access the minimum in Python? What are the time complexities?

**Back:**
```python
import heapq

heap = []                    # Create empty heap (just a list)
heapq.heappush(heap, 3)      # Push element
heapq.heappush(heap, 1)
heapq.heappush(heap, 2)

top = heap[0]                # Peek at minimum (1)
```

**Time Complexity:**
- `heappush()`: **O(log n)** — appends to end, then sifts up (swaps with parent until heap property restored)
- `heap[0]` (peek): **O(1)**

**Space Complexity:** O(n) for n elements

**Note:** There's no `.top()` method — just index with `[0]`.

---

### Heap Pop
<!-- anki:1767069231097 -->
**Front:**
How do you remove and return the minimum element from a heap? What is the time complexity? What happens if the heap is empty?

**Back:**
`heapq.heappop(heap)`

```python
import heapq

heap = [1, 2, 3]  # Assume valid heap
heapq.heapify(heap)

smallest = heapq.heappop(heap)  # Returns 1, heap is now [2, 3]
```

**Time Complexity:** O(log n) — must restore heap property after removal

**Space Complexity:** O(1)

**Empty heap:** Raises `IndexError` if you pop from an empty heap.

```python
empty = []
heapq.heappop(empty)  # IndexError: index out of range
```

---

### heappushpop vs heapreplace
<!-- anki:1788923054676 -->
**Front:**
What do `heappushpop` and `heapreplace` do, and how do they differ? What pattern are they for?

**Back:**
Both combine a push and a pop into **one sift** instead of two — same O(log n), but they express "swap an element, keep the size fixed" in a single call.

**The difference is the order, and it matters:**
- `heappushpop(h, x)` — **pushes first**, then pops the min. If `x` is smaller than the current min, `x` comes straight back out and the heap is unchanged.
- `heapreplace(h, x)` — **pops first**, then pushes. Always evicts the current min, even when `x` is smaller than it.

```python
h = [5, 7, 9]
heapq.heappushpop(h, 2)  # returns 2, h unchanged — 2 was too small to belong
heapq.heapreplace(h, 2)  # returns 5, h now holds 2 — evicted 5 to make room for something worse
```

**The pattern: a bounded heap of size k for streaming top-k.**

```python
h = []
for x in stream:
    if len(h) < k:
        heapq.heappush(h, x)
    else:
        heapq.heappushpop(h, x)   # h stays at exactly k
# h holds the k largest, since the min gets kicked out each time
```

This is the shape behind `nlargest`, "keep the 10 best checkpoints", and top-k filtering.

**Use `heappushpop`** for top-k — the guard against admitting a too-small element is exactly what you want. Reaching for `heapreplace` here is a silent correctness bug: it drops a good element to admit a worse one.

**Use `heapreplace`** when the swap is unconditional — you're consuming the min and always have a successor to put in its place (e.g. merging k sorted streams: pop the smallest, push the next item from that same stream).

**Empty heap:** `heapreplace` raises `IndexError`; `heappushpop` just returns `x`.

---

### Heapify
<!-- anki:1767069281085 -->
**Front:**
How do you convert an existing list into a heap? Why is this more efficient than pushing elements one by one?

**Back:**
```python
import heapq

nums = [4, 2, 5, 3, 1]
heapq.heapify(nums)      # Converts in-place to valid heap

while nums:
    print(heapq.heappop(nums))  # 1, 2, 3, 4, 5
```

**Time Complexity:**
- `heapify()`: **O(n)**
- Pushing n elements one by one: **O(n log n)**

`heapify()` is faster because it builds the heap **bottom-up, sifting down**. In a binary tree, half the nodes are leaves (zero work), a quarter sift down 1 level, an eighth sift down 2, etc. Only the root sifts the full height. The expensive work is done by very few nodes.

Pushing one by one sifts each element **up** from the bottom. As the tree grows, most elements travel the full height — the expensive work is done by most nodes.

**Note:** Modifies the list in-place, returns `None`.

---

### Max Heap in Python
<!-- anki:1767069399217 -->
**Front:**
Python only provides a min heap. How do you implement a max heap?

**Back:**
**Negate values** when pushing and negate back when popping:

```python
import heapq

nums = [4, 2, 3, 5]

# Method 1: Push one by one
max_heap = []
for num in nums:
    heapq.heappush(max_heap, -num)

# Method 2: Heapify (more efficient)
max_heap = [-num for num in nums]
heapq.heapify(max_heap)

# Pop largest
largest = -heapq.heappop(max_heap)  # 5
next_largest = -heapq.heappop(max_heap)  # 4
```

**Key:** Negate going in, negate coming out.

---

### Custom Heap Priorities with Tuples
<!-- anki:1767069462862 -->
**Front:**
How do you create a heap with custom priorities in Python (e.g., sort by absolute value)?

**Back:**
Use **tuples** where the first element is the priority:

```python
import heapq

nums = [4, -2, 3, -5]
heap = []

for num in nums:
    heapq.heappush(heap, (abs(num), num))  # (priority, value)

while heap:
    priority, original = heapq.heappop(heap)
    print(original)  # -2, 3, 4, -5
```

**How it works:**
- Python compares tuples element-by-element
- First element (priority) determines heap order
- If priorities tie, compares second element, then third, etc.

**Common pattern:** `(priority, tiebreaker, value)` when you need to handle ties explicitly.

---

### nsmallest and nlargest
<!-- anki:1767070269351 -->
**Front:**
How do you efficiently find the k smallest or largest elements from a collection?

**Back:**
```python
import heapq

nums = [1, 6, 3, 5, 7, 9, 8, 10, 2, 12]

heapq.nsmallest(3, nums)  # [1, 2, 3] — sorted ascending
heapq.nlargest(3, nums)   # [12, 10, 9] — sorted descending
```

**Time Complexity** (m = input size, k = elements requested):

Python adapts based on k vs m:
- **k small relative to m:** O(m log k) — uses a heap of size k (most common case)
- **k close to m:** O(m log m) — switches to sorting internally
- **k = 1:** O(m) — effectively just `min()`/`max()`

**Counterintuitive implementation:**
- `nlargest` uses a **min heap** — the min lets you kick out the smallest of your "large" elements when a bigger one arrives
- `nsmallest` uses a **max heap** — the max lets you kick out the largest of your "small" elements when a smaller one arrives

**When to use what:**
- `nsmallest(k, data)` / `nlargest(k, data)` — when k is small relative to m (the typical use case)
- `sorted(data)[:k]` — when k is close to m
- `min(data)` / `max(data)` — when k = 1

**With key function:**
```python
words = ["banana", "pie", "apple"]
heapq.nsmallest(2, words, key=len)  # ['pie', 'apple']
```

---

### When to Use Sorted Containers
<!-- anki:1767149417972 -->
**Front:**
When should you use `SortedDict` or `SortedSet` from the `sortedcontainers` library instead of regular dict/set?

**Back:**
Python has no built-in sorted containers. Use `sortedcontainers` when you need:

- **Iterate in sorted order** — keys/elements always maintained in order
- **Access min/max efficiently** — get first/last without full scan
- **Range queries** — slice or iterate over a range of keys

**Trade-off:** O(log n) for all operations vs O(1) for regular dict/set.

```python
from sortedcontainers import SortedDict, SortedSet
```

**Use regular dict/set when:**
- You only need sorted output occasionally (just call `sorted()` - returns a list of keys)
- You need O(1) lookups and don't care about order

---

### SortedDict Basics
<!-- anki:1767149516931 -->
**Front:**
How do you create and use a `SortedDict`? Show insertion, access, deletion, and lookup.

**Back:**
```python
from sortedcontainers import SortedDict

sd = SortedDict()

# Insertion — O(log n)
sd['C'] = 90
sd['B'] = 80
sd['A'] = 70
print(sd)  # SortedDict({'A': 70, 'B': 80, 'C': 90})

# Access — O(log n)
print(sd['A'])  # 70

# Lookup — O(log n)
'B' in sd  # True

# Deletion — O(log n)
del sd['C']
sd.pop('B')  # Returns 80
```

Same interface as regular dict, but keys are always sorted. No duplicate keys allowed.

**All operations are O(log n)** (vs O(1) for regular dict).

---

### SortedDict popitem() with Index
<!-- anki:1767149987515 -->
**Front:**
How does `popitem()` work differently on a `SortedDict` compared to a regular dict?

**Back:**
`SortedDict.popitem()` accepts an optional index to remove by position in sorted order:

```python
from sortedcontainers import SortedDict

sd = SortedDict({'a': 1, 'b': 2, 'c': 3, 'd': 4})

sd.popitem()   # ('d', 4) — removes LAST (largest key)
sd.popitem(0)  # ('a', 1) — removes FIRST (smallest key)
```

**Contrast with regular dict:**
- Regular `dict.popitem()` removes in LIFO order (last inserted)
- `SortedDict.popitem()` removes by sorted position

**Time Complexity:** O(log n)

Raises `KeyError` if dict is empty.

---

### SortedSet Basics
<!-- anki:1767150110388 -->
**Front:**
How do you create and use a `SortedSet`? Show add, remove, discard, lookup, and clear.

**Back:**
```python
from sortedcontainers import SortedSet

ss = SortedSet()

# Add — O(log n)
ss.add(90)
ss.add(80)
ss.add(85)
print(ss)  # SortedSet([80, 85, 90])

# Lookup — O(log n)
80 in ss  # True

# Remove — O(log n)
ss.remove(90)   # Raises KeyError if not found
ss.discard(100) # No error if not found

# Clear — O(n)
ss.clear()
```

Elements always in ascending order. No duplicates allowed.

`remove()` vs `discard()` behavior is the same as regular sets.

---

### SortedSet pop() Behavior
<!-- anki:1767150243305 -->
**Front:**
How does `pop()` work on a `SortedSet`? How do you get the smallest vs largest element?

**Back:**
```python
from sortedcontainers import SortedSet

ss = SortedSet([80, 85, 90, 95])

ss.pop()   # 95 — removes and returns LARGEST (last index)
ss.pop(0)  # 80 — removes and returns SMALLEST (first index)
```

**Contrast with regular set:**
- Regular `set.pop()` removes an arbitrary element
- `SortedSet.pop()` removes by position in sorted order

**Time Complexity:** O(log n)

Raises `KeyError` if set is empty.

**Use case:** Efficiently track and remove min/max values.

---

### `with` Statement for File Handling
<!-- anki:1770696454553 -->
**Front:**
Why should you use `with open()` instead of manually calling `open()` and `close()`? Show the pattern.

**Back:**
`with` automatically closes the file when the block exits — even if an exception occurs. It also makes the file's lifecycle visually clear.

```python
with open('data.txt', 'r') as f:
    content = f.read()
# f is automatically closed here
```

Without `with`, you risk leaving files open if an error occurs between `open()` and `close()`.

```python
f = open('data.txt', 'r')
content = f.read()    # if this raises, close() never runs
f.close()
```

The `with` statement works with any **context manager** (not just files) — database connections, locks, etc.

---

### File Reading: readlines() vs Iterating the File Object
<!-- anki:1770696495533 -->
**Front:**
What's the difference between `f.readlines()` and iterating directly over a file object? When does it matter?

**Back:**
`f.readlines()` — loads **all lines into a list** in memory at once.

Iterating `for line in f:` — reads **one line at a time** (lazy iterator).

```python
with open('large_file.txt', 'r') as f:
    # Loads entire file into memory
    lines = f.readlines()

with open('large_file.txt', 'r') as f:
    # Memory efficient — one line at a time
    for line in f:
        process(line)
```

**When it matters:** Large files. `readlines()` on a 10GB file will try to allocate 10GB of memory. The iterator won't.

**Use `readlines()`** when you need indexing/slicing (e.g., `lines[1:]` to skip a header).
**Use the iterator** when you're processing sequentially and don't need random access.

**Other read methods:**
- `f.read()` — returns entire file as a **single string**
- `f.readline()` — returns the **next single line** (including `\n`)
  - Might use with a `while` loop pattern but iterator (`for line in f`) is more common

---

### map() Function
<!-- anki:1770783864547 -->
**Front:**
What does `map()` do, what does it return, and when would you use it over a list comprehension?

**Back:**
`map(function, iterable)` applies a function to every element and returns an **iterator** (wrap with `list()` to get a list).

```python
nums = [1, 2, 3]
list(map(str, nums))        # ['1', '2', '3']
list(map(lambda x: x * 2, nums))  # [2, 4, 6]
```

**List comprehensions are generally preferred** — they're more readable and Pythonic:
```python
[str(n) for n in nums]      # Preferred over map(str, nums)
[x * 2 for x in nums]       # Preferred over map(lambda x: x * 2, nums)
```

**When `map()` is a good fit:**
- Applying an **existing named function** to every element — `map(str, nums)` is arguably cleaner than `[str(n) for n in nums]`
- Chaining with other functional tools in a pipeline
- **Large/streaming data** — since it returns an iterator, elements are processed one at a time without building the full list in memory (list comprehensions materialize the entire list; generator expressions `(x for x in ...)` are the comprehension equivalent)

If you find yourself writing `map(lambda ..., seq)`, a list comprehension is almost always better.

---

### filter() Function
<!-- anki:1770783936941 -->
**Front:**
What does `filter()` do, what does it return, and when would you use it over a list comprehension?

**Back:**
`filter(function, iterable)` keeps only elements where the function returns `True`. Returns an **iterator**.

```python
nums = [1, 2, 3, 4, 5, 6]
list(filter(lambda x: x % 2 == 0, nums))  # [2, 4, 6]
```

**List comprehensions are generally preferred:**
```python
[x for x in nums if x % 2 == 0]  # Preferred — clearer intent
```

**When `filter()` is a good fit:**
- Filtering with an **existing named function** — `filter(str.isdigit, characters)` reads cleanly
- **Large/streaming data** — since it returns an iterator, elements are processed one at a time without building the full list in memory (list comprehensions materialize the entire list; generator expressions `(x for x in ...)` are the comprehension equivalent)
- Using `filter(None, iterable)` to remove falsy values:

```python
items = [0, 1, "", "hello", None, 42]
list(filter(None, items))  # [1, 'hello', 42]
```

The `filter(None, ...)` pattern is the one case where `filter()` is notably more concise than the comprehension equivalent (`[x for x in items if x]`).

---

### json.loads() vs json.dumps()
<!-- anki:1770864006253 -->
**Front:**
What do `json.loads()` and `json.dumps()` do? What do the "s" suffixes stand for?

**Back:**
Both are in the `json` module. The "s" stands for **string**.

- `json.loads(string)` — **load string** → parses a JSON string into a Python object (dict or list)
- `json.dumps(object)` — **dump string** → converts a Python object into a JSON string

```python
import json

# JSON string → Python object
data = json.loads('{"name": "Alice", "age": 30}')
data['name']  # 'Alice'

# Python object → JSON string
json.dumps(data)  # '{"name": "Alice", "age": 30}'
```

**Useful `dumps()` parameters for debugging:**
```python
json.dumps(data, indent=2)          # Pretty-print with indentation
json.dumps(data, sort_keys=True)    # Alphabetize keys
```

**Note:** There are also `json.load(file)` and `json.dump(obj, file)` (no "s") which read/write directly from/to file objects instead of strings.

---

### requests.get() Basics
<!-- anki:1770864191455 -->
**Front:**
How do you make an HTTP GET request in Python? What are the key attributes of the response object?

**Back:**
Use the `requests` module (third-party, install with `pip install requests`).

```python
import requests

# Basic request
resp = requests.get("https://api.example.com/data")

# With query parameters (handles URL encoding for you)
resp = requests.get("https://api.example.com/search", params={"q": "hello world", "limit": 5})
# Generates: https://api.example.com/search?q=hello+world&limit=5
```

**Key Response attributes:**
- `resp.status_code` — HTTP status (200 = success, 404 = not found, etc.)
- `resp.text` — response body as a string
- `resp.json()` — parse response body as JSON (shorthand for `json.loads(resp.text)`)
- `resp.url` — the actual URL that was requested (useful for debugging)

**Always use `params`** instead of manually building query strings — it handles special character encoding (spaces → `+`, quotes → `%22`, etc.).

**Alternatives:** `urllib` (built-in, more verbose) and `httpx` (newer, supports async natively).

---
