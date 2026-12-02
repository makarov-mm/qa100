# Rust JuniorPlus Interview Questions

Question-answer interview preparation file for Rust at JuniorPlus level.

## Question 001

### Question
What are lifetime annotations and what do they actually tell the compiler?

### Answer
Lifetime annotations such as `'a` are generic parameters that describe how the lifetimes of references relate to each other; they never change how long a value lives. In `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str`, the annotation says the returned reference is valid for at most the shorter of the two input lifetimes. The borrow checker then uses that contract at call sites: if the caller drops one of the inputs while still holding the result, compilation fails. A common misconception is that annotations "extend" a lifetime — they cannot. They only let the compiler verify that references are used safely when it cannot infer the relationship on its own, typically when a function takes several references and returns one.

## Question 002

### Question
What are the lifetime elision rules?

### Answer
Elision rules are three patterns the compiler applies so you can omit lifetimes in common signatures. First, each reference parameter gets its own distinct lifetime. Second, if there is exactly one input lifetime, it is assigned to all output references. Third, if one of the parameters is `&self` or `&mut self`, the lifetime of `self` is assigned to all output references. So `fn first_word(s: &str) -> &str` needs no annotations, and a method returning a reference into the struct also needs none. When the rules do not determine the output lifetime — for example, a free function taking two references and returning one — the compiler asks you to annotate explicitly. Knowing these rules explains why most code compiles without any visible lifetimes.

## Question 003

### Question
How do you store a reference inside a struct?

### Answer
A struct that holds a reference must declare a lifetime parameter: `struct Parser<'a> { input: &'a str }`. This states that a `Parser` instance cannot outlive the string it borrows, and the compiler enforces it everywhere the struct is used. The `impl` block must repeat the parameter: `impl<'a> Parser<'a> { ... }`. This is useful for zero-copy views such as tokenizers or parsers over a buffer. The trade-off is that the lifetime "infects" every type and function that holds the struct, which can make APIs awkward. A common beginner mistake is to put references in long-lived structs (application state, caches) where owned data like `String` or `Arc<str>` would be much simpler and avoid fighting the borrow checker.

## Question 004

### Question
What does `'static` mean?

### Answer
`'static` has two related meanings. As a reference lifetime, `&'static T` points to data that lives for the entire program, such as string literals embedded in the binary or leaked allocations. As a trait bound, `T: 'static` means the type contains no non-static references — it may be owned data like `String` or `Vec<u8>` that can be dropped at any time, but it does not borrow anything temporary. This bound appears on `std::thread::spawn` because the thread may outlive the caller's stack frame. A frequent mistake is thinking `T: 'static` means "lives forever"; it actually means "could live forever if kept", which is why owned values satisfy it. Another mistake is adding `'static` to silence errors instead of fixing ownership.

## Question 005

### Question
What is Non-Lexical Lifetimes (NLL)?

### Answer
NLL is the borrow-checker model, stable since Rust 2018, in which a borrow lasts only until its last use rather than until the end of the enclosing lexical scope. Before NLL, code like `let r = &v[0]; println!("{r}"); v.push(1);` failed because `r` was considered alive until the closing brace. With NLL the borrow ends after the `println!`, so the mutable borrow for `push` is allowed. NLL removed many artificial errors and made the borrow checker match intuition more closely. It does not relax the actual safety rules: if the reference is used after the mutation, the code is still rejected. Understanding NLL helps you fix errors by shortening the region where a reference is used, for example by reordering statements.

## Question 006

### Question
What is a common borrow-checker error when mutating a collection while iterating, and how do you fix it?

### Answer
Iterating with `for x in &v` holds a shared borrow of `v` for the whole loop, so calling `v.push(...)` inside produces "cannot borrow `v` as mutable because it is also borrowed as immutable". This is not pedantry: pushing may reallocate the buffer and invalidate the iterator, the classic C++ iterator-invalidation bug. Fixes depend on intent. Collect changes into a separate vector and apply them after the loop. Iterate by index (`for i in 0..v.len()`) if you only modify elements in place. Use `retain` to remove items by predicate, `iter_mut` to modify items in place, or `extend` with a computed iterator. Choosing the right method usually yields clearer code than fighting the error with clones.

## Question 007

### Question
What are associated types in traits?

### Answer
An associated type is a placeholder type declared inside a trait and fixed by each implementation, for example `type Item;` in `Iterator`. An implementor writes `impl Iterator for Counter { type Item = u32; ... }`, and users refer to `Counter::Item` or write bounds like `I: Iterator<Item = u32>`. The key difference from a generic trait parameter (`trait Iterator<T>`) is cardinality: with an associated type, a type can implement the trait only once, so there is exactly one item type and callers never need to specify it. Generic parameters allow multiple implementations, such as `From<u8>` and `From<u16>` for the same type. Use associated types when the relationship is one-to-one; it makes signatures shorter and type inference better.

## Question 008

### Question
What is a trait object (`dyn Trait`)?

### Answer
A trait object is a value whose concrete type is erased and only known to implement a trait, written `dyn Trait` and always used behind a pointer: `&dyn Shape`, `Box<dyn Shape>`, `Arc<dyn Shape>`. The pointer is "fat": it contains a data pointer and a pointer to a vtable holding the method implementations, size, and drop function. This enables heterogeneous collections like `Vec<Box<dyn Shape>>` and plugin-style designs where the type is chosen at runtime. The cost is an indirect call per method, which also blocks inlining, and a heap allocation when boxed. Trait objects only work for object-safe (dyn-compatible) traits. A typical mistake is reaching for `dyn` by default; generics are usually preferred unless you need runtime heterogeneity.

## Question 009

### Question
What is the difference between static and dynamic dispatch?

### Answer
Static dispatch happens with generics and `impl Trait`: the compiler generates a specialized copy of the function for each concrete type (monomorphization), so calls are direct and can be inlined, giving zero-cost abstraction. The price is larger binaries and longer compile times. Dynamic dispatch happens with `dyn Trait`: one copy of the code exists, and each method call goes through a vtable lookup at runtime. That costs an indirect call and prevents some optimizations but keeps code size small and allows mixing types in one collection. Choose static dispatch for hot paths and libraries where callers know types at compile time; choose dynamic dispatch for heterogeneous collections, plugin architectures, or to reduce compile-time bloat in rarely called code.

## Question 010

### Question
What does `impl Trait` mean in argument and return position?

### Answer
In argument position, `fn draw(s: impl Shape)` is shorthand for a generic `fn draw<S: Shape>(s: S)`: the caller chooses the type and the function is monomorphized. The only difference is that callers cannot specify the type with turbofish. In return position, `fn evens() -> impl Iterator<Item = u32>` means the function chooses one concrete type and hides it; callers only see the trait. This is essential for returning closures and iterator chains whose real types are unnameable or enormous. The limitation is that all return paths must produce the same concrete type — returning `a.iter()` in one branch and `a.iter().rev()` in another fails. For that case you need `Box<dyn Iterator>` or an enum such as `either::Either`.

## Question 011

### Question
What is a `where` clause and when should you use it?

### Answer
A `where` clause moves trait bounds out of the angle brackets to the end of a signature: `fn print_all<T, U>(t: T, u: U) where T: Display + Clone, U: Debug`. It is purely syntactic for simple bounds but improves readability when there are several generic parameters or long bounds. It is also more expressive: you can bound types that are not plain parameters, such as `where Vec<T>: Debug` or `where T::Item: Display`, and associated-type constraints read naturally there. Many style guides recommend `where` once bounds stop fitting on one line. A common mistake is over-constraining: adding bounds to a struct definition forces them everywhere; it is usually better to place bounds only on the `impl` blocks or methods that need them.

## Question 012

### Question
What is the orphan rule?

### Answer
The orphan rule (part of coherence) says you can implement a trait for a type only if either the trait or the type is defined in your crate. You may implement your trait for `Vec<T>` or `Display` for your struct, but not `Display` for `Vec<T>`, because both belong to the standard library. The rule guarantees that two crates cannot provide conflicting implementations, so adding a dependency never breaks trait resolution. The standard workaround is the newtype pattern: wrap the foreign type in a local tuple struct, `struct Wrapper(Vec<String>);`, and implement the trait on the wrapper. Developers coming from languages with extension methods often hit this rule when trying to add `Serialize` or `Display` to third-party types.

## Question 013

### Question
What is a blanket implementation?

### Answer
A blanket implementation implements a trait for every type that satisfies some bound: `impl<T: Display> ToString for T { ... }` is the standard library example, which is why any `Display` type automatically gets `to_string()`. Blanket impls are powerful for building layered abstractions: implement a small core trait and get a rich extension trait for free. The trade-offs are coherence-related. Once a crate provides a blanket impl, neither it nor downstream crates can add a specific impl that overlaps, and adding a blanket impl to a published library is a breaking change. Also, error messages can become confusing when a type almost satisfies the bound. Use them deliberately, typically for extension traits like `IteratorExt` or for forwarding through references (`impl<T: Trait> Trait for &T`).

## Question 014

### Question
What are `From` and `Into`, and how are they related?

