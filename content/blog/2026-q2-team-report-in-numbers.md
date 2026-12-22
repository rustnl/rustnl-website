+++
title = "Rust Maintainers Team in numbers: merged PRs in Q2 2026"
date = 2026-07-05
authors = ["Erik Jonkers"]
draft = false # drafts are only rendered with `zola serve --drafts`

[taxonomies]
tags = ["team update"]

[extra]
# image = "/images/blog/example.png"  # Optional share image (og:image).
+++

In Q2 2026 - starting May 1st, the date we started operation - members of RustNL's [Rust Maintainers Team](https://rustnl.org/maintainers/) were either the author or a reviewer of **32% of all merged PRs** on rust-lang/rust.

<!-- more -->

If we give more weight to larger PRs (by number of lines changed or number of comments), we get an average of **roughly 41% of weighted PRs**.

*Please note that these statistics only cover pull requests on rust-lang/rust. They don't capture contributions in other repositories, or important work such as mentoring contributors.*

### Team

For the work in Q2 2026 we thank all the Staff maintainers, Partner maintainers, Interns and Grantees of RustNL's Rust Maintainers Team:\
[oli-obk](https://github.com/oli-obk), [WaffleLapkin](https://github.com/WaffleLapkin), [JonathanBrouwer](https://github.com/JonathanBrouwer), [BoxyUwU](https://github.com/BoxyUwU), [jdonszelmann](https://github.com/jdonszelmann), [nia-e](https://github.com/nia-e), [khyperia](https://github.com/khyperia), [m-ou-se](https://github.com/m-ou-se), [bjorn3](https://github.com/bjorn3), [folkertdev](https://github.com/folkertdev), [bal-e](https://github.com/bal-e).

### Monthly overview of merged PRs

