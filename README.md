# Boxed Externref for Rust

This is a draft proposal for supporting a [boxed `Externref`](externref-proposal.md) type in Rust.

## Background

`externref` is a fundamental WebAssembly type introduced in the Reference Types proposal, and available in all stable browsers and JS engines as part of WebAssembly 2.0. It can be used to represent arbitrary host-defined types such as JavaScript values, while integrating with the host garbage collector.

All WebAssembly interoperating with JS must deal with host-defined JS values, whose representation in WebAssembly is thus `externref`.

For example, consider importing a JS string `"hello world"` and passing it to a `console.log` function:

```wat
(module
  ;; "hello world" is a JS UTF-16 string, imported as an immutable externref global
  (import "strings" "hello world" (global $hello (ref extern)))

  ;; console.log takes the string by value as an externref
  (import "console" "log" (func $log (param externref)))

  (func (export "main")
    global.get $hello
    call $log))
```

The string never exists in linear memory. It flows from the global to the stack to the call as an opaque handle; the module cannot inspect or copy its bytes, only pass it around and hand it to imports.

Yet WebAssembly like the above is not possible to output from the Rust compiler. Instead, all Rust toolchains needing to marshall `externref` values must do so indirectly through toolchain-specific tables with `table.get` and `table.set` instructions on all `externref` parameter and return paths. This suffers from both a performance cost, and a composition cost in toolchains.

Providing first-class `externref` support for the Rust language can solve this problem and alleviate the burden on Wasm toolchains for Rust in having to provide custom solutions for WebAssembly JS FFI.

### Prior Art

Clang supports `__externref_t` for first-class support for `externref` value marshalling in FFI.

Various discussions on Rust `externref` have been brought up over the years by various parties. A good overview of approaches is provided by @TimNN in https://hackmd.io/@TimNN/SJh8MNiN6.

Earlier in 2026, the same team now recommending this proposal drafted [RFC 3987](https://github.com/rust-lang/rfcs/pull/3987).

### Opaque Type Representation

[RFC 3987](https://github.com/rust-lang/rfcs/pull/3987) specifies a direct representation of Clang's `__externref_t` for Rust, as a new opaque lang type. Its unsized property is designated unobservable by banning its usage in all generic positions and thereby restricting usage to FFI marshalling only to support the use case.

Feedback on the proposal was mixed, with one objection being that it violates Rust's operational semantics, which assume every value can be represented as bytes (with provenance). An opaque reference owned by the host garbage collector would by definition be a change to these semantics.

This proposal addresses the by-value conversion alternative to that proposal, while introducing an externref pointer.

## Proposal

This proposal specifies a boxed externref which, instead of referring to the unsized and unrepresentable `__externref_t`, is built on `externref_ptr`, a raw pointer to the externref, which is fully sized and representable. On top of it, `Externref` is an owned pointer freed on drop and `ExternrefRef<'a>` is a borrowed one, analogous to `RawFd`, `OwnedFd` and `BorrowedFd<'a>`.

To support FFI, `extern "C"` signatures may use a `ByValue<_>` wrapper which acts as an ABI signal that the position is marshalled as `__externref_t` rather than as a table index. Arguments are `ByValue<ExternrefRef<'_>>` and returns are `ByValue<Externref>`. This is then fully compatible with C and JS linking conventions for proper `externref` passing on the FFI boundary.

The `ByValue<_>` wrapper works by having the compiler emit table operations at the boundary: on an import, an argument is loaded from its borrowed slot with `table.get` and a returned `externref` is stored into a newly allocated slot with `table.set`; symmetrically on an export, an incoming argument is stored into a call-scoped slot and a returned slot is loaded and freed.

For example:

```rs
use core::arch::wasm32::{AsExternref, ByValue, Externref, ExternrefRef};

unsafe extern "C" {
    fn format(s: ByValue<ExternrefRef<'_>>) -> ByValue<Externref>;
    fn log(s: ByValue<ExternrefRef<'_>>);
}

#[unsafe(no_mangle)]
extern "C" fn greet(s: ByValue<ExternrefRef<'_>>) -> ByValue<Externref> {
    let formatted: Externref = unsafe { format(s) }.into_inner();
    unsafe { log(ByValue::new(formatted.as_externref())) };
    ByValue::new(formatted)
}
```

`greet` exports with the Wasm signature `(param externref) (result externref)`, `format` imports `(param externref) (result externref)`, and `log` imports `(param externref)`. The incoming `s` is borrowed for the call, `format` returns a newly owned `Externref`, `log` borrows it without copying, and returning `ByValue::new(formatted)` transfers ownership to the export wrapper to load and free the slot.

`ByValue<_>` wraps the owned and borrowed types rather than a raw pointer type because of what the compiler does with the pointer in each case. An argument is read during the call, so its pointer must stay valid for the call, which is a borrow. A returned pointer is freed by the export wrapper, so it must be uniquely owned, which is a move. `ExternrefRef<'a>` and `Externref` express both in the type system, so that functions passing externrefs by value are safe to define and call.

While this approach does incur an overhead over a pure `externref` representation due to these extra table operations, it is exactly the model existing Wasm toolchains such as wasm-bindgen already implement today: a `JsValue` is an index into a JS-side heap table, with a `table.get`/`table.set` on every boundary crossing. Moving that model into the compiler costs nothing new relative to current Rust-to-JS practice, while gaining a C-compatible ABI and compiler visibility into the table operations.

That visibility is what enables optimization. Hood Chatham's [LLVM RFC for `__externref_t` pointers](https://discourse.llvm.org/t/rfc-webassembly-externref-t-pointers-in-clang-and-llvm/91914) makes table slots pointers that LLVM understands, with slot allocation and free carrying the same attributes as `malloc` and `free`. The existing optimization pipeline then removes paired allocations whose slot does not escape, so inlined chains of table store and table load fold away to direct `externref` passing, achieving parity with `__externref_t` marshalling in C.

[See the complete proposal here](externref-proposal.md).

### Tradeoffs

The proposal does not depend on new backend support. In a first phase Rust owns the table and its allocator, since `externref_ptr` is opaque and can be represented as a plain table index. This gives complete by-value interop with C and the host, at the cost that existing toolchains pay today.

The optimizations, and sharing slots with C as `__externref_t*`, depend on the LLVM RFC, which has not yet been approved. Adopting it is a change of representation only, with no change to user code.

## Next Steps

We are currently seeking early feedback on this proposal approach, to determine whether it should be recommended for RFC.
