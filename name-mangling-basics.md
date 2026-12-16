## Name Mangling Explained From the Basics

My personal reference notes for the SME mangling fix I did in Clang ([#199567](https://github.com/llvm/llvm-project/pull/199567)). See also: [LLVM Project Contribution](/llvm.md).

---

### 1. Why names need changing at all

When you compile code, every function becomes a **symbol**: a name in the object file that the **linker** uses to connect a call in one file to the function's code in another file.

The linker is simple: it only matches **plain strings**. It knows nothing about C++ types.

C++ allows several functions to share a name (**overloading**):

```cpp
void print(int x);
void print(double x);
namespace a { void print(int x); }
```

If all three became the symbol `print`, the linker could not tell them apart. So the compiler gives each one a **unique, encoded name** that includes its namespace, class, parameter types and so on. That encoding is **name mangling**.

### 2. When does a function get another name?

It happens **at compile time, when the compiler emits the symbol** for a function: when it defines the function, calls it, or takes its address. Your source code keeps the readable name. Only the symbol in the object file is mangled.

- **C++ functions**: almost always mangled.
- **C functions / `extern "C"`**: not mangled (C has no overloading). That is why `extern "C"` is used to call C++ from C and other languages.
- `main` is never mangled.

### 3. Two different mangling "languages"

There is no single standard. Each platform's ABI defines its own:

| Scheme | Used on | `void print(int)` becomes |
|---|---|---|
| **Itanium** | Linux, macOS, Android | `_Z5printi` |
| **Microsoft** | Windows (MSVC-compatible) | `?print@@YAXH@Z` |

Clang implements both: `ItaniumMangle.cpp` and `MicrosoftMangle.cpp`.

You can decode names with `c++filt _Z5printi` (Itanium) or `undname` (Microsoft).

### 4. The rule: different types → different names

If two functions (or function pointer types) are *different* to the language, they **must** mangle differently. Otherwise you get:

- two different functions colliding on the same symbol (linker errors, or the wrong function being called)
- template instantiations being wrongly merged

### 5. What SME has to do with it

**SME (Scalable Matrix Extension)** is an ARM feature for matrix math. Functions can carry attributes that change **how they must be called**:

- `__arm_streaming`: the function runs in "streaming mode", so the CPU must switch modes before calling it.
- `__arm_streaming_compatible`: works in either mode.
- `__arm_in("za")`, `__arm_agnostic("sme_za_state")`: rules about the special ZA matrix register.

So `void (*)()` and `void (*)() __arm_streaming` are **different types**: calling one as if it were the other is wrong. Per rule 4, they need different mangled names.

### 6. The bug and my fix

- The **Itanium** mangler (Linux/macOS) already encoded these attributes.
- The **Microsoft** mangler (Windows on ARM) **ignored them**, so both types above produced the same name.

My fix in `MicrosoftMangle.cpp`: when a function type has SME attributes, add a marker `__clang_sme_attr<N>` into its mangled name. `N` is the attribute bit flags as a number.

```
void fn(void (*foo)() __arm_streaming)
  before:  ?fn@@YAXP6AXXZ@Z                  ← same as with no attribute!
  after:   ?fn@@YAXP6A__clang_sme_attr1XXZ@Z
```

Examples from my tests: `__arm_streaming` → `1`, `__arm_streaming_compatible` → `2`, ZA-agnostic → `256`, streaming + ZA-agnostic → `257`. With no attributes, the name is unchanged, so existing code is not affected.

### 7. Where mangling happens: the front end, and it ends up in the IR

Mangling is decided by the **front end** (Clang), while it turns the AST into LLVM IR. The mangled name is already in the IR. The backend and linker just copy it through:

```llvm
define dso_local void @"?fn_streaming@@YAXP6A__clang_sme_attr1XXZ@Z"(...)
```

**Which scheme is used depends on the target, not on my computer.** Clang reads the **target triple** (for example `x86_64-linux-gnu` or `aarch64-windows-msvc`), which picks the ABI, which picks the mangler:

```
same source file
   ├─ target *-linux / *-apple-*   →  ItaniumMangle.cpp   →  _Z5printi
   └─ target *-windows-msvc         →  MicrosoftMangle.cpp →  ?print@@YAXH@Z
```

By default, the target is the machine you are on. But you can choose any target. My test ran on a Mac and compiled for Windows on ARM with `-triple aarch64-windows-msvc`. That is **cross-compiling**. Same source + same target = same names, on any machine.

### 8. "So IR is specific to the architecture?" Yes and no

- **The LLVM IR *language* is generic.** Every target uses the same instructions (`add`, `load`, `call`, `br`) and the same file format.
- **A particular IR file made from C/C++ is not portable.** The front end has already made target choices, and the file says so at the top:

```llvm
target datalayout = "e-m:w-p:64:64-i64:64-..."   ; type sizes, alignment, mangling style
target triple = "aarch64-pc-windows-msvc"
```

**Why it can't be portable:** C/C++ itself depends on the target before any IR exists.

- `#ifdef _WIN32` is resolved by the preprocessor, so different code reaches the compiler on each platform.
- `sizeof(long)` is 8 on Linux and 4 on Windows, and code can use that value in its logic.
- Struct layout, calling conventions and mangling are fixed by the platform ABI.

The front end has to choose all of these to produce correct code. Mangled names are just one more of those choices.

**So what is IR for?** Sharing work. A front end for any language (C, Rust, Swift) produces IR. One shared optimiser improves it. Then a backend for each CPU produces machine code. LLVM does not need N languages × M CPUs compilers, only N front ends + M backends.

The backend then handles what is left that depends on the CPU: choosing instructions, allocating registers and scheduling.

There are a few exceptions that aim for real portability, like **WebAssembly** and **SPIR-V**. They do it by defining one fixed, made-up "machine" that every platform agrees on.

### 9. One-line summary

> Mangling turns a C++ function's full identity into a unique string so the linker can tell functions apart. Windows mangling forgot the ARM SME calling-mode attributes, so I added them to the name.
