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

### 7. One-line summary

> Mangling turns a C++ function's full identity into a unique string so the linker can tell functions apart. Windows mangling forgot the ARM SME calling-mode attributes, so I added them to the name.
