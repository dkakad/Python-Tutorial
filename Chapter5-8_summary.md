# Python Tutorial Ch 5–8: Key Points

Progress: Ex 1–12 pass (Ch 5–7). Ex 13–15 (Ch 8) still to do.

## Watch for these first
These four caused most of the bugs, in this assignment and the last one.

| Mistake | Example | Fix |
|---|---|---|
| **Rebinding vs mutating** | `nums = new_list`, `cart = []` | `nums[:] = new_list`. `=` only moves the local name; the caller still has the old list |
| **Discarding a return value** | `text.lower()`, `json.load(f)`, `"".join(...)` alone on a line | Strings are immutable, so methods return a *new* value: `s = s.lower()` |
| **The comma makes a tuple** | `(value)`, `case ('undo'):` | `(value,)`, `case ('undo',):` |
| **Shadowing built-ins** | `map = {}`, `transpose = [...]`, `dict`, `sum` | Use names like `groups`, `result` |

Also:
- **Using something that doesn't exist yet:** `d[k].append()` with no list, `stack[-1]` on an empty stack, a loop variable used before its `for`.
- **Read the last line of the error first.** It usually names the bug, as in `KeyError: 2` or `unhashable type: 'set'`.

---

## Ch 5: Data structures

### Lists (Ex 1)
- `append(x)` adds to the end, `insert(i, x)` adds at a position, `remove(x)` removes the **first** match and raises `ValueError` if `x` is missing, `pop()` removes the last item and raises `IndexError` if the list is empty.
- Guard first: `if x in lst:`, `if lst:` (an empty list is falsy).
- `.sort()` sorts **in place and returns `None`**. `sorted(x)` returns a new list.

### Stack and queue (Ex 2)
- **Stack:** a list, with `append()` and `pop()`.
- **Queue:** `collections.deque`, with `append()` and `popleft()`. Popping from the front of a plain list is slow.
- `if stack and stack[-1] == ...`: the `and` stops early, so `[-1]` never runs on an empty list.
- `deque` is the class and `deq = deque(names)` is your object. `deque(names)` also copies, so `names` isn't changed.

### Comprehensions (Ex 3)
```python
[x*x for x in nums if x % 2 == 0]              # filter + transform
[x for row in m for x in row]                  # flatten: ONE list, `for`s read left to right
[[row[i] for row in m] for i in range(cols)]   # transpose: a list INSIDE a list
```
- To choose: is one element of the result **a value** (one set of brackets) or **a list** (nested brackets)?
- In a nested comprehension, the **outer** loop is the one written last.
- Don't use a comprehension for side effects, as in `[lst.append(x) for ...]`. Use a `for` loop.

### `del`, tuples, comparing sequences (Ex 4)
- `del items[1::2]` deletes a slice in place. `del` is a statement, so no parentheses.
- `(x,)` is a one-element tuple. `tuple("hi")` gives `('h', 'i')`, because it splits an iterable.
- Tuples compare item by item, so `(1, 10, 0) > (1, 9, 2)`. Strings compare character by character, so `"1.9" > "1.10"`.
- `max(items, key=f)` **compares** `f(item)` but **returns** the original item.
```python
max(versions, key=lambda v: tuple(int(p) for p in v.split(".")))
```

### Sets (Ex 5)
| `a & b` | `a - b` | `a ^ b` | `a \| b` |
|---|---|---|---|
| both | only a | exactly one | either |
- `{c for c in s}` is a set comprehension. **`{}` is an empty dict**, so an empty set is `set()`.
- `(c for c in s)` is a **generator**: lazy, it runs only when something asks for values.
- Set elements and dict keys must be hashable, so a set can't contain a set.

### Dicts (Ex 6)
- `d[k]` raises `KeyError` if `k` is missing. Reading a key doesn't create it.
- `d.get(k, 0)` returns a default instead of raising. Use it for **counting**: `d[w] = d.get(w, 0) + 1`.
- `d.setdefault(k, []).append(x)` creates the list if missing. Use it for **grouping**.
- `for k in d` gives keys only. `for k, v in d.items()` gives pairs.
- `{v: k for k, v in d.items()}` inverts a dict, building a new one.
- `{a, b}` is a set and `{k: v}` is a dict.

