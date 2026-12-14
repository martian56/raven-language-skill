# Raven standard library (3.12)

Every module is bundled into the compiler. Import functions by name with
`from std.fs import read, write`, or import the module and call through it
with `import std.fs` then `fs.read(path)`. String methods, `dict`, `set`,
`Result`/`Option` helpers, and `Error` are in the prelude and need no
import. Fallible calls return `Result[T, Error]`; `e.message()` reads the
text of an `Error`.

The stdlib source in `stdlib/std/*.rv` is the authoritative signature list.

## std.io

`print(x)`, `println(x)`, `read_line() -> Option[str]`, `input(prompt)`.
The builtin `print(a, b, ...)` covers most output.

## std.fs

`read(path) -> Result[str, Error]`, `read_lines`, `write(path, text)`,
`append`, `exists`, `is_file`, `is_dir`, `is_symlink`, `size`, `list_dir`,
`walk`, `create_dir`, `create_dir_all`, `remove_file`, `remove_dir`,
`copy`, plus path helpers `join`, `basename`, `dirname`.

## std.path

Path strings without touching the disk: `join`, `basename`, `dirname`,
`stem`, `extension`, `with_extension`, `components`, `normalize`,
`is_absolute`, `is_relative`.

## std.env

`args() -> list[str]`, `arg_at(i)`, `arg_count()`, `get_env(name)`,
`get_env_or(name, default)`, `get(name) -> Option[str]`, `has_env(name)`, `os_name()`, `arch()`,
`exit(code)`.

## std.process

`run(cmd, args) -> Result[Output, Error]` (`Output` has `code`, `stdout`,
`stderr`), `run_with_input`, `start` for a `Child`.

## std.time

`now() -> int` (seconds), `now_millis()`, `sleep_millis(ms)`,
`from_timestamp(secs) -> DateTime`, `format_timestamp`, `parse_timestamp`,
`weekday`; `Date`, `Time`, `DateTime` classes. `DateTime.of(...)` panics on
an out-of-range field; `DateTime.try_of(...)` returns a `Result`.
`parse_timestamp` honors `%z` offsets and accepts a date with no time.

## std.json

`parse(text) -> Result[JsonValue, Error]`, `stringify(value)`. A parsed
integer is `JsonValue.Int(i)` and a fractional number `JsonValue.Number(f)`,
so a `match` on numbers needs both arms (or read with `as_int()` /
`as_number()`); an integer too large for `int` is a parse error. With
`@derive(ToJson, FromJson)` on a class, `x.to_json()` and `T.from_json(v)`.
Lists, dicts (`str` or `int` keys), sets, tuples, `Option`, `Result`,
`char`, `Uuid`, `Url`, `DateTime`, `Duration` and `Error` convert too.

## std.math

`sqrt`, `pow`, `exp`, `ln`, `log`, `log2`, `log10`, `sin`, `cos`, `tan`,
`asin`, `acos`, `atan`, `atan2`, `hypot`, `cbrt`, `floor`, `ceil`,
`trunc`, `round`, `fabs`, `fmod`, `pi()`, `e()`, `tau()`, `min`, `max`,
`clamp`, `abs`, `sign`, `gcd`, `lcm`, `pow_int`, `to_degrees`,
`to_radians`, `is_nan`, `is_inf`, `is_finite`, `factorial`,
`log_base(x, base)`, `isclose(a, b, rel_tol: ..., abs_tol: ...)`. `sqrt`, `floor`, `ceil`, `trunc`, and
`fabs` compile to single instructions.

## std.random

`Rng.new(seed)` or `Rng.from_entropy()`, then `next_int()`, `next_float()`,
`next_bool()`, `gen_range(a, b)`, `gen_range_float(a, b)`, `shuffle(xs)`,
`choice(xs)`, `sample(xs, k)`, `weighted_choice(xs, weights)`.

## std.fmt

`pad_left(s, width, fill)`, `pad_right`, `center`, `pad_int`, `join`,
`repeat`, `format_float(x, places)`, `to_hex`, `to_binary`, `to_octal`,
`to_radix`, `from_hex`, `from_radix`, and the `Debug` trait (derivable).
Interpolation format specs (`"${x:.2}"`) cover most formatting.

## std.regex

`compile(pattern) -> Result[Regex, Error]`, then `re.is_match(s)`,
`re.find(s)`, `re.find_all(s)`, `re.replace_all(s, with)`, `re.captures(s)`,
`re.split(s)`, `re.find_span(s)` and `re.find_all_spans(s)` (character offsets),
`re.named_captures(s)`, `re.capture_names()`.

## std.encoding

`hex_encode`, `hex_decode`, `base64_encode`, `base64_decode`,
`base32_encode`, `base32_decode`, `url_encode`, `url_decode`.

## std.hash

`fnv1a`, `djb2`, `crc32`, `checksum`, `combine`, `hash_int`.

## std.cmp

