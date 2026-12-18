# Raven built-ins and core methods (3.16)

Everything on this page is in scope with no import.

## Builtin functions

| Call | Meaning |
|------|---------|
| `print(a, b, ...)` | print values separated by spaces, then a newline |
| `len(x)` | length of a `str` (characters), list, dict, or set |
| `range(n)`, `range(a, b)`, `range(a, b, step)` | the ints `0..n`, `a..b`, stepped |
| `sum(xs)`, `sum(xs, start)`, `min(xs)`, `max(xs)` | over a list, dict (its keys), set, string or generator (`min`/`max` panic when empty); `min(a, b, c)` and `key:` work too |
| `sorted(xs)`, `sorted(xs, key: f, reverse: true)`, `reversed(xs)` | new lists; the argument can be any iterable, so `sorted(d)` sorts a dict's keys |
| `list(x)` | a copy of a list, or a string's characters |
| `enumerate(xs)`, `enumerate(xs, start)`, `zip(a, b)` | lists of `(index, item)` and `(a, b)` tuples; on an `Iterator[T]`, `enumerate(it)` yields `(int, T)` tuples (`it.enumerate()` still yields `Indexed`) |
| `str(x)`, `int(x)`, `float(x)` | conversions; `int("42")` parses and panics on bad input |
| `abs(x)`, `round(x)`, `round(x, n)` | numbers; int `abs` panics on overflow, `round` sends halves to the even neighbor |
| `any(xs)`, `all(xs)`, `map(f, xs)`, `filter(f, xs)` | as in Python, returning lists; a builtin is a value, so `map(int, parts)` and `sorted(xs, key: len)` work |
| `ord(c)`, `chr(n)`, `divmod(a, b)`, `pow(a, b)` | codepoints and integer helpers |
| `bool(x)`, `hash(x)`, `repr(x)`, `input(prompt)` | conversions, hashing, debug text (`repr("a\"b")` quotes and escapes as Python does, and so does printing a string inside a list, dict, tuple or `Option`), a line from stdin |
| `dict(...)`, `set(xs)` | build a dict or a set |
| `panic(msg)` | stop the program with a message |
| `assert cond` / `assert cond, msg` | statement; fails with the condition's text or `msg` |
| `set()` | an empty set |
| `type_name[T]()`, `field_names[T]()` | compile-time reflection |

Casts: `x as int` (truncates), `x as float`, `x as str`.

## Numbers

`/` always returns a `float` (`7 / 2` is `3.5`); `a div b` is floor division
(`7 div 2` is `3`, `-7 div 2` is `-4`, `7.5 div 2.0` is `3.0`). `%` takes the
sign of the divisor, so `a == (a div b) * b + a % b`. An `int` meeting a
`float` in arithmetic or a comparison becomes a `float`. Int `/`, `div` and
`%` by zero panic; float division follows IEEE 754. Int `**` and `abs` panic
when the result does not fit, while `+`, `-` and `*` wrap. Floats print in
their shortest form (`0.1`, `5.0`, `1e+300`).

## Values in the prelude

`Some(x)`, `None`, `Ok(x)`, `Err(e)`, `true`, `false`. The `Error` type from
`std.error` and the core traits `ToString`, `Eq`, `Ord`, `Hash`, and
`Iterator[T]` are in scope too.

## Operators on collections and strings

- `x in xs`, `x not in xs` for lists, sets, dict keys, and substrings.
- `xs[i]`, `xs[-1]`, `xs[a..b]`, `xs[a..]`, `xs[..b]`, `xs[a..=b]`; negative
  bounds count from the end. Stepped slices use Python's form: `xs[::2]`,
  `xs[::-1]`, `xs[a:b:k]`, and plain `xs[a:b]`, `xs[a:]`, `xs[:b]`. `xs[a..b] = ys` replaces a range. Indexing and
  slicing a `str` count characters.
- `d[k]` reads (panics when missing), `d[k] = v`, `d[k] += 1`, `del d[k]`;
  `del xs[i]` removes a list item.
- Tuples index and iterate: `t[0]`, `len(t)`, `x in t`, `for x in t`.
- `list + list`, `list * n`, `str + str`, `str * n`.
- `for x in xs`, `for k in d` (keys), `for k, v in d.items()`, `for c in s`
  (characters), `for i, x in enumerate(xs)`, `for a, b in rows` (unpacks each list), `for i in 0..n`,
  `for i in (0..n).step(2)`. `for` and `while` take an `else` block.

## list[T] methods