### Answer
`From<T>` defines an infallible conversion from `T` into the implementing type: `impl From<io::Error> for AppError`. `Into<U>` is the reciprocal; the standard library has a blanket impl `impl<T, U: From<T>> Into<U> for T`, so you should implement `From` and get `Into` automatically. Use `From` for constructors (`String::from("x")`) and `Into` in generic parameters to make APIs ergonomic: `fn new(name: impl Into<String>)` accepts both `&str` and `String`. `From` also powers the `?` operator, which calls `From::from` on the error to convert it into the function's error type. Conversions should be lossless and obvious; if they can fail, use `TryFrom`, and if they are expensive or surprising, prefer a named method.

## Question 015

### Question
What are `TryFrom` and `TryInto`?

### Answer
`TryFrom<T>` is the fallible counterpart of `From`: it returns `Result<Self, Self::Error>`, where `Error` is an associated type. Numeric conversions are the classic case: `u8::try_from(300i32)` returns an error instead of silently truncating like `300i32 as u8`, which yields 44. You implement `TryFrom` for validating constructors, for example converting a raw `String` into an `Email` newtype, so that invalid values cannot exist. `TryInto` is derived automatically via a blanket impl, just like `Into`. Both traits are in the prelude since the 2021 edition. A common mistake is using `as` for numeric conversions in code paths that see external input; `try_from` makes overflow explicit and pairs naturally with `?` for error propagation.

## Question 016

### Question
What are `AsRef` and `Borrow`, and how do they differ?

### Answer
Both traits produce a cheap reference to an inner representation, but with different promises. `AsRef<T>` is a general conversion to `&T` and is mainly used to make functions flexible: `fn open<P: AsRef<Path>>(p: P)` accepts `&str`, `String`, `PathBuf`, and `&Path`. `Borrow<T>` is stricter: it requires that `Eq`, `Ord`, and `Hash` behave identically on the owned and borrowed forms. That guarantee is why `HashMap<String, V>::get` accepts `&str` — `String: Borrow<str>`, and hashing a `String` gives the same result as hashing its `str`. Use `AsRef` for argument flexibility and `Borrow` when writing collections or lookup APIs. Implementing `Borrow` with inconsistent hashing breaks map lookups silently.

## Question 017

### Question
What is the `Default` trait?

### Answer
`Default` provides a canonical "empty" or "zero" value via `T::default()`. It can be derived when all fields implement it, yielding `0`, `false`, empty strings and collections, and `None`. It combines well with struct update syntax: `Config { verbose: true, ..Default::default() }` sets one field and defaults the rest, which is a lightweight alternative to builders. Many std APIs use it, such as `Option::unwrap_or_default`, `mem::take`, and `HashMap::entry(k).or_default()`. Since Rust 1.62 you can derive `Default` on enums by marking a unit variant with `#[default]`. A mistake to avoid is deriving `Default` when the zero value is not a valid domain state — for example, a port of 0 — because it lets invalid objects be created easily.

## Question 018

### Question
What are `PartialEq` and `Eq`, and why are there two traits?

### Answer
`PartialEq` defines `==` and `!=`; `Eq` is a marker trait adding the guarantee that equality is reflexive, meaning `a == a` is always true. The split exists because of floating point: `NaN != NaN`, so `f32` and `f64` implement `PartialEq` but not `Eq`. Some APIs require full equivalence: `HashMap` keys need `Eq + Hash`, because a key that is not equal to itself could never be found again. Deriving `PartialEq` compares all fields in order; deriving `Eq` additionally requires all fields to be `Eq`. You can implement `PartialEq` manually to compare only an identifier field, but then make sure `Hash` is consistent with it. A common surprise is being unable to use a struct containing `f64` as a map key.

## Question 019

### Question
What are `PartialOrd` and `Ord`?

### Answer
`PartialOrd` enables `<`, `>`, `<=`, `>=` via `partial_cmp`, which returns `Option<Ordering>` because some values are incomparable (again `NaN`). `Ord` provides a total order via `cmp` returning `Ordering` and is required by `sort`, `BTreeMap` keys, `max`, and `binary_search`. Deriving them orders structs lexicographically by fields in declaration order and enums by variant order, so field order in the definition matters. For floats you cannot call `v.sort()`; use `v.sort_by(|a, b| a.total_cmp(b))` or a wrapper type. Manual `Ord` implementations must be consistent with `PartialOrd` and `PartialEq`; a typical approach is implementing `Ord` and making `partial_cmp` return `Some(self.cmp(other))`. Inconsistent implementations can produce wrong sorts or panics.

## Question 020

### Question
What is the `Hash` trait and what rule must it follow?

### Answer
`Hash` lets a value feed its contents into a `Hasher`, which is how `HashMap` and `HashSet` place keys into buckets. Deriving it hashes every field. The essential rule is consistency with equality: if `a == b`, then `hash(a) == hash(b)`. If you implement `PartialEq` manually — say, comparing users only by `id` — you must also implement `Hash` manually over the same `id` field; otherwise equal keys land in different buckets and lookups fail silently. The converse is not required: different values may share a hash. Also avoid mutating a key in a way that changes its hash while it is stored in a map; Rust prevents this through borrowing, but interior mutability (`RefCell`, `Cell`) can reintroduce the bug.

## Question 021

### Question
How does operator overloading work in Rust?

### Answer
Operators are syntactic sugar for traits in `std::ops`: `a + b` calls `Add::add(a, b)`, `a[i]` uses `Index`, `-a` uses `Neg`, `a += b` uses `AddAssign`. To support `+` for a vector type you write `impl Add for Vec2 { type Output = Vec2; fn add(self, o: Vec2) -> Vec2 { ... } }`. The `Output` associated type allows mixed results, and a generic parameter allows mixed operands such as `impl Mul<f32> for Vec2`. Note that `add` takes `self` by value, so for non-`Copy` types you often also implement it for references (`impl Add<&Matrix> for &Matrix`) to avoid moving operands. Rust deliberately does not allow defining new operators or overloading `&&`, `||`, or `=`, which keeps code predictable.

## Question 022

### Question
What is the `Deref` trait and what is deref coercion?

### Answer
`Deref` lets a type customize the `*` operator by returning a reference to an inner value; `Box<T>`, `String` (to `str`), `Vec<T>` (to `[T]`), and `Rc<T>` all implement it. Deref coercion is the compiler automatically inserting `deref` calls when types do not match: passing `&String` where `&str` is expected, or `&Box<Vec<i32>>` where `&[i32]` is expected, just works. Method calls also auto-deref, so `my_string.len()` finds `str::len`. `DerefMut` provides the mutable version. The guideline is to implement `Deref` only for smart-pointer-like types. Using it to emulate inheritance — making `Employee` deref to `Person` — is a known anti-pattern because it causes confusing method resolution and breaks the expectation that deref is cheap and transparent.

## Question 023

### Question
What is the newtype pattern and why use it?

### Answer
A newtype is a tuple struct with one field that wraps an existing type: `struct UserId(u64);` or `struct Meters(f64);`. It has zero runtime cost but creates a distinct type, so the compiler rejects passing an `OrderId` where a `UserId` is expected, or adding meters to seconds. It also bypasses the orphan rule, letting you implement foreign traits on foreign types through the wrapper. Newtypes enforce invariants: if the field is private and the only constructor is a validating `TryFrom`, every `Email` value is guaranteed valid. The downside is boilerplate, since the wrapper does not inherit the inner type's methods; you add the needed ones explicitly or derive traits. Avoid implementing `Deref` just to expose all inner methods, as it undermines the type distinction.

## Question 024

### Question
What are type aliases and how do they differ from newtypes?

### Answer
A type alias, `type Kilometers = i32;`, creates a synonym, not a new type: `Kilometers` and `i32` are fully interchangeable, so the compiler will not catch mixing them up. Aliases are for readability and shortening long types, for example `type Result<T> = std::result::Result<T, MyError>;`, which `std::io` and many crates use, or a long `HashMap<String, Vec<Box<dyn Fn(u32) -> u32>>>`. Newtypes, by contrast, create distinct types with type safety and the ability to implement traits, at the cost of wrapping and unwrapping. Use an alias when you only want a shorter name; use a newtype when you want the compiler to enforce a distinction or invariant. A common mistake is expecting an alias to prevent unit mix-ups.

## Question 025

### Question
How do you implement the `Iterator` trait for your own type?

### Answer
Implementing `Iterator` requires one associated type and one method: `type Item` and `fn next(&mut self) -> Option<Self::Item>`. For example, a `Counter { n: u32 }` returns `Some(self.n)` after incrementing until a limit, then `None`. Once `next` exists you get dozens of adapters for free — `map`, `filter`, `zip`, `sum`, `collect` — because they are default methods on the trait. You can override `size_hint` to help `collect` preallocate. For collections you usually also implement `IntoIterator` for the type, for `&T`, and for `&mut T` so that `for x in &coll` works; the iterator itself is then often a separate struct holding a reference and position. A subtle point is that iterators should keep returning `None` after the end, or use `fuse()`.

## Question 026

### Question
What is the difference between `iter()`, `iter_mut()`, and `into_iter()`?