`min`, `max`, `clamp`, `min_of`, `max_of`, `sort`, `sorted_by`. Classes get
ordering with `@derive(Ord)`.

## std.iter

Lazy adapters over an `Iterator[T]`: `from_list(xs)`, then `map`, `filter`,
`take`, `skip`, `enumerate`, and consumers `collect`, `sum`, `product`,
`count`, `fold`, `find`, `any`, `all`, `min`, `max`, `last`, `nth`,
`for_each`, plus `zip`, `chain`, `take_while` and `flat_map`. List methods
and comprehensions cover most uses.

## std.itertools and std.functools

itertools: `chain`, `chain_all`, `product`, `product_repeat`,
`permutations`, `combinations`, `combinations_with_replacement`,
`accumulate`, `groupby`, `count`, all over lists. functools: `reduce`,
`reduce_from`, `partial`, `memoize`.

## std.list

Free-function forms of the list methods: `index_of(xs, x) -> Option[int]`,
`contains`, `first`, `last`, `concat`, `reverse`, `slice`.

## std.sync

`channel() -> Channel[T]`, `channel_buffered(n)`, with `ch.send(x)`,
`ch.recv()`; `select_recv`; `mutex()` with `lock()` and
`unlock()`; `wait_group()`; `yield_now()`, `sleep_millis`;
`catch_panic(f) -> Option[str]` runs `f` and returns the panic message, if
any. Channels can be closed and iterated with `for x in ch`, tasks return
values, and there are worker pools, typed `select` and cancellation
contexts. Start work with the `spawn { }` statement. `Mutex` and
`Semaphore` implement `Resource`, so `with lock { ... }` holds the lock for
the block.

## std.net

`connect(addr) -> Result[TcpStream, Error]`, `listen(addr) -> TcpListener`
with `accept()`; a stream has `read()`, `read_all()`, `write(s)`, `close()`,
and read/write timeouts. Also `dns_lookup`, `reachable`.

## std.http

Client: `get(url)`, `post(url, body)`, `put`, `patch`, `delete`, `head`,
`request(...)`, `request_with_timeout`, each returning
`Result[Response, Error]` with `status` and `body`.

Server: `Server.new()`, routes with `app.get("/path/:id", handler)`,
`app.post`, `app.put`, `app.patch`, `app.delete`, `app.all`, then listen:

- `app.listen(8080)` binds `127.0.0.1:8080`
- `app.listen_on("0.0.0.0", 8080)` takes a host
- `app.listen_addr("127.0.0.1:8080")` takes an address string

All three block while serving and return `Result[Listening, Error]`, so a
failed bind is an error: `app.listen(8080)?` in `main`, or `match`. Port `0`
picks a free port; `app.wait_listening()` from another goroutine reports it.
`shutdown()` stops the server and `listen` returns.

A handler is `fun(req: Request) -> Response`; `app.handle(f)` adapts one that
returns `Result[Response, Error]`. Build responses with `Response.text(s)`,
`Response.html(s)`, `Response.json(value)` (any `ToJson`),
`Response.json_raw(s)`, `Response.not_found()`, `Response.with_body(code, s)`.
Read requests with `req.param("id")`, `req.query_value("q")`,
`req.header(name)`, `req.json[T]()`, `req.form()`, `req.ip`. Routers group
routes under a prefix with `app.mount(prefix, router)`; `app.use(mw)` adds
middleware and `cors(origin)` is one. `app.static(dir)` serves files, HEAD
and OPTIONS are answered, an unknown method gets 405, and a panicking handler
answers 500 instead of stopping the server.

## std.tls

`connect(host_port, server_name) -> Result[TlsStream, Error]`,
`connect_with(config, ...)`, `upgrade(tcp, server_name)` for STARTTLS,
`config()` for a `TlsConfig`. `TlsStream` has `read`, `read_all`,
`write`, `close`, and timeouts.

## std.ffi

`alloc[T](n) -> CPtr[T]`, `free`, `load(p)`, `store(p, v)`, `offset(p, i)`,
`null_ptr`, `is_null`, `to_cstr(s)`, `from_cstr(p)`, `free_cstr`.
Declare C functions in `extern "C" { ... }` and lay classes out with
`@repr(C)`.

## std.test

`assert_true`, `assert_false`, `assert_eq(a, b)`, `assert_ne`,
`assert_eq_int`, `assert_eq_str`, `assert_eq_float(a, b, eps)`,
`assert_msg(cond, msg)`, `assert_some`, `assert_none`, `assert_ok`,
`assert_err`. The built-in `assert cond, msg` statement needs no import.
Tests are `fun test_*()` in `*_test.rv` files, run by `rvpm test [NAME]`.

## std.error (prelude)

`Error` with `message()`, `kind()`, and `with_context(text)`; `error(msg)`, `error_kind(kind, msg)`,
and the `Result` helpers `ok`, `err`, `is_ok`, `is_err`, `map_ok`,
`map_err`, `unwrap_or`, `unwrap_or_else`.
