# Boxed Externrefs in Rust

Rust's operational semantics assume that any Rust value can be serialized to a
"bag of bytes with provenance". A true `externref` value is an opaque reference
to an object owned by the host garbage collector. Thus, adding a Rust type that
is lowered to an externref is incompatible with the current operational
semantics.

This proposal works around this constraint by having Rust only handle pointers
to `externref`, which can be represented as a numeric table index in WebAssembly
(Wasm).

We define three new types:

* `externref_ptr` for a raw pointer to an externref,
* `Externref`, an owned externref pointer, and
* `ExternrefRef<'a>` which represents a borrowed externref pointer that is
   guaranteed to be valid for lifetime `'a`.

These are all passed as table indices to/from all `extern "C"` functions, as
well as any other non `"rust"` ABI functions, which we imply when we refer to
all `extern "C"` functions in this proposal.

The use case for `externref` is that the WebAssembly bytecode should expose
C functions that take and return `__externref_t` directly. For this reason, we
define a `ByValue<_>` struct that can be used to wrap `Externref` and
`ExternrefRef<'a>`. It marks the parameters and return values of `extern "C"`
functions as representing `__externref_t` instead of a table index. If any of
the parameters or the return values have the `ByValue<_>` marker, the compiler
emits appropriate wrappers to adapt between the table index and `__externref_t`.

The only place that we materialize a true `externref` is at the boundary of an
`extern "C"` function when a parameter or return type is explicitly marked
`ByValue<_>`.

