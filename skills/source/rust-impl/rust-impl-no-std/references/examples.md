# rust-impl-no-std : examples reference

Complete, copy-ready crate templates for `no_std` work. Each example is self-contained and states its target.

---

## Example 1 : Pure no_std library (no heap)

A reusable library that compiles on bare-metal AND std targets, using only `core`.

`Cargo.toml`:

```toml
[package]
name        = "fixedpoint"
version     = "0.1.0"
edition     = "2024"
rust-version = "1.85"
license     = "MIT OR Apache-2.0"
```

`src/lib.rs`:

```rust
#![no_std]

/// A Q16.16 fixed-point number. No heap, no OS, pure core.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Q16(i32);

impl Q16 {
    pub const fn from_int(n: i16) -> Self {
        Q16((n as i32) << 16)
    }

    pub fn checked_add(self, rhs: Self) -> Option<Self> {
        self.0.checked_add(rhs.0).map(Q16)
    }
}

impl core::fmt::Display for Q16 {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        let whole = self.0 >> 16;
        write!(f, "{}", whole)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    // `std` is implicitly available to the test harness even in a #![no_std]
    // crate, so plain `assert_eq!` works here.
    #[test]
    fn adds() {
        let a = Q16::from_int(2);
        let b = Q16::from_int(3);
        assert_eq!(a.checked_add(b), Some(Q16::from_int(5)));
    }
}
```

This library has NO `#[panic_handler]` : libraries never define one. The binary that links it provides the handler.

Verify the no_std path:

```bash
cargo build --target thumbv7em-none-eabihf
```

---

## Example 2 : no_std library that uses the alloc crate

`Cargo.toml`:

```toml
[package]
name        = "ringbuf"
version     = "0.1.0"
edition     = "2024"
rust-version = "1.85"
license     = "MIT OR Apache-2.0"
```

`src/lib.rs`:

```rust
#![no_std]

extern crate alloc;

use alloc::collections::VecDeque;
use alloc::vec::Vec;

/// A bounded ring buffer backed by an allocator-provided VecDeque.
pub struct RingBuffer<T> {
    inner: VecDeque<T>,
    cap: usize,
}

impl<T> RingBuffer<T> {
    pub fn new(cap: usize) -> Self {
        RingBuffer { inner: VecDeque::with_capacity(cap), cap }
    }

    pub fn push(&mut self, item: T) -> Option<T> {
        let evicted = if self.inner.len() == self.cap {
            self.inner.pop_front()
        } else {
            None
        };
        self.inner.push_back(item);
        evicted
    }

    pub fn drain(&mut self) -> Vec<T> {
        self.inner.drain(..).collect()
    }
}
```

This crate depends on a heap. The binary that links it MUST register a `#[global_allocator]`.

---

## Example 3 : Hybrid std + no_std library (three feature tiers)

The canonical pattern. Default build gives std consumers everything; `--no-default-features` drops to pure core.

`Cargo.toml`:

```toml
[package]
name        = "datacodec"
version     = "0.1.0"
edition     = "2024"
rust-version = "1.85"
license     = "MIT OR Apache-2.0"

[features]
default = ["std"]
std     = ["alloc"]            # std implies alloc
alloc   = []                   # heap tier, opt-in independently

[dependencies]
```

`src/lib.rs`:

```rust
#![cfg_attr(not(feature = "std"), no_std)]

#[cfg(feature = "alloc")]
extern crate alloc;

#[cfg(feature = "alloc")]
use alloc::vec::Vec;

/// Decode a length-prefixed frame. Available on every tier (core only).
pub fn frame_len(header: &[u8]) -> Option<usize> {
    let bytes: [u8; 4] = header.get(..4)?.try_into().ok()?;
    Some(u32::from_le_bytes(bytes) as usize)
}

/// Collect all frames into an owned Vec. Needs the heap, so gate it on `alloc`.
#[cfg(feature = "alloc")]
pub fn decode_all(mut input: &[u8]) -> Vec<&[u8]> {
    let mut out = Vec::new();
    while let Some(len) = frame_len(input) {
        let (frame, rest) = input[4..].split_at(len);
        out.push(frame);
        input = rest;
    }
    out
}

/// Stream frames straight to disk. Only meaningful with std.
#[cfg(feature = "std")]
pub fn decode_to_writer<W: std::io::Write>(input: &[u8], mut w: W) -> std::io::Result<()> {
    let mut rest = input;
    while let Some(len) = frame_len(rest) {
        let (frame, tail) = rest[4..].split_at(len);
        w.write_all(frame)?;
        rest = tail;
    }
    Ok(())
}

/// Error type that implements the trait on every tier.
#[derive(Debug)]
pub struct DecodeError;

// core::error::Error is stable in no_std since Rust 1.81, so no cfg needed.
impl core::error::Error for DecodeError {}
impl core::fmt::Display for DecodeError {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        write!(f, "frame decode failed")
    }
}
```