### Answer
They differ in what they yield and what happens to the collection. `iter()` borrows the collection immutably and yields `&T`; the collection remains usable afterward. `iter_mut()` borrows it mutably and yields `&mut T`, allowing in-place modification such as `for x in v.iter_mut() { *x *= 2; }`. `into_iter()` consumes the collection by value and yields owned `T`, so the collection cannot be used afterward. The `for` loop calls `IntoIterator::into_iter` on its expression, which is why `for x in v` moves `v`, `for x in &v` is equivalent to `iter()`, and `for x in &mut v` to `iter_mut()`. A common surprise: on arrays before edition 2021, `array.into_iter()` yielded references; since 2021 it yields values.

## Question 027

### Question
What do `enumerate`, `zip`, and `chain` do?

### Answer
These adapters combine or annotate iterators lazily. `enumerate()` pairs each item with its index: `for (i, x) in v.iter().enumerate()` replaces manual counters. `zip(other)` walks two iterators in lockstep, yielding tuples, and stops when the shorter one ends — convenient for element-wise operations like dot products, but be aware that a length mismatch is silently truncated. `chain(other)` yields all items of the first iterator then all of the second, as long as they have the same `Item` type. All three are zero-cost: the compiler typically turns them into the same loop you would write by hand, without bounds checks in many cases. Using them instead of index arithmetic avoids off-by-one errors and makes intent explicit.

## Question 028

### Question
What do `take`, `skip`, `take_while`, and `skip_while` do?

### Answer
They limit which items flow through an iterator. `take(n)` yields at most the first `n` items and is essential with infinite iterators such as `(1..).map(f).take(10)`. `skip(n)` discards the first `n`, for example to skip a CSV header line. `take_while(pred)` yields items while the predicate is true and stops permanently at the first false, while `skip_while(pred)` discards items until the predicate first becomes false, then yields everything after, even items that would match again. The distinction from `filter` matters: `filter` tests every element, whereas the `_while` variants react only to the first transition. A subtle point is that `take_while` consumes the first failing element from the underlying iterator, so that element is lost if you continue using it.

## Question 029

### Question
What do `fold` and `reduce` do?

### Answer
`fold(init, f)` is the most general consuming adapter: it starts with an accumulator `init` and calls `f(acc, item)` for every element, returning the final accumulator. `sum`, `product`, `count`, and many others could be written with it; for example `words.iter().fold(0, |acc, w| acc + w.len())`. The accumulator can be any type, including a `HashMap` or `String`. `reduce(f)` is similar but uses the first element as the initial accumulator and returns `Option<Item>`, being `None` for an empty iterator; it is natural for max-like operations. `try_fold` short-circuits on `Err` or `None`, useful for checked arithmetic. Prefer specialized methods like `sum` or `max_by_key` when they exist, because they communicate intent more clearly than a generic fold.

## Question 030

### Question
What do `any`, `all`, `find`, and `position` do?

### Answer
These are short-circuiting consumers that stop as soon as the answer is known. `any(pred)` returns `true` on the first matching element; `all(pred)` returns `false` on the first non-matching element, and returns `true` for an empty iterator (vacuous truth), a frequent source of surprise. `find(pred)` returns `Option<Item>` with the first matching element; because the predicate receives `&Item`, iterating over references gives `&&T`, which explains the common `|&&x| x > 3` pattern. `position(pred)` returns `Option<usize>` with the index of the first match. `find_map` combines finding and transforming. Using these instead of manual loops with flags makes code shorter and guarantees early exit, which matters on large or infinite iterators.

## Question 031

### Question
What do `flat_map` and `flatten` do?

### Answer
`flatten()` turns an iterator of iterables into a single iterator of their items: `vec![vec![1, 2], vec![3]].into_iter().flatten()` yields 1, 2, 3. It also works on iterators of `Option` or `Result`, because they implement `IntoIterator`; `opts.into_iter().flatten()` keeps only the `Some` values. `flat_map(f)` is `map(f).flatten()` in one step: each element is mapped to an iterable whose items are spliced into the output, as in `lines.flat_map(|l| l.split_whitespace())`. Both are lazy. A common mistake is using `flatten` on `Result` items and silently dropping errors; if errors matter, collect into `Result<Vec<_>, _>` instead. For `Option` filtering, `filter_map` is often the most readable choice.

## Question 032

### Question
What does `peekable` do?

### Answer
`peekable()` wraps an iterator so you can look at the next element without consuming it, via `peek()` returning `Option<&Item>`. It also provides `next_if(pred)`, which consumes the next element only if it matches. This is the standard tool for hand-written lexers and parsers: you peek to decide whether the current number continues with more digits, then consume. Internally it buffers at most one item. A typical pattern is `while let Some(&c) = it.peek() { if c.is_ascii_digit() { num.push(c); it.next(); } else { break; } }`. Beware that `peek` takes `&mut self`, because it may need to advance the underlying iterator to fill its buffer, so you cannot keep the peeked reference while calling `next`.

## Question 033

### Question
How does `collect` know what type to build, and what is the turbofish?

### Answer
`collect` is generic over the target type, which must implement `FromIterator<Item>`. The compiler infers it from context: `let v: Vec<_> = it.collect();` or a function return type. When there is no context, you specify it with the turbofish syntax `::<>`: `it.collect::<Vec<_>>()` or `"42".parse::<i32>()`. The `_` asks the compiler to infer the element type. `FromIterator` has many useful implementations: `String` from chars or `&str`, `HashMap` from `(K, V)` tuples, `HashSet`, and `Result<Vec<T>, E>` from an iterator of `Result<T, E>`, which stops at the first error. The common error "type annotations needed" almost always means a `collect` or `parse` without a target type.

## Question 034

### Question
How do you collect an iterator of `Result` values?

### Answer
Because `Result<C, E>` implements `FromIterator<Result<T, E>>` when `C: FromIterator<T>`, you can write `let nums: Result<Vec<i32>, _> = strs.iter().map(|s| s.parse::<i32>()).collect();`. The collection stops at the first `Err` and returns it; otherwise you get `Ok` with all values. Combined with `?`, this gives concise all-or-nothing validation: `let nums = input.iter().map(|s| s.parse()).collect::<Result<Vec<i32>, _>>()?;`. The same works for `Option`. If instead you want to keep successes and gather all errors, use `partition` and then unwrap each side, or a loop. A frequent beginner mistake is collecting into `Vec<Result<...>>` and then unwrapping each element, which loses the early-exit and error-propagation benefit.

## Question 035

### Question
What are the `Fn`, `FnMut`, and `FnOnce` traits?

### Answer
Every closure implements one or more of these traits, depending on how it uses captured variables. `FnOnce` closures may consume captured values, so they can be called only once; every closure implements `FnOnce`. `FnMut` closures mutate captured state, such as incrementing a counter, and can be called repeatedly through `&mut`. `Fn` closures only read captured state and can be called through a shared reference, even concurrently. The hierarchy is `Fn: FnMut: FnOnce`, so an `Fn` closure is accepted where `FnMut` or `FnOnce` is required. When writing APIs, require the least restrictive trait the function needs: `Option::map` takes `FnOnce` because it calls the closure at most once, while `Iterator::map` needs `FnMut`. Plain function pointers implement all three.

## Question 036

### Question
What does the `move` keyword on a closure do?

### Answer
By default a closure captures variables in the least demanding way: by shared reference, by mutable reference, or by value only when the body requires ownership. `move` forces capture by value for all used variables, transferring ownership into the closure (or copying `Copy` types). It is required whenever the closure must outlive the current scope, such as in `thread::spawn(move || ...)` or when returning a closure from a function, because references to local variables would dangle. Note that `move` affects how variables are captured, not which `Fn` trait is implemented: a `move` closure that only reads its captured data still implements `Fn`. A common pattern is to clone an `Arc` before the closure so the clone is moved in and the original stays usable.

## Question 037

### Question
How do you return a closure from a function?

### Answer
Each closure has a unique, unnameable type, so you cannot write it directly in a signature. The usual solution is `impl Fn`: `fn adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }`. The `move` is needed because `n` is a parameter that would otherwise be borrowed past its lifetime. This is static dispatch with no allocation. If different branches must return different closures, they have different types, so you need `Box<dyn Fn(i32) -> i32>`, which allocates and uses dynamic dispatch. Storing closures in structs follows the same choice: a generic field `F: Fn()` for one fixed closure type, or `Box<dyn Fn()>` for a collection of callbacks like event handlers.

## Question 038

### Question
What is the difference between a closure and a function pointer (`fn`)?

### Answer
A function pointer type, written in lowercase as `fn(i32) -> i32`, points to a named function or to a closure that captures nothing; it is a plain pointer-sized value with no environment. A closure that captures variables carries that environment as hidden fields and therefore has its own anonymous type, which implements the `Fn*` traits but cannot coerce to `fn`. Function pointers are useful for FFI callbacks, lookup tables of operations, and when you want one concrete type without generics. For API parameters, prefer a generic `F: Fn(i32) -> i32` because it accepts both functions and closures. Note the case difference: `fn` is a type, `Fn` is a trait; confusing them produces errors such as "expected fn pointer, found closure".

## Question 039

### Question
What is `Rc<T>` and when do you use it?

