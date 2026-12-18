---
name: raven-language-skill
description: Reference and patterns for writing Raven programming language source (.rv files). Use this whenever the user is writing, editing, debugging, or reviewing Raven code, working in an rvpm project (rv.toml), discussing Raven syntax, importing from Raven's stdlib (std.io, std.string, std.fmt, std.collections, std.math, std.iter, std.fs, std.time, std.json, std.net, std.http, std.tls, std.ffi, std.sync, std.cmp, std.random, std.shlex, std.template, std.env, std.encoding, std.hash, std.crypto, std.secrets, std.path, std.glob, std.shutil, std.tempfile, std.process, std.regex, std.itertools, std.functools, std.csv, std.toml, std.ini, std.cli, std.log, std.textwrap, std.html, std.test, std.websocket, std.xml, std.archive, std.mail, std.mimetypes, std.statistics, std.bigint, std.decimal, std.fractions, std.unicodedata, std.heapq, std.bisect), or running raven/rvpm commands. Raven 3 reads like Python with braces and compiles to native code (Cranelift backend, tracing GC), with classes, traits, generics, sum types, pattern matching, concurrency, a C FFI, and metaprogramming. This skill steers Claude away from the syntax traps (lowercase types, `let` is immutable, `case` arms, square-bracket generics, `from x import y`). Trigger even when the user just mentions a `.rv` file or rvpm. Do NOT trigger for the Raven compiler source itself (the `.rs` files) or unrelated languages.
metadata:
  author: martian56
  version: 3.16.0
---

# Raven Language (3.16)

Raven reads like Python with braces: blocks use `{ }`, statements end at a newline, and types are checked at compile time but mostly inferred. Source compiles ahead of time through Cranelift to a native binary, and a tracing garbage collector manages memory. This skill's main job is to keep the first version of your code compiling.

> Raven 3 is not source compatible with Raven 2. Old material with `struct`, `const`, `Int`/`String`, `List<T>`, `&&`/`||`/`!`, `Point { x: 1 }`, `Ok(x) -> ...` match arms, `fun(x) { }` lambdas, or `import std/io { println }` is Raven 2, and the 3.x compiler rejects each of those forms with an error naming the replacement.

> Raven 3.9 changed numbers to follow Python: `/` always gives a `float` and integer floor division is `a div b`. Code written for 3.8 or earlier that divides ints with `/` no longer type checks. See pitfall 17.

> Raven 3.11 moved closer to Python again. `for k in d` visits a dict's keys and `for k, v in d.items()` its pairs (the old `for (k, v) in d` is an error). Strings count characters: `len(s)`, `s[i]`, slices, `find`, `index_of` and `reverse`; the `byte_*` methods work on UTF-8 bytes. `JsonValue` has an `Int` variant next to `Number`, and `s.rsplit(sep, n)` takes Python's maxsplit. See pitfalls 11, 16 and 19.

> Raven 3.12 adds class inheritance with `super()`, properties, `*args` and `**kwargs`, nested functions, generators (`yield`), `with`, and `try`/`except`. Two changes break old code: a name that starts with one `_` is private to its module (importing `_helper` or reading `obj._field` from another file is an error, and `pub` now only warns), and a lambda shares a `var` it captures, so a later assignment is visible inside it. See pitfalls 8 and 9.

> Raven 3.13 grows the stdlib toward Python's: `std.csv`, `std.toml`, `std.ini`, `std.cli` (argparse), handlers for `std.log`, `Counter` and `DefaultDict`, pathlib's `Path` methods, `std.glob`, `std.shutil`, `std.tempfile`, `process.Command`, and `StringIO` / `BufReader` in `std.io`. Classes nest (`Outer.Inner`), and `.map`, `.filter`, `.to_list` and the other iterator methods work on every iterator, generators included. Three changes break old code: a `File`'s `write` returns `Result[int, Error]` (bytes written), so match `Ok(_)` rather than `Ok(true)`; the `_` privacy rule holds in every module, libraries and tests included; and one type cannot apply the same generic trait twice (`Parent[bool] + Parent[int]`). (3.13.0 could not import `std.csv` next to `std.fs` or `std.io`; 3.14.0 fixes that.)