The proposal can be implemented in two [phases](#implementation-phases):

* **Phase 1**: In the first phase, the externref table is owned and defined by
  Rust, so the proposal does not depend on any new backend support.
* **Phase 2**: The second phase builds on the
  [LLVM RFC for pointers to externref](#llvm-rfc-to-add-support-for-pointer-to-externref),
  which enables optimization of the table operations and sharing externref
  pointers with C as `__externref_t*`. Only the representation of
  `externref_ptr` changes between them, and no user code does.

## Background

### Wasm `externref`

WebAssembly's `externref` is an opaque reference to a garbage collected host
object. An `externref` can be an argument to a function, or a WebAssembly local
but it cannot be stored in linear memory. The only places `externref` can live
are the operand stack, locals, globals, and externref tables. An externref table
is a growable array of externrefs, indexed by integers, accessed with
`table.get` and `table.set`. An `externref` may be null, which is written
`ref.null`.

The only way that we can reference an externref from linear memory is by putting
it into a table and recording the index.

### LLVM RFC to add support for pointer to externref

There is an
[LLVM RFC](https://discourse.llvm.org/t/rfc-webassembly-externref-t-pointers-in-clang-and-llvm/91914)
to add support for pointer to externref, denoted `__externref_t*` in C.
Here I summarize the relevant details of the LLVM proposal for this proposal.

A blessed table is laid out with a bss section, a stack section, and a heap
section. Dereferencing a pointer to externref is lowered as a `table.get`.
Assigning to one is lowered as a `table.set`.

A pointer to externref can be allocated on the heap with
`__externref_table_alloc()` and `__externref_table_free()`. They have the
following LLVM attributes:

`__externref_table_alloc`:
    `allockind("alloc,zeroed")` `allocsize(0)` `"alloc-family"="__externref_table"`
    `mustprogress` `nofree` `nounwind` `willreturn` `memory(inaccessiblemem: readwrite)`

`__externref_table_free`:
    `allockind("free")` `allocsize(0)` `"alloc-family"="__externref_table"`
    `mustprogress` `nounwind` `willreturn` `memory(argmem: readwrite, inaccessiblemem: readwrite)`

This are almost the same attributes as are present on `malloc` and `free`. These
attributes allow a paired `__externref_table_alloc` and `__externref_table_free`
to be optimized out.

With this, C and Rust objects linked together share the same table, so no glue
code is needed to pass externref pointers between them.

## Specification

### The `externref_ptr` type

```rs
// core::arch::wasm32, on wasm32/wasm64 with the `reference-types` feature.

/// A pointer to a table slot holding an externref.
#[lang = "externref_ptr"]
pub struct externref_ptr {
    _private: (),
}
```

This type is a lang item representing a pointer to a table slot. It is a thin
pointer whose pointee cannot be read or written directly from Rust since the
pointee is not made of bytes. It is `Copy` and pointer-sized. Like raw pointers,
it is `!Send + !Sync`. In phase 1 it is lowered as a table index, and in phase 2
as an LLVM pointer to externref with the ABI of `__externref_t*`.

Its semantics are those of a pointer with provenance in both phases, following
the allocation and provenance rules of `*mut T`, so that code written against
phase 1 remains valid in phase 2. Slot `0` is reserved as a null niche. Each
`externref_alloc` call produces a distinct allocation. It is not allowed to cast
`externref_ptr` to or from an integer, and its provenance can never be exposed,
so it has no equivalent of `expose_provenance()` or `with_exposed_provenance()`.

It is only available on `wasm32`/`wasm64` targets with the `reference-types`
target feature, and lives in `core::arch::wasm32` alongside the types below.

### Intrinsic Helpers

```rs
// core::arch::wasm32

/// Allocates a slot holding `ref.null`.
pub fn externref_alloc() -> externref_ptr;

/// Frees an allocation from `externref_alloc`.
pub unsafe fn externref_free(ptr: externref_ptr);

/// `*to = *from`
pub unsafe fn externref_assign(from: externref_ptr, to: externref_ptr);

/// `*ptr = ref.null`
pub unsafe fn externref_set_null(ptr: externref_ptr);

/// `ref.is_null(*ptr)`
pub unsafe fn externref_is_null(ptr: externref_ptr) -> bool;
```

In both implementation phases, `externref_assign`, `externref_set_null`, and
`externref_is_null` are implemented as compiler intrinsics. The allocator
functions `externref_alloc` and `externref_free` are library defined in Rust's
`compiler-builtins` in the first phase and by LLVM's compiler-rt in the second
phase.

A freshly allocated slot contains `ref.null` and `externref_free` nulls the slot
before returning it to the free list, so a freed slot never pins a host object.

### Raw Pointer Safety Model

A WebAssembly externref table slot is treated as an allocation, with
`externref_ptr`, its table index, treated as a raw pointer to it. The rules for
allocating, using and freeing a slot are those of `*mut T` with the table in
place of memory. Because no Rust reference can point into the table, it has no
aliasing rules just like any raw pointer not derived from a reference.

Using a null pointer or a pointer to a freed slot, or freeing a slot twice, is
therefore undefined behaviour in both phases, which is why the helpers are
`unsafe`.

### Owned and Borrowed Externref Pointers

We define two types `Externref` and `ExternrefRef<'a>`. The first represents an
owned externref pointer that will be freed on drop. The second represents a
borrowed externref pointer that is valid for lifetime `'a`.

The design is analogous to the `std::os::fd` safety types: `externref_ptr`
corresponds to `RawFd`, `Externref` corresponds to `OwnedFd` and
`ExternrefRef<'a>` corresponds to `BorrowedFd<'a>`.

Both are `repr(transparent)` over `externref_ptr`. They are both assumed
non-null so `0` is available as a niche. Because `externref_ptr` is
`!Send + !Sync`, so are they.

`Externref` uniquely owns a live heap slot from construction to drop, and
`ExternrefRef<'a>` points at a slot that is live for `'a`. Given these, every
method on both types is safe.

`Externref` and `ExternrefRef<_>` have interior mutibility. Because Rust does
not represent `__externref_t`, it is not possible for the pointer owned by an
`ExternrefRef` to ever alias with a Rust reference. For this reason, the
interior mutability poses no safety problems.

#### `Externref`

The type `Externref` is defined as follows:

```rs
/// An owned externref pointer.
#[repr(transparent)]
pub struct Externref { ptr: externref_ptr }

/// Anything that can lend out a slot.
pub trait AsExternref {
    fn as_externref(&self) -> ExternrefRef<'_>;
}
impl AsExternref for Externref { /* ... */ }
impl<T: AsExternref + ?Sized> AsExternref for &T { /* ... */ }

impl Externref {
    /// Allocates an externref pointer with value initialized to `ref.null`.
    pub fn null() -> Externref {
        Externref { ptr: externref_alloc() }
    }

    pub fn is_null(&self) -> bool { self.as_externref().is_null() }
    pub fn set(&self, src: impl AsExternref) { self.as_externref().set(src) }
    pub fn set_null(&self) { self.as_externref().set_null() }

    /// `ptr` must be a live owned allocation from `externref_alloc`.
    pub unsafe fn from_raw(ptr: externref_ptr) -> Self { /* ... */ }

    /// Releases ownership without freeing. Leaking is safe.
    pub fn into_raw(self) -> externref_ptr { /* ... */ }
}

impl Drop for Externref {
    fn drop(&mut self) {
        unsafe { externref_free(self.ptr) };
    }
}

impl Clone for Externref {
    fn clone(&self) -> Self { self.as_externref().to_owned() }
}
```

#### Borrowed Externref Pointers

The type `ExternrefRef<'a>` is defined as follows:

```rs
/// A borrowed externref pointer, valid for `'a`.
#[repr(transparent)]
#[derive(Clone, Copy)]
pub struct ExternrefRef<'a> {
    ptr: externref_ptr,
    _marker: PhantomData<&'a ()>,
}

impl AsExternref for ExternrefRef<'_> { /* ... */ }

impl ExternrefRef<'_> {
    pub fn is_null(self) -> bool {
        unsafe { externref_is_null(self.ptr) }
    }

    pub fn set(self, src: impl AsExternref) {
        unsafe { externref_assign(src.as_externref().ptr, self.ptr) }
    }

    pub fn set_null(self) {
        unsafe { externref_set_null(self.ptr) }
    }

    /// Copies the referenced value into a new owned slot.
    pub fn to_owned(self) -> Externref {
        let result = Externref::null();
        result.set(self);
        result
    }

    /// `ptr` must be valid for `'a`.
    pub unsafe fn from_raw(ptr: externref_ptr) -> Self { /* ... */ }
    pub fn as_raw(self) -> externref_ptr { self.ptr }
}
```

### By-Value Wrapper Generation

The design goal is to be able to emit `extern "C"` functions to WebAssembly
that take a direct `externref` as a parameter or a return type, while passing
only an `externref_ptr` to such functions. The compiler can then convert
between `externref_ptr` and an actual `externref` in a wrapper function around
the original `extern "C"` function. This wrapper gets a different ABI than the
unwrapped `extern "C"` function, where we use a marker in the signature for the
compiler to make such conversions.

We call the parameter or return type where the compiler makes this conversion a
*by-value position*. There are four of them: the parameters and the return type
of an *import*, which is a foreign function declared in an `extern` block, and
the parameters and the return type of an *export*, which is an `extern "C"`
function defined in Rust.

The wrappers require two things of the WebAssembly externref table index
pointers that they are given:

* `externref` pointer parameters must be valid for reads.
* Ownership of externref pointer return values is transferred to the caller.

The first is a borrow and the second is a move, so we mark the by-value
positions on types which express them: `ExternrefRef<'a>` for parameters and
`Externref` for returns. The compiler then checks both requirements, and
functions which pass externrefs by value are safe to define.

If we instead marked these positions with a raw `Copy` type, both requirements
would be left unchecked, so every export that handles an externref would need
`unsafe`. See the
[by-value positions on a raw type](#by-value-positions-on-a-raw-type)
alternative for the details of this design decision.

#### The `ByValue<_>` Type

To mark positions with C ABI `__externref_t`, we define the `ByValue<T>` lang
item. When this appears as an argument or a return value to an `extern "C"`
function, the compiler emits special wrapper code to convert to/from raw
`__externref_t`.

Passing `Externref` and `ExternrefRef<'a>` by value directly, without a wrapper,
would make their ABI depend on where they appear in a signature (see
[By-value positions without a wrapper](#by-value-positions-without-a-wrapper)).

In an `extern "C"` function signature, it is only legal for `ByValue<T>` to
appear as a top level type. If it appears as a reference or pointer target, or
as a tuple, struct, or array element, a compiler error is emitted. Furthermore
each position admits exactly one `T`: arguments must be
`ByValue<ExternrefRef<'_>>` and returns must be `ByValue<Externref>`. If a
parameter has type `ByValue<Externref>` or a return value has type
`ByValue<ExternrefRef<'_>>` a compile error is emitted. `T` must also be written
out: `ByValue<T>` where `T` is a type parameter, or an associated type of one,
is a compile error.

```rs
// Trait bound to limit T to one of Externref or ExternrefRef
pub trait ByValueRepr: AsExternref + sealed::Sealed {}
impl ByValueRepr for Externref {}
impl ByValueRepr for ExternrefRef<'_> {}

/// Marker: at a non-`"Rust"` ABI boundary the C side sees a bare
/// `__externref_t`; the Rust side sees `T`.
#[lang = "externref_by_value"]
pub struct ByValue<T: ByValueRepr>(T);

impl<T: ByValueRepr> ByValue<T> {
    pub fn new(t: T) -> Self { ByValue(t) }
    pub fn into_inner(self) -> T { self.0 }
}
impl<T: ByValueRepr> From<T> for ByValue<T> { /* free */ }
impl<T: AsExternref + ByValueRepr> AsExternref for ByValue<T> { /* ... */ }
```

`ByValue<T>` has the same layout as `T`. It is not `repr(transparent)`, since
that would promise the same `extern "C"` ABI as `T`, which is what `ByValue<T>`
changes.

The four by-value positions and the slot each one works with are:

| Position | Type | Wrapper | Slot ownership |
|---|---|---|---|
| import parameter | `ByValue<ExternrefRef<'_>>` | `table.get` the slot, pass the value | caller lends for the call |
| import return | `ByValue<Externref>` | `externref_alloc()`, `table.set` the value | caller owns |
| export parameter | `ByValue<ExternrefRef<'_>>` | `table.set` into a slot scoped to the call, pass its address | wrapper lends for the call |
| export return | `ByValue<Externref>` | `table.get`, `externref_free`, return the value | body transfers, wrapper frees |

The by-value translation happens inside the Rust object, so the wasm the linker
sees uses plain `externref` parameters and results. Clang, GCC, or hand-written
wat link against it without knowing anything about Rust.

The conversions below are shown in C, using the notation of the LLVM RFC in
which an `__externref_t*` is a table index, `*p` is a `table.get` and `*p = x`
is a `table.set`. They are the same in both phases.

#### Import ABI Wrappers

For a foreign function declared in an `extern` block, calls from Rust resolve
to a compiler-generated wrapper that translates each `ByValue` position:

* `ByValue<Externref>` argument: Compile error. Pass
  `ByValue::new(x.as_externref())` instead.
* `ByValue<ExternrefRef<'_>>` argument: The wrapper loads the externref and
  passes it by value. In C the conversion code would look like:
  ```C
  __externref_t convert_borrowed_arg(__externref_t* arg) {
    return *arg;
  }
  ```

* `ByValue<Externref>` return: The wrapper allocates a fresh externref pointer,
  stores the returned externref into it, and returns the slot as an owned
  `Externref`. In C the conversion code would look like:
  ```C
  __externref_t* convert_return_value(__externref_t retval) {
    __externref_t* result = externref_alloc();
    *result = retval;
    return result;
  }
  ```

* `ByValue<ExternrefRef<'_>>` return: Compile error.

Example:

```rs
unsafe extern "C" {
    fn c_import(x: ByValue<ExternrefRef<'_>>, y: ExternrefRef<'_>) -> ByValue<Externref>;
}
```

corresponds to the C declaration

```C
__externref_t c_import(__externref_t x, __externref_t* y);
```

Only the `ByValue` parameter and the return are translated; `y` is already a
pointer, which C can receive in phase 2.

Calls to `c_import` from Rust resolve to an implicit wrapper that loads the
argument slot, allocates a slot for the return value, and stores into it. In
pseudo code:

```rs
fn c_import(x: ByValue<ExternrefRef<'_>>, y: ExternrefRef<'_>) -> ByValue<Externref> {
    let result = Externref::null();
    unsafe { c_import_do_call(x.0.ptr, y.ptr, result.ptr) };
    ByValue(result)
}
```

with the C helper

```C
void c_import_do_call(__externref_t* x, __externref_t* y, __externref_t* result) {
    *result = orig_c_import(*x, y);
}
```

#### Export ABI Wrappers

For a Rust-defined `extern` function, the exported symbol is a
compiler-generated wrapper with the C by-value signature that calls the real
Rust body with table indices:

* `ByValue<Externref>` argument: Compile error. Declare the parameter as
  `ByValue<ExternrefRef<'_>>` and call `.to_owned()` in the body if an owned
  slot is needed.
* `ByValue<ExternrefRef<'_>>` argument: Store the incoming `__externref_t` into
  a slot scoped to the call and pass its address. In phase 2 this is an alloca
  on the table stack. In C the conversion looks like:
  ```C
  __externref_t* wrapper(..., __externref_t by_value_arg, /* ... other args */) {
    return rust_func(..., &by_value_arg, ...);
  }
  ```
* `ByValue<Externref>` return: The Rust body returns an owned externref
  pointer. The wrapper loads the externref, frees the pointer, and returns the
  externref by value. In C the conversion code would look like:
  ```C
  __externref_t convert_return_value(__externref_t* retval) {
    __externref_t result = *retval;
    externref_free(retval);
    return result;
  }
  ```
* `ByValue<ExternrefRef<'_>>` return: Compile error.

Example:

```rs
#[unsafe(no_mangle)]
extern "C" fn c_export(x: ByValue<ExternrefRef<'_>>) -> ByValue<Externref> {
    // ... do something
}
```

exports the C signature `__externref_t c_export(__externref_t x)` via the
wrapper:

```C
__externref_t c_export(__externref_t x) {
    __externref_t* result_ptr = orig_c_export(&x);
    __externref_t result = *result_ptr;
    externref_free(result_ptr);
    return result;
}
```

Direct calls to `c_export` from Rust resolve to `orig_c_export`, i.e. they
pass table slots and never go through the wrapper. The symbol
`c_export` (or the name given by `#[export_name]`) always refers to the
wrapped export.

#### Export Parameter Lifetimes

The slot behind a `ByValue<ExternrefRef<'a>>` parameter of an export belongs to
the wrapper, so it is only live for the duration of the call. The caller is the
host, which cannot be checked against a lifetime, so the export must accept any
lifetime. Otherwise safe code could keep the slot beyond the call:

```rs
extern "C" fn stash(x: ByValue<ExternrefRef<'static>>) {
    KEEP.set(Some(x.into_inner()))
}

extern "C" fn stash_into<'a>(x: ByValue<ExternrefRef<'a>>, v: &mut Vec<ExternrefRef<'a>>) {
    v.push(x.into_inner())
}
```

Both are compile errors. The lifetime of a by-value parameter of an export must
be elided, written `'_`. Each `'_` is a lifetime of its own which the body knows
nothing about, so the borrow checker rejects any body which keeps the argument
beyond the call:

```rs
extern "C" fn stash(x: ByValue<ExternrefRef<'_>>) {
    KEEP.set(Some(x.into_inner())) // ERROR: borrowed data escapes the function
}
```

The rule is checked on the signature of the export after type aliases are
expanded, so an alias cannot hide a named lifetime. The return type may not use
the lifetime either, which elision would otherwise allow when it is the only
one in the parameters:

```rs
// ERROR: the return type borrows from a by-value parameter
extern "C" fn first(x: ByValue<ExternrefRef<'_>>) -> ExternrefRef<'_> {
    x.into_inner()
}
```

`ExternrefRef<'a>` is covariant in `'a`, so nothing is lost: a body can still
use several by-value parameters at one common lifetime.

The rule applies to the definition of an export, and not to imports or function
pointer types, which may name any lifetime. When they are called from Rust, the
lifetime is a requirement on the caller which the borrow checker enforces, and
the import wrapper only reads the slot. A function pointer type which names a
lifetime does not permit a function which keeps its argument:

```rs
unsafe extern "C" {
    fn register(cb: extern "C" fn(ByValue<ExternrefRef<'static>>));
}
```

When C calls the pointer it was given, the function it points at is either a C
function, which receives the externref by value, or an export. Every export is
checked where it is defined, so the first `stash` above does not exist to be
passed to `register`. An export which does compile has the type
`for<'a> extern "C" fn(ByValue<ExternrefRef<'a>>)` and coerces to the pointer
type above. Its body is checked for every `'a`, so it cannot keep its argument
whichever lifetime the pointer type names.

Lifetimes are erased before a generic function is instantiated, so none of this
can be checked through a type parameter:

```rs
extern "C" fn f<T: Stash>(x: T) { x.stash() }
extern "C" fn g<T: ByValueRepr + Stash>(x: ByValue<T>) { x.into_inner().stash() }

let p: extern "C" fn(ByValue<ExternrefRef<'static>>) = f;
let q: extern "C" fn(ByValue<ExternrefRef<'static>>) = g;
```

By-value positions must therefore be written out in the export. `g` is rejected
where it is defined, because `ByValue<T>` must name its `T`. For `f`, where a
type parameter or associated type is itself a top-level parameter or return type
of an export, instantiating it with `ByValue<_>` is an error, reported at
monomorphization.

#### `ByValue<_>` and Function Pointers

An `extern "C"` function pointer mentioning `ByValue<_>` always has the C
by-value ABI.

For isntance, a function `f` declared like
```rs
extern "C" fn f(ByValue<ExternrefRef<'_>>) -> ByValue<Externref>
```
has C signature:
```C
__externref_t f(__externref_t)
```
Coercing `f` to a pointer type yields the address of the export wrapper. Calling
through such a pointer from Rust goes through an import wrapper. This ensures
that the pointer type has the same ABI whether the pointer came from Rust or
from C.

#### Example

```rs
unsafe extern "C" {
    fn host_lookup(key: *const c_char) -> ByValue<Externref>;
    fn host_process(v: ByValue<ExternrefRef<'_>>);
}

/// Import return: the wrapper allocated the slot, and we own it.
pub fn lookup(key: &CStr) -> Externref {
    unsafe { host_lookup(key.as_ptr()) }.into_inner()
}

/// Import argument: lend the slot for the duration of the call.
pub fn process(v: ExternrefRef<'_>) {
    unsafe { host_process(ByValue::new(v)) }
}

/// Export: the parameter is borrowed, so returning it requires a copy.
#[unsafe(no_mangle)]
extern "C" fn rust_id(x: ByValue<ExternrefRef<'_>>) -> ByValue<Externref> {
    ByValue::new(x.into_inner().to_owned())
}
```

#### Structs

No translation is applied to struct fields. In phase 2, a `repr(C)` struct
containing `Externref` fields corresponds to a C struct containing
`__externref_t*` fields.

```rs
#[repr(C)]
struct Pair {
    x: Externref,
    y: Externref,
}
```
corresponds to:
```C
struct Pair {
    __externref_t* x;
    __externref_t* y;
};
```

No Rust type corresponds to a C struct with a bare `__externref_t` field,
because no such C struct can exist. A struct with a `ByValue<_>` field is an
ordinary Rust type holding a table index, but it has no C ABI: as with any
`ByValue<_>` which is not at the top level, using it in an `extern "C"`
signature is a compile error.

### `with_stack_slot`

```rs
pub fn with_stack_slot<R>(f: impl for<'a> FnOnce(ExternrefRef<'a>) -> R) -> R;
```

A scoped intrinsic providing a slot for the duration of the closure: the slot is
set to `ref.null` on entry, the closure receives its address, and it is cleared
again on exit so that it does not pin host objects after the scope ends. In
phase 2 it is lowered to an `alloca` of one `__externref_t` on the table stack,
and in phase 1 to a heap slot which is freed on exit. The HRTB lifetime prevents
the slot from escaping; code that needs the value afterwards calls `to_owned()`
and gets an explicit heap `Externref`.

The use case is scratch slots in small, frequently-called functions, where an
`Externref::null()` cannot be hoisted out of a loop because the function
boundary is the loop body:

```rs
fn swap(a: ExternrefRef<'_>, b: ExternrefRef<'_>) {
    with_stack_slot(|tmp| {
        tmp.set(a);
        a.set(b);
        b.set(tmp);
    });
}
```

The other common case, once slots can be shared with C in phase 2, is a
C function that returns through an out-pointer, where the received value is only
forwarded:

```C
void lookup(const char* key, __externref_t* out);
void process(__externref_t x);
```

```rs
unsafe extern "C" {
    fn lookup(key: *const c_char, out: ExternrefRef<'_>);
    fn process(x: ByValue<ExternrefRef<'_>>);
}

fn lookup_and_process(key: &CStr) {
    with_stack_slot(|tmp| unsafe {
        lookup(key.as_ptr(), tmp);
        process(ByValue::new(tmp));
    });
}
```

Note this only helps for out-pointer returns. A C function that returns
`__externref_t` by value is declared `-> ByValue<Externref>` and the import
wrapper allocates a heap slot for the result; Rust has no way to express
"return into this slot", so that allocation stays unless the optimizer removes
it.

## Implementation Phases

### Phase 1: a Rust-owned table

Before the LLVM RFC is implemented, we propose a new Rust-owned table:

* `externref_ptr` is represented as a plain `usize` table index. Public API
  surface still treats the type as having provenance for forwards compatibility.
* Rust defines the table and its allocator. Index `0` is never allocated.
* All symbols are private. The table and allocator are internal to the linked
  module under Rust-private symbol names, and nothing is exported from or
  imported into the Wasm module. They therefore cannot collide with symbols that
  existing toolchains already export.
* There is no table stack. A slot that is scoped to a call is a heap slot which
  is freed on exit.

This is the model that toolchains such as wasm-bindgen implement today, moved
into the compiler. In this phase, all calls to C and host functions must pass
`externref`s by value because LLVM lacks a notion of externref pointer. Table
operations are also not optimized because we lower `externref_ptr` to integers
with no provenance.

### Phase 2: with the LLVM RFC

Once the `__externref_t*` LLVM RFC is implemented, we make the following
changes:

* we lower `externref_ptr` to an LLVM pointer to externref,
* we stop defining our own externref table in favor of using the LLVM externref
  table, and
* we remove the definitions of `externref_alloc` and `externref_free` in Rust's
  compiler-builtins in favor of compiler-rt's `__externref_table_alloc` and
  `__externref_table_free`.

This leads to the following benefits:

* **Optimization.** All of the optimizations that LLVM performs on normal
  pointers will also apply to externref pointers. For instance, the default
  `-O2` optimization pipeline will remove a paired allocate and free if the
  pointer does not escape.
* **A table stack.** A slot that is scoped to a call is allocated on the table
  stack rather than on the heap.
* **Pointer interop with C.** An `externref_ptr` is an `__externref_t*`, so it
  can be passed between C and Rust with no glue. Similarly, an externref pointer
  allocated in C may be freed in Rust and vice versa.

#### Borrowed slots across the boundary

In phase 2, C code that passes the address of a table-stack local, e.g.

```C
void c_fn(__externref_t* p);
__externref_t local = ...;
c_fn(&local);
```

is declared in Rust as `fn c_fn(p: ExternrefRef<'_>)` or, for a Rust export,
`extern "C" fn c_fn(p: ExternrefRef<'_>)`.

#### Optimizing out allocations

This section applies to phase 2, where the allocator has the attributes given in
the LLVM RFC. Most `externref_alloc`/`externref_free` pairs introduced by the
wrappers have the shape

```C
__externref_t* p = externref_alloc();
*p = x;
use(*p);
externref_free(p);
```
where the slot never escapes as a pointer. The default `-O2` compilation
pipeline will optimize this to the following:
```C
use(x);
```

An import return passed straight into another import therefore compiles to two
calls with no table traffic. An export parameter is a table-stack slot of the
wrapper, so there is no allocation to remove, including when the export is
called from the host. A body that keeps its parameter pays for the `to_owned()`
copy.

Only pointers that escape into a callee survive. For those, eliminating the
allocation requires the `AAHeapToStack` pass, which runs only under the
Attributor and is not in the default compilation pipeline. Using
`with_stack_slot` manually ensures that no allocation occurs in these cases. For
example, here the pointer escapes:
```C
__externref_t* p = externref_alloc();
*p = x;
use(p);
externref_free(p);
```
Ideally after optimizations the output would be the same as for the following:
```C
use(&x);
```
In order for this to happen, we must compile with the attributor and it must
prove one of the following two conditions:
1. `use()` never unwinds and never runs forever, or
2. `use()` does not capture or free the pointer.

Unfortunately, in order for `use()` to do anything useful with `p` it probably
has to give it to a host function and the Attributor probably can't prove
anything about what happens from there.

## Alternatives

### By-value positions on a raw type

Instead of using `Externref` and `ExternrefRef<'a>`, the by-value positions
could be marked with a second raw type: `externref`, a `Copy` wrapper around
`externref_ptr` which has the same table index representation, and is passed as
a bare `__externref_t` when it is a top-level parameter or return type. Owned
and borrowed types would then not need to be known to the compiler. They could
be written in a library over the raw types, as `OwnedFd` and `BorrowedFd<'a>`
are over `RawFd`.

```rs
// __externref_t c_import(__externref_t x);
// __externref_t c_export(__externref_t x);

// Primitives only
unsafe extern "C" {
    fn c_import(x: externref) -> externref;
}

#[unsafe(no_mangle)]
#[unsafe(externref_return)]
unsafe extern "C" fn c_export(x: externref) -> externref { /* ... */ }

// Owned and borrowed types
unsafe extern "C" {
    fn c_import(x: ByValue<ExternrefRef<'_>>) -> ByValue<Externref>;
}

#[unsafe(no_mangle)]
extern "C" fn c_export(x: ByValue<ExternrefRef<'_>>) -> ByValue<Externref> { /* ... */ }
```

This is a smaller proposal, but `externref` has no lifetime and no invariants,
so neither of the
[two requirements](#by-value-wrapper-generation) can be checked:

* A raw pointer can dangle in safe code, so a function with an `externref`
  parameter has to be `unsafe`. Rust has no rule which requires a function to be
  `unsafe` because of the types in its signature, so this would be a new one,
  and it would also have to cover function pointer types after generic
  substitution.
* Since `externref` is `Copy`, a body can return a pointer which is still owned
  elsewhere, which the export wrapper then frees:

  ```rs
  extern "C" fn get() -> externref {
      CACHE.with(|c| externref::from(c.as_externref().as_raw()))
  }
  ```

  This is a promise made by the body rather than by the caller, which
  `unsafe fn` does not express, so it needs a new unsafe attribute
  (`#[unsafe(externref_return)]` above).

Every export that handles an externref then requires `unsafe`, to call if it
takes one and to define if it returns one, even if its body only uses safe
types.

| | Primitives only | Owned and borrowed types |
|---|---|---|
| Types known to the compiler | `externref_ptr`, `externref` | `externref_ptr`, `Externref`, `ExternrefRef<'a>`, `ByValue<_>` |
| Owned and borrowed types | in libraries | in `core::arch::wasm32` |
| Live parameter slot | promised by the caller: a function taking an `externref` must be `unsafe` | checked as a borrow |
| Uniquely owned return slot | promised by the body, through a new unsafe attribute | checked as a move |
| Export signatures | `unsafe` to call (parameters) or to define (returns), even if the body only uses safe types | safe |
| New rules | a function must be `unsafe` because of the types in its signature | each by-value position admits one type, and export parameter lifetimes must be elided |
| Export parameter | a call-scoped slot whose lifetime is an unchecked `unsafe` precondition on the body, or an owned heap slot which the body must free | a borrowed slot scoped to the call, copied with `to_owned()` if kept |

The cost of the owned and borrowed types is that they have to be part of this
proposal rather than a library, along with the rule in
[Export Parameter Lifetimes](#export-parameter-lifetimes).

### By-value positions without a wrapper

`Externref` and `ExternrefRef<'a>` could be passed by value themselves when they
are a top-level parameter or return type of an `extern "C"` function, leaving
`externref_ptr` as the only type passed as a table index. That needs no wrapper
type, and no `ByValue::new(x)` or `x.into_inner()` at the boundary:

```rs
// __externref_t c_import(__externref_t x, __externref_t* y);

// No wrapper
fn c_import(x: ExternrefRef<'_>, y: externref_ptr) -> Externref;

// `ByValue<_>` wrapper
fn c_import(x: ByValue<ExternrefRef<'_>>, y: ExternrefRef<'_>) -> ByValue<Externref>;
```

| | No wrapper | `ByValue<_>` wrapper |
|---|---|---|
| Types added | none | one generic wrapper |
| At the boundary | nothing | `ByValue::new(x)`, `x.into_inner()` |
| `__externref_t*` positions | `externref_ptr` only (`Externref` params and `ExternrefRef<'_>` returns are errors) | `Externref`, `ExternrefRef<'a>` |
| ABI of `Externref` and `ExternrefRef<'a>` | `__externref_t` at the top level, a table index in a field | a table index in every position |
| `#[repr(transparent)]` newtypes (e.g. `JsValue(Externref)`) | must either propagate by-value rules to newtypes or break `repr(transparent)` ABI equivalence | table index, matching `Externref` |
| Rejected as a top-level type parameter | `Externref`, `ExternrefRef<'a>` | `ByValue<_>` |

What it would cost is the single ABI of `Externref` and `ExternrefRef<'a>`. They
would be an `__externref_t` at the top level of a signature and a table index in
a field. `#[repr(transparent)]` newtypes around them would have to either follow
the same rule or stop being ABI-equivalent to them. And `__externref_t*`
parameters such as C out-pointers could only be written with the raw
`externref_ptr`.

### Dedicated by-value types

Instead of a generic wrapper, each by-value position could have its own type,
for example `ExternrefVal` and `ExternrefRefVal<'a>`:

```rs
// `ByValue<_>` wrapper
fn c_import(x: ByValue<ExternrefRef<'_>>) -> ByValue<Externref>;

// Dedicated types
fn c_import(x: ExternrefRefVal<'_>) -> ExternrefVal;
```

These behave as `ByValue<ExternrefRef<'a>>` and `ByValue<Externref>` do, with
the same wrappers, the same conversions at the boundary and the same ABI. They
would save the `ByValueRepr` trait and the type parameter, so that `ByValue<T>`
with a generic `T` could not be written and would need no rule to reject it.

What they would cost is two new types rather than one, each with its own
conversions to and from `Externref` or `ExternrefRef<'a>`. With `ByValue<_>` it
is explicit that a by-value position holds one of those two types, and is only
passed differently. The rest of the proposal is the same with either (see
[#9](https://github.com/wasm-bindgen/rust-externref-rfc/issues/9)).