### Answer
`Rc<T>` (reference counted) enables shared ownership of heap data in single-threaded code. `Rc::new(value)` allocates the value with a counter; `Rc::clone(&rc)` increments the count and returns another handle without copying the data; when the last handle is dropped, the value is freed. Use it when several parts of a program need to own the same data and there is no clear single owner, such as nodes shared by multiple graph edges or immutable configuration shared by components. `Rc` gives only shared, immutable access; for mutation combine it with `RefCell`. It is not thread-safe — the compiler rejects sending it across threads because it is not `Send` — use `Arc` instead. Writing `Rc::clone(&x)` rather than `x.clone()` signals a cheap clone.

## Question 040

### Question
What is `RefCell<T>` and interior mutability?

### Answer
Interior mutability lets you mutate data through a shared reference, moving the borrow rules from compile time to runtime. `RefCell<T>` tracks borrows dynamically: `borrow()` returns a `Ref<T>` guard for shared access, and `borrow_mut()` returns a `RefMut<T>` for exclusive access. If you violate the rules — for example, calling `borrow_mut` while a `Ref` is alive — the program panics with `BorrowMutError`; `try_borrow_mut` returns a `Result` instead. It is used when the borrow checker cannot prove correctness statically, such as with mock objects that record calls through `&self`, or graph structures. It is single-threaded only; the thread-safe counterparts are `Mutex` and `RwLock`. Overusing `RefCell` turns compile-time errors into runtime panics, so keep guard scopes short.

## Question 041

### Question
What is `Cell<T>` and how does it differ from `RefCell<T>`?

### Answer
`Cell<T>` also provides interior mutability, but never hands out references to its contents. Instead you `get()` a copy (for `T: Copy`), `set()` a new value, `replace()`, or `take()`. Because no reference to the inner value ever exists, there is nothing to track and no runtime borrow check or panic possibility; it has zero overhead. This makes `Cell` ideal for small `Copy` values like counters, flags, or cached numbers mutated through `&self`, such as a hit counter inside a struct otherwise shared immutably. `RefCell` is needed when you must borrow the inner value — for example calling `push` on a `Vec` in place — and pays for that with a runtime counter and potential panics. Both are `!Sync`, so they are single-threaded.

## Question 042

### Question
Why is `Rc<RefCell<T>>` a common combination?

### Answer
`Rc` provides shared ownership but only immutable access; `RefCell` provides mutation through a shared reference. Combined, `Rc<RefCell<T>>` gives multiple owners that can all mutate the same value, checked at runtime. It is the typical single-threaded solution for structures such as doubly linked lists, trees where children need to modify shared state, observer lists, or GUI models shared by several widgets. Usage looks like `let shared = Rc::new(RefCell::new(vec![])); shared.borrow_mut().push(1);`. The thread-safe equivalent is `Arc<Mutex<T>>`. Drawbacks: borrow errors become panics, reference cycles leak memory, and the pattern can be a sign that ownership has not been thought through. Often an arena with indices or message passing gives a cleaner design.

## Question 043

### Question
What is `Weak<T>` and how does it prevent memory leaks?

### Answer
`Rc` frees memory only when the strong count reaches zero, so a cycle — A holds an `Rc` to B and B holds an `Rc` to A — keeps both alive forever, which is a memory leak even in safe Rust. `Weak<T>` is a non-owning handle created with `Rc::downgrade(&rc)`; it increments a separate weak count that does not keep the value alive. To use it, call `upgrade()`, which returns `Option<Rc<T>>` — `None` if the value has already been dropped. The standard design is strong references in the owning direction and weak references back: a tree's parent owns children via `Rc`, children point to the parent via `Weak`. Observers and caches also use weak references so they do not extend the lifetime of what they observe.

## Question 044

### Question
How do you define a custom error type?

### Answer
A custom error is usually an enum listing the failure modes of your module: `enum ConfigError { Missing(String), Parse(std::num::ParseIntError), Io(std::io::Error) }`. To integrate with the ecosystem, implement `Debug` (usually derived), `Display` with a human-readable message, and `std::error::Error`, optionally overriding `source()` to expose the underlying cause. Then implement `From<io::Error>` and similar for each wrapped error so the `?` operator converts automatically. An enum lets callers `match` on specific cases and react differently, unlike a string error. In practice the `thiserror` crate generates all of this with attributes such as `#[error("missing key {0}")]` and `#[from]`. Avoid using `String` as an error type in library code; it cannot be matched reliably.

## Question 045

### Question
What is the `std::error::Error` trait?

### Answer
`Error` is the common interface for error values. It requires `Debug` and `Display`, and provides an optional `source()` method returning the lower-level error that caused this one, forming a chain that reporting tools can walk to print "failed to load config: failed to read file: permission denied". Implementing it lets your error be boxed as `Box<dyn Error>`, used with `anyhow`, and returned from `main`. The trait has few required methods; most work is in `Display`. A good message is lowercase, without trailing punctuation, and describes only this layer, leaving the cause to `source()` to avoid duplicated text. Errors that should cross threads must also be `Send + Sync + 'static`, which is why `Box<dyn Error + Send + Sync>` is common.

## Question 046

### Question
What is `Box<dyn Error>` and when is it appropriate?

### Answer
`Box<dyn Error>` is a type-erased error: any type implementing `Error` can be converted into it automatically by `?`, thanks to a `From` impl in the standard library. This lets a function combine I/O, parsing, and custom errors without defining an enum: `fn main() -> Result<(), Box<dyn Error>>`. It is convenient for applications, prototypes, examples, and tests. The downside is that callers cannot easily match on the specific cause; they must use `downcast_ref::<io::Error>()`, which is clumsy. For libraries, a concrete error enum is usually better because it becomes part of the API contract. Add `+ Send + Sync` if errors cross threads or async tasks. The `anyhow::Error` type is an improved version with context and backtraces.

## Question 047

### Question
What is the difference between `thiserror` and `anyhow`?

### Answer
They serve different sides of error handling. `thiserror` is a derive macro for defining concrete error types: you write an enum with `#[derive(Error)]`, `#[error("...")]` messages, and `#[from]` conversions, and it generates the `Display`, `Error`, and `From` implementations with no runtime cost. It suits libraries where callers need to match on errors. `anyhow` provides a single opaque `anyhow::Error` type plus `anyhow::Result<T>`, the `context()`/`with_context()` methods for adding human-readable layers, the `bail!` and `ensure!` macros, and backtrace capture. It suits applications where errors are mainly reported, not handled case by case. A common setup is `thiserror` in library crates and `anyhow` in the binary crate that ties everything together.

## Question 048

### Question
What do `map_err`, `ok_or`, and `ok_or_else` do?

### Answer
They convert between error representations. `map_err(f)` transforms the error inside a `Result` while leaving `Ok` untouched: `s.parse::<u16>().map_err(|e| ConfigError::BadPort(e))`. Since tuple-variant constructors are functions, this is often written `map_err(ConfigError::BadPort)`. `ok_or(err)` converts `Option<T>` into `Result<T, E>`, turning `None` into `Err(err)`, which is how you use `?` on an `Option` inside a function returning `Result`: `map.get(k).ok_or(Error::Missing)?`. `ok_or_else(f)` is the lazy version that only builds the error when needed — important when constructing it allocates, like `format!`. The general rule is to use the `_else` variant whenever the argument is not a cheap constant.

## Question 049

### Question
What do `and_then`, `unwrap_or`, `unwrap_or_else`, and `unwrap_or_default` do?

### Answer
`and_then(f)` chains fallible operations: if the value is `Some`/`Ok`, it calls `f`, which itself returns an `Option`/`Result`; this avoids nested `Option<Option<T>>`. It is the monadic bind, used for pipelines like `parse(s).and_then(validate)`. `unwrap_or(default)` extracts the value or returns a fixed fallback; the default is evaluated eagerly. `unwrap_or_else(f)` computes the fallback only on failure and receives the error for `Result`, useful for logging or expensive defaults. `unwrap_or_default()` uses `T::default()`. These are safe alternatives to `unwrap()` because they never panic. A common performance mistake is `unwrap_or(expensive())` or `unwrap_or(String::new())` inside hot loops; the lazy variant avoids unnecessary work.

## Question 050

### Question
When is it acceptable to use `unwrap` or `expect`?

### Answer
`unwrap` and `expect` panic on `None` or `Err`, so they should be used only when failure indicates a bug rather than an expected runtime condition. Acceptable cases are tests, examples, prototypes, and invariants that you can prove, such as parsing a hard-coded literal (`"127.0.0.1".parse::<IpAddr>().unwrap()`) or a regex constant. Prefer `expect` with a message explaining why the value must exist — `expect("config validated at startup")` — because it documents the invariant and helps debugging. For anything driven by user input, files, network, or environment, propagate the error with `?` or handle it. Lock poisoning on `mutex.lock().unwrap()` is a widely accepted exception, since a poisoned lock usually means another thread already panicked.

## Question 051

### Question
What is the `HashMap` entry API?

