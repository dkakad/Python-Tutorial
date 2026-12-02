# Python Tutorial Ch 1–4: Key Points

## 1. Strings
- Index: `s[0]`, `s[-1]` (last). Slice: `s[a:b]` (b excluded).
- `"*" * 3` → `"***"`, `"a" + "b"` → `"ab"`.
- Split in half: `s[len(s)//2:] + s[:len(s)//2]`.

## 2. Lists
- Multiple assignment: `a, b = b, a + b` (Fibonacci).
- Slice assignment edits **in place**: `items[1:-1] = ["..."]`.
- Aliasing: `alias = data` → same list, changes show in both.
- Functions that modify in place usually return `None`.

## 3. if / elif / else
- Check invalid cases first, then go top-down: `elif score >= 80` already implies `< 90`.

## 4. for / else
- `else` on a loop runs only if the loop **didn't `break`**.
- Prime check: inner loop breaks on a divisor; `else` → prime.

## 5. break & continue
- `continue` → skip to next item. `break` → exit loop.
- **Order matters**: put the `break` check first if it must always win.

## 6. match (structural pattern matching)
- Match the whole subject: `match command:`, not `command[0]`.
- `case ("go", direction):` checks it's a sequence, has length 2 and starts with `"go"`, then binds `direction`.
- Quoted = literal to compare; bare name = capture.
- `|` joins patterns: `case ("quit",) | ("exit",):`
- `_` = wildcard / fallback.
- One-element tuple needs a comma: `("quit",)`, not `("quit")`.

## 7. Mutable default trap
- Defaults are created **once**, so `basket=[]` is shared across calls.
- Fix:
  ```python
  def add_item(item, basket=None):
      if basket is None:
          basket = []
  ```

## 8. Special parameters `/` and `*`
```python
def f(pos_only, /, either, *, kw_only): ...
```
- Before `/`: positional only. After `*`: keyword only.
- `/` lets you rename params safely; `*` makes calls readable (`reverse=True`).

## 9. *args / **kwargs
- `*args` → **tuple** (use `list(args)` if a list is needed).
- `**kwargs` → **dict**. Merge dicts: `d1 | d2` (3.9+).
- Don't shadow built-ins (`dict`, `sum`, `list`) as variable names.

## 10. lambda
- `key=` takes **one** element and returns the value to sort by:
  `pairs.sort(key=lambda p: p[1])`
- `.sort()` → in place, returns `None`. `sorted()` → new list.
- Return a function: `return lambda x: x * n`.

## 11. Unpacking
| Where | Effect |
|---|---|
| `def f(*args)` | **packs** arguments into a tuple |
| `f(*lst)` | **unpacks** a list into arguments |
| `f(**d)` | unpacks a dict into keyword args |
- Guard against an empty input: `if not nums: return 0`.

## 12. Docstrings & annotations
```python
def area(width: float, height: float = 1.0) -> float:
    """Return the area of a rectangle."""
```
- Docstring = first string in the body (comments don't count).
  First line: short sentence, capital letter, ends with `.`.
- Stored in `f.__doc__` and `f.__annotations__`.
- Annotations are **not enforced** at runtime; they're hints for people and tools.

## Common mistakes seen
- Missing spaces in string concatenation (`'Going' + d`).
- Comparing a tuple to a string in `match`.
- Code left after `return` (never runs).
- Returning a tuple where a list was expected.
