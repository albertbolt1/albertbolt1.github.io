## Open Source Contributions

### LLVM Project (Compilers, Toolchains, and the C Library)

🔗 https://github.com/llvm/llvm-project

LLVM is the compiler infrastructure behind Clang, Swift, Rust and many GPU/shader toolchains. I started contributing to it to see, first hand, how a compiler turns source code into machine instructions. My work touched several very different layers: Clang's front end, the new ClangIR (CIR) code generator, the SPIR-V GPU backend, and LLVM's own C standard library (libc).

---

### Key Contributions

<details>
<summary><b>ClangIR: AArch64 NEON shift-left builtins</b> (<a href="https://github.com/llvm/llvm-project/pull/186406">#186406</a>, <a href="https://github.com/llvm/llvm-project/pull/187516">#187516</a>, <a href="https://github.com/llvm/llvm-project/pull/191655">#191655</a>)</summary>

ClangIR is a new intermediate layer that sits between the C/C++ source and LLVM IR. Many ARM NEON (SIMD) builtins were not yet supported and failed with a "not implemented" error. I filled in the shift-left family. ([ClangIR explained from the basics](/clangir-basics.md))

- **Scalar shifts (`vshld_n_s64`, `vshld_s64`, ...)**: for constant shifts I extracted the constant and emitted a plain shift left. For variable shifts I reused an existing helper for SISD (Single Instruction, Single Data) operations, so they lower to `llvm.aarch64.neon.sshl` / `ushl`.
- **Vector shifts by a constant (`vshlq_n_*`, `vshl_n_*`)**: a vector shift needs both sides to be vectors of the same shape. So the constant shift amount is copied into every lane of a vector (this is called a **splat**). For example, a `64x2` vector gets a `64x2` vector of shift amounts.
- **Fixing the vector type with a bitcast**: the input came in as the default `int8x16`. An `8x16` vector and a `64x2` vector are both 128 bits, so a **bitcast** reinterprets the same bits in the right shape without changing any data.
- **Vector-by-vector shifts (`vshl_v`, `vshlq_v`)**: mapped to the signed or unsigned LLVM intrinsic depending on the element type.
- Wrote tests for every intrinsic, modelled on Clang's existing `neon-shifts.c` tests, and ran them with `llvm-lit`.

</details>

---

<details>
<summary><b>SPIR-V backend: recognising <code>degrees()</code>, and then reverting it</b> (<a href="https://github.com/llvm/llvm-project/pull/216506">#216506</a>, <a href="https://github.com/llvm/llvm-project/pull/237935">#237935</a>, <a href="https://github.com/llvm/llvm-project/pull/239353">#239353</a>)</summary>

SPIR-V is the format GPUs use for shaders and OpenCL kernels. When HLSL's `degrees(x)` is compiled, it becomes a plain multiply: `fmul x, 180/pi`.

- **The optimisation**: I added a pattern-matching rule to the GlobalISel pre-legalizer (`SPIRVCombine.td` and `SPIRVCombinerHelper.cpp`).
  - `matchDegrees` checks whether a multiply has `180/pi` as one of its operands (either side).
  - `applyDegrees` replaces it with the native GLSL `degrees` instruction.
  - I checked it end to end: HLSL → LLVM IR with Clang → SPIR-V with `llc`, and confirmed the output contained `OpExtInst ... degrees`.
- **What went wrong**: reviewers pointed out that the rule ran for *every* SPIR-V target, including OpenCL. OpenCL requires a multiply to be correctly rounded (within 0.5 ulp), but `degrees` only has to be within 2 ulp. So the "optimisation" silently made results less precise for anyone who needed an exact multiply.
- **The fix**: I first tried to limit the rule to shader targets (`STI.isShader()`). After discussion, the community decided a full revert was the cleaner choice, and I opened the revert PR, which was merged.

The biggest lesson for me: a transformation that is mathematically "the same" is not always the same on real hardware. Floating-point precision guarantees are part of the contract.

</details>

---

<details>
<summary><b>Clang: Microsoft name mangling for ARM SME attributes</b> (<a href="https://github.com/llvm/llvm-project/pull/199567">#199567</a>)</summary>

C++ compilers encode a function's full type into its symbol name ("name mangling") so the linker can tell overloads apart. ARM's SME (Scalable Matrix Extension) adds attributes such as `__arm_streaming` and `__arm_agnostic("sme_za_state")` that change how a function must be called.

- The Itanium (Linux/macOS) mangler already encoded these attributes, but the Microsoft (Windows on ARM) mangler ignored them. So two function pointer types that behave differently could end up with the same symbol name.
- I updated `MicrosoftMangle.cpp` to add a `__clang_sme_attr<N>` marker to the mangled function type whenever SME attributes are present.
- Added tests for streaming, streaming-compatible, ZA-agnostic, shared-ZA and no-attribute functions, so the exact mangled names are checked.

Fixes issue [#178804](https://github.com/llvm/llvm-project/issues/178804). ([Name mangling explained from the basics](/name-mangling-basics.md))

</details>

---

<details>
<summary><b>LLVM libc: <code>iswlower</code> and <code>rsqrtbf16</code></b> (<a href="https://github.com/llvm/llvm-project/pull/185221">#185221</a>, <a href="https://github.com/llvm/llvm-project/pull/235422">#235422</a>)</summary>

LLVM is writing its own C standard library from scratch.

- **`iswlower`**: the wide-character version of `islower`. I added the entry point in `wctype.yaml`, the header and implementation, the CMake target and unit tests. This taught me how a libc function is actually *exposed*: the code is only one part, and the build and entry-point setup are the rest.
- **`rsqrtbf16`**: reciprocal square root (`1 / sqrt(x)`) for `bfloat16`, the 16-bit float format widely used in machine learning. It is part of a larger effort to give `bfloat16` a full set of math functions.

</details>

---

<details>
<summary><b>Clang: C++26 parameter-pack regression (closed)</b> (<a href="https://github.com/llvm/llvm-project/pull/198207">#198207</a>)</summary>

- While a parameter pack was being expanded, Clang reached a `requires` clause that needed the length of the pack, but the pack could not be found in the local instantiation scope, so compilation failed.
- I investigated and proposed a fix. The PR was closed without merging, but tracing how Clang instantiates templates was a great deep dive into its semantic analysis.

</details>

---

### What I learned

Contributing to LLVM gave me hands-on exposure to:

- How a compiler is layered: front end (Clang), intermediate representations (ClangIR, LLVM IR), and backends (AArch64, SPIR-V)
- SIMD programming concepts: vector lanes, splats, bitcasts, and how intrinsics map to hardware instructions
- Pattern-matching optimisations in GlobalISel, and why floating-point precision rules limit them
- How ABIs and name mangling differ between platforms (Itanium vs Microsoft)
- How a C standard library is built, exposed and tested
- Working in a very large open source community: writing clear PRs, responding to review, and knowing when the right move is to revert my own change