### Answer
The entry API lets you look up a key once and then insert or modify in place, avoiding a double lookup and borrow-checker conflicts between `get` and `insert`. `map.entry(key)` returns an `Entry` enum, either `Occupied` or `Vacant`. Common helpers are `or_insert(v)`, `or_insert_with(|| ...)`, and `or_default()`, which return `&mut V`. The idiomatic word count is `*counts.entry(word).or_insert(0) += 1;` and grouping is `groups.entry(key).or_default().push(item);`. `and_modify(|v| ...)` updates existing values before falling back to `or_insert`. Note that `entry` takes the key by value, so for `String` keys you may allocate even when the key exists; in hot paths, check `get_mut` first if allocation matters.

## Question 052

### Question
What are `HashSet`, `BTreeMap`, and `BTreeSet`, and when do you use them?

### Answer
`HashSet<T>` stores unique values with average O(1) insertion and lookup, implemented as a `HashMap<T, ()>`; it supports set operations like `union`, `intersection`, and `difference`. `BTreeMap<K, V>` is an ordered map based on a B-tree with O(log n) operations; iteration yields keys in sorted order, and it supports range queries such as `map.range(10..20)`. `BTreeSet` is the ordered set equivalent. Choose hash-based collections for fastest lookups when order does not matter, and B-tree collections when you need sorted output, deterministic iteration order (helpful for tests and reproducible output), range scans, or keys that implement `Ord` but not `Hash`. B-trees also have good cache locality, so they are competitive with hash maps for small sizes.

## Question 053

### Question
What is `VecDeque` and when would you choose it over `Vec`?

### Answer
`VecDeque<T>` is a growable ring buffer that supports O(1) amortized push and pop at both ends via `push_front`, `push_back`, `pop_front`, and `pop_back`. A `Vec` has O(1) operations only at the end; `v.remove(0)` or `v.insert(0, x)` shifts every element, which is O(n). Use `VecDeque` for queues, breadth-first search, sliding windows, and undo histories of bounded size. The trade-off is that its contents may wrap around the buffer, so it is not always one contiguous slice; `as_slices()` returns two parts, and `make_contiguous()` rearranges it when you need a single `&mut [T]`. For a priority queue, use `BinaryHeap` instead, and for most other cases plain `Vec` remains the fastest default.

## Question 054

### Question
What is `BinaryHeap`?

### Answer
`BinaryHeap<T>` is a priority queue implemented as a max-heap: `push` is O(log n), `pop` returns the largest element in O(log n), and `peek` returns it in O(1). Elements must implement `Ord`. For a min-heap, wrap values in `std::cmp::Reverse`: `heap.push(Reverse(dist))`, which is the standard trick in Dijkstra's algorithm, often with tuples like `Reverse((cost, node))` so ordering uses the cost first. Iteration over a heap is in arbitrary order; use `into_sorted_vec()` or repeated `pop` for sorted output. Floats cannot be stored directly because they are not `Ord`; use a wrapper with `total_cmp` or the `ordered-float` crate. A common mistake is assuming `BinaryHeap` is a min-heap like in some other languages.

## Question 055

### Question
How do `chars()` and `bytes()` differ when processing strings?

### Answer
Rust strings are UTF-8, so a character may occupy one to four bytes. `bytes()` iterates over raw `u8` values and is fastest, appropriate for ASCII-only protocols or byte-level parsing. `chars()` decodes UTF-8 and yields `char` values, each a Unicode scalar value, which is what you want for most text logic. `char_indices()` additionally gives the byte offset of each char, which you need for slicing correctly. Note that even `chars()` is not the same as user-perceived characters: an emoji with skin-tone modifiers or an accented letter written as a combining sequence consists of several `char`s; grapheme clusters require the `unicode-segmentation` crate. `s.len()` returns bytes, not characters, so `s.chars().count()` is needed for a char count.

## Question 056

### Question
Why can slicing a string panic, and how do you slice safely?

### Answer
String slicing `&s[a..b]` uses byte offsets, and the indices must fall on UTF-8 character boundaries. For `s = "привет"`, each Cyrillic letter takes two bytes, so `&s[0..1]` splits a character and panics at runtime with "byte index 1 is not a char boundary". To slice safely, compute offsets from `char_indices()`, use `s.is_char_boundary(i)` to check, or use `s.get(a..b)`, which returns `Option<&str>` instead of panicking. Search methods like `find` return valid byte offsets, so slicing at their results is safe. Tests using only ASCII input often hide this bug; always test string-processing code with non-ASCII data such as Cyrillic or emoji.

## Question 057

### Question
What are common ways to build and concatenate strings?

### Answer
`format!("{a}-{b}")` is the most readable way to combine values, though it always allocates a new `String`. For appending in loops, create a buffer, ideally with `String::with_capacity(n)`, and use `push_str` and `push`, or `write!` from `std::fmt::Write`. The `+` operator works as `s1 + &s2`: it takes ownership of `s1`, appends, and returns it, which is efficient but confusing because the left operand is moved. To join a collection, use `parts.join(", ")` or `concat()`. Iterator collection also works: `words.iter().map(|w| w.to_uppercase()).collect::<String>()`. A performance mistake is calling `format!` repeatedly in a loop or using `s = s + ...` patterns that clone unnecessarily.

## Question 058

### Question
What is `Cow` (clone-on-write)?

### Answer
`std::borrow::Cow<'a, B>` is an enum that holds either a borrowed reference (`Cow::Borrowed(&'a B)`) or an owned value (`Cow::Owned(B::Owned)`). It lets a function return borrowed data in the common case and allocate only when modification is needed. For example, a function that escapes HTML can return `Cow::Borrowed(input)` when no special characters are present and `Cow::Owned(escaped_string)` otherwise. Callers use it like `&str` via `Deref`, and call `into_owned()` when they need a `String`. `String::from_utf8_lossy` returns `Cow<str>` for this reason. The main benefit is avoiding allocations on hot paths; the cost is a lifetime parameter and slightly more complex types, so use it where profiling or API design justifies it.

## Question 059

### Question
How does visibility work in Rust modules?

### Answer
Items are private by default, visible only within the module where they are defined and its descendants. `pub` makes an item visible to anyone who can see its parent module. Restricted forms narrow this: `pub(crate)` is visible throughout the current crate but not to external users, `pub(super)` to the parent module, and `pub(in path)` to a specific ancestor. Struct fields have independent visibility: a `pub struct` can have private fields, which forces construction through functions and protects invariants. Enum variants and their fields are public whenever the enum is. Good practice is to start private and widen deliberately, using `pub(crate)` for internal helpers, because everything `pub` in a library becomes part of the public API and its compatibility promise.

## Question 060

### Question
What is a re-export (`pub use`) and why is it used?

### Answer
`pub use` imports an item and makes it publicly available at the new path. Libraries use it to present a clean public API independent of the internal module structure: the type may live in `crate::internal::parser::ast::Node`, but `pub use internal::parser::ast::Node;` in `lib.rs` lets users write `my_crate::Node`. This allows refactoring internal modules without breaking users. It is also used for preludes — a module like `my_crate::prelude` re-exporting the most common traits so users can `use my_crate::prelude::*;` — and for re-exporting dependency types that appear in your API, so users get matching versions. Overusing glob re-exports can make it hard to find where an item is defined, so prefer explicit lists.

## Question 061

### Question
How are modules mapped to files?

### Answer
A `mod network;` declaration tells the compiler to load the module from `network.rs` next to the current file, or from `network/mod.rs`. Submodules of `network` declared inside `network.rs` live in a `network/` directory, such as `network/client.rs`. Since the 2018 edition, the `network.rs` plus `network/` layout is preferred over `mod.rs`, avoiding many open tabs named `mod.rs`. Files are not modules automatically: a file not declared with `mod` somewhere is ignored by the compiler, which surprises developers coming from languages with file-based imports. The crate root is `src/lib.rs` or `src/main.rs`. Paths can be absolute (`crate::network::client`) or relative (`self::`, `super::`), with `crate::` usually clearer in larger projects.

## Question 062

### Question
What is a Cargo workspace?

### Answer
A workspace is a set of packages that share one `Cargo.lock` and one `target` directory, defined by a root `Cargo.toml` with a `[workspace]` section listing `members`. It is used to split a large project into crates — for instance `core`, `api`, `cli` — that can depend on each other via path dependencies while being built and tested together with `cargo build --workspace` or `cargo test --workspace`. Sharing the target directory avoids recompiling common dependencies, and the shared lockfile guarantees consistent versions. Since Rust 1.64 you can centralize versions and metadata with `[workspace.dependencies]` and `[workspace.package]`, then inherit them via `serde.workspace = true`. Splitting into crates also improves incremental compile times and enforces architectural boundaries via visibility.

## Question 063

### Question
What is the purpose of `Cargo.lock`, and should you commit it?

### Answer
`Cargo.toml` declares version requirements such as `serde = "1.0"`, which means any compatible `1.x` version; `Cargo.lock` records the exact versions and checksums actually resolved, making builds reproducible across machines and over time. `cargo update` deliberately refreshes it. For binaries and applications, committing the lockfile has always been recommended. Since 2023, Cargo's guidance is to commit it for libraries as well by default, because it makes CI reproducible and bisectable; library users are not affected, since only the top-level lockfile of the final build is used. Some library maintainers also test against the latest versions in CI to catch breakage early. Never edit `Cargo.lock` by hand; use `cargo update -p crate_name` to change a single dependency.

