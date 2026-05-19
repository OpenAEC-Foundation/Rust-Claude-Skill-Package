# rust-core-stdlib-overview : methods reference

Exact item names per `std` module. Use this file when you need the canonical type or function name without re-reading the entire SKILL.md.

All names are verified against https://doc.rust-lang.org/std/ as of Rust 1.85 (edition 2024).

---

## std::collections

| Type | Path | Notes |
|------|------|-------|
| `Vec<T>` | `std::vec::Vec` (re-exported from prelude) | Default growable array; from `alloc::vec::Vec` |
| `HashMap<K, V, S = RandomState>` | `std::collections::HashMap` | Default hasher is `RandomState`; std-only (not in `alloc`) |
| `HashSet<T, S = RandomState>` | `std::collections::HashSet` | std-only |
| `BTreeMap<K, V>` | `std::collections::BTreeMap` | Available in `alloc::collections` |
| `BTreeSet<T>` | `std::collections::BTreeSet` | Available in `alloc::collections` |
| `VecDeque<T>` | `std::collections::VecDeque` | Ring-buffer double-ended queue; in `alloc` |
| `BinaryHeap<T>` | `std::collections::BinaryHeap` | Max-heap; in `alloc` |
| `LinkedList<T>` | `std::collections::LinkedList` | Doubly linked list; rarely the right choice |
| `RandomState` | `std::collections::hash_map::RandomState` | Default `BuildHasher` for `HashMap`/`HashSet` |
| `Entry<K, V>` | `std::collections::hash_map::Entry` / `std::collections::btree_map::Entry` | API: `or_insert`, `or_insert_with`, `and_modify` |

---

## std::sync

| Type | Path | Stabilized |
|------|------|------------|
| `Arc<T>` | `std::sync::Arc` | 1.0 |
| `Weak<T>` | `std::sync::Weak` | 1.0 |
| `Mutex<T>` | `std::sync::Mutex` | 1.0 |
| `MutexGuard<'_, T>` | `std::sync::MutexGuard` | 1.0 |
| `LockResult<T>` | `std::sync::LockResult` | 1.0 |
| `PoisonError<T>` | `std::sync::PoisonError` | 1.0 |
| `RwLock<T>` | `std::sync::RwLock` | 1.0 |
| `RwLockReadGuard<'_, T>`, `RwLockWriteGuard<'_, T>` | `std::sync::RwLockReadGuard` / `RwLockWriteGuard` | 1.0 |
| `Once` | `std::sync::Once` | 1.0 |
| `OnceLock<T>` | `std::sync::OnceLock` | 1.70 |
| `LazyLock<T, F>` | `std::sync::LazyLock` | 1.80 |
| `Barrier`, `BarrierWaitResult` | `std::sync::Barrier` | 1.0 |
| `Condvar`, `WaitTimeoutResult` | `std::sync::Condvar` | 1.0 |
| `mpsc::channel`, `mpsc::sync_channel` | `std::sync::mpsc` | 1.0 |
| `mpsc::Sender<T>`, `mpsc::Receiver<T>`, `mpsc::SyncSender<T>` | `std::sync::mpsc` | 1.0 |

### std::sync::atomic

| Type | Path |
|------|------|
| `AtomicBool` | `std::sync::atomic::AtomicBool` |
| `AtomicI8` / `AtomicI16` / `AtomicI32` / `AtomicI64` / `AtomicIsize` | `std::sync::atomic::*` |
| `AtomicU8` / `AtomicU16` / `AtomicU32` / `AtomicU64` / `AtomicUsize` | `std::sync::atomic::*` |
| `AtomicPtr<T>` | `std::sync::atomic::AtomicPtr` |
| `Ordering` enum | `std::sync::atomic::Ordering::{Relaxed, Acquire, Release, AcqRel, SeqCst}` |
| `fence(Ordering)` | `std::sync::atomic::fence` |

---

## std::io

| Item | Kind |
|------|------|
| `Read` | trait : `read`, `read_to_end`, `read_to_string`, `read_exact`, `bytes`, `chain`, `take` |
| `Write` | trait : `write`, `write_all`, `write_fmt`, `flush` |
| `BufRead` | trait : `fill_buf`, `consume`, `read_until`, `read_line`, `lines`, `split` |
| `Seek` | trait : `seek`, `rewind`, `stream_position` |
| `BufReader<R>` | struct |
| `BufWriter<W>` | struct |
| `LineWriter<W>` | struct |
| `Cursor<T>` | struct : in-memory `Read`/`Write`/`Seek` over `T: AsRef<[u8]>` |
| `Stdin`, `StdinLock`, `Stdout`, `StdoutLock`, `Stderr`, `StderrLock` | structs |
| `stdin()`, `stdout()`, `stderr()` | functions returning the handles |
| `io::Result<T>` | type alias for `Result<T, io::Error>` |
| `io::Error`, `io::ErrorKind` | error type and discriminant enum |
| `io::copy(&mut R, &mut W) -> io::Result<u64>` | function |
| `io::empty()`, `io::sink()`, `io::repeat(byte)` | constructors |

