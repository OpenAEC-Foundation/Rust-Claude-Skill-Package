# Borrowing: Working Code Examples

All examples target Rust 1.85+, edition 2024. Compile each with `cargo run --edition 2024` in a fresh project.

---

## Example 1: Basic shared and exclusive borrows

```rust
fn main() {
    let s = String::from("hello");

    // Many shared borrows: fine.
    let r1 = &s;
    let r2 = &s;
    let r3 = &s;
    println!("{r1} {r2} {r3}");

    // One exclusive borrow at a time.
    let mut owned = String::from("world");
    let m = &mut owned;
    m.push('!');
    println!("{m}");
}
```

Expected output:

```
hello hello hello
world!
```

---

## Example 2: NLL ends a borrow at last use

```rust
fn main() {
    let mut v = vec![1, 2, 3];

    let r = &v[0];        // immutable borrow starts
    println!("first = {r}"); // last use of r; borrow ends here

    v.push(4);            // OK on edition 2018+
    println!("{v:?}");
}
```

Expected output:

```
first = 1
[1, 2, 3, 4]
```

If you move `println!("first = {r}")` to **after** `v.push(4)`, the program fails to compile with E0502.

---

## Example 3: Two-phase borrow allows `vec.push(vec.len())`

```rust
fn main() {
    let mut v = vec![10, 20, 30];
    v.push(v.len() as i32);    // OK: two-phase borrow.
    println!("{v:?}");
}
```

Expected output: `[10, 20, 30, 3]`.

Compare to the **non**-method-call pattern, which does NOT get two-phase:

```rust
fn main() {
    let mut v = vec![10, 20, 30];
    // let r = &mut v;
    // let len = v.len();      // would fail E0502 if r is taken first
    let len = v.len();
    let r = &mut v;
    r.push(len as i32);
    println!("{v:?}");
}
```

---

## Example 4: Implicit reborrow when passing `&mut`

```rust
fn append_excl(s: &mut String) { s.push('!'); }

fn main() {
    let mut s = String::from("hi");
    let r: &mut String = &mut s;

    append_excl(r);  // implicit reborrow: function receives &mut *r
    append_excl(r);  // r is still usable after the previous call
    r.push('?');
    println!("{r}");
}
```

Expected output: `hi!!?`.

Without implicit reborrow each function call would **move** `r`, leaving it unusable.

---

## Example 5: Split borrow across struct fields

```rust
struct Pair {
    a: String,
    b: String,
}

fn split_struct(p: &mut Pair) {
    let ra = &mut p.a;
    let rb = &mut p.b;     // OK: disjoint paths p.a vs p.b
    ra.push('!');
    rb.push('?');
}

fn main() {
    let mut p = Pair {
        a: String::from("alpha"),
        b: String::from("beta"),
    };
    split_struct(&mut p);
    println!("{} {}", p.a, p.b);
}
```

Expected output: `alpha! beta?`.

This works because the compiler tracks `p.a` and `p.b` as **distinct borrow paths**. Going through a helper method (e.g. `fn a_mut(&mut self) -> &mut String`) would collapse the borrow to the whole `Pair`.

---

## Example 6: Split borrow on a slice via `split_at_mut`

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4];
    let (left, right) = v.split_at_mut(2);

    left[0] = 100;
    right[0] = 300;

    println!("{v:?}");
}
```

Expected output: `[100, 2, 300, 4]`.

For iterating with all elements mutable in parallel-style code use `iter_mut`:

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4];
    for x in v.iter_mut() {
        *x *= 10;
    }
    println!("{v:?}");
}
```

Expected output: `[10, 20, 30, 40]`.

---

## Example 7: `Cell<T>` for `Copy` types (no runtime cost)

```rust
use std::cell::Cell;

fn main() {
    let counter = Cell::new(0_u32);

    // Multiple shared references can mutate via &Cell.
    let inc = |c: &Cell<u32>| c.set(c.get() + 1);
    inc(&counter);
    inc(&counter);
    inc(&counter);

    println!("counter = {}", counter.get());
}
```

Expected output: `counter = 3`.

For non-`Copy` types use `replace` / `take`:

```rust
use std::cell::Cell;

fn main() {
    let s = Cell::new(String::from("alpha"));
    let old = s.replace(String::from("beta"));
    println!("old = {old}, new = {}", s.into_inner());
}
```

Expected output: `old = alpha, new = beta`.

---

## Example 8: `RefCell<T>` for runtime-checked borrows

```rust
use std::cell::RefCell;

fn main() {
    let log = RefCell::new(Vec::<String>::new());

    log.borrow_mut().push(String::from("event 1"));
    log.borrow_mut().push(String::from("event 2"));

    for line in log.borrow().iter() {
        println!("{line}");
    }
}
```

Expected output:

```
event 1
event 2
```

Panic example (DO NOT RUN in production):

```rust
use std::cell::RefCell;

fn main() {
    let r = RefCell::new(0);
    let _hold = r.borrow();
    let _conflict = r.borrow_mut();  // panics: already borrowed
}
```

Use `try_borrow_mut()` to recover:

```rust
use std::cell::RefCell;

fn main() {
    let r = RefCell::new(0);
    let _hold = r.borrow();
    match r.try_borrow_mut() {
        Ok(mut m) => *m += 1,
        Err(e) => eprintln!("cannot lock: {e}"),
    }
}
```

---

## Example 9: `Mutex<T>` for thread-safe interior mutability

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0_u64));
    let mut handles = vec![];

    for _ in 0..8 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1_000 {
                let mut g = c.lock().unwrap();
                *g += 1;
            }
        }));
    }
    for h in handles { h.join().unwrap(); }

    println!("counter = {}", *counter.lock().unwrap());
}
```

Expected output: `counter = 8000`.

Note: for a pure counter use `AtomicU64::fetch_add` for lock-free performance. `Mutex<T>` is the right tool when the protected data is more complex than a single primitive.

---

## Example 10: Explicit reborrow to please a type signature

Sometimes the compiler does not infer reborrow lifetimes. Explicit `&mut *r`:

```rust
fn longest_mut<'a>(a: &'a mut [i32], b: &'a mut [i32]) -> &'a mut [i32] {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let mut x = vec![1, 2, 3];
    let mut y = vec![10, 20];

    {
        let r = longest_mut(&mut *x, &mut *y);  // explicit reborrow
        r[0] = 99;
    }

    println!("{x:?} / {y:?}");
}
```

Expected output: `[99, 2, 3] / [10, 20]`.

The `&mut *x` is needed here because `x` and `y` are `Vec`, and we want `&mut [i32]` reborrows that the function can return for whichever owns the longer slice.

---

## Example 11: Borrow vs Move decision in API design

```rust
// Bad: takes ownership for read-only work.
fn count_chars_bad(s: String) -> usize { s.chars().count() }

// Good: takes &str. Caller keeps ownership.
fn count_chars(s: &str) -> usize { s.chars().count() }

fn main() {
    let s = String::from("hello world");
    println!("{}", count_chars(&s));   // works
    println!("{}", count_chars(&s));   // still works because &s is shared
    println!("len = {}", s.len());     // s is still owned
}
```

ALWAYS take `&str` over `&String`, `&[T]` over `&Vec<T>`, `&Path` over `&PathBuf`, `&dyn Trait` over `&Box<dyn Trait>`. Clippy enforces this via `ptr_arg`.