## Question 064

### Question
How does semantic versioning work with Cargo dependencies?

### Answer
Cargo follows SemVer with a Rust-specific rule for `0.x` versions. A plain requirement `"1.2.3"` is a caret requirement meaning `>=1.2.3, <2.0.0`, because minor and patch versions must be backward compatible. For `0.x`, the minor number is treated as the breaking component: `"0.4.2"` means `>=0.4.2, <0.5.0`. Other operators include `~1.2.3` (patch updates only), `=1.2.3` (exact), and wildcards. Cargo can include two semver-incompatible versions of the same crate in one build, which avoids resolution failures but can cause confusing errors like "expected `Foo`, found `Foo`" when types from two versions meet. Tools such as `cargo tree -d` find duplicates, and `cargo-semver-checks` validates your own releases.

## Question 065

### Question
What are Cargo features?

### Answer
Features are named compile-time flags declared in `Cargo.toml` under `[features]` that enable optional code and optional dependencies. In code you gate items with `#[cfg(feature = "json")]`. Users enable them with `serde = { version = "1", features = ["derive"] }`, and `default` lists features enabled unless `default-features = false` is specified. Features are additive and unified: if two crates in the dependency graph enable different features of the same dependency, it is compiled once with the union. Therefore a feature must only add functionality, never remove it or change behavior incompatibly; mutually exclusive features are an anti-pattern. Features keep compile times and binary size down, for example by making TLS backends, async runtimes, or serialization support optional.

## Question 066

### Question
How do you write unit tests in Rust?

### Answer
Unit tests usually live in the same file as the code, inside a module marked `#[cfg(test)] mod tests { use super::*; ... }`, so they are compiled only for `cargo test`. Each test is a function annotated with `#[test]`; it passes if it returns without panicking. Assertions use `assert!`, `assert_eq!`, and `assert_ne!`, which print both values on failure, requiring `Debug`. Tests may return `Result<(), E>` so you can use `?` instead of `unwrap`. Because the tests module is a child module, it can access private functions, which is the idiomatic way to test internals. Tests run in parallel threads by default, so shared global state such as files or environment variables needs care or `--test-threads=1`.

## Question 067

### Question
What are integration tests and how do they differ from unit tests?

### Answer
Integration tests live in the `tests/` directory at the package root; each file there is compiled as a separate crate that depends on your library. They can access only the public API, exactly as an external user would, so they verify that the components work together and that the API is usable. Shared helpers go in `tests/common/mod.rs`, not `tests/common.rs`, which would be treated as a test file itself. Run one file with `cargo test --test api`. Binary-only crates cannot be integration-tested this way, which is one reason to keep logic in `lib.rs` and a thin `main.rs`. Unit tests, by contrast, live next to the code and may test private functions in isolation.

## Question 068

### Question
What are documentation tests?

### Answer
Code blocks inside `///` doc comments are compiled and executed by `cargo test` as doc tests. This guarantees that examples in documentation stay correct as the API evolves — a common problem in other ecosystems. A doc test is compiled as an external crate, so it uses only the public API, and you write it as the user would: `/// let v = my_crate::parse("1")?;`. Lines starting with `#` are hidden in rendered docs but still compiled, for setup and imports. Annotations control behavior: `ignore`, `no_run` (compile only), `should_panic`, and `compile_fail`, the last useful for demonstrating that misuse is rejected. Doc tests are slower to compile than unit tests, since each is a separate binary.

## Question 069

### Question
What do `#[should_panic]` and `#[ignore]` do in tests?

### Answer
`#[should_panic]` marks a test that passes only if the code panics, useful for verifying that invariants are enforced, such as an out-of-range constructor argument. Add `expected = "substring"` to check the panic message, otherwise the test might pass because of an unrelated panic. For fallible APIs it is better to return a `Result` and assert on the `Err` value directly. `#[ignore]` excludes a test from the default run, typically for slow, flaky, or environment-dependent tests such as those needing network access or a database. Run ignored tests with `cargo test -- --ignored` or include them with `--include-ignored`. Both attributes should be used sparingly: `should_panic` tests are weaker than result assertions, and ignored tests tend to rot unless CI runs them.

## Question 070

### Question
What are `cargo check`, `cargo clippy`, and `cargo fmt`?

### Answer
`cargo check` type-checks and borrow-checks the code without generating machine code, so it is much faster than `cargo build` and is the main feedback loop during development; rust-analyzer uses the same analysis in editors. `cargo fmt` runs rustfmt, formatting code to the community standard style, configurable via `rustfmt.toml`; teams run `cargo fmt --check` in CI to avoid style debates. `cargo clippy` runs hundreds of lints beyond the compiler's warnings, catching unidiomatic code, performance pitfalls such as needless clones or `len() == 0`, and likely bugs. Lints are grouped by category and configurable with attributes like `#[allow(clippy::too_many_arguments)]`. A typical CI step is `cargo clippy --all-targets -- -D warnings` to fail on any warning.

## Question 071

### Question
What are match guards and `@` bindings?

### Answer
A match guard is an extra `if` condition on a pattern arm: `Some(n) if n > 100 => ...`. The arm matches only if both the pattern and the condition succeed; otherwise matching continues with the next arm. Guards can reference outer variables, which patterns alone cannot do. Note that the compiler does not consider guards when checking exhaustiveness, so you often need a fallback arm. The `@` operator binds a name to a value while also testing it against a pattern: `n @ 1..=9 => println!("digit {n}")` or `msg @ Message::Move { .. } => log(msg)`. This avoids repeating the value and is convenient with ranges. With bindings in `|` alternatives, `x @ (1 | 2)` binds whichever alternative matched.

## Question 072

### Question
What are range patterns and slice patterns?

### Answer
Range patterns match a value within an inclusive range: `0..=9 => "digit"`, `'a'..='z' => "lowercase"`. Exclusive range patterns `0..10` are stable since Rust 1.80, and half-open ranges like `100..` are also allowed. They work for integers and `char`. Slice patterns destructure arrays and slices by shape: `[] => empty`, `[x] => one`, `[first, .., last] => ...`, `[head, tail @ ..] => ...`. The `..` matches any number of elements, and `@ ..` binds the remainder as a subslice, which enables recursive processing without indexing. Slice patterns make length checks and element extraction a single, exhaustive construct, avoiding off-by-one errors and panics from indexing into an empty slice. They also work with references and on `Vec` via `v.as_slice()`.

## Question 073

### Question
What is destructuring and where can patterns be used?

### Answer
Destructuring breaks a compound value into parts using a pattern. Patterns appear in `let` (`let (x, y) = point;`, `let Point { x, y: py } = p;`), function and closure parameters (`|&(a, b)| a + b`), `for` loops (`for (k, v) in &map`), `match`, `if let`, `while let`, and `let else`. `..` ignores remaining fields, and `_` ignores one value without binding it, so it does not move the value, whereas `_name` binds and therefore moves. Nested patterns can destructure deeply: `Some(Point { x: 0, y })`. Patterns in `let` and parameters must be irrefutable — they must always match — while `if let` and `match` arms accept refutable patterns. Destructuring makes intent explicit and reduces temporary variables.

## Question 074

### Question
What is `let else`?

### Answer
`let PATTERN = EXPR else { DIVERGE };`, stable since Rust 1.65, binds variables from a refutable pattern and, if the pattern does not match, executes an `else` block that must diverge — return, break, continue, or panic. For example, `let Some(user) = find_user(id) else { return Err(NotFound); };` leaves `user` in scope for the rest of the function. This flattens early-exit validation code that would otherwise need nested `if let` blocks or a `match` with an extracting arm. It is the Rust equivalent of a guard clause. Compared with `?`, it works for any pattern, not just `Option` or `Result`, and lets you produce a custom error or log before returning. The `else` block cannot access the bindings, because they do not exist there.

## Question 075

### Question
What are `matches!` and other useful standard macros?

### Answer
`matches!(value, pattern)` returns `bool` for whether a value matches a pattern, with optional guards: `matches!(c, 'a'..='z' | 'A'..='Z')` or `matches!(state, State::Running { .. })`. It replaces a two-arm `match` returning `true`/`false`. Other everyday macros: `vec!` builds a `Vec`; `dbg!` prints the file, line, expression, and value to stderr and returns the value, ideal for quick debugging; `todo!` and `unimplemented!` mark unfinished code and panic if reached, while still type-checking; `unreachable!` documents impossible branches; `assert!`, `assert_eq!`, and `debug_assert!` check invariants, the last only in debug builds; `write!` and `writeln!` format into a writer. Macros are recognizable by the `!` and can accept syntax functions cannot.

## Question 076

### Question
How do you spawn a thread and wait for it to finish?