`ErrorKind` variants include: `NotFound`, `PermissionDenied`, `ConnectionRefused`, `ConnectionReset`, `ConnectionAborted`, `NotConnected`, `AddrInUse`, `AddrNotAvailable`, `BrokenPipe`, `AlreadyExists`, `WouldBlock`, `InvalidInput`, `InvalidData`, `TimedOut`, `WriteZero`, `Interrupted`, `Unsupported`, `UnexpectedEof`, `OutOfMemory`, `Other`.

---

## std::fs

| Function or type | Returns |
|------------------|---------|
| `File::open(path)` | `io::Result<File>` (read-only) |
| `File::create(path)` | `io::Result<File>` (write-only, truncate) |
| `File::create_new(path)` | `io::Result<File>` (since 1.77; fails if exists) |
| `OpenOptions::new()` | builder for `.read`, `.write`, `.append`, `.create`, `.create_new`, `.truncate` |
| `fs::read(path)` | `io::Result<Vec<u8>>` |
| `fs::read_to_string(path)` | `io::Result<String>` |
| `fs::write(path, contents)` | `io::Result<()>` |
| `fs::metadata(path)` | `io::Result<Metadata>` |
| `fs::symlink_metadata(path)` | `io::Result<Metadata>` (does not follow symlinks) |
| `fs::create_dir(path)` / `fs::create_dir_all(path)` | `io::Result<()>` |
| `fs::remove_file(path)` | `io::Result<()>` |
| `fs::remove_dir(path)` / `fs::remove_dir_all(path)` | `io::Result<()>` |
| `fs::rename(from, to)` | `io::Result<()>` |
| `fs::copy(from, to)` | `io::Result<u64>` |
| `fs::hard_link(original, link)` | `io::Result<()>` |
| `fs::read_dir(path)` | `io::Result<ReadDir>` (iterator of `io::Result<DirEntry>`) |
| `Metadata` | `len`, `file_type`, `is_dir`, `is_file`, `is_symlink`, `permissions`, `modified`, `accessed`, `created` |
| `Permissions::readonly` / `set_readonly` | bool flag (platform-specific bits via `PermissionsExt`) |

---

## std::process

| Item | Description |
|------|-------------|
| `Command::new(program)` | Builder |
| `Command::arg`, `args`, `env`, `env_clear`, `env_remove`, `envs`, `current_dir`, `stdin`, `stdout`, `stderr` | Setters |
| `Command::output()` | `io::Result<Output>` (runs and captures) |
| `Command::status()` | `io::Result<ExitStatus>` (runs, no capture) |
| `Command::spawn()` | `io::Result<Child>` (streaming I/O) |
| `Child::wait()`, `wait_with_output()`, `try_wait()`, `kill()`, `id()` | Methods |
| `Child::stdin`, `stdout`, `stderr` | `Option<ChildStdin>` etc. |
| `Stdio::piped()`, `inherit()`, `null()` | Stdio configurations |
| `Output { status, stdout, stderr }` | struct, `stdout`/`stderr` are `Vec<u8>` |
| `ExitStatus::success()`, `code()`, `signal()` (Unix) | Status inspection |
| `process::exit(code)`, `process::abort()` | Process termination (NO destructors run) |

---

## std::thread

| Item | Description |
|------|-------------|
| `thread::spawn(F) -> JoinHandle<T>` | `F: FnOnce() -> T + Send + 'static`, `T: Send + 'static` |
| `thread::scope(\|s\| { ... })` | Scoped threads (since 1.63); `s.spawn(F)` returns `ScopedJoinHandle<'scope, T>` |
| `thread::Builder::new()` | Builder with `.name(String)`, `.stack_size(usize)`, then `.spawn(F)` |
| `JoinHandle::join()` | `Result<T, Box<dyn Any + Send + 'static>>` |
| `JoinHandle::thread()` | `&Thread` |
| `thread::current() -> Thread` | Current thread handle |
| `thread::sleep(Duration)` | Block current thread |
| `thread::park()` / `thread::park_timeout(Duration)` | Park current thread |
| `Thread::unpark()` | Wake a parked thread |
| `thread::available_parallelism()` | `io::Result<NonZeroUsize>` (hardware concurrency) |
| `thread_local!` macro | Per-thread static storage |

---

## std::time