### Looping techniques (Ex 7)
- `enumerate(items, start=1)` gives index and item. `zip(a, b)` stops at the shorter list.
- **Never change a collection while looping over it.** Build a new one, then copy it in with `lst[:] = new`. Changing a dict's size mid-loop raises `RuntimeError`.

---

## Ch 6: Modules (Ex 8–9)
```python
import sys
SIDES = {...}                       # module-level names: imports, then constants, then functions
def rect_area(w, h): ...
if __name__ == "__main__":          # runs only as a script, not when imported
    print(rect_area(float(sys.argv[1]), float(sys.argv[2])))
```
- `sys.argv[0]` is the **script name**. Arguments start at `[1]` and are always strings.
- **Package:** a folder with `__init__.py`. `__all__ = ["a", "b"]` controls what `from pkg import *` brings in.
- **Relative import** inside a package: `from . import cleaning` or `from .cleaning import normalize`.
- `dir(module)` lists its names, already sorted. Filter out private ones with `[n for n in dir(m) if not n.startswith("_")]`.
- `" ".join(s.split())` trims both ends and collapses inner whitespace in one go. `split()` with no arguments splits on any run of whitespace. `" ".join("hi")` gives `"h i"`, because a string is a sequence of characters.

---

## Ch 7: Input and output

### Format specs (Ex 10)
`{value!conversion:align width , .precision type}`

| Spec | Result |
|---|---|
| `f"{s:10}"` / `f"{s:<10}"` | left-align, width 10 (strings default left) |
| `f"{x:>8.2f}"` | right-align, width 8, 2 decimals (numbers default right) |
| `f"{0.425:.1%}"` | `42.5%` (multiplies by 100 and adds the `%`) |
| `f"{1234567:,}"` | `1,234,567` |
| `f"{v!r}"` | `repr()`: `'hi'` keeps its quotes, `3` stays `3` |
- Don't mix f-strings with `.format()`. An f-string is already filled in.

### Files (Ex 11–12)
```python
with open(path, "w", encoding="utf-8") as f:   # closed automatically, even on error
    for line in lines:
        f.write(line + "\n")                   # write() takes ONE str
```
| Mode | Meaning |
|---|---|
| `"r"` (default) | read |
| `"w"` | write, **replaces** the file |
| `"a"` | append to the end |
| `"rb"` / `"wb"` | binary: bytes, **no `encoding`** |
- **Two files:** `with open(a) as fin, open(b, "w") as fout:`. Each `open` gets its own `as`.
- `for line in f:` gives lines that **already end in `"\n"`**. Don't add another.
- `"\n".join(lines)` puts newlines *between* items, so the last line gets none.
- **JSON:** `json.dump(data, f)` takes **the data first, then the file**. `data = json.load(f)` must keep its result.
- **Missing file:** wrap only the loading in `try` / `except FileNotFoundError:`.
- **`seek(offset, whence)`:** `whence` is `0` for the start, `1` for the current position, `2` for the end. It **returns the new position**, so `f.seek(0, 2)` gives the file size. Seeking before the start raises `OSError`, so clamp with `max(0, size - n)`.

---

## Ch 8: Errors and exceptions (preview for Ex 13–15)
```python
try:
    risky()
except ValueError:          # catch specific types only, so other bugs still surface
    ...
except (KeyError, TypeError) as e:
    ...
else:                       # runs only if NO exception was raised
    ...
finally:                    # ALWAYS runs, even after return or an uncaught error
    ...
```
- Keep the `try` block small: only the line that can fail.
- `raise ValueError("message")`. A custom exception is `class MyError(Exception): pass`, and a subclass is caught by its parent's `except`.
- `raise NewError("msg") from e` chains the errors and sets `__cause__`.
- `e.args` holds the arguments the exception was created with.
- `ExceptionGroup("msg", [e1, e2])` raises several errors together. `except* ValueError:` handles every matching error in the group, and `return` isn't allowed inside it.
- `e.add_note("context")` attaches extra information, shown in the traceback.