### Answer
`std::thread::spawn` takes a closure and starts an OS thread, returning a `JoinHandle<T>`, where `T` is the closure's return value. Calling `handle.join()` blocks until the thread finishes and returns `Result<T, _>`, which is `Err` if the thread panicked; panics do not propagate automatically. The closure must be `Send + 'static`, so it usually needs `move` to take ownership of the data it uses, because the thread might outlive the function that spawned it. For example: `let h = thread::spawn(move || data.iter().sum::<u64>()); let total = h.join().unwrap();`. If the main thread returns, the process exits and other threads are killed, so forgetting to `join` is a common source of lost work.

## Question 077

### Question
What are scoped threads?

### Answer
`std::thread::scope`, stable since Rust 1.63, creates a scope in which spawned threads are guaranteed to finish before the scope returns. Because of that guarantee, they can borrow local data without `move`, `Arc`, or `'static` bounds: `thread::scope(|s| { s.spawn(|| process(&left)); s.spawn(|| process(&right)); });`. The borrow checker still enforces the rules: several threads may share `&data`, or each may get a disjoint `&mut` part, for example via `split_at_mut`. All threads are joined automatically at the end of the scope, and a panic in any thread is propagated. Scoped threads are the simplest way to parallelize work over local data, replacing many uses of `Arc` and cloning.

## Question 078

### Question
What is `Arc<T>` and how does it differ from `Rc<T>`?

### Answer
`Arc<T>` (atomically reference counted) is the thread-safe version of `Rc<T>`: cloning increments the counter with atomic instructions, so handles can be shared and dropped on different threads safely. `Arc<T>` is `Send` and `Sync` when `T` is `Send + Sync`. Atomic operations are more expensive than plain increments, which is why `Rc` exists for single-threaded code; the compiler stops you from accidentally sending an `Rc` to another thread. Like `Rc`, `Arc` only gives shared, immutable access, so mutation requires `Arc<Mutex<T>>`, `Arc<RwLock<T>>`, or atomics inside. A typical pattern is `let cfg = Arc::new(config); for _ in 0..n { let cfg = Arc::clone(&cfg); thread::spawn(move || use_cfg(&cfg)); }`.

## Question 079

### Question
How does `Mutex<T>` work in Rust?

### Answer
`Mutex<T>` owns the data it protects; you cannot reach the data without locking. `lock()` blocks until the mutex is available and returns `LockResult<MutexGuard<T>>`; the guard derefs to `T`, and the lock is released automatically when the guard is dropped (RAII). This design makes "forgot to lock" impossible and "forgot to unlock" very unlikely. The `Result` exists because of poisoning: if a thread panics while holding the lock, the mutex is marked poisoned, and later `lock()` calls return `Err`, since the data may be inconsistent. Common pitfalls are holding the guard too long — for instance across a slow I/O call — and deadlocks from locking two mutexes in different orders. Keep critical sections small, using an explicit block or `drop(guard)`.

## Question 080

### Question
What is `RwLock<T>` and when is it better than `Mutex<T>`?

### Answer
`RwLock<T>` allows either many simultaneous readers (`read()` returns a `RwLockReadGuard`) or one writer (`write()` returns a `RwLockWriteGuard`). It can improve throughput for read-heavy data such as configuration or caches that are read constantly and updated rarely. However, it is not automatically faster: its bookkeeping is more expensive than a mutex, and under write contention it may perform worse. Writer starvation behavior depends on the operating system's implementation. For short critical sections, a `Mutex` is often as fast or faster. Like `Mutex`, it supports poisoning. Alternatives for read-mostly data include swapping an `Arc<T>` snapshot (for example with the `arc-swap` crate) so readers never block. Always measure before replacing a mutex with an `RwLock`.

## Question 081

### Question
What are channels (`mpsc`) and when do you use them?

### Answer
`std::sync::mpsc::channel()` creates a multi-producer, single-consumer queue, returning a `Sender<T>` and `Receiver<T>`. Senders can be cloned and moved to worker threads; the receiver gets values with `recv()`, which blocks, `try_recv()`, or by iterating `for msg in rx`, which ends when all senders are dropped. Sending moves ownership of the value, so there is no shared mutable state — the "share memory by communicating" style. `sync_channel(n)` creates a bounded channel that blocks senders when full, providing backpressure. Channels suit pipelines, worker pools, and event loops. For multi-consumer or higher performance, `crossbeam-channel` is popular, and async code uses `tokio::sync::mpsc`. Forgetting to drop the original sender causes the receiver loop to wait forever.

## Question 082

### Question
What are the `Send` and `Sync` traits?

### Answer
They are auto-implemented marker traits describing thread safety. A type is `Send` if ownership of it can be transferred to another thread; it is `Sync` if it can be shared between threads by reference — formally, `T` is `Sync` if `&T` is `Send`. Most types are both. Notable exceptions are `Rc<T>` (neither, due to a non-atomic counter), `RefCell<T>` and `Cell<T>` (`Send` but not `Sync`), raw pointers, and `MutexGuard` (not `Send`). The compiler derives these automatically from a type's fields, and APIs like `thread::spawn` require `Send`, which is how data races become compile errors rather than runtime bugs. Implementing them manually requires `unsafe impl` and is only for low-level code that guarantees safety itself.

## Question 083

### Question
What are atomic types?

### Answer
Types in `std::sync::atomic`, such as `AtomicBool`, `AtomicUsize`, and `AtomicI64`, provide lock-free operations on single values that are safe to share between threads through `&` references: `load`, `store`, `fetch_add`, `swap`, and `compare_exchange`. They are ideal for counters, flags such as a "shutdown requested" signal, and simple statistics, avoiding the overhead of a `Mutex`. Each operation takes an `Ordering` argument that controls memory visibility guarantees; `SeqCst` is the safest default, while `Relaxed` suffices for independent counters, and `Acquire`/`Release` pair up to publish data. Atomics only protect one value; if several fields must change together consistently, use a mutex. A common pattern is `Arc<AtomicBool>` passed to workers to stop them gracefully.

## Question 084

### Question
What do `std::mem::take`, `replace`, and `swap` do?

### Answer
These functions move values out of mutable references without violating ownership rules. You cannot move a field out of `&mut self` directly, because that would leave it uninitialized. `mem::replace(&mut x, new)` puts `new` into place and returns the old value. `mem::take(&mut x)` is `replace` with `Default::default()`, so `let items = mem::take(&mut self.items);` takes the vector and leaves an empty one. `mem::swap(&mut a, &mut b)` exchanges two values. Typical uses are state machines (`self.state = match mem::take(&mut self.state) { ... }`), draining buffers, and reusing allocations. `Option::take()` is the same idea specialized for options. These tools often eliminate unnecessary `clone()` calls that beginners use to appease the borrow checker.

## Question 085

### Question
What do `Option::as_ref`, `as_mut`, `take`, and `as_deref` do?

### Answer
Many `Option` methods consume the option by value, which is a problem when it lives in a struct field you only want to inspect. `as_ref()` converts `&Option<T>` into `Option<&T>`, so you can call `self.name.as_ref().map(|n| n.len())` without moving the `String`. `as_mut()` gives `Option<&mut T>` for in-place modification. `as_deref()` goes further, turning `&Option<String>` into `Option<&str>`, handy for matching on literals: `match opt.as_deref() { Some("yes") => ..., _ => ... }`. `take()` moves the value out and leaves `None`, as in `if let Some(conn) = self.conn.take() { conn.close(); }`. Knowing these avoids errors like "cannot move out of `self.name` which is behind a shared reference".

## Question 086

### Question
How do you get two mutable references into one collection or struct?

### Answer
The borrow checker reasons about whole values in many situations, so `let a = &mut v[0]; let b = &mut v[1];` fails, because indexing borrows the entire vector. For slices, use `split_at_mut(mid)` to obtain two non-overlapping `&mut` halves, `chunks_mut` for many pieces, `swap(i, j)` to exchange elements, or `get_disjoint_mut([i, j])` in recent Rust versions. For structs, the compiler does track fields separately inside one function — `let a = &mut s.x; let b = &mut s.y;` compiles — but not through method calls, because `fn x_mut(&mut self)` borrows all of `self`. The fixes are borrowing fields directly, splitting the struct into smaller parts, or having a method return several field references at once.

## Question 087

### Question
What are useful slice methods such as `windows`, `chunks`, `split_at`, and `binary_search`?

### Answer
Slices have a rich API that eliminates manual index arithmetic. `windows(n)` yields overlapping subslices of length `n`, ideal for comparing neighbors: `v.windows(2).all(|w| w[0] <= w[1])` checks sorting. `chunks(n)` yields non-overlapping pieces, the last possibly shorter, while `chunks_exact` gives only full chunks plus a remainder. `split_at(i)` returns two halves; `split(pred)` splits on separators. `binary_search(&x)` on a sorted slice returns `Ok(index)` if found or `Err(insert_position)`, which is useful for sorted insertion. `contains`, `starts_with`, `iter().rev()`, `first`, `last`, and `get` (which returns `Option` instead of panicking) round out the toolkit. These methods are usually bounds-check-friendly and as fast as hand-written loops.

## Question 088

### Question
What are `sort`, `sort_unstable`, `sort_by_key`, `dedup`, and `retain`?

### Answer
`sort()` is a stable sort, preserving the order of equal elements, and allocates a temporary buffer; `sort_unstable()` is usually faster and in-place, preferable for primitives or when stability does not matter. `sort_by(|a, b| ...)` takes a comparator, and `sort_by_key(|x| x.age)` sorts by an extracted key; for expensive keys, `sort_by_cached_key` computes each key once. Chain comparisons with `a.x.cmp(&b.x).then_with(|| b.y.cmp(&a.y))`. `dedup()` removes consecutive duplicates only, so it is normally called after sorting. `retain(|x| pred)` keeps elements matching a predicate in place in O(n), the idiomatic way to remove items while iterating. `drain(range)` removes and yields a range.

