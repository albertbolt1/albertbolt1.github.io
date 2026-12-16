## ClangIR Explained From the Basics

My personal reference notes for the ClangIR work I did in LLVM. See also: [LLVM Project Contribution](/llvm.md).

---

### 1. What a compiler does, in layers

A compiler does not turn C code into machine code in one jump. It goes through several steps, and each step has its own way of representing the program:

```
C / C++ source
     │  Clang front end: parse the code, check types → AST (a tree of the code)
     ▼
LLVM IR      ← a simple, assembly-like language that works on any CPU
     │  LLVM optimiser + backend
     ▼
Machine code (x86, ARM, ...)
```

- **AST (Abstract Syntax Tree)**: the code as a tree: "this is a function, it contains an if, which contains a call...".
- **IR (Intermediate Representation)**: a language that sits between source code and machine code. LLVM IR is low-level: registers, loads, stores, jumps.

### 2. The problem ClangIR solves

The jump from the AST straight to LLVM IR is large. By the time code is in LLVM IR, a lot of C++ meaning is gone: there are no classes, scopes, loops or "this was a NEON shift". There are only loads, stores and branches. So it is hard to:

- do C++-specific optimisations or analysis (for example lifetime or safety checks)
- know what the programmer originally wrote

**ClangIR (CIR)** adds a new, higher-level layer in between:

```
C / C++ source
     ▼
AST
     ▼
ClangIR (CIR)  ← NEW: still knows about scopes, loops, C++ concepts
     ▼
LLVM IR
     ▼
Machine code
```

CIR is built on **MLIR**, a framework for building IRs. MLIR is part of the LLVM project.

### 3. Is ClangIR used yet?

**It exists and it works, but it is still experimental. It is not the default.**

- When you run `clang file.c` today, Clang still goes from the AST straight to LLVM IR, using the old code generator (`clang/lib/CodeGen`).
- ClangIR is only used if you ask for it with the flag **`-fclangir`**.
- ClangIR was first built in a separate repository (the "incubator", `llvm/clangir`). The community is now **moving it into the main llvm-project repository, piece by piece**. That process is called **upstreaming**. Any feature that has not been upstreamed yet fails with a *"not yet implemented" (NYI)* error.
- The long-term goal is for CIR to become a normal part of the Clang pipeline once it can handle everything the old path handles.

### 4. So what did I actually do?

I did **not** add a new feature to Clang. The old code generator could already compile these instructions. What I did was **teach the new ClangIR path to handle them too**, so the new path catches up with the old one.

Specifically, I added the ARM NEON **shift-left** builtins:

- **NEON** is ARM's SIMD unit: one instruction works on many numbers at once.
- A **builtin/intrinsic** like `vshlq_n_s32(v, 3)` means "shift every element of vector `v` left by 3 bits". You write it in C, and it maps to one hardware instruction.
- Before my PRs, compiling these with `-fclangir` gave a "not implemented" error. After my PRs, it produced the correct CIR, and the output matched the LLVM IR from the old path.

| PR | What it added to ClangIR |
|---|---|
| [#186406](https://github.com/llvm/llvm-project/pull/186406) | Scalar 64-bit shifts (`vshld_n_s64`, `vshld_s64`, ...) |
| [#187516](https://github.com/llvm/llvm-project/pull/187516) | Vector shifts by a constant (`vshlq_n_*`, `vshl_n_*`) |
| [#191655](https://github.com/llvm/llvm-project/pull/191655) | Vector-by-vector shifts (`vshl_v`, `vshlq_v`) |

### 5. The key ideas I learnt along the way

- **Splat**: a vector shift needs a vector on both sides. Given `shift by 3`, you copy 3 into every lane, so `[3, 3, 3, 3]`.
- **Bitcast**: the input arrived typed as 16 × 8-bit lanes, but I needed 2 × 64-bit lanes. Both are 128 bits, so a bitcast just *relabels* the same bits. No data changes.
- **SISD vs SIMD**: Single Instruction Single Data (one number) vs Single Instruction Multiple Data (a whole vector). The scalar shifts reused an existing SISD helper.
- **Testing by comparison**: the old path's tests (`neon-shifts.c`) show the expected LLVM IR. I wrote CIR tests that check the new path produces the same thing, and ran them with `llvm-lit`.

### 6. One-line summary

> ClangIR is Clang's new, experimental middle layer (turned on with `-fclangir`). It is being moved into the main LLVM repository bit by bit. My PRs moved the ARM NEON shift-left instructions into it, so code using them no longer fails on the new path.