> Raven 3.14 adds networking and more Python-style modules: `std.websocket` (client and `Server.websocket`), streaming and SSE responses in `std.http` plus `is_success`, `header`, `json` and `error_for_status` on client responses, `req.ctx()` cancellation, UDP and Unix sockets and `IpAddr` in `std.net`, a TLS server in `std.tls`, and the new `std.statistics`, `std.bigint`, `std.decimal`, `std.fractions`, `std.unicodedata`, `std.xml`, `std.mail`, `std.mimetypes`, `std.archive`, `std.heapq` and `std.bisect`. Two changes break old code: `std.test.skip(reason)` ends the test with exit code 77, which `rvpm test` reports as skipped; and `is_alpha`, `is_digit`, `is_alnum`, `isspace`, `strip`/`trim` (and the `parse_int`/`parse_float` they feed) follow Unicode, so `"\u{a0}".isspace()` is true and `is_digit` accepts `½`. For lexers, protocols and file formats that mean ASCII, use `is_ascii_digit()`, `is_ascii_alpha()`, byte checks such as `s.byte_at(i) >= 48 and s.byte_at(i) <= 57`, or `strip(" \t\r\n")`. `raven fmt` no longer turns if/else statements into expressions or `let` into `var`, so formatting may change code that 3.13 formatted.

> Raven 3.15 adds `raven lsp` (a language server; the VS Code extension starts it), `rvpm search` and `rvpm add <name>` from the package index, `rvpm doc --html` and `rvpm doc --std`, `raven build --static` for fully static Linux binaries, HTTPS serving with `app.listen_tls(port, cfg)`, and streaming uploads (`app.post_stream`, `put_stream`, `route_stream` with `req.body_reader()`). One change breaks old code: a whole-module import no longer puts the module's names in scope. After `import std.math`, write `math.sqrt(x)`, or import the name with `from std.math import sqrt`; a bare `sqrt(x)` is an error. See pitfall 9.

> Raven 3.16 makes Python-style code work as written: list unpacking (`let a, b = s.split("-")`, `let first, *rest = xs`, `for k, v in rows`), dunder methods (`__str__`, `__repr__`, `__eq__`, `__hash__`, `__len__`, `__iter__`, `__contains__`, `__getitem__`, `__add__` and the other operators), `sorted`/`min`/`max`/`sum`/`reversed`/`enumerate`/`zip` over dicts, sets, strings and generators, plain slices `xs[a:b]`, `t[0]` on tuples, `del xs[i]` and `del d[k]`, and builtins as values (`map(int, parts)`, `sorted(words, key: len)`). `std.regex` gains Python's `re` API, `std.random` gets module functions, and `std.shlex` and `std.template` are new. Several changes break old code: `${n:5}` right-aligns numbers (write `${n:<5}` for the old left alignment); `repr()` and strings printed inside lists, dicts, tuples and `Option` escape quotes, backslashes and control characters; `math.floor`, `ceil` and `trunc` return `int`; `enumerate(it)` on an iterator yields `(int, T)` tuples; an unsupported dunder such as `__ne__` or `__del__` is a compile error; a private `_field` cannot be set through a constructor from another module, and the internals of `dict`, `set` and stdlib classes are private; `json.stringify` writes whole floats as `2.0`; `Server.static` hides dotfiles; `std.log` `get_logger(name)` follows the root logger and propagates to it; `std.ini` is strict by default. See pitfalls 10, 16, 17 and 20.

## When to read what

- **This file**: read every time. The pitfalls and templates cover most tasks.
- **`references/builtins.md`**: builtins (`print`, `len`, `range`, ...) and the methods on `str`, `list`, `dict`, `set`, `Option`, `Result`.
- **`references/stdlib.md`**: per-module API for the `std.*` modules.
- **`references/rvpm.md`**: starting a project, `rv.toml`, GitHub-direct packages, the `raven` and `rvpm` CLIs.
- **`references/grammar.md`**: exact lexical and grammar rules when something parses surprisingly.

The stdlib source lives in `stdlib/std/*.rv` in the Raven repo, written in Raven, so reading it is the authoritative answer for any signature.

## Pitfalls to internalise