| Item | Description |
|------|-------------|
| `Duration::new(secs, nanos)` | Construct |
| `Duration::from_secs`, `from_millis`, `from_micros`, `from_nanos` | Construct |
| `Duration::as_secs`, `as_millis`, `as_micros`, `as_nanos`, `as_secs_f64` | Accessors |
| `Duration::ZERO`, `MAX`, `SECOND`, `MILLISECOND`, `MICROSECOND`, `NANOSECOND` | Constants (since 1.53 / 1.66) |
| `Instant::now()` | Monotonic timestamp |
| `Instant::elapsed()`, `duration_since(earlier)`, `checked_duration_since`, `saturating_duration_since` | Methods |
| `SystemTime::now()` | Wall-clock |
| `SystemTime::UNIX_EPOCH` | Constant |
| `SystemTime::duration_since(earlier)` | `Result<Duration, SystemTimeError>` |

---

## std::path

| Item | Description |
|------|-------------|
| `Path` | Borrowed path slice (unsized) |
| `PathBuf` | Owned, growable path |
| `Path::new(s)` | `&Path` from `&str` / `&OsStr` |
| `Path::components()`, `iter()`, `parent()`, `file_name()`, `file_stem()`, `extension()` | Inspection |
| `Path::join(other)`, `with_file_name`, `with_extension`, `display()`, `to_path_buf()` | Manipulation |
| `Path::exists()`, `is_file()`, `is_dir()`, `metadata()`, `canonicalize()`, `read_dir()`, `read_link()` | Filesystem (call `std::fs` under the hood) |
| `Path::is_absolute()`, `is_relative()`, `has_root()`, `starts_with`, `ends_with`, `strip_prefix` | Path logic |
| `PathBuf::new()`, `push`, `pop`, `set_extension`, `set_file_name`, `as_path` | Owned manipulation |
| `Component` enum | `RootDir`, `CurDir`, `ParentDir`, `Normal(&OsStr)`, `Prefix` (Windows) |

---

## std::env

| Function | Returns |
|----------|---------|
| `env::args()` | `Args` over `String`; panics on non-UTF-8 |
| `env::args_os()` | `ArgsOs` over `OsString` |
| `env::var(key)` | `Result<String, VarError>` |
| `env::var_os(key)` | `Option<OsString>` |
| `env::vars()`, `env::vars_os()` | Iterators |
| `env::set_var(key, value)` (unsafe in 1.85+) | `()` |
| `env::remove_var(key)` (unsafe in 1.85+) | `()` |
| `env::current_dir()` | `io::Result<PathBuf>` |
| `env::set_current_dir(path)` | `io::Result<()>` |
| `env::current_exe()` | `io::Result<PathBuf>` |
| `env::temp_dir()` | `PathBuf` |
| `env::home_dir()` | `Option<PathBuf>` (behavior fixed in 1.85) |
| `env::consts::OS`, `env::consts::ARCH`, `env::consts::FAMILY`, etc. | `&'static str` |

---

## std::ffi

| Type | Purpose |
|------|---------|
| `CString` | Owned NUL-terminated C string |
| `CStr` | Borrowed NUL-terminated C string (unsized) |
| `NulError` | Returned by `CString::new` when input has interior NUL |
| `FromVecWithNulError` | Returned by `CString::from_vec_with_nul` |
| `OsString` | Owned platform-native string |
| `OsStr` | Borrowed platform-native string (unsized) |
| `c_char`, `c_int`, `c_uint`, `c_long`, `c_ulong`, `c_short`, `c_ushort`, `c_void` (etc.) | C-ABI type aliases (re-exported from `core::ffi`) |

Useful methods:

- `CString::new(bytes) -> Result<CString, NulError>`
- `CString::as_ptr() -> *const c_char`
- `CStr::from_ptr(*const c_char) -> &CStr` (unsafe)
- `CStr::to_str() -> Result<&str, Utf8Error>`
- `OsString::from(s: &str)`, `OsString::push`, `OsString::into_string -> Result<String, OsString>`
- `OsStr::to_str() -> Option<&str>`, `OsStr::to_string_lossy() -> Cow<'_, str>`

---

## Prelude (std::prelude::v1)

The full prelude (edition 2024) :

- Traits: `Copy`, `Send`, `Sized`, `Sync`, `Unpin`, `Drop`, `Clone`
- Pointers and ownership: `Box`, `String`, `ToString`, `Vec`, `ToOwned`
- Option / Result: `Option`, `Some`, `None`, `Result`, `Ok`, `Err`
- Conversions: `Default`, `From`, `Into`, `TryFrom`, `TryInto`, `AsRef`, `AsMut`
- Comparison: `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`
- Formatting (derive macros only via Debug): `Debug`
- Iteration: `Iterator`, `IntoIterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `Extend`
- Closures: `Fn`, `FnMut`, `FnOnce`
- Async (edition 2024 only): `Future`, `IntoFuture`
- Macros (always in scope, not strictly prelude): `println!`, `print!`, `eprintln!`, `eprint!`, `format!`, `vec!`, `panic!`, `assert!`, `assert_eq!`, `assert_ne!`, `dbg!`, `todo!`, `unimplemented!`, `unreachable!`, `matches!`, `write!`, `writeln!`