`len`, `is_empty`, `push(x)` (or `append(x)`), `pop()`, `reserve(n)`,
`reverse()` (in place), `sort(reverse: true)`, `extend(other)`,
`concat(other)`, `contains(x)`, `index_of(x)` (`Option`), `count(f)`, `first()`,
`last()` (both `Option`), `slice(a, b)`, `take(n)`, `skip(n)`, `reversed()`,
`sort()`, `sorted()`, `sorted_by(cmp)`, `min()`, `max()` (both `Option`),
`sum()`, `join(sep)` (for `list[str]`), `map(f)`, `filter(f)`,
`fold(init, f)`, `each(f)`, `any(f)`, `all(f)`, `find(f)`, `position(f)`,
`enumerate()`, `zip(other)`, `step(k)`, `sort_by_key(f)` (in place),
`sorted_by_key(f)`, `min_by(cmp)`, `max_by(cmp)`, `min_by_key(f)`,
`max_by_key(f)`, `chunks(n)`, `windows(n)`, `dedup()` (drops consecutive
repeats), `flat_map(f)`,
`binary_search(x)` (`Option`, on a sorted list). Lists, `Option` and
`Result` hash and sort when their items do.

## str methods

Lengths, indexes and offsets count characters: `len("héllo")` is `5`,
`"héllo"[1]` is `"é"`. ASCII strings index in constant time; for other text
`s[i]` walks from the start, so iterate with `for c in s` rather than over
indexes. The `byte_*` methods work on UTF-8 bytes, for protocols and file
formats: `byte_len()`, `byte_at(i)` (an `int`), `byte_slice(a, b)`,
`byte_index_of(p)`, `byte_last_index_of(p)`, `byte_find(p)`.

`len()`, `is_empty()`, `split(sep)`, `split_whitespace()`, `lines()`,
`strip()`, `trim_start()`, `trim_end()`, `upper()`, `lower()`, `casefold()`,
`replace(a, b)`, `startswith(p)`, `endswith(p)`, `contains(p)`,
`index_of(p)`, `last_index_of(p)`, `count(p)`, `slice(a, b)`, `repeat(n)`,
`reverse()`, `join(parts)` (`", ".join(xs)`), `char_at(i)`, `byte_at(i)`,
`parse_int()`, `parse_float()` (both `Option`), `is_blank()`, `iter()`
(characters), `find(p)` and `rfind(p)` (`Option[int]`), `partition(sep)` and
`rpartition(sep)` (a `(before, sep, after)` tuple), `splitn(sep, n)`,
`rsplit(sep, maxsplit)` (Python's maxsplit: `"a.b.c".rsplit(".", 1)` is
`["a.b", "c"]`), `splitlines()`, `zfill(n)`, `center(w)`, `strip(chars)`, `strip_prefix(p)` and `strip_suffix(p)` (`Option`),
`remove_prefix(p)`, `remove_suffix(p)`, `capitalize()`, `title()`,
`char_count()`, `is_digit()`, `is_alpha()`, `is_alnum()`, `isspace()`,
`is_ascii()`, `is_ascii_digit()`, `is_ascii_alpha()`.

Since 3.14 the classifiers and `strip`/`trim`/`trim_start`/`trim_end`
follow Unicode: `"é".is_alpha()` and `"½".is_digit()` are true, and U+00A0
is stripped as whitespace. `parse_int` and `parse_float` trim the same way.
Code that parses a protocol or file format should use the `is_ascii_*`
methods, byte checks, or `strip(chars)` with an explicit ASCII set.

## dict[K, V] and set[T] methods

dict: `len`, `is_empty`, `get(k)` (`Option`), `get(k, default)`, `get_or(k, default)`,
`set(k, v)`, `contains(k)`, `remove(k)`, `pop(k)` (`Option`, removes),
`get_or_insert(k, default)`, `keys()`, `values()`, `items()`
(`(k, v)` tuples), `clear()`. set: `len`, `is_empty`, `add(x)`,
`contains(x)`, `remove(x)`, `to_list()`, `union(o)`, `intersection(o)`,
`difference(o)`, `is_subset(o)`. Iterating a dict visits its keys; `items()` gives the pairs. Sets and dicts
take `|`, `&`, `-` and `^`. Iteration follows insertion order. Keys and elements
must implement `Eq` and `Hash` (`int`, `bool`, `str`, tuples of those, and
any plain class).

## Option[T] and Result[T, E] methods

`unwrap()`, `expect(msg)`, `unwrap_or(x)`, `unwrap_or_else(f)`, `map(f)`,
`and_then(f)`, `or_else(f)`, `is_some()`, `is_none()`, `is_ok()`,
`is_err()`, `ok_or(e)`, `ok()`, `err()`, `map_err(f)`, `unwrap_err()`.

## Concurrency

`spawn { ... }` starts a goroutine and returns a task with `join()`.
Channels come from `std.sync`: `channel()`, `channel_buffered(n)`, typed
`Channel[T]` with `send(x)` and `recv()`.