1. **`let` cannot be reassigned; `var` can.** `var count = 0` then `count += 1`. Assigning to a `let` is a compile error. `let` freezes the binding, not the value: a `let` list can still be pushed to.
2. **Types are lowercase:** `int`, `float`, `bool`, `str`, `char`, `list[int]`, `dict[str, int]`, `set[str]`, `(int, str)`. User types and `Option[T]` / `Result[T, E]` are capitalized.
3. **Generics use square brackets:** `fun first[T](xs: list[T]) -> Option[T]`, bounds inline `[T: Eq + Hash]`, `class Box[T] { value: T }`.
4. **`and`, `or`, `not`.** `&&`, `||`, `!` are errors.
5. **No semicolons needed.** A newline ends a statement.
6. **Classes, not structs:** `class Point { x: float = 0.0  fun len(self) -> float { ... } }` holds fields, defaults, and methods together. Build values with call syntax: `Point(1.0, 2.0)`, `Point(x: 1.0)`, `Point(..p, y: 5.0)`. Every class value is a reference. `class Dog: Animal { }` inherits one base class (base fields come first in the constructor), overrides methods, and calls the base version with `super().name(...)`; traits follow the base after the colon. `fun init(self)` runs after construction, and `get name(self)` / `set name(self, v)` declare properties.
7. **`match` uses `case` blocks:** `match s { case Shape.Circle(r) { ... } case _ { ... } }`. Patterns nest (`case Some(Ok(0))`), take guards (`case n if n > 0`), and are checked for exhaustiveness. Enum values are built qualified: `Shape.Circle(2.0)`.
8. **Lambdas are `=>`:** `x => x * 2`, `(a, b) => a + b`, `() => { ... }`. Parameter types are inferred from the call site or from how the lambda is used. A lambda shares the `var`s it captures, as in Python: `var k = 2; let f = () => k; k = 100` makes `f()` return `100`. Copy into a `let` first to keep the old value, for example when building lambdas in a loop. `spawn` still copies.
9. **Imports are Python style:** `import std.fs`, `from std.json import parse, stringify`, `from "./models" import User`, `from "github.com/user/repo" import Thing`. Every top-level item is importable except names that start with one `_`: those (and `_field`, `_method`) are private to their module, tests included, so give anything another file uses a public name. `pub` has no effect and warns; leave it out. `import std.math` binds only the module name, so call `math.sqrt(x)`; to call `sqrt(x)` bare, write `from std.math import sqrt`.
10. **Python builtins work with no import:** `print(a, b)`, `len`, `range`, `sum`, `min`, `max`, `sorted`, `reversed`, `enumerate`, `zip`, `abs`, `round`, `str`, `int`, `float`, `any`, `all`, `map`, `filter`, `ord`, `chr`, `divmod`, `input`. `x in xs`, `xs[-1]`, slices `xs[1:3]` (or `xs[1..3]`), `xs[2:]`, `xs[:2]`, stepped `xs[::-1]`, `del xs[i]`, `del d[k]`. Tuple assignment `a, b = b, a`, list unpacking `let a, b = s.split("-")` and `let first, *rest = xs` (a length mismatch stops the program), and chained comparisons `0 < x < 10` work. The builtins take any iterable (`sorted(d)` sorts the keys, `max("abc")`, `sum(x for x in xs)`) and can be passed as values: `map(int, parts)`, `sorted(words, key: len)`.
11. **Collections:** `[1, 2]` list, `{"a": 1}` dict, `{1, 2}` and `{x}` sets, `{}` empty dict, `set()` empty set. Comprehensions: `[x * 2 for x in xs if x > 0]`, `{k: v for ...}`. `d[k]`, `d[k] = v`. `for k in d` visits the keys; use `for k, v in d.items()` for pairs.
12. **No `null`.** Absence is `Option[T]` (`Some(x)` / `None`); fallible results are `Result[T, E]` (`Ok` / `Err`) with `?`. A failing `?` inside `main` stops the program with the error's message. `try { ... } except "io" as e { ... } except e { ... } finally { ... }` catches a failing `?` or `raise e` inside the block; it is sugar over `Result`, not exceptions, and `raise e` outside a `try` is `return Err(e)`.
13. **`if` / `match` are statements; for a value use `a if cond else b`.** `elif` works as `else if`, and `x ** y` is power. Functions return with `return`, or use a one-line body `fun sq(x: int) -> int = x * x`.
14. **`fun main()` is the entry point.** Define it; never call it. A single-file script may instead hold top-level statements.
15. **A trait used as a type is a trait object:** `fun total(shapes: list[Shape])` takes any class implementing `Shape`, and a list literal of mixed classes converts automatically.
16. **Strings:** `"hello ${name}"` interpolation, format specs `"${x:.2}"`, `"${s:>8}"`, `"${n:05}"`; as in Python, a width alone right-aligns numbers and left-aligns strings (`"${n:5}"` is `"   42"`, `"${n:<5}"` is `"42   "`). Strings inside a printed list or dict, and `repr(s)`, are quoted and escaped (`["a\nb"]`). `len(s)`, `s.split(",")`, `s.strip()`, `s.upper()`, `", ".join(parts)`, `"ab" * 3`. No import needed. Lengths, indexes and slices count characters (`len("héllo")` is `5`); `byte_len()`, `byte_at(i)`, `byte_slice(a, b)` and `byte_index_of(p)` count UTF-8 bytes, for protocols and file formats. A loop over `s[i]` is quadratic on non-ASCII text, so iterate with `for c in s`.
17. **Numbers follow Python.** `7 / 2` is `3.5`: `/` always returns a `float`, so an `int` result needs `a div b` (floor division, `-7 div 2` is `-4`). `//` is a comment, never division (the compiler warns on `total // 2`). `%` takes the sign of the divisor (`-7 % 3` is `2`). An `int` mixed with a `float` is promoted to `float` (`1 + 0.5`, `3 == 3.0`). Integer `**` and `abs` panic on overflow, and `x.round()` rounds halves to even (`2.5.round()` is `2`). `int(x)` truncates a float; `x.to_int()` too. `math.floor`, `math.ceil` and `math.trunc` return `int`.
18. **Named arguments and defaults work on functions and methods,** `greet("bob", punct: "?")`. On a method they apply only when every method with that name, on any type, has the same parameters; a name shared with a stdlib method of a different shape (`get`, `pop`) must be called positionally.
19. **JSON integers are `JsonValue.Int(i)`;** `Number(f)` holds floats. Match both, or read with `v.as_int()` / `v.as_number()`. A panic prints `raven panic: msg` and then `  at file.rv:LINE in func`; set `RAVEN_BACKTRACE=1` for the whole call stack.
20. **Python special methods work on classes:** `__str__` (used by `print` and `str()`), `__repr__`, `__eq__`, `__hash__`, `__lt__` and the other comparisons, `__add__`, `__sub__`, `__mul__` and the other arithmetic operators, `__len__`, `__iter__`, `__contains__`, `__getitem__`. A dunder Raven does not support (`__ne__`, `__del__`, `__format__`) is a compile error, so rename it. A private `_field` can only be set by a constructor call in its own module; another module goes through a public method.