## Question 089

### Question
How does integer overflow handling work beyond the default behavior?

### Answer
By default, arithmetic overflow panics in debug builds and wraps silently in release builds, so relying on either behavior is a bug. When overflow is possible, choose explicit methods. `checked_add` returns `Option`, `None` on overflow, suitable for validating input. `wrapping_add` wraps around intentionally, used in hashing and checksums; the `Wrapping<T>` type does this for operators. `saturating_add` clamps to the minimum or maximum, good for counters and audio samples. `overflowing_add` returns the wrapped value plus a `bool` flag. Similar variants exist for `sub`, `mul`, `pow`, `shl`, and others. You can enable overflow checks in release builds with `overflow-checks = true` in the profile, which some security-sensitive projects do at a modest performance cost.

## Question 090

### Question
What are the pitfalls of numeric casting with `as`?

### Answer
`as` performs primitive casts that never fail, which means they can silently change values. Casting to a smaller integer truncates: `300i32 as u8` is `44`. Signed-to-unsigned reinterprets bits: `-1i32 as u32` is `4294967295`. Float-to-integer casts saturate and map `NaN` to `0` (well-defined since Rust 1.45, but still lossy), and large integers cast to `f32` lose precision. Because the compiler accepts all of these without warning, `as` is risky with external or computed data. Prefer `From`/`Into` for lossless widening, such as `u64::from(x_u32)`, and `TryFrom` for narrowing with error handling. Clippy has lints like `cast_possible_truncation` to flag dangerous casts. `as` remains fine for deliberate bit manipulation.

## Question 091

### Question
How do enum discriminants work, and how do you convert an enum to an integer and back?

### Answer
For C-like enums without data, each variant has an integer discriminant, assigned from 0 or set explicitly: `enum Status { Ok = 200, NotFound = 404 }`. `#[repr(u16)]` fixes the underlying integer type, which matters for FFI and binary protocols. Converting to an integer is a simple cast: `Status::Ok as u16`. The reverse is not automatic, because not every integer is a valid variant, and an invalid enum value would be undefined behavior. Implement `TryFrom<u16>` with a `match` that returns an error for unknown values, or use crates like `num_enum` or `strum` that derive it. Never use `transmute` to convert integers to enums without validation. Enums with data have discriminants too but cannot be cast with `as`.

## Question 092

### Question
What is a `const fn`?

### Answer
A `const fn` can be evaluated at compile time when called in a constant context — initializing a `const`, a `static`, an array length, or a const generic argument — and also works as a normal function at runtime. For example, `const fn kib(n: usize) -> usize { n * 1024 }` lets you write `const BUF: usize = kib(64);` and `[0u8; BUF]`. This moves computation to compile time and allows constructors such as `Vec::new()` or `Mutex::new()` to be used in `static` items. Const functions have restrictions: no heap allocation, no trait-method calls in general, and no non-const functions inside, though the allowed set has grown steadily (loops, `if`, `match`, and mutable locals are permitted). Mark functions `const` when it is natural, since removing it later is a breaking change.

## Question 093

### Question
What are const generics?

### Answer
Const generics let types and functions be parameterized by constant values, not only by types: `struct Matrix<const R: usize, const C: usize> { data: [[f32; C]; R] }`. Before their stabilization in Rust 1.51, arrays of different sizes were hard to handle generically; now you can write `fn sum<const N: usize>(a: [i32; N]) -> i32` and the standard library implements traits for arrays of any length. Const generics enable compile-time checked dimensions, so multiplying a 2x3 by a 4x4 matrix fails to compile, and stack-allocated fixed-size buffers. Supported parameter types are integers, `bool`, and `char`. Limitations remain: complex expressions on parameters, such as `N + 1` in a return type, are not stable yet.

## Question 094

### Question
How do `main` returning `Result` and `std::process::exit` work?

### Answer
`main` can return `Result<(), E>` where `E: Debug`; if it returns `Err`, the error's `Debug` representation is printed to stderr and the process exits with code 1. This allows `?` in `main`, which is convenient for small tools: `fn main() -> Result<(), Box<dyn Error>>`. More generally, `main` can return any type implementing `Termination`, including `ExitCode` for custom codes: `return ExitCode::from(2);`. `std::process::exit(code)` terminates immediately, but it does not run destructors for values on the stack, so buffered writers may not flush and temporary files may not be removed. Prefer returning from `main` with an `ExitCode`. For user-friendly output, many apps handle the error in `main` and print a custom message instead.

## Question 095

### Question
How do you read files and command-line arguments in Rust?

### Answer
For simple file I/O, `std::fs::read_to_string(path)?` returns the whole file as a `String`, `fs::read` returns bytes, and `fs::write(path, data)?` writes a file. For large files, open with `File::open` and wrap in `BufReader` to iterate efficiently with `.lines()`, each line being a `Result<String>`. Writing many small pieces should use `BufWriter` to avoid a system call per write. Paths are represented by `Path` (borrowed) and `PathBuf` (owned), which handle platform differences and non-UTF-8 names; build them with `join` rather than string formatting. Command-line arguments come from `std::env::args()`, with the first item being the program name. Real tools usually use the `clap` crate for parsing, validation, and help text.

## Question 096

### Question
What is the difference between debug and release builds?

### Answer
`cargo build` uses the `dev` profile: no optimization (`opt-level = 0`), debug info, debug assertions, and integer-overflow panics. It compiles quickly but runs slowly — often 10 to 100 times slower for numeric code. `cargo build --release` uses the `release` profile with `opt-level = 3`, no debug assertions, and wrapping overflow, outputting to `target/release`. Benchmarking or judging performance on a debug build is a classic mistake. Profiles are customizable in `Cargo.toml`: enable `lto = true` and `codegen-units = 1` for maximum speed, `panic = "abort"` for smaller binaries, `debug = true` in release for profiling, or set `opt-level = 1` for the dev profile, or for specific dependencies, when debug builds are too slow to be usable.

## Question 097

### Question
What is the builder pattern in Rust?

### Answer
Rust has no default or named arguments and no constructor overloading, so types with many optional settings often use a builder. A `RequestBuilder` holds the optional fields with defaults, exposes chained setter methods like `.timeout(Duration::from_secs(5)).header("a", "b")`, and ends with `build()` returning the target type or a `Result` if validation can fail. Setters typically take and return `self` by value, which allows chaining in a single expression, or `&mut self` when the builder is configured conditionally. Builders keep constructors readable and stable as options are added. For simpler cases, a config struct implementing `Default` with struct update syntax is enough. Crates like `derive_builder` and `bon` generate builders automatically, and `std::process::Command` is a standard example.

## Question 098

### Question
What are Rust editions?

### Answer
Editions — 2015, 2018, 2021, and 2024 — are opt-in sets of language changes that may break backward compatibility, selected per crate with `edition = "2021"` in `Cargo.toml`. Crates of different editions interoperate seamlessly in one build, so the ecosystem never splits. Editions introduced changes such as `async` and `dyn` keywords and the module path rework (2018), disjoint closure captures and arrays' `IntoIterator` by value (2021), and `gen` as a reserved keyword, RPIT lifetime capture rules, and `unsafe extern` blocks (2024). Most features, however, ship in regular six-weekly releases for all editions. `cargo fix --edition` migrates code automatically in most cases. New projects should use the latest edition, which `cargo new` selects by default.

## Question 099

### Question
What common mistakes do developers make when moving beyond the basics of Rust?

### Answer
Frequent mistakes include cloning everywhere to silence the borrow checker instead of restructuring ownership, using `Rc<RefCell<T>>` as a default rather than as a last resort, and putting references with lifetimes into long-lived structs. Other common issues are calling `unwrap` on fallible input, using `String` as the error type in libraries, and using `as` casts that silently truncate. Developers also often reach for `dyn Trait` by default instead of generics, benchmark debug builds, or fight the borrow checker by mutating collections while iterating instead of using `retain`, `iter_mut`, or two-pass approaches. In concurrent code, typical errors are holding a `MutexGuard` too long and forgetting that `all()` on an empty iterator is true. Running Clippy regularly catches many of these.

## Question 100

### Question
What should a JuniorPlus Rust developer be comfortable with?

### Answer
Beyond the Junior basics, a JuniorPlus developer should read and write lifetime annotations where elision does not apply and understand that `T: 'static` does not mean "lives forever". They should choose between generics, `impl Trait`, and `dyn Trait` consciously, and implement standard traits such as `From`, `TryFrom`, `Display`, `Default`, `PartialEq`, `Hash`, and `Iterator`. They should use the iterator adapter toolkit fluently, understand `Fn`, `FnMut`, and `FnOnce` and `move` closures, and know when to use `Rc`, `RefCell`, `Weak`, `Arc`, and `Mutex`. They should design error types with `thiserror` or `anyhow`, organize code with modules, visibility, workspaces, and features, write unit, integration, and doc tests, and keep code clean with `cargo fmt` and Clippy.