Merged pull requests on [rust-lang/rust](https://github.com/rust-lang/rust):

<table>
  <thead>
    <tr>
      <th style="border-bottom: none; padding-bottom: 0;"></th>
      <th align="right" style="border-bottom: none; padding-bottom: 0;">Merged</th>
      <th colspan="4" align="left" style="border-bottom: none; padding-bottom: 0; border-left: 3px solid;">Contributions by RustNL's Rust Maintainers:</th>
    </tr>
    <tr>
      <th style="border-bottom: none; padding-top: 0; padding-bottom: 0;"></th>
      <th align="right" style="border-bottom: none; padding-top: 0; padding-bottom: 0;">PR</th>
      <th style="border-bottom: none; padding-top: 0; padding-bottom: 0; border-left: 3px solid;"></th>
      <th style="border-bottom: none; padding-top: 0; padding-bottom: 0;"></th>
      <th style="border-bottom: none; padding-top: 0; padding-bottom: 0;"></th>
      <th style="border-bottom: none; padding-top: 0; padding-bottom: 0;"></th>
    </tr>
    <tr>
      <th align="left" style="padding-top: 0;">Month</th>
      <th align="right" style="padding-top: 0;">total*</th>
      <th align="right" style="padding-top: 0; border-left: 3px solid;">Combined</th>
      <th align="right" style="padding-top: 0; font-weight: normal;">Authored</th>
      <th align="right" style="padding-top: 0; font-weight: normal;">Reviewed</th>
      <th align="right" style="padding-top: 0; font-weight: normal;">Approved</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">May</td>
      <td align="right">512</td>
      <td align="right" style="border-left: 3px solid;"><b>157 (31%)</b></td>
      <td align="right">51 (10%)</td>
      <td align="right">112 (22%)</td>
      <td align="right">102 (20%)</td>
    </tr>
    <tr>
      <td align="left">Jun</td>
      <td align="right">668</td>
      <td align="right" style="border-left: 3px solid;"><b>221 (33%)</b></td>
      <td align="right">88 (13%)</td>
      <td align="right">147 (22%)</td>
      <td align="right">145 (22%)</td>
    </tr>
  </tbody>
</table>

---

<div class="report-legend">
  <p>
    Authored: Author of the pull request.<br>
    Reviewed: Left a GitHub code review.<br>
    Approved: Gave the @bors approval for merging.<br>
    Combined: One or more of the above
  </p>
  <p>
    * Excluding rollups.
  </p>
</div>

---

### Percentages weighted by change size

<table>
  <thead>
    <tr>
      <th align="left">Month</th>
      <th align="right" style="border-left: 3px solid;">Combined</th>
      <th align="right" style="font-weight: normal;">Authored</th>
      <th align="right" style="font-weight: normal;">Reviewed</th>
      <th align="right" style="font-weight: normal;">Approved</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">May</td>
      <td align="right" style="border-left: 3px solid;"><b>41%</b></td>
      <td align="right">17%</td>
      <td align="right">33%</td>
      <td align="right">26%</td>
    </tr>
    <tr>
      <td align="left">Jun</td>
      <td align="right" style="border-left: 3px solid;"><b>43%</b></td>
      <td align="right">17%</td>
      <td align="right">32%</td>
      <td align="right">27%</td>
    </tr>
  </tbody>
</table>

### Percentages weighted by number of comments

<table>
  <thead>
    <tr>
      <th align="left">Month</th>
      <th align="right" style="border-left: 3px solid;">Combined</th>
      <th align="right" style="font-weight: normal;">Authored</th>
      <th align="right" style="font-weight: normal;">Reviewed</th>
      <th align="right" style="font-weight: normal;">Approved</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">May</td>
      <td align="right" style="border-left: 3px solid;"><b>39%</b></td>
      <td align="right">14%</td>
      <td align="right">33%</td>
      <td align="right">20%</td>
    </tr>
    <tr>
      <td align="left">Jun</td>
      <td align="right" style="border-left: 3px solid;"><b>42%</b></td>
      <td align="right">11%</td>
      <td align="right">36%</td>
      <td align="right">24%</td>
    </tr>
  </tbody>
</table>

---

<div class="report-legend">
  <p>
    Change-size weight = <code>min(2000, max(additions, deletions))</code><br>
    Comment weight = GitHub's total comment count for the PR<br>
    Each percentage is the covered weight divided by all non-rollup PR weight that month.
  </p>
</div>

---

### Merged PRs with Rust Maintainers Team involvement

<details>
<summary>May: 157 PRs</summary>

- [#155249](https://github.com/rust-lang/rust/pull/155249) Fix: On wasm targets, call `panic_in_cleanup` if panic occurs in cleanup (bors-approved by @bjorn3; merged May 1)
- [#155821](https://github.com/rust-lang/rust/pull/155821) c-variadic: document `Clone` and `Drop` instances and require `VaArgSafe: Copy` (authored by @folkertdev; merged May 1)
- [#155853](https://github.com/rust-lang/rust/pull/155853) Use `_mcount` as the mcount symbol name on RISC-V Linux GNU targets (reviewed by @bjorn3; merged May 1)
- [#155974](https://github.com/rust-lang/rust/pull/155974) add `c_variadic_experimental_arch` feature (authored by @folkertdev; merged May 1)
- [#155987](https://github.com/rust-lang/rust/pull/155987) Make lifting infallible (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 1)
- [#155991](https://github.com/rust-lang/rust/pull/155991) Catch unwinds from the global ctxt callback to complete queries profiling data in more cases (reviewed by @bjorn3; bors-approved by @bjorn3; merged May 1)
- [#156002](https://github.com/rust-lang/rust/pull/156002) Allow to use `Diagnostic` directly in `SharedContext::emit_lint` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 1)
- [#156003](https://github.com/rust-lang/rust/pull/156003) Pass Session to optimize\_and\_codegen\_fat\_lto (authored by @bjorn3; merged May 1)
- [#149637](https://github.com/rust-lang/rust/pull/149637) Do not run jump-threading for GPUs (reviewed by @bjorn3, @folkertdev; merged May 1)
- [#154971](https://github.com/rust-lang/rust/pull/154971) Verify that penultimate segment of enum variant path refers to enum if it has args (bors-approved by @BoxyUwU; merged May 1)
- [#155186](https://github.com/rust-lang/rust/pull/155186) Avoid loop\_match self-assignment in MIR lowering (reviewed by @WaffleLapkin, @folkertdev; bors-approved by @WaffleLapkin, @folkertdev; merged May 1)
- [#155995](https://github.com/rust-lang/rust/pull/155995) -Zembed-source: also embed external source (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 1)
- [#156019](https://github.com/rust-lang/rust/pull/156019) Feed cleanups (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 1)
- [#156030](https://github.com/rust-lang/rust/pull/156030) Make stable hashing names consistent (part 1) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 2)
- [#156037](https://github.com/rust-lang/rust/pull/156037) Add AcceptContext::expect\_no\_args (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 2)
- [#156048](https://github.com/rust-lang/rust/pull/156048) Make `diverging_type_vars` a vec of `TyVid` (authored by @JonathanBrouwer; reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged May 2)
- [#156053](https://github.com/rust-lang/rust/pull/156053) Reuse CTFE MIR for constructors. (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 2)
- [#156083](https://github.com/rust-lang/rust/pull/156083) Move tests attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 2)
- [#154341](https://github.com/rust-lang/rust/pull/154341) Make retags an implicit part of typed copies (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 2)
- [#155940](https://github.com/rust-lang/rust/pull/155940) refactor rustc\_on\_unimplemented's filtering (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged May 3)
- [#156079](https://github.com/rust-lang/rust/pull/156079) Move and rename the `clone-never.rs` test (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged May 3)
- [#156065](https://github.com/rust-lang/rust/pull/156065) Remove unused spans from AttributeKind (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 3)
- [#156091](https://github.com/rust-lang/rust/pull/156091) change field `tools` on `AttributeParser` to hold `&'tcx RegisteredTools` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 3)
- [#152216](https://github.com/rust-lang/rust/pull/152216) Fix 'assign to data in an index of' collection suggestions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 3)
- [#155433](https://github.com/rust-lang/rust/pull/155433) Rip out rustc\_layout\_scalar\_valid\_range\_\* attribute support (authored by @oli-obk; reviewed by @oli-obk; merged May 3)
- [#153536](https://github.com/rust-lang/rust/pull/153536) Add `const_param_ty_unchecked` gate (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged May 3)
- [#155528](https://github.com/rust-lang/rust/pull/155528) const-stabilize `char::is_control()` (bors-approved by @folkertdev; merged May 3)
- [#156086](https://github.com/rust-lang/rust/pull/156086) VaList::next\_arg: track\_caller for better Miri errors (bors-approved by @folkertdev; merged May 3)
- [#156044](https://github.com/rust-lang/rust/pull/156044) Move tests array slice vec (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 4)
- [#156132](https://github.com/rust-lang/rust/pull/156132) More lifting tweaks (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 4)
- [#155681](https://github.com/rust-lang/rust/pull/155681) Remove windows-sys from the library workspace (authored by @bjorn3; merged May 5)
- [#156043](https://github.com/rust-lang/rust/pull/156043) c-variadic: gate `va_arg` on `c_variadic_experimental_arch` (authored by @folkertdev; merged May 5)
- [#156135](https://github.com/rust-lang/rust/pull/156135) Remove most uses of def\_id\_to\_node\_id (authored by @oli-obk; merged May 5)
- [#156154](https://github.com/rust-lang/rust/pull/156154) tests: mark import UI tests as check-pass (bors-approved by @folkertdev; merged May 5)
- [#155543](https://github.com/rust-lang/rust/pull/155543) docs(unstable-book): Document const generics features (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged May 5)
- [#156104](https://github.com/rust-lang/rust/pull/156104) Relax `T: Sized` bound on `try_as_dyn` / `try_as_dyn_mut` (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 5)
- [#154861](https://github.com/rust-lang/rust/pull/154861) Add rlib digest to identify Rust object files (reviewed by @bjorn3; merged May 5)
- [#155957](https://github.com/rust-lang/rust/pull/155957) Revert const hacks and use const closures in std (authored by @oli-obk; reviewed by @JonathanBrouwer, @oli-obk; merged May 6)
- [#155341](https://github.com/rust-lang/rust/pull/155341) generic\_const\_args: allow paths to non type consts (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged May 6)
- [#155808](https://github.com/rust-lang/rust/pull/155808) Always use `ConstFn` context for `const` closures (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 6)
- [#156062](https://github.com/rust-lang/rust/pull/156062) Added command-line argument support for `wasm32-wali-linux-musl` (reviewed by @nia-e; bors-approved by @nia-e; merged May 6)
- [#156148](https://github.com/rust-lang/rust/pull/156148) Use `all_impls` instead of handrolling it (authored by @oli-obk; merged May 6)
- [#156186](https://github.com/rust-lang/rust/pull/156186) fix: remap ci-llvm debug paths via `-ffile-prefix-map` (reviewed by @bjorn3; merged May 6)
- [#155443](https://github.com/rust-lang/rust/pull/155443) Improve caching by introducing `TypingMode::ErasedNotCoherence` (authored by @jdonszelmann; reviewed by @jdonszelmann, @oli-obk; merged May 6)
- [#156251](https://github.com/rust-lang/rust/pull/156251) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged May 7)
- [#154327](https://github.com/rust-lang/rust/pull/154327) change the type of the argument of `drop_in_place` lang item to `&mut _` (authored by @WaffleLapkin; reviewed by @WaffleLapkin, @bjorn3; merged May 7)
- [#149509](https://github.com/rust-lang/rust/pull/149509) Lint unused pub items in binary crates (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged May 7)
- [#156223](https://github.com/rust-lang/rust/pull/156223) Refactor `Type::size` field to `TypeId::size` method for `type_info` (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 7)
- [#155961](https://github.com/rust-lang/rust/pull/155961) Deny warnings in the test for crates that are available on stable (authored by @jdonszelmann; reviewed by @bjorn3; merged May 7)
- [#156130](https://github.com/rust-lang/rust/pull/156130) Fold/visit tweaks (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged May 7)
- [#156173](https://github.com/rust-lang/rust/pull/156173) Fewer global node\_id\_to\_def\_id lookups (authored by @oli-obk; merged May 7)
- [#154846](https://github.com/rust-lang/rust/pull/154846) Add better default spans for the `Ty` impl of `QueryKey` (reviewed by @oli-obk; merged May 7)
- [#155220](https://github.com/rust-lang/rust/pull/155220) cg\_clif: Don't show verbose run-make cmd output for passing tests (reviewed by @bjorn3; bors-approved by @bjorn3; merged May 7)
- [#156024](https://github.com/rust-lang/rust/pull/156024) CFI: Fix LTO for `#![no_builtins]` crates with CFI (reviewed by @bjorn3; bors-approved by @bjorn3; merged May 7)
- [#156204](https://github.com/rust-lang/rust/pull/156204) Implemented `PathBuf::into_string` (bors-approved by @nia-e; merged May 7)
- [#156243](https://github.com/rust-lang/rust/pull/156243) Move CrateInfo computation after codegen\_crate (authored by @bjorn3; reviewed by @bjorn3; merged May 7)
- [#156245](https://github.com/rust-lang/rust/pull/156245) Move invocation\_temp into OutputFilenames (authored by @bjorn3; reviewed by @oli-obk; bors-approved by @oli-obk; merged May 7)
- [#151753](https://github.com/rust-lang/rust/pull/151753) Experiment: Reborrow traits (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 8)
- [#152487](https://github.com/rust-lang/rust/pull/152487) core: drop unmapped ZSTs in array `map` (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged May 8)
- [#156061](https://github.com/rust-lang/rust/pull/156061) Support `-Cpanic=unwind` on WASI targets (reviewed by @bjorn3; bors-approved by @bjorn3; merged May 8)
- [#156198](https://github.com/rust-lang/rust/pull/156198) Add `sync` option to `-Z threads` to force synchronization on one thread (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 8)
- [#156123](https://github.com/rust-lang/rust/pull/156123) Simplify the creation of synthetic HIR. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 8)
- [#156298](https://github.com/rust-lang/rust/pull/156298) Rename the unstable integer `extend` function to `widen` (bors-approved by @nia-e; merged May 8)
- [#155734](https://github.com/rust-lang/rust/pull/155734) Reject outer attributes on `cfg_select` branches (reviewed by @JonathanBrouwer, @folkertdev; bors-approved by @JonathanBrouwer; merged May 8)
- [#156038](https://github.com/rust-lang/rust/pull/156038) turn `compute_goal_fast_path` into a single match (authored by @jdonszelmann; merged May 8)
- [#156246](https://github.com/rust-lang/rust/pull/156246) Introduce a `RerunNonErased` error type mirroring `NoSolution`, to better track when we're bailing (authored by @jdonszelmann; reviewed by @jdonszelmann; merged May 8)
- [#156141](https://github.com/rust-lang/rust/pull/156141) Resolve some cases of \#132279 by using the right typing mode in the next solver (authored by @jdonszelmann; merged May 9)
- [#156235](https://github.com/rust-lang/rust/pull/156235) fix: Guard SizeSkeleton::compute against stack overflow (reviewed by @oli-obk; merged May 9)
- [#156359](https://github.com/rust-lang/rust/pull/156359) use `cfg_select!` in integer `{to, from}_{le, be}` (authored by @folkertdev; merged May 9)
- [#148214](https://github.com/rust-lang/rust/pull/148214) Consider `Result<T, Uninhabited>` and `ControlFlow<Uninhabited, T>` to be equivalent to `T` for must use lint (authored by @WaffleLapkin; merged May 10)
- [#155817](https://github.com/rust-lang/rust/pull/155817) validate `#[link_name = "..."]` & `#[link(name = "...")]` parameters (authored by @folkertdev; reviewed by @folkertdev; merged May 10)
- [#156006](https://github.com/rust-lang/rust/pull/156006) Update a bunch of bootstrap dependencies to remove windows-target (authored by @bjorn3; merged May 10)
- [#156363](https://github.com/rust-lang/rust/pull/156363) `rustc_attr_parsing`: add `AcceptContext::expect_string_literal` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 10)
- [#155515](https://github.com/rust-lang/rust/pull/155515) error on empty `export_name` (authored by @folkertdev; reviewed by @folkertdev, @jdonszelmann; bors-approved by @jdonszelmann; merged May 10)
- [#144537](https://github.com/rust-lang/rust/pull/144537) Add `Drop::pin_drop` for pinned drops (reviewed by @bjorn3; merged May 10)
- [#154972](https://github.com/rust-lang/rust/pull/154972) Implement `core::arch::return_address` and tests (reviewed by @bjorn3; merged May 11)
- [#156323](https://github.com/rust-lang/rust/pull/156323) Handle --print=backend-has-mnemonic in cg\_clif (authored by @bjorn3; merged May 11)
- [#156365](https://github.com/rust-lang/rust/pull/156365) stream\_send\_recv\_stress tests: wait for threads to finish (bors-approved by @nia-e; merged May 11)
- [#156372](https://github.com/rust-lang/rust/pull/156372) remove allows\_weak\_linkage target spec flag (bors-approved by @oli-obk; merged May 11)
- [#156466](https://github.com/rust-lang/rust/pull/156466) Refactor `CheckAttrVisitor` so rustfmt can format it. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 12)
- [#155184](https://github.com/rust-lang/rust/pull/155184)  Have arrays' `drop_glue` just unsize and call the slice version (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged May 12)
- [#156429](https://github.com/rust-lang/rust/pull/156429) Simplify `intrinsic::raw_eq` in MIR when possible (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 12)
- [#155887](https://github.com/rust-lang/rust/pull/155887) -Zassumptions-on-binders (authored by @BoxyUwU; reviewed by @BoxyUwU; merged May 12)
- [#156428](https://github.com/rust-lang/rust/pull/156428) Move `std::io::Cursor` to `core::io` (reviewed by @nia-e; bors-approved by @nia-e; merged May 13)
- [#156431](https://github.com/rust-lang/rust/pull/156431) Move `std::io::util` to `core::io` (reviewed by @nia-e; bors-approved by @nia-e; merged May 13)
- [#156224](https://github.com/rust-lang/rust/pull/156224) Unnormalized migration: assert\_fully\_normalized, struct\_tail, and `field.ty` (authored by @khyperia; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged May 13)
- [#156325](https://github.com/rust-lang/rust/pull/156325) Don't treat const param default as projection (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged May 13)
- [#156504](https://github.com/rust-lang/rust/pull/156504) bootstrap: remap windows-style OUT\_DIR paths (reviewed by @bjorn3; bors-approved by @bjorn3; merged May 13)
- [#156524](https://github.com/rust-lang/rust/pull/156524) Remove the dummy `PreCodegen` mir-opt pass, and use `runtime-optimized` instead (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 13)
- [#155815](https://github.com/rust-lang/rust/pull/155815) Add Swift function call ABI (reviewed by @bjorn3; merged May 13)
- [#156425](https://github.com/rust-lang/rust/pull/156425) Fix unused assignments in diverging branches (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 13)
- [#156543](https://github.com/rust-lang/rust/pull/156543) Update rustbook dependencies to remove windows-targets dependency (authored by @bjorn3; merged May 13)
- [#138995](https://github.com/rust-lang/rust/pull/138995) Split the node\_id\_to\_def\_id table into a per-owner table (authored by @oli-obk; reviewed by @oli-obk; merged May 14)
- [#156539](https://github.com/rust-lang/rust/pull/156539) Add `ChildExt::kill_process_group` (reviewed by @nia-e; bors-approved by @nia-e; merged May 14)
- [#156319](https://github.com/rust-lang/rust/pull/156319) Require EIIs to be defined when we compile a rust dylib (authored by @bjorn3; bors-approved by @jdonszelmann; merged May 16)
- [#156586](https://github.com/rust-lang/rust/pull/156586) Use DropCtxt::new\_block and new\_block\_with\_statements systematically. (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 16)
- [#156600](https://github.com/rust-lang/rust/pull/156600) Make const param default test reproduce original ICE (bors-approved by @BoxyUwU; merged May 16)
- [#156655](https://github.com/rust-lang/rust/pull/156655) Disable rust-analyzer tests on LLVM 21 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 18)
- [#156585](https://github.com/rust-lang/rust/pull/156585) explicit tail calls: ignore some tests on unsupported LLVM targets (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 18)
- [#156196](https://github.com/rust-lang/rust/pull/156196) Include vendored sources in the rust-src component (authored by @bjorn3; reviewed by @bjorn3; merged May 18)
- [#149696](https://github.com/rust-lang/rust/pull/149696) Clarify UTF-16 decoding errors (reviewed by @bjorn3; merged May 18)
- [#156702](https://github.com/rust-lang/rust/pull/156702) Update list of platforms vulnerable to TOCTOU in `remove_dir_all` (reviewed by @bjorn3; merged May 18)
- [#155006](https://github.com/rust-lang/rust/pull/155006) stabilize `feature(cfg_target_has_atomic_equal_alignment)` (authored by @WaffleLapkin; merged May 18)
- [#156444](https://github.com/rust-lang/rust/pull/156444) Implement `OsStr::split_at` (reviewed by @nia-e; bors-approved by @nia-e; merged May 18)
- [#156791](https://github.com/rust-lang/rust/pull/156791) Unsafe kept in help text (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 21)
- [#156784](https://github.com/rust-lang/rust/pull/156784) Fix reborrow\_info early return skipping field validation (reviewed by @oli-obk; merged May 24)
- [#156847](https://github.com/rust-lang/rust/pull/156847) Fix suggestion of unused variables with raw identifier in struct pattern (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 25)
- [#156876](https://github.com/rust-lang/rust/pull/156876) Remove useless -Zunpretty=identified option (bors-approved by @bjorn3; merged May 25)
- [#156884](https://github.com/rust-lang/rust/pull/156884) Revert "Allow `global_asm!` in statement positions" (authored by @folkertdev; merged May 25)
- [#156900](https://github.com/rust-lang/rust/pull/156900) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged May 25)
- [#156862](https://github.com/rust-lang/rust/pull/156862) Convert strict\_provenance\_lints to late lint passes (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 25)
- [#156901](https://github.com/rust-lang/rust/pull/156901) compiletest: Simplify `//@ needs-asm-mnemonic: ret` to just `//@ needs-asm-ret` (bors-approved by @folkertdev; merged May 25)
- [#156161](https://github.com/rust-lang/rust/pull/156161) rustc\_on\_unimplemented: introduce format specifiers (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 26)
- [#156752](https://github.com/rust-lang/rust/pull/156752) fix E0371 description (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 26)
- [#156872](https://github.com/rust-lang/rust/pull/156872) Drop skip\_move\_check\_fns query. (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 26)
- [#156959](https://github.com/rust-lang/rust/pull/156959) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged May 26)
- [#156385](https://github.com/rust-lang/rust/pull/156385) std::net::tcp: let the OS pick the port numbers (bors-approved by @nia-e; merged May 27)
- [#156942](https://github.com/rust-lang/rust/pull/156942) Remove unneeded `#[skip_arg]` attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 27)
- [#156975](https://github.com/rust-lang/rust/pull/156975) Move check\_cfg out of diagnostic attr module (bors-approved by @JonathanBrouwer; merged May 27)
- [#155678](https://github.com/rust-lang/rust/pull/155678) Merge several HIR-level queries into one (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 27)
- [#157002](https://github.com/rust-lang/rust/pull/157002) std: Fix thread::available\_parallelism on Redox targets (bors-approved by @bjorn3; merged May 28)
- [#156390](https://github.com/rust-lang/rust/pull/156390) Constify Iterator-related methods and functions (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 28)
- [#156988](https://github.com/rust-lang/rust/pull/156988) interpret/validity: properly treat zero-variant enums so that we do not have to check layout.is\_uninhabited (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 28)
- [#157022](https://github.com/rust-lang/rust/pull/157022) MIR inlining: allow backends to opt-in to inlining intrinsics (bors-approved by @oli-obk; merged May 28)
- [#156403](https://github.com/rust-lang/rust/pull/156403) Add `TypeId` methods `variants` `fields` `field` for `type_info` (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged May 28)
- [#156797](https://github.com/rust-lang/rust/pull/156797) Suggest adding quotation marks to identifiers in attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 28)
- [#156932](https://github.com/rust-lang/rust/pull/156932) relnotes for 1.96 (authored by @BoxyUwU; reviewed by @BoxyUwU; merged May 28)
- [#157014](https://github.com/rust-lang/rust/pull/157014) Allow building the source tarballs while offline (authored by @bjorn3; merged May 28)
- [#157025](https://github.com/rust-lang/rust/pull/157025) Show crate root path in misplaced crate-level attribute diagnostic (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 28)
- [#156568](https://github.com/rust-lang/rust/pull/156568) Fix Xtensa vaarg stack transition algorithm (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 28)
- [#156659](https://github.com/rust-lang/rust/pull/156659) coverage: Build the expansion tree around `SyntaxContext` (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 28)
- [#156941](https://github.com/rust-lang/rust/pull/156941) Offload: Update confusing and outdated file name (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 28)
- [#157056](https://github.com/rust-lang/rust/pull/157056) Update Xtensa target data layouts to match upstream LLVM (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 28)
- [#157050](https://github.com/rust-lang/rust/pull/157050) Couple of changes to help with moving LTO to the link phase (authored by @bjorn3; merged May 29)
- [#154835](https://github.com/rust-lang/rust/pull/154835) std::offload sharedmem (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 30)
- [#156960](https://github.com/rust-lang/rust/pull/156960) Some cleanups around passing extra lifetime params from the resolver to ast lowering (authored by @oli-obk; reviewed by @oli-obk; merged May 30)
- [#157053](https://github.com/rust-lang/rust/pull/157053) Eagerly resolve delegations in late resolution (authored by @oli-obk; reviewed by @oli-obk; merged May 30)
- [#157076](https://github.com/rust-lang/rust/pull/157076) Various proc-macro related code cleanups (authored by @bjorn3; merged May 30)
- [#157088](https://github.com/rust-lang/rust/pull/157088) Improve suggestions for malformed deprecated attribute (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 30)
- [#157098](https://github.com/rust-lang/rust/pull/157098) Add the `clflushopt` x86 target feature (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 30)
- [#157116](https://github.com/rust-lang/rust/pull/157116) rustc\_public: add `with_cx()` to `CompilerInterface` (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 30)
- [#157120](https://github.com/rust-lang/rust/pull/157120) Cleanups around attribute target checking (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged May 30)
- [#156672](https://github.com/rust-lang/rust/pull/156672) Misc improvements to coroutine transform code (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 30)
- [#157051](https://github.com/rust-lang/rust/pull/157051) Allow two object files for a single CGU in CompiledModule (authored by @bjorn3; reviewed by @bjorn3; merged May 30)
- [#157100](https://github.com/rust-lang/rust/pull/157100) Some more per owner things (authored by @oli-obk; merged May 30)
- [#157139](https://github.com/rust-lang/rust/pull/157139) compiler: `ops::RangeInclusive` → `range::RangeInclusive` (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 30)
- [#155849](https://github.com/rust-lang/rust/pull/155849) Move `IoSlice` and `IoSliceMut` to `core::io` (bors-approved by @nia-e; merged May 30)
- [#156875](https://github.com/rust-lang/rust/pull/156875) Correct and document semantics of `yield` terminator (reviewed by @oli-obk; bors-approved by @oli-obk; merged May 30)
- [#156887](https://github.com/rust-lang/rust/pull/156887) Rename `-Zdebuginfo-for-profiling` switch (reviewed by @folkertdev; bors-approved by @folkertdev; merged May 30)
- [#157125](https://github.com/rust-lang/rust/pull/157125) Rewrite the `#[repr]` attribute parser (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged May 30)
- [#157150](https://github.com/rust-lang/rust/pull/157150) Revert "drop derive helpers during ast lowering"  (authored by @JonathanBrouwer; bors-approved by @jdonszelmann; merged May 30)
- [#156642](https://github.com/rust-lang/rust/pull/156642) `offload_kernel` macro expansion (reviewed by @JonathanBrouwer; merged May 31)
- [#157165](https://github.com/rust-lang/rust/pull/157165) Async return ty (authored by @jdonszelmann; merged May 31)
- [#157175](https://github.com/rust-lang/rust/pull/157175) Don't suggest semicolon after if expression closing brace (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 31)
- [#157183](https://github.com/rust-lang/rust/pull/157183) Mark a test as binary for git (authored by @bjorn3; merged May 31)
- [#156995](https://github.com/rust-lang/rust/pull/156995) Bootstrap update (reviewed by @folkertdev; merged May 31)
- [#157156](https://github.com/rust-lang/rust/pull/157156) Expose an API for polymorphic drop glue translation (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged May 31)

</details>

<details>
<summary>June: 221 PRs</summary>

- [#157185](https://github.com/rust-lang/rust/pull/157185) Don't lower `inner_span` multiple times (authored by @JonathanBrouwer; merged Jun 1)
- [#157211](https://github.com/rust-lang/rust/pull/157211) use custom `Exhaustive` enum instead of `bool` (authored by @folkertdev; merged Jun 1)
- [#157159](https://github.com/rust-lang/rust/pull/157159) Fix CI free-disk-space-linux script (reviewed by @JonathanBrouwer; merged Jun 1)
- [#153957](https://github.com/rust-lang/rust/pull/153957) Add bootstrap step for stdarch-verify (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 1)
- [#157094](https://github.com/rust-lang/rust/pull/157094) introduce UnevaluatedConstKind (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 2)
- [#157108](https://github.com/rust-lang/rust/pull/157108) Add Xtensa va\_arg assembly coverage (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 2)
- [#155193](https://github.com/rust-lang/rust/pull/155193) Check arguments of attributes where no arguments are expected (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @jdonszelmann; bors-approved by @jdonszelmann; merged Jun 2)
- [#156516](https://github.com/rust-lang/rust/pull/156516) nix: remove some unneeded variables (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Jun 2)
- [#156817](https://github.com/rust-lang/rust/pull/156817) Add `#[unsafe_eii]` to unsafe EII UI tests (bors-approved by @jdonszelmann; merged Jun 2)
- [#156924](https://github.com/rust-lang/rust/pull/156924) Use \#\[panic\_handler\] rather than \#\[lang = "panic\_impl"\] (authored by @bjorn3; reviewed by @bjorn3; bors-approved by @jdonszelmann; merged Jun 2)
- [#157291](https://github.com/rust-lang/rust/pull/157291) Clean up attribute target checking diagnostics (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 2)
- [#156467](https://github.com/rust-lang/rust/pull/156467) mark the 'import linkage' statics as unnamed\_addr (bors-approved by @bjorn3; merged Jun 2)
- [#156923](https://github.com/rust-lang/rust/pull/156923) Couple of diagnostics improvements for EII (authored by @bjorn3; reviewed by @bjorn3, @jdonszelmann; bors-approved by @jdonszelmann; merged Jun 2)
- [#157195](https://github.com/rust-lang/rust/pull/157195) Move feature gating to the new attr parsing infrastructure (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 2)
- [#157301](https://github.com/rust-lang/rust/pull/157301) Remove unused import from a test (authored by @bjorn3; merged Jun 2)
- [#157308](https://github.com/rust-lang/rust/pull/157308) make typing mode exhaustive again... (authored by @jdonszelmann; bors-approved by @oli-obk; merged Jun 2)
- [#157312](https://github.com/rust-lang/rust/pull/157312) disallow most attrs on eiis (authored by @jdonszelmann; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 2)
- [#157070](https://github.com/rust-lang/rust/pull/157070) Remove `skip_arg` attribute from `Diagnostic` and `Subdiagnostic` proc-macros (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 3)
- [#157182](https://github.com/rust-lang/rust/pull/157182) Restore simpler Encode/Decode impls for u32 and (on 64bit systems) usize (authored by @bjorn3; merged Jun 3)
- [#157215](https://github.com/rust-lang/rust/pull/157215) Implement argument-dependent target checking for the `#[repr]` parser (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 3)
- [#157321](https://github.com/rust-lang/rust/pull/157321) Remove unnecessary arm in `handle_res` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 3)
- [#157324](https://github.com/rust-lang/rust/pull/157324) Add test for undefined EII static error (authored by @bjorn3; bors-approved by @jdonszelmann; merged Jun 3)
- [#154144](https://github.com/rust-lang/rust/pull/154144) Fix malformed transmute handling during mir build (reviewed by @oli-obk; merged Jun 3)
- [#157364](https://github.com/rust-lang/rust/pull/157364) Rewrite target checking of `rustc_dummy` (authored by @JonathanBrouwer; merged Jun 3)
- [#156928](https://github.com/rust-lang/rust/pull/156928) Remove -Zemscripten-wasm-eh (authored by @bjorn3; reviewed by @bjorn3; merged Jun 3)
- [#157263](https://github.com/rust-lang/rust/pull/157263) rustc\_codegen\_ssa: Refactor `ArchiveEntry` to include entry kind (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 3)
- [#157287](https://github.com/rust-lang/rust/pull/157287) Const generics: remove AliasTerm::kind(), and small fixes (authored by @khyperia; bors-approved by @BoxyUwU; merged Jun 3)
- [#157294](https://github.com/rust-lang/rust/pull/157294) Split coroutine layout computation to its own file (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 3)
- [#157311](https://github.com/rust-lang/rust/pull/157311) Use weak linkage for EII defaults (authored by @jdonszelmann; bors-approved by @bjorn3; merged Jun 3)
- [#157331](https://github.com/rust-lang/rust/pull/157331) Rewrite target checking for `#[link]` (authored by @JonathanBrouwer; merged Jun 3)
- [#157336](https://github.com/rust-lang/rust/pull/157336) Enable `clippy::mem_replace_with_default` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 3)
- [#157290](https://github.com/rust-lang/rust/pull/157290) interpret: fix mir::UnOp layout computation (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 4)
- [#157332](https://github.com/rust-lang/rust/pull/157332) Rewrite target checking for `#[sanitize]` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 4)
- [#157379](https://github.com/rust-lang/rust/pull/157379) Some more simple per-owner resolver changes (authored by @oli-obk; merged Jun 4)
- [#155512](https://github.com/rust-lang/rust/pull/155512) interpreter: improve comments and error message in mir\_assign\_valid\_types (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 4)
- [#145477](https://github.com/rust-lang/rust/pull/145477) Introduce `TypingMode::Codegen` to avoid layout cycles on coroutines (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 4)
- [#157377](https://github.com/rust-lang/rust/pull/157377) Add target checking to `#[register_tool]` (authored by @JonathanBrouwer; merged Jun 4)
- [#154586](https://github.com/rust-lang/rust/pull/154586) Record failed tests with `--record`, and rerun them with `--rerun` (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Jun 4)
- [#157305](https://github.com/rust-lang/rust/pull/157305) Eagerly decide whether relaxed bounds are allowed or not (authored by @oli-obk; merged Jun 4)
- [#157423](https://github.com/rust-lang/rust/pull/157423) Refactor/expand rustc\_attr\_parsing docs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 4)
- [#157435](https://github.com/rust-lang/rust/pull/157435) Introduce -Zdisable-incr-comp-backend-caching (authored by @bjorn3; merged Jun 5)
- [#156414](https://github.com/rust-lang/rust/pull/156414) std/sys/net/xous: read NetError code from byte 4 in recv/accept paths (reviewed by @nia-e; bors-approved by @nia-e; merged Jun 5)
- [#157443](https://github.com/rust-lang/rust/pull/157443) Make distinction between crate-level attributes that are warned vs errored (authored by @JonathanBrouwer; merged Jun 5)
- [#143328](https://github.com/rust-lang/rust/pull/143328) Avoid loading HIR for check\_well\_formed on type declarations (authored by @oli-obk; reviewed by @oli-obk; merged Jun 5)
- [#157470](https://github.com/rust-lang/rust/pull/157470) Avoid ICE when emitting TargetMachine config errors (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 6)
- [#157474](https://github.com/rust-lang/rust/pull/157474) Forbid optimize(none) with inline(always) or inline. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 6)
- [#157479](https://github.com/rust-lang/rust/pull/157479) Warn when `#[macro_use]` or `#[macro_escape]` is used on the crate root (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 6)
- [#157486](https://github.com/rust-lang/rust/pull/157486) Remove unused attributes from issue-29485.rs. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 6)
- [#157190](https://github.com/rust-lang/rust/pull/157190) Silence recursive RUSTC\_LOG\_FORMAT\_JSON messages (authored by @khyperia; merged Jun 6)
- [#157467](https://github.com/rust-lang/rust/pull/157467) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Jun 6)
- [#157275](https://github.com/rust-lang/rust/pull/157275) interpret: add per-interpreter layout cache (bors-approved by @oli-obk; merged Jun 6)
- [#157016](https://github.com/rust-lang/rust/pull/157016) add `extern "tail"` calling convention (authored by @folkertdev; reviewed by @WaffleLapkin, @bjorn3, @folkertdev; bors-approved by @WaffleLapkin; merged Jun 7)
- [#157471](https://github.com/rust-lang/rust/pull/157471) Debug assert that parsed attributes are in the `BUILTIN_ATTRIBUTE_MAP` (authored by @JonathanBrouwer; merged Jun 7)
- [#157485](https://github.com/rust-lang/rust/pull/157485) Rename `errors.rs` file to `diagnostics.rs` (1/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 7)
- [#157526](https://github.com/rust-lang/rust/pull/157526) std tests: skip a slow test on Miri (bors-approved by @JonathanBrouwer; merged Jun 7)
- [#157533](https://github.com/rust-lang/rust/pull/157533) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Jun 7)
- [#156155](https://github.com/rust-lang/rust/pull/156155) macros: report unbound metavariables directly (bors-approved by @BoxyUwU; merged Jun 8)
- [#157444](https://github.com/rust-lang/rust/pull/157444) Couple of work product cleanups (authored by @bjorn3; merged Jun 8)
- [#157545](https://github.com/rust-lang/rust/pull/157545) Suggest using comma to separate valid attribute list items (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 8)
- [#157580](https://github.com/rust-lang/rust/pull/157580) Importing suggestion reported twice when reporting privacy error (bors-approved by @folkertdev; merged Jun 8)
- [#155338](https://github.com/rust-lang/rust/pull/155338) Staticlib hide internal symbols (reviewed by @bjorn3; merged Jun 8)
- [#157535](https://github.com/rust-lang/rust/pull/157535) Rename `errors.rs` file to `diagnostics.rs` (2/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 8)
- [#157592](https://github.com/rust-lang/rust/pull/157592) Suggest comma multiple (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 8)
- [#157374](https://github.com/rust-lang/rust/pull/157374) remove UnevaluatedConstKind::def\_id (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 8)
- [#157596](https://github.com/rust-lang/rust/pull/157596) test: remove ineffective link-extern-crate-with-drop-type test (bors-approved by @JonathanBrouwer; merged Jun 8)
- [#147302](https://github.com/rust-lang/rust/pull/147302) asm! support for the Xtensa architecture (reviewed by @bjorn3, @folkertdev; merged Jun 8)
- [#148820](https://github.com/rust-lang/rust/pull/148820) Add very basic "comptime" fn implementation (authored by @oli-obk; reviewed by @jdonszelmann, @oli-obk; merged Jun 8)
- [#157383](https://github.com/rust-lang/rust/pull/157383) tests: codegen-llvm: Ignore BPF targets in c-variadic-opt (bors-approved by @folkertdev; merged Jun 8)
- [#157413](https://github.com/rust-lang/rust/pull/157413) fix: don't suggest .into\_iter() for .cloned()/.copied() on non-reference Option (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 8)
- [#157587](https://github.com/rust-lang/rust/pull/157587) explain that the size\_of constant also serves to avoid optimizing away 'unused' size\_of calls (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 8)
- [#157624](https://github.com/rust-lang/rust/pull/157624) Move AttributeTemplate from rustc\_feature to rustc\_attr\_parsing (bors-approved by @JonathanBrouwer; merged Jun 9)
- [#157623](https://github.com/rust-lang/rust/pull/157623) rustc\_resolve: point the label span at the segment that could not be resolved (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 9)
- [#156187](https://github.com/rust-lang/rust/pull/156187) obligations\_for\_self\_ty: skip irrelevant goals (recompute sub\_root from stalled\_vars) (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 9)
- [#129543](https://github.com/rust-lang/rust/pull/129543) Make trait refs & assoc ty paths properly induce trait object lifetime defaults (reviewed by @BoxyUwU, @oli-obk; FCP-approved by @BoxyUwU, @oli-obk; merged Jun 10)
- [#156067](https://github.com/rust-lang/rust/pull/156067) Fix async drop glue for Box\<T\> (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 10)
- [#156399](https://github.com/rust-lang/rust/pull/156399) fix improper ctypes in Znext solver (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Jun 10)
- [#157166](https://github.com/rust-lang/rust/pull/157166) Change type of async context parameter after state transform. (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 10)
- [#157571](https://github.com/rust-lang/rust/pull/157571) Remove ProcMacro enum from proc macro ABI (authored by @bjorn3; reviewed by @bjorn3; merged Jun 10)
- [#157605](https://github.com/rust-lang/rust/pull/157605) Arg splat experiment - syntax impl (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 10)
- [#157630](https://github.com/rust-lang/rust/pull/157630) Add multibyte JSON diagnostic regression test (bors-approved by @folkertdev; merged Jun 10)
- [#157642](https://github.com/rust-lang/rust/pull/157642) Report duplicate relaxed bounds during ast lowering (authored by @oli-obk; reviewed by @oli-obk; merged Jun 10)
- [#157661](https://github.com/rust-lang/rust/pull/157661) Update to ar\_archive\_writer v0.5.2 (authored by @bjorn3; merged Jun 10)
- [#157668](https://github.com/rust-lang/rust/pull/157668) Add test for matches in `rustc_must_match_exhaustively` (authored by @jdonszelmann; merged Jun 10)
- [#153847](https://github.com/rust-lang/rust/pull/153847) Fix marker trait winnowing depending on impl order (reviewed by @oli-obk; merged Jun 10)
- [#156583](https://github.com/rust-lang/rust/pull/156583) Support defaults for static EIIs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 11)
- [#157330](https://github.com/rust-lang/rust/pull/157330) remove `IsTypeConst` from `hir::TraitItemKind` (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 11)
- [#157646](https://github.com/rust-lang/rust/pull/157646) Keep rename-imported main alive in dead-code analysis under `--test` (reviewed by @bjorn3; merged Jun 11)
- [#157647](https://github.com/rust-lang/rust/pull/157647) Start using comptime for reflection intrinsics and their wrapper functions (authored by @oli-obk; merged Jun 11)
- [#157670](https://github.com/rust-lang/rust/pull/157670) Rename `errors.rs` file to `diagnostics.rs` (4/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 11)
- [#157700](https://github.com/rust-lang/rust/pull/157700) Rename `errors.rs` file to `diagnostics.rs` (5/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 11)
- [#141030](https://github.com/rust-lang/rust/pull/141030) Expand free alias types during variance computation (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 11)
- [#154853](https://github.com/rust-lang/rust/pull/154853) mgca: Register `ConstArgHasType` when normalizing projection consts (reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 11)
- [#157746](https://github.com/rust-lang/rust/pull/157746) supports\_c\_variadic\_definitions: extend checklist for new targets (bors-approved by @folkertdev; merged Jun 12)
- [#155299](https://github.com/rust-lang/rust/pull/155299) make repr\_transparent\_non\_zst\_fields a hard error (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Jun 12)
- [#157667](https://github.com/rust-lang/rust/pull/157667) Rename typing modes to better describe real usage (authored by @jdonszelmann; merged Jun 12)
- [#157698](https://github.com/rust-lang/rust/pull/157698) Remove an unnecessary cloning (authored by @oli-obk; merged Jun 12)
- [#157699](https://github.com/rust-lang/rust/pull/157699) Arg splat experiment - hir FnDecl impl (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 12)
- [#157713](https://github.com/rust-lang/rust/pull/157713) resolve: Remove exported imports from `maybe_unused_trait_imports` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 12)
- [#157722](https://github.com/rust-lang/rust/pull/157722) Move create\_scope\_map to rustc\_codegen\_ssa. (bors-approved by @oli-obk; merged Jun 12)
- [#156934](https://github.com/rust-lang/rust/pull/156934) Add a check for impossible predicates to trivial\_const (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 12)
- [#157622](https://github.com/rust-lang/rust/pull/157622) Disable retagging for variadic arguments in const-eval (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 13)
- [#157680](https://github.com/rust-lang/rust/pull/157680) Require `#[pin_v2]` for explicit pin-projection patterns (bors-approved by @folkertdev; merged Jun 13)
- [#157684](https://github.com/rust-lang/rust/pull/157684) -Zassumptions-on-binders: insert empty assumptions when entering binders in the solver (authored by @BoxyUwU; merged Jun 13)
- [#157766](https://github.com/rust-lang/rust/pull/157766) interpret: avoid computing layout of sized raw pointee (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 13)
- [#157803](https://github.com/rust-lang/rust/pull/157803) Rename `errors.rs` file to `diagnostics.rs` (7/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 13)
- [#157594](https://github.com/rust-lang/rust/pull/157594) note which target a missing target\_feature belongs to (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 13)
- [#157653](https://github.com/rust-lang/rust/pull/157653) remove AliasTerm::def\_id() (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 13)
- [#157773](https://github.com/rust-lang/rust/pull/157773) Remove AnonConstKind::GCA and reject generic anon consts (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 13)
- [#157782](https://github.com/rust-lang/rust/pull/157782) Added `PhantomPinned` diagnostic item and prevented dead field warning on `PhantomPinned` (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 13)
- [#157793](https://github.com/rust-lang/rust/pull/157793) Refactor libproc\_macro: remove \* imports (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 13)
- [#157752](https://github.com/rust-lang/rust/pull/157752) Rename `errors.rs` file to `diagnostics.rs` (6/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 13)
- [#157861](https://github.com/rust-lang/rust/pull/157861) Rename `errors.rs` file to `diagnostics.rs` (8/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 13)
- [#157201](https://github.com/rust-lang/rust/pull/157201) Move logic for emitting UNSAFE\_CODE for unsafe attributes to attr parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Jun 13)
- [#157613](https://github.com/rust-lang/rust/pull/157613) Improve invalid cfg predicate error (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 13)
- [#157791](https://github.com/rust-lang/rust/pull/157791) Add regression test for pclmulqdq inlining across target feature (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 14)
- [#157884](https://github.com/rust-lang/rust/pull/157884) Rename `errors.rs` file to `diagnostics.rs` (9/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 14)
- [#157888](https://github.com/rust-lang/rust/pull/157888) Avoid `&raw` call recovery inside nested delimiters (bors-approved by @folkertdev; merged Jun 14)
- [#157826](https://github.com/rust-lang/rust/pull/157826) make test succeed on targets lacking a personality (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 15)
- [#157911](https://github.com/rust-lang/rust/pull/157911) Rename `errors.rs` file to `diagnostics.rs` (10/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 15)
- [#157916](https://github.com/rust-lang/rust/pull/157916) Avoid ICE on invalid crate-level cfg\_attr predicates (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 16)
- [#157919](https://github.com/rust-lang/rust/pull/157919) mention in the `extern "tail"` error that it's supported on x86 (authored by @WaffleLapkin; reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 16)
- [#155750](https://github.com/rust-lang/rust/pull/155750) Document that `ManuallyDrop`'s `Box` interaction has been fixed (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Jun 16)
- [#157627](https://github.com/rust-lang/rust/pull/157627) remove LLVM `va_end` calls (authored by @folkertdev; reviewed by @folkertdev; merged Jun 16)
- [#157660](https://github.com/rust-lang/rust/pull/157660) normalize instead of evaluating type const patterns (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 16)
- [#157707](https://github.com/rust-lang/rust/pull/157707) Introduce `-Z lint-rust-version` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 16)
- [#157831](https://github.com/rust-lang/rust/pull/157831) test `carryless_mul` codegen (authored by @folkertdev; reviewed by @folkertdev; merged Jun 16)
- [#157934](https://github.com/rust-lang/rust/pull/157934) update AttributeTemplate docs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 16)
- [#156816](https://github.com/rust-lang/rust/pull/156816) Add unstable loop unrolling hint attributes (reviewed by @JonathanBrouwer, @folkertdev, @jdonszelmann; bors-approved by @JonathanBrouwer, @folkertdev; merged Jun 16)
- [#142830](https://github.com/rust-lang/rust/pull/142830) Make lowering incremental, take 3/N (reviewed by @oli-obk; merged Jun 16)
- [#156619](https://github.com/rust-lang/rust/pull/156619) `-Znext-solver` Less normalizes-to janks (reviewed by @khyperia; merged Jun 16)
- [#157702](https://github.com/rust-lang/rust/pull/157702) Add expansion info to implied bounds (authored by @oli-obk; reviewed by @oli-obk; merged Jun 17)
- [#157974](https://github.com/rust-lang/rust/pull/157974) Rename `errors.rs` file to `diagnostics.rs` (11/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 17)
- [#155616](https://github.com/rust-lang/rust/pull/155616) constify `TryFrom<Vec>` for array (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 17)
- [#156538](https://github.com/rust-lang/rust/pull/156538) Refactor `AliasTy`. `AliasTerm` & `UnevaluatedConst` to use `Alias` (reviewed by @khyperia; merged Jun 17)
- [#156950](https://github.com/rust-lang/rust/pull/156950) Staticlib rename internal symbols (reviewed by @bjorn3; merged Jun 17)
- [#157958](https://github.com/rust-lang/rust/pull/157958) doc: Document `-Zlint-rust-version` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 17)
- [#157910](https://github.com/rust-lang/rust/pull/157910) Dont rerun stalled goals if erased runs succeeded\* (authored by @jdonszelmann; merged Jun 17)
- [#157681](https://github.com/rust-lang/rust/pull/157681) Add instrument\_fn attribute (bors-approved by @oli-obk; merged Jun 17)
- [#157980](https://github.com/rust-lang/rust/pull/157980) Some minor cleanups around hir ty/pat/expr (authored by @oli-obk; merged Jun 17)
- [#157988](https://github.com/rust-lang/rust/pull/157988) Fix incremental-finalize-fail proc macro test on AIX (bors-approved by @folkertdev; merged Jun 17)
- [#149219](https://github.com/rust-lang/rust/pull/149219) Allow shortening lifetime in CoerceUnsized for &mut (FCP-approved by @BoxyUwU, @oli-obk; merged Jun 17)
- [#157992](https://github.com/rust-lang/rust/pull/157992) tidy: revisions inherit global directives (authored by @folkertdev; merged Jun 17)
- [#157873](https://github.com/rust-lang/rust/pull/157873) mips: set llvm\_args -mno-check-zero-division for all mips targets (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 18)
- [#157886](https://github.com/rust-lang/rust/pull/157886) Reject extra fields in MGCA struct const arguments (reviewed by @BoxyUwU; merged Jun 18)
- [#157917](https://github.com/rust-lang/rust/pull/157917) Don't suggest adding `in` to a `for` loop that already has one (bors-approved by @folkertdev; merged Jun 18)
- [#157967](https://github.com/rust-lang/rust/pull/157967) Preserve track\_caller for by-value dyn vtable shims (bors-approved by @folkertdev; merged Jun 18)
- [#158023](https://github.com/rust-lang/rust/pull/158023) Move `UnusedDuplicate` diag struct to `rustc_attr_parsing` (authored by @JonathanBrouwer; merged Jun 18)
- [#158042](https://github.com/rust-lang/rust/pull/158042) Outline part of `evaluate_goal_raw` into its own `#[cold]` function (authored by @jdonszelmann; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 18)
- [#158054](https://github.com/rust-lang/rust/pull/158054) fix unresolved import suggestion before outer attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 18)
- [#158002](https://github.com/rust-lang/rust/pull/158002) Replace `unwrap` with `expect` in `get_module_children` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 19)
- [#158009](https://github.com/rust-lang/rust/pull/158009) Reject `impl const Trait` since the right syntax is `const impl Trait` now (authored by @oli-obk; merged Jun 19)
- [#157384](https://github.com/rust-lang/rust/pull/157384) Add `#[rustc_dump_generics]` attribute (reviewed by @jdonszelmann, @oli-obk; bors-approved by @oli-obk; merged Jun 19)
- [#158040](https://github.com/rust-lang/rust/pull/158040) Codegen ctors in Runtime mir phase (authored by @jdonszelmann; reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 19)
- [#158122](https://github.com/rust-lang/rust/pull/158122) Revert "Add expansion info to implied bounds" (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 19)
- [#158075](https://github.com/rust-lang/rust/pull/158075) Point to the unstable segment of an import path instead of to the whole path (authored by @oli-obk; merged Jun 19)
- [#158134](https://github.com/rust-lang/rust/pull/158134) Rename `lint-rust-version` to `hint-msrv` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 19)
- [#158138](https://github.com/rust-lang/rust/pull/158138) Remove redundant check for `#[loop_match]` and `#[const_continue]` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 19)
- [#158106](https://github.com/rust-lang/rust/pull/158106) Expand diagnostic for attributes on macro calls (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 20)
- [#157976](https://github.com/rust-lang/rust/pull/157976) Improve `NumBufferTrait` associated items (reviewed by @JonathanBrouwer; merged Jun 20)
- [#157977](https://github.com/rust-lang/rust/pull/157977) c-variadic: initialize the copied `VaList` in const-eval (authored by @folkertdev; reviewed by @folkertdev; merged Jun 20)
- [#158141](https://github.com/rust-lang/rust/pull/158141) \[AArch64\] FEAT\_SVE implies FEAT\_FP16 (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 21)
- [#155439](https://github.com/rust-lang/rust/pull/155439) Enable Cargo's new build-dir layout (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 21)
- [#157942](https://github.com/rust-lang/rust/pull/157942) Do not use desugared local names in tail\_expr\_drop\_order diagnostics (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 21)
- [#158193](https://github.com/rust-lang/rust/pull/158193) Remove `has_delayed_lints` optimization (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; bors-approved by @jdonszelmann; merged Jun 21)
- [#158204](https://github.com/rust-lang/rust/pull/158204) More general assert in Interner const fn check (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 21)
- [#156356](https://github.com/rust-lang/rust/pull/156356) bootstrap: add bootstrap step to run intrinsic-test in CI (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 22)
- [#157711](https://github.com/rust-lang/rust/pull/157711) Move proc-macro dlopen from proc-macro-srv to rustc\_metadata (authored by @bjorn3; merged Jun 22)
- [#157836](https://github.com/rust-lang/rust/pull/157836) rebuild LLVM when `bootstrap.toml` config changes (authored by @folkertdev; reviewed by @folkertdev; merged Jun 22)
- [#158178](https://github.com/rust-lang/rust/pull/158178) Use the target checking infrastructure for the diagnostic attributes (authored by @JonathanBrouwer; merged Jun 22)
- [#158170](https://github.com/rust-lang/rust/pull/158170) parse attrs if a loop's parent hir node is a stmt (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 22)
- [#158221](https://github.com/rust-lang/rust/pull/158221) Specify target list for `#[export_stable]` (authored by @JonathanBrouwer; merged Jun 22)
- [#157978](https://github.com/rust-lang/rust/pull/157978) Avoid `&raw` recovery ICE after trailing comma (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 23)
- [#158172](https://github.com/rust-lang/rust/pull/158172) update `asm_experimental_reg` comments (authored by @folkertdev; merged Jun 23)
- [#158242](https://github.com/rust-lang/rust/pull/158242) Fix linking for wasm with crate metadata included (authored by @bjorn3; reviewed by @bjorn3; merged Jun 23)
- [#158258](https://github.com/rust-lang/rust/pull/158258) Use an unexpanded span for actually written down opt out params (authored by @oli-obk; merged Jun 23)
- [#158262](https://github.com/rust-lang/rust/pull/158262) Change compiler leads in triagebot.toml (authored by @jdonszelmann; merged Jun 23)
- [#158013](https://github.com/rust-lang/rust/pull/158013) remove AliasTy::def\_id() (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 23)
- [#158379](https://github.com/rust-lang/rust/pull/158379) Workaround: Skip rustc book on i686 (authored by @JonathanBrouwer; merged Jun 25)
- [#157883](https://github.com/rust-lang/rust/pull/157883) Remove strict invariant node\_type on hir\_type during ty privacy visit (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 25)
- [#157921](https://github.com/rust-lang/rust/pull/157921) trait solver: Resolve region vars in max universe (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jun 25)
- [#157983](https://github.com/rust-lang/rust/pull/157983) Lift the same-signature restriction for `extern "tail"` (authored by @folkertdev; reviewed by @WaffleLapkin, @bjorn3, @folkertdev; bors-approved by @WaffleLapkin; merged Jun 25)
- [#158039](https://github.com/rust-lang/rust/pull/158039) c-variadic: test that we use equality up to free lifetimes (authored by @folkertdev; merged Jun 25)
- [#158105](https://github.com/rust-lang/rust/pull/158105) Extract all instance shim variants into new `ShimKind` enum (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 25)
- [#158223](https://github.com/rust-lang/rust/pull/158223) Move target checking for \#\[lang\] to the attribute parser (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @bjorn3, @oli-obk; merged Jun 25)
- [#158263](https://github.com/rust-lang/rust/pull/158263) Only load the feature list once in the entire resolver (authored by @oli-obk; reviewed by @oli-obk; merged Jun 25)
- [#158279](https://github.com/rust-lang/rust/pull/158279) Follow goto and drop when linting unreachable code (bors-approved by @folkertdev; merged Jun 25)
- [#158300](https://github.com/rust-lang/rust/pull/158300) Improve unknown crate\_type diagnostic suggestions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 25)
- [#156885](https://github.com/rust-lang/rust/pull/156885) Fix misattributed type inference error span for index expressions (bors-approved by @BoxyUwU; merged Jun 25)
- [#157271](https://github.com/rust-lang/rust/pull/157271) simplify some `proc_macro` things (reviewed by @bjorn3; merged Jun 25)
- [#157419](https://github.com/rust-lang/rust/pull/157419) move rustc\_type\_ir Term things to term\_kind.rs (authored by @khyperia; bors-approved by @BoxyUwU; merged Jun 25)
- [#157807](https://github.com/rust-lang/rust/pull/157807) don't ice on non-lifetime binders under `-Zassumptions-on-binders` (bors-approved by @BoxyUwU; merged Jun 25)
- [#156742](https://github.com/rust-lang/rust/pull/156742) Add rigid alias marker (reviewed by @BoxyUwU; merged Jun 25)
- [#155535](https://github.com/rust-lang/rust/pull/155535) export symbols: support macos/windows(32/64) (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 26)
- [#158278](https://github.com/rust-lang/rust/pull/158278) autodiff - typtree cleanups (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jun 26)
- [#158374](https://github.com/rust-lang/rust/pull/158374) disallow tail calling extern "rust-call" functions (authored by @WaffleLapkin; bors-approved by @folkertdev; merged Jun 26)
- [#158380](https://github.com/rust-lang/rust/pull/158380) Revert "rebuild LLVM when `bootstrap.toml` config changes" (authored by @folkertdev; bors-approved by @folkertdev; merged Jun 26)
- [#157397](https://github.com/rust-lang/rust/pull/157397) cmse: clear padding when crossing the secure boundary (authored by @folkertdev; reviewed by @folkertdev; merged Jun 26)
- [#158036](https://github.com/rust-lang/rust/pull/158036) Add -Zinstrument-mcount=fentry to -Zinstrument-mcount (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jun 26)
- [#158261](https://github.com/rust-lang/rust/pull/158261) Move part of the target checking for `#[may_dangle]` to the parser (authored by @JonathanBrouwer; merged Jun 26)
- [#153697](https://github.com/rust-lang/rust/pull/153697) Add arg splat experiment initial tuple impl (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Jun 27)
- [#157127](https://github.com/rust-lang/rust/pull/157127) cg\_LLVM: Stop needing an alloca for volatile loads (reviewed by @bjorn3; merged Jun 27)
- [#158355](https://github.com/rust-lang/rust/pull/158355) Fixup the refactoring errors in \#156246 (authored by @jdonszelmann; merged Jun 27)
- [#158360](https://github.com/rust-lang/rust/pull/158360) Various borrowck cleanups and param\_env/opaque\_types\_defined\_by query simplifications for typeck children (authored by @oli-obk; reviewed by @oli-obk; merged Jun 27)
- [#158361](https://github.com/rust-lang/rust/pull/158361) Move `check_ffi_pure` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 27)
- [#158446](https://github.com/rust-lang/rust/pull/158446) Update Enzyme submodule (bors-approved by @oli-obk; merged Jun 27)
- [#158115](https://github.com/rust-lang/rust/pull/158115) Rename UnevaluatedConst to AliasConst (reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU, @khyperia; merged Jun 27)
- [#158475](https://github.com/rust-lang/rust/pull/158475) Fix doc comment on get\_debug\_as\_hex. (authored by @m-ou-se; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 27)
- [#158476](https://github.com/rust-lang/rust/pull/158476) Fix doc comment on FormattingOptions::new(). (authored by @m-ou-se; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 27)
- [#158313](https://github.com/rust-lang/rust/pull/158313) Move `check_target_feature` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 27)
- [#158502](https://github.com/rust-lang/rust/pull/158502) Revert "LLVM 23: Adapt codegen test to moved assume" (bors-approved by @JonathanBrouwer; merged Jun 28)
- [#158233](https://github.com/rust-lang/rust/pull/158233) Allow the unstable attribute on foreign type (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 28)
- [#158497](https://github.com/rust-lang/rust/pull/158497) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Jun 28)
- [#158518](https://github.com/rust-lang/rust/pull/158518) Fix mixed use of "a" / "an" article in E0277 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jun 28)
- [#158454](https://github.com/rust-lang/rust/pull/158454) regression test for `Trait<A><B>` in "consider further restricting this bound" suggestion (bors-approved by @folkertdev; merged Jun 28)
- [#158477](https://github.com/rust-lang/rust/pull/158477) Remove redundant dyn-compatibility check. (bors-approved by @oli-obk; merged Jun 29)
- [#146275](https://github.com/rust-lang/rust/pull/146275) lint ImproperCTypes: refactor linting architecture (part 3) (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Jun 29)
- [#155722](https://github.com/rust-lang/rust/pull/155722) Introduce aarch64-unknown-linux-pauthtest target (reviewed by @folkertdev; merged Jun 30)
- [#158375](https://github.com/rust-lang/rust/pull/158375) Support `DefKind::InlineConst` in `ConstKind::Unevaluated` (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jun 30)
- [#158073](https://github.com/rust-lang/rust/pull/158073) bootstrap: fix panic when repo path contains spaces by switching to CARGO\_ENCODED\_RUSTFLAGS (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 30)
- [#158256](https://github.com/rust-lang/rust/pull/158256) Avoid parser panics bubbling out to proc macros (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jun 30)
- [#158560](https://github.com/rust-lang/rust/pull/158560) Move per-function debuginfo methods from codegen to builder methods (authored by @bjorn3; merged Jun 30)

</details>