## Anatomy of a Raven file

```rust
from std.math import sqrt

trait Shape {
    fun area(self) -> float

    fun describe(self) -> str {
        return "shape with area ${self.area():.2}"
    }
}

class Circle: Shape {
    r: float = 1.0

    fun area(self) -> float = 3.14159 * self.r * self.r
}

class Point {
    x: float
    y: float

    fun dist(self, o: Point) -> float {
        let dx = self.x - o.x
        let dy = self.y - o.y
        return sqrt(dx * dx + dy * dy)
    }
}

fun main() {
    print(Circle(r: 2.0).describe())
    print(Point(0.0, 0.0).dist(Point(3.0, 4.0)))
}
```

## Templates

### Variables and control flow

```rust
fun classify(n: int) -> str {
    if n < 0 {
        return "negative"
    } else if n == 0 {
        return "zero"
    }
    return "big" if n > 100 else "small"
}

fun main() {
    var total = 0
    for i in range(10) {
        if i % 2 == 0 {
            continue
        }
        total += i
    }
    var n = 3
    while n > 0 {
        n -= 1
    }
    print(total, classify(total))
}
```

### Collections and comprehensions

```rust
fun main() {
    let words = ["apple", "bob", "cherry"]
    let lengths = {w: len(w) for w in words}
    let long = [w for w in words if len(w) > 3]
    print(lengths["bob"], long, sorted(words, reverse: true)[0])
    let seen = {"apple"}
    seen.add("kiwi")
    print("kiwi" in seen, len(seen))
    for i, w in enumerate(words) {
        print(i, w)
    }
    for w, n in lengths.items() {
        print(w, n)
    }
    let (first, rest) = (words[0], words[1..])
    print(first, rest)
}
```

### Enums, match, Option, Result, ?

```rust
enum Shape {
    Circle(r: float),
    Rect(w: float, h: float),
    Dot,
}

fun area(s: Shape) -> float {
    match s {
        case Shape.Circle(r) { return 3.14 * r * r }
        case Shape.Rect(w, h) if w == h { return w * w }
        case Shape.Rect(w, h) { return w * h }
        case Shape.Dot { return 0.0 }
    }
}

fun half(n: int) -> Result[int, str] {
    if n % 2 == 1 {
        return Err("${n} is odd")
    }
    return Ok(n div 2)
}

fun quarter(n: int) -> Result[int, str] {
    let h = half(n)?
    return half(h)
}

fun main() {
    print(area(Shape.Rect(2.0, 3.0)), quarter(8), quarter(6).is_err())
    let found: Option[int] = Some(3)
    if let Some(v) = found {
        print("found", v)
    }
    print(quarter(12)?)
}
```

### Generics and traits

