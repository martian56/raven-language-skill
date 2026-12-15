# Raven standard library (3.13)

Every module is bundled into the compiler. Import functions by name with
`from std.fs import read, write`, or import the module and call through it
with `import std.fs` then `fs.read(path)`. String methods, `dict`, `set`,
`Result`/`Option` helpers, and `Error` are in the prelude and need no
import. Fallible calls return `Result[T, Error]`; `e.message()` reads the
text of an `Error`.

The stdlib source in `stdlib/std/*.rv` is the authoritative signature list.

## std.io

`print(x)`, `println(x)`, `read_line() -> Option[str]`, `input(prompt)`.
`stdin_lines()` yields stdin a line at a time. The `Reader` and `Writer`
traits cover files, stdin/stdout, sockets and buffers; `StringIO.new()` is an
in-memory stream (`getvalue()` reads it back) and `BufReader.new(r)` adds
`read_line()` and `lines()` to any `Reader`.
The builtin `print(a, b, ...)` covers most output.

## std.fs

`read(path) -> Result[str, Error]`, `read_lines`, `write(path, text)`,
`append`, `exists`, `is_file`, `is_dir`, `is_symlink`, `size`, `list_dir`,
`walk`, `create_dir`, `create_dir_all`, `remove_file`, `remove_dir`,
`copy`, plus path helpers `join`, `basename`, `dirname`. Also `copy_tree`,
`remove_tree`, `move`, `write_atomic`, `which(name) -> Option[str]`,
`metadata`, `set_permissions`, `symlink`, `read_link`, `glob`.
`create(path)`, `open(path)` and `open_append(path)` return a `File`, whose
`write(data)` gives `Result[int, Error]` with the bytes written.

## std.path

Path strings without touching the disk: `join`, `basename`, `dirname`,
`stem`, `extension`, `with_extension`, `components`, `normalize`,
`is_absolute`, `is_relative`.

`Path` is pathlib's class: `Path("data") / "raw" / "a.csv"`, `name()`,
`stem()`, `parent()`, `with_extension(ext)`, `Path.cwd()`, `Path.home()`, and
the disk methods `exists()`, `is_file()`, `read_text()`, `write_text(s)`,
`iterdir()`, `glob(pat)`, `rglob(pat)`, `mkdir(parents: true, exist_ok: true)`,
`touch()`, `unlink()`, `rename(t)`, `resolve()`, `stat()`.

## std.env

`args() -> list[str]`, `arg_at(i)`, `arg_count()`, `get_env(name)`,
`get_env_or(name, default)`, `get(name) -> Option[str]`, `has_env(name)`, `os_name()`, `arch()`,
`exit(code)`, `pid()`, `cpu_count()`, `hostname()`, `user()`.
`load_dotenv(path = ".env", override = false)` reads a `.env` file into the
environment.

## std.process

`run(cmd, args) -> Result[Output, Error]` (`Output` has `code`, `stdout`,
`stderr`, plus `success()` and `check()`), `run_with_input`, `start` for a
`Child`. `Command.new(prog).args([...]).cwd(dir).env(k, v).timeout_ms(ms)`
then `.run()` or `.start()`; `process.shell(line)` runs through the shell.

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
and comprehensions cover most uses. The adapters are methods on every
iterator, generators and your own `Iterator` classes included:
`gen().map(f).filter(p).to_list()`. `enumerate(it)` yields `Indexed` values
with `index` and `value`.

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

## std.csv

`csv.parse(text)` (or `reader`) gives `Result[list[list[str]], Error]`,
`parse_records(text)` rows keyed by the header, `DictReader(text).rows()`.
`Writer()` and `DictWriter(fieldnames: [...])` collect rows with `writerow`,
`writerows` and `writeheader`; `getvalue()` returns the text. Options:
`delimiter`, `quotechar`, `lineterminator` (default `"\r\n"`), `quoting`
(`csv.QUOTE_MINIMAL`, `QUOTE_ALL`, `QUOTE_NONNUMERIC`, `QUOTE_NONE`).

## std.toml and std.ini

`toml.parse(text)` (or `loads`) returns a `JsonValue` object tree,
`toml.decode[T](text)` fills a `FromJson` class, `toml.stringify(doc)` writes
TOML. `ini.parse(text)` returns a `ConfigParser`: `sections()`, `get(s, o)`,
`getint`, `getfloat`, `getboolean` (all `Option`), `set`, `add_section`,
`remove_option`; `str(cfg)` writes it back. `[DEFAULT]` options show in every
section.

## std.cli

argparse: `p = cli.ArgumentParser(prog: "x", description: "...")`, then
`p.add_argument("dir")`, `p.add_argument("-v", "--verbose", action: "store_true")`,
`p.add_argument("-n", default: "1", type: "int", choices: [...], nargs: "+")`.
`args = p.parse_args()` reads the process arguments (`--help` prints and
exits); `args["dir"]`, `args.get_int("n")`, `args.flag("verbose")`.
Subcommands come from `p.add_subparsers()`.

## std.log

`Logger.new(name)` or `Logger.from_env(name)` (`LOG_LEVEL`, `LOG_FORMAT=json`),
with `debug`, `info`, `warn`, `error`, `critical`, `with_field(k, v)`,
`with_level(Level.DEBUG)`, `with_format("%(levelname)s %(message)s")`.
Handlers: `StreamHandler()`, `FileHandler(path: p)`,
`FileHandler.rotating(p, max_bytes, backup_count)`, added with
`with_handler(h)`. `basicConfig(...)` and `getLogger(name)` share a root logger.

## std.collections

`Counter.from_list(xs)` counts items (`get(x)`, `most_common(n)`, `total()`,
`a + b`, `a - b`); `DefaultDict[K, V](() => default)` fills missing keys.
`Deque` and `PriorityQueue` live here too.

## std.glob, std.shutil and std.tempfile

`glob.glob("src/**/*.rv") -> list[str]`. shutil: `copyfile`, `copy`,
`copytree`, `rmtree`, `move`, `which`, `disk_usage`. tempfile: `gettempdir()`,
`mkdtemp(prefix)`, `mkstemp(suffix, prefix, dir)`, `TemporaryDirectory.new()`
(`name`, `cleanup()`), `NamedTemporaryFile.new()`.

## std.crypto and std.secrets

crypto: `sha256_hex`, `sha512`, `md5_hex`, `sha1_hex`, `hmac_sha256`, and
friends. secrets: `token_hex(n)`, `token_urlsafe(n)`, `token_bytes(n)`,
`randbelow(n)`, `choice(xs)`, `compare_digest(a, b)`.

## std.textwrap, std.html and std.string

textwrap: `wrap(text, width)`, `fill`, `shorten`, `dedent`, `indent`.
html: `escape(s)`, `unescape(s)`. `std.string` has Python's constants
(`ascii_letters`, `digits`, `punctuation`, `whitespace`, ...), and
`s.casefold()` lowercases for caseless comparison.

## std.error (prelude)

`Error` with `message()`, `kind()`, and `with_context(text)`; `error(msg)`, `error_kind(kind, msg)`,
and the `Result` helpers `ok`, `err`, `is_ok`, `is_err`, `map_ok`,
`map_err`, `unwrap_or`, `unwrap_or_else`.