CI matrix that proves every tier:

```bash
cargo build --no-default-features                   # pure core
cargo build --no-default-features --features alloc  # core + heap
cargo build                                         # default = std
cargo build --all-features                          # additivity check
```

---

## Example 4 : Minimal Cortex-M binary with a custom allocator

`Cargo.toml`:

```toml
[package]
name        = "firmware"
version     = "0.1.0"
edition     = "2024"
rust-version = "1.85"

[dependencies]
cortex-m       = "0.7"
cortex-m-rt    = "0.7"
embedded-alloc = "0.6"

[profile.dev]
panic = "abort"

[profile.release]
panic         = "abort"
opt-level     = "z"
lto           = "fat"
codegen-units = 1
strip         = "symbols"
```

`src/main.rs`:

```rust
#![no_std]
#![no_main]

extern crate alloc;

use alloc::vec::Vec;
use core::mem::MaybeUninit;
use core::panic::PanicInfo;
use cortex_m_rt::entry;
use embedded_alloc::Heap;

#[global_allocator]
static HEAP: Heap = Heap::empty();

#[entry]
fn main() -> ! {
    // Initialize the heap BEFORE the first allocation.
    {
        const HEAP_SIZE: usize = 2048;
        static mut MEMORY: [MaybeUninit<u8>; HEAP_SIZE] = [MaybeUninit::uninit(); HEAP_SIZE];
        unsafe { HEAP.init(MEMORY.as_ptr() as usize, HEAP_SIZE) }
    }

    let mut samples: Vec<u32> = Vec::new();   // safe now, heap is live
    samples.push(42);

    loop {
        cortex_m::asm::wfi();                 // wait for interrupt
    }
}

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    cortex_m::asm::udf()                      // trap; never returns
}
```

Build:

```bash
rustup target add thumbv7em-none-eabihf
cargo build --release --target thumbv7em-none-eabihf
```

---

## Example 5 : Heapless formatting without alloc

When `format!` is unavailable (no allocator), format into a fixed-capacity buffer.

`Cargo.toml`:

```toml
[dependencies]
heapless = "0.8"
```

```rust
#![no_std]

use core::fmt::Write;
use heapless::String;

/// Format a status line into a 64-byte stack buffer. No heap touched.
pub fn status_line(code: u16, ok: bool) -> String<64> {
    let mut s: String<64> = String::new();
    // write! returns Err if the buffer would overflow; handle it explicitly.
    let _ = write!(s, "code={} ok={}", code, ok);
    s
}
```

`heapless::Vec<T, N>` and `heapless::String<N>` are the standard alloc-free containers : capacity is a const generic, all storage is inline.

---

## Example 6 : Separate test crate for a no_std library

When on-target testing is not practical, put integration tests in a std workspace member.

```
my-workspace/
  Cargo.toml          # [workspace] members = ["sensor", "sensor-tests"]
  sensor/             # #![no_std] library
    Cargo.toml
    src/lib.rs
  sensor-tests/       # ordinary std crate, exercises the library
    Cargo.toml
    tests/integration.rs
```

`sensor-tests/Cargo.toml`:

```toml
[package]
name    = "sensor-tests"
version = "0.0.0"
edition = "2024"
publish = false

[dev-dependencies]
sensor = { path = "../sensor", default-features = false }
```

`sensor-tests/tests/integration.rs`:

```rust
// This crate is a normal std crate; it can use the full test machinery.
use sensor::Reading;

#[test]
fn parses_a_reading() {
    let r = Reading::parse(&[0x01, 0x00]).unwrap();
    assert_eq!(r.value(), 1);
}
```

`cargo test -p sensor-tests` runs against the no_std library with `default-features = false`, proving the no_std API surface without an embedded target.