```rust
trait Describe {
    fun describe(self) -> str
}

class Dog: Describe {
    name: str

    fun describe(self) -> str = "dog ${self.name}"
}

fun largest[T: Ord](xs: list[T]) -> Option[T] = xs.max()

fun all_text[T: Describe](items: list[T]) -> list[str] = [i.describe() for i in items]

fun main() {
    print(largest([3, 9, 2]), all_text([Dog("rex")]))
}
```

### Inheritance and properties

```rust
class Animal {
    name: str

    fun speak(self) -> str = "..."
    fun describe(self) -> str = "${self.name} says ${self.speak()}"
}

class Dog: Animal {
    breed: str

    fun speak(self) -> str = "woof"
    fun describe(self) -> str = super().describe() + " (${self.breed})"
}

class Temp {
    _c: float = 0.0

    get celsius(self) -> float = self._c

    set celsius(self, v: float) {
        self._c = -273.15 if v < -273.15 else v
    }
}

fun main() {
    let pets: list[Animal] = [Dog("rex", "lab"), Animal("cat")]
    for p in pets {
        print(p.describe())
    }
    let t = Temp()
    t.celsius = 100.0
    print(t.celsius, isinstance(pets[0], Dog))
}
```

### Generators, with, try

```rust
fun evens(n: int) -> Iterator[int] {
    for i in range(n) {
        if i % 2 == 0 {
            yield i
        }
    }
}

class Span: Resource {
    name: str

    fun enter(self) {
        print("start " + self.name)
    }

    fun exit(self, failed: bool) {
        print("end " + self.name)
    }
}

fun parse_port(text: str) -> Result[int, Error] {
    let n = text.parse_int().ok_or(error_kind("parse", "not a number: ${text}"))?
    if n < 1 or n > 65535 {
        raise error_kind("range", "out of range: ${n}")
    }
    return Ok(n)
}

fun total(*nums: int) -> int = sum(nums)

fun main() {
    print(list(evens(7)), sum(x * x for x in evens(5)), total(1, 2, 3))
    with Span("work") as s {
        print("inside " + s.name)
    }
    var msg = ""
    try {
        msg = "port ${parse_port("99999")?}"
    } except "parse" as e {
        msg = "bad input: " + e.message
    } except e {
        msg = "rejected: " + e.message
    }
    print(msg)
}
```

### Lambdas and higher-order functions

```rust
fun apply(f: fun(int) -> int, x: int) -> int = f(x)

fun main() {
    let add = (a, b) => a + b
    print(apply(x => x * 10, 4), add(1, 2))
    let evens = [1, 2, 3, 4].filter(x => x % 2 == 0)
    print(evens, [1, 2, 3].fold(0, (acc, x) => acc + x))
}
```

### Concurrency: spawn and channels

```rust
from std.sync import Channel, channel_buffered

fun main() {
    let results: Channel[int] = channel_buffered(4)
    for k in range(4) {
        spawn {
            results.send(k * k)
        }
    }
    var total = 0
    for _ in range(4) {
        total += results.recv()
    }
    print(total)
    let task = spawn {
        print("in task")
    }
    task.join()
}
```

### Tests

```rust
// math_test.rv, run with `rvpm test` (or `rvpm test add` for matching names)
from std.test import assert_eq_int

fun add(a: int, b: int) -> int = a + b

fun test_add() {
    assert add(2, 3) == 5
    assert_eq_int(add(-1, 1), 0)
}
```

### Derive, JSON, defer

```rust
@derive(Ord, ToJson, FromJson)
class Item {
    name: str
    qty: int
}

fun main() {
    defer print("done")
    let items = sorted([Item("b", 2), Item("a", 1)])
    print(items[0].name, items[0] == Item("a", 1))
}
```

## Running

```bash
raven run file.rv          # compile and run one file
raven check file.rv        # type check only
raven fmt file.rv --write  # format in place
rvpm new app               # new project (rvpm new lib --lib for a library)
rvpm run / rvpm build / rvpm test [NAME] / rvpm fmt
```

`rv.toml` carries `edition = "v3"`. A package with `edition = "v2"` is Raven 2 syntax and is rejected.

## Recommended workflow

1. Write the code using the templates above.
2. `raven check file.rv` (or `rvpm build`) and fix what the compiler reports; its errors name the 3.x form when you write a Raven 2 one, and an `int` that came out `float` usually means a `/` that should be `div`.
3. `raven fmt --write` to normalise layout.
4. Add `*_test.rv` files with `test_*` functions and run `rvpm test`.

## Style

Four-space indentation, one blank line between top-level items, snake_case functions and variables, PascalCase classes, enums, and traits. Prefer `let` unless the binding must change, comprehensions over manual loops for building lists, and `?` over nested `match` for propagating errors.
