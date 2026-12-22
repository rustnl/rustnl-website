+++
title = "Rust Maintainers Team in numbers: merged PRs in Q3 2026"
date = 2026-10-06
authors = ["Erik Jonkers"]
draft = false # drafts are only rendered with `zola serve --drafts`

[taxonomies]
tags = ["team update"]

[extra]
# image = "/images/blog/example.png"  # Optional share image (og:image).
+++

In Q3 2026, members of RustNL's [Rust Maintainers Team](https://rustnl.org/maintainers/) were either the author or a reviewer of **30% of all merged PRs** on rust-lang/rust.

<!-- more -->

If we give more weight to larger PRs (by number of lines changed or number of comments), we get an average of **roughly 37% of weighted PRs**.

*Please note that these statistics only cover pull requests on rust-lang/rust. They don't capture contributions in other repositories, or important work such as mentoring contributors.*

### Team

In Q3 we welcomed interns [tiif](https://github.com/tiif), [addiesh](https://github.com/addiesh) and [yara-blue](https://github.com/yara-blue).

For the work in this quarter we thank all the Staff maintainers, Partner maintainers, Interns and Grantees of RustNL's Rust Maintainers Team:\
[oli-obk](https://github.com/oli-obk), [WaffleLapkin](https://github.com/WaffleLapkin), [JonathanBrouwer](https://github.com/JonathanBrouwer), [tiif](https://github.com/tiif), [BoxyUwU](https://github.com/BoxyUwU), [jdonszelmann](https://github.com/jdonszelmann), [nia-e](https://github.com/nia-e), [khyperia](https://github.com/khyperia), [m-ou-se](https://github.com/m-ou-se), [bjorn3](https://github.com/bjorn3), [folkertdev](https://github.com/folkertdev), [bal-e](https://github.com/bal-e), [yara-blue](https://github.com/yara-blue), [addiesh](https://github.com/addiesh).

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
      <td align="left">Jul</td>
      <td align="right">758</td>
      <td align="right" style="border-left: 3px solid;"><b>196 (26%)</b></td>
      <td align="right">64 (8%)</td>
      <td align="right">146 (19%)</td>
      <td align="right">142 (19%)</td>
    </tr>
    <tr>
      <td align="left">Aug</td>
      <td align="right">896</td>
      <td align="right" style="border-left: 3px solid;"><b>284 (32%)</b></td>
      <td align="right">80 (9%)</td>
      <td align="right">183 (20%)</td>
      <td align="right">207 (23%)</td>
    </tr>
    <tr>
      <td align="left">Sep</td>
      <td align="right">759</td>
      <td align="right" style="border-left: 3px solid;"><b>237 (31%)</b></td>
      <td align="right">79 (10%)</td>
      <td align="right">156 (21%)</td>
      <td align="right">173 (23%)</td>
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
      <td align="left">Jul</td>
      <td align="right" style="border-left: 3px solid;"><b>32%</b></td>
      <td align="right">17%</td>
      <td align="right">24%</td>
      <td align="right">23%</td>
    </tr>
    <tr>
      <td align="left">Aug</td>
      <td align="right" style="border-left: 3px solid;"><b>39%</b></td>
      <td align="right">14%</td>
      <td align="right">31%</td>
      <td align="right">24%</td>
    </tr>
    <tr>
      <td align="left">Sep</td>
      <td align="right" style="border-left: 3px solid;"><b>32%</b></td>
      <td align="right">15%</td>
      <td align="right">26%</td>
      <td align="right">23%</td>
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
      <td align="left">Jul</td>
      <td align="right" style="border-left: 3px solid;"><b>35%</b></td>
      <td align="right">13%</td>
      <td align="right">31%</td>
      <td align="right">23%</td>
    </tr>
    <tr>
      <td align="left">Aug</td>
      <td align="right" style="border-left: 3px solid;"><b>42%</b></td>
      <td align="right">12%</td>
      <td align="right">35%</td>
      <td align="right">25%</td>
    </tr>
    <tr>
      <td align="left">Sep</td>
      <td align="right" style="border-left: 3px solid;"><b>38%</b></td>
      <td align="right">13%</td>
      <td align="right">32%</td>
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
<summary>July: 196 PRs</summary>

- [#158573](https://github.com/rust-lang/rust/pull/158573) stabilize `feature(atomic_from_mut)` (authored by @WaffleLapkin; merged Jul 1)
- [#158294](https://github.com/rust-lang/rust/pull/158294) Use .drectve for MSVC DLL exports (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Jul 1)
- [#158549](https://github.com/rust-lang/rust/pull/158549) process::exec: using appropriate exit code on vxworks. (reviewed by @bjorn3; merged Jul 5)
- [#158606](https://github.com/rust-lang/rust/pull/158606) use ProjectionPredicate instead of AliasRelate (authored by @khyperia; reviewed by @khyperia; merged Jul 5)
- [#158680](https://github.com/rust-lang/rust/pull/158680) Avoid ICE for `NonZero<char>` in improper\_ctypes (bors-approved by @oli-obk; merged Jul 5)
- [#158681](https://github.com/rust-lang/rust/pull/158681) Remove unnecessary `Hash` derives from MIR types (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 5)
- [#158682](https://github.com/rust-lang/rust/pull/158682) Avoid delayed bug for disabled on\_type\_error arguments (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 5)
- [#158169](https://github.com/rust-lang/rust/pull/158169) Fix debuginfo compression in bootstrap (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 5)
- [#134021](https://github.com/rust-lang/rust/pull/134021) Implement `IntoIterator` for `[&[mut]] Box<[T; N], A>` (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Jul 6)
- [#158698](https://github.com/rust-lang/rust/pull/158698) Update TypeVisitable implementation (authored by @addiesh; reviewed by @addiesh, @oli-obk; bors-approved by @oli-obk; merged Jul 6)
- [#158711](https://github.com/rust-lang/rust/pull/158711) library: Comment on libtest's dicey internal soundness (reviewed by @bjorn3; merged Jul 6)
- [#157820](https://github.com/rust-lang/rust/pull/157820) consider subtyping when checking if an infer var is sized (authored by @WaffleLapkin; reviewed by @WaffleLapkin, @jdonszelmann; FCP-approved by @BoxyUwU, @oli-obk; merged Jul 6)
- [#156976](https://github.com/rust-lang/rust/pull/156976) enable eager `param_env` norm in new solver (FCP-approved by @oli-obk; merged Jul 6)
- [#158310](https://github.com/rust-lang/rust/pull/158310) Remove unexpected usage of Unambig in non-infer variants (reviewed by @khyperia; bors-approved by @khyperia; merged Jul 7)
- [#158377](https://github.com/rust-lang/rust/pull/158377) add `-Zforce-intrinsic-fallback` flag (authored by @folkertdev; reviewed by @folkertdev; merged Jul 7)
- [#158694](https://github.com/rust-lang/rust/pull/158694) Positive test for closures needing expectations (authored by @jdonszelmann; reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Jul 7)
- [#158765](https://github.com/rust-lang/rust/pull/158765) Fix ICE on non-ident path in `doc(auto_cfg values)` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 7)
- [#158786](https://github.com/rust-lang/rust/pull/158786) Add regression test for builtin attr macro values (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 7)
- [#158819](https://github.com/rust-lang/rust/pull/158819) Put `InhabitedPredicate::NotInModule` earlier in disjunction since it can be a lot faster (bors-approved by @khyperia; merged Jul 7)
- [#158825](https://github.com/rust-lang/rust/pull/158825) Fix typo (authored by @bjorn3; merged Jul 7)
- [#158577](https://github.com/rust-lang/rust/pull/158577) Polish some macro parsing code (authored by @bal-e; reviewed by @bal-e; merged Jul 7)
- [#158245](https://github.com/rust-lang/rust/pull/158245) Update the rustc\_perf submodule (authored by @jdonszelmann; merged Jul 7)
- [#158553](https://github.com/rust-lang/rust/pull/158553) Avoid infinite recursion when trying to build valtrees for self-referential consts (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 7)
- [#158867](https://github.com/rust-lang/rust/pull/158867) rewrite `Align::max_for_target` in a more obvious way (authored by @WaffleLapkin; merged Jul 7)
- [#158646](https://github.com/rust-lang/rust/pull/158646) powerpc64le\_unknown\_freebsd.rs: link with -lgcc (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 8)
- [#158791](https://github.com/rust-lang/rust/pull/158791) Avoid unused braces lint for macro generated arguments (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 8)
- [#158889](https://github.com/rust-lang/rust/pull/158889) tests: catch up with LLVM returning f128 on the stack (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 8)
- [#156016](https://github.com/rust-lang/rust/pull/156016) view-types: store view types in the AST (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 8)
- [#157801](https://github.com/rust-lang/rust/pull/157801) Rewrite safety requirements for `Allocator` impls (reviewed by @nia-e; merged Jul 8)
- [#158333](https://github.com/rust-lang/rust/pull/158333) Fix typetree generation for differentiated functions (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 8)
- [#158621](https://github.com/rust-lang/rust/pull/158621) disallow `extern "custom"` on wasm and spirv targets (authored by @folkertdev; reviewed by @bjorn3, @folkertdev; bors-approved by @bjorn3; merged Jul 8)
- [#158696](https://github.com/rust-lang/rust/pull/158696) Rename some `body_id` to `body_def_id` (bors-approved by @oli-obk; merged Jul 8)
- [#157104](https://github.com/rust-lang/rust/pull/157104) Predicate/clause cleanups (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 8)
- [#158871](https://github.com/rust-lang/rust/pull/158871) add relnotes for 1.97.0 (authored by @BoxyUwU; reviewed by @BoxyUwU; merged Jul 9)
- [#156144](https://github.com/rust-lang/rust/pull/156144) Better docs for PartialEq (includes macro rename) (reviewed by @nia-e; bors-approved by @nia-e; merged Jul 9)
- [#156548](https://github.com/rust-lang/rust/pull/156548)  Library support for aarch64-unknown-linux-pauthtest target (reviewed by @folkertdev; merged Jul 9)
- [#158495](https://github.com/rust-lang/rust/pull/158495) Rename HAS\_CT\_PROJECTION to HAS\_CONST\_ALIAS (reviewed by @khyperia; bors-approved by @BoxyUwU, @khyperia; merged Jul 9)
- [#158741](https://github.com/rust-lang/rust/pull/158741) Simplify `Option::into_flat_iter` signature (authored by @WaffleLapkin; merged Jul 9)
- [#158894](https://github.com/rust-lang/rust/pull/158894) Make the ordering of non-terminal binds in ambiguity error messages deterministic (authored by @bal-e; merged Jul 9)
- [#158927](https://github.com/rust-lang/rust/pull/158927) add core test run with `-Zforce-intrinsic-fallback` (authored by @folkertdev; bors-approved by @folkertdev; merged Jul 9)
- [#158937](https://github.com/rust-lang/rust/pull/158937) Emit the emscripten entry point as `__main_argc_argv` (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 9)
- [#158968](https://github.com/rust-lang/rust/pull/158968) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Jul 9)
- [#158865](https://github.com/rust-lang/rust/pull/158865) \[perf\] Specialize common `(1, 1)` case for arg unification. (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 9)
- [#150946](https://github.com/rust-lang/rust/pull/150946) intrinsics: Add a fallback for non-const libm float functions (reviewed by @folkertdev; merged Jul 10)
- [#156370](https://github.com/rust-lang/rust/pull/156370) Reject linked dylib EII default overrides (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 10)
- [#156508](https://github.com/rust-lang/rust/pull/156508) Infer all anonymous lifetimes in assoc consts as `'static` (authored by @oli-obk; reviewed by @JonathanBrouwer; FCP-approved by @oli-obk; merged Jul 10)
- [#158617](https://github.com/rust-lang/rust/pull/158617) allow mGCA const arguments to fall back to anon consts (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jul 10)
- [#158645](https://github.com/rust-lang/rust/pull/158645) Fix splat ICEs and ban it in closures (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 10)
- [#158722](https://github.com/rust-lang/rust/pull/158722) delegation: do not always inherit `ConstArgHasType` predicates (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 10)
- [#158739](https://github.com/rust-lang/rust/pull/158739) view-types: HIR lowering (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 10)
- [#158859](https://github.com/rust-lang/rust/pull/158859) Improve `-Zls` diagnostic message on `.rs` files (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 10)
- [#158996](https://github.com/rust-lang/rust/pull/158996) \[compiler\] Implement `PartialOrd` via `Ord` for `Span` and newtype\_indexes (bors-approved by @folkertdev; merged Jul 10)
- [#155429](https://github.com/rust-lang/rust/pull/155429) Support `u128`/`i128` c-variadic arguments (authored by @folkertdev; reviewed by @folkertdev; merged Jul 10)
- [#158640](https://github.com/rust-lang/rust/pull/158640) Handle nested inline consts in const argument checks (bors-approved by @BoxyUwU; merged Jul 10)
- [#159004](https://github.com/rust-lang/rust/pull/159004) Lang item cleanups (authored by @oli-obk; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 11)
- [#156735](https://github.com/rust-lang/rust/pull/156735) Move NativeLib::filename to the rmeta-link archive member (reviewed by @bjorn3; merged Jul 11)
- [#157153](https://github.com/rust-lang/rust/pull/157153) allow `Allocator`s to be used as `#[global_allocator]`s (reviewed by @nia-e; bors-approved by @nia-e; merged Jul 11)
- [#158767](https://github.com/rust-lang/rust/pull/158767) merge DefKind::InlineConst into AnonConst (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jul 11)
- [#159005](https://github.com/rust-lang/rust/pull/159005) Use `as_lang_item` instead of repeatedly matching (authored by @oli-obk; merged Jul 11)
- [#159062](https://github.com/rust-lang/rust/pull/159062) Remove unused WEAK\_ONLY\_LANG\_ITEMS static (authored by @bjorn3; merged Jul 11)
- [#159092](https://github.com/rust-lang/rust/pull/159092) make volatile operations const (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 11)
- [#159089](https://github.com/rust-lang/rust/pull/159089) riscv: update c-variadic test for LLVM changes (bors-approved by @folkertdev; merged Jul 11)
- [#159093](https://github.com/rust-lang/rust/pull/159093) pretty-print: use inline asm's actual macro name (bors-approved by @folkertdev; merged Jul 11)
- [#158523](https://github.com/rust-lang/rust/pull/158523) Fix feature gate for `repr(simd)` (authored by @JonathanBrouwer; merged Jul 11)
- [#159153](https://github.com/rust-lang/rust/pull/159153) Rename `errors.rs` file to `diagnostics.rs` (12/N) (bors-approved by @JonathanBrouwer; merged Jul 12)
- [#158974](https://github.com/rust-lang/rust/pull/158974) Preparatory changes for macro parsing BFS-\>DFS (authored by @bal-e; merged Jul 12)
- [#158732](https://github.com/rust-lang/rust/pull/158732) Apply MCP 1003 and move diagnostics.rs into its own module (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 13)
- [#159112](https://github.com/rust-lang/rust/pull/159112) Fix segfault in env access in statically linked FreeBSD binaries (reviewed by @bjorn3; merged Jul 13)
- [#159185](https://github.com/rust-lang/rust/pull/159185) Add codegen test for trailing zeros match (bors-approved by @folkertdev; merged Jul 13)
- [#158882](https://github.com/rust-lang/rust/pull/158882) enable `do_not_recommend` attr for method call errors in current solver (reviewed by @khyperia; bors-approved by @khyperia; merged Jul 13)
- [#158846](https://github.com/rust-lang/rust/pull/158846) Fix unused variable warnings for diverging expressions (reviewed by @tiif; bors-approved by @tiif; merged Jul 14)
- [#159002](https://github.com/rust-lang/rust/pull/159002) Small refactorings in `need_type_info` module (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Jul 14)
- [#157706](https://github.com/rust-lang/rust/pull/157706) Deny `todo!()` in tidy (authored by @jdonszelmann; reviewed by @WaffleLapkin, @jdonszelmann; bors-approved by @WaffleLapkin; merged Jul 14)
- [#158535](https://github.com/rust-lang/rust/pull/158535) Support `#[track_caller]` on EII declarations (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 14)
- [#158632](https://github.com/rust-lang/rust/pull/158632) First steps of late-bound turbofishing (place FnDef behind a dummy binder) (authored by @addiesh; reviewed by @BoxyUwU, @addiesh, @oli-obk; bors-approved by @oli-obk; merged Jul 14)
- [#158854](https://github.com/rust-lang/rust/pull/158854) Add `#[rustc_test_entrypoint_marker]` (authored by @jdonszelmann; reviewed by @JonathanBrouwer, @jdonszelmann; bors-approved by @JonathanBrouwer; merged Jul 14)
- [#158998](https://github.com/rust-lang/rust/pull/158998) Some minor ast validation and visiting cleanups (authored by @oli-obk; merged Jul 14)
- [#159061](https://github.com/rust-lang/rust/pull/159061) Skip trivial cast lint for trait object upcasts (bors-approved by @folkertdev; merged Jul 14)
- [#159250](https://github.com/rust-lang/rust/pull/159250) Rename `errors.rs` file to `diagnostics.rs` (13/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 14)
- [#158976](https://github.com/rust-lang/rust/pull/158976) Eagerly check for ambiguity in macro parsing (authored by @bal-e; merged Jul 15)
- [#158993](https://github.com/rust-lang/rust/pull/158993) rerun in original typing mode if we meet any opaques in post analysis (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Jul 15)
- [#159235](https://github.com/rust-lang/rust/pull/159235) Add regression test for \#95719 (bors-approved by @oli-obk; merged Jul 15)
- [#159269](https://github.com/rust-lang/rust/pull/159269) disable range-len-try-from.rs on s390x (bors-approved by @folkertdev; merged Jul 15)
- [#159277](https://github.com/rust-lang/rust/pull/159277) Construct `tokens` for attrs made by `mk_attr_word` and other variants (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Jul 15)
- [#155013](https://github.com/rust-lang/rust/pull/155013) Suggest the `[const] Destruct` bound for type parameters in const functions when missing (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 15)
- [#156047](https://github.com/rust-lang/rust/pull/156047) Fix trait method resolution on an adjusted never type (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @WaffleLapkin; bors-approved by @WaffleLapkin; FCP-approved by @oli-obk; merged Jul 15)
- [#157824](https://github.com/rust-lang/rust/pull/157824) Comptime inherent impls (authored by @oli-obk; reviewed by @oli-obk; merged Jul 15)
- [#158235](https://github.com/rust-lang/rust/pull/158235) Store `DefId` instead of `EiiDecl` in `EiiImplResolution::Known` (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 15)
- [#158723](https://github.com/rust-lang/rust/pull/158723) Support EII on Windows MSVC (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 15)
- [#159183](https://github.com/rust-lang/rust/pull/159183) Introduce InstanceKind::LlvmIntrinsic (authored by @bjorn3; reviewed by @bjorn3; bors-approved by @folkertdev; merged Jul 15)
- [#158720](https://github.com/rust-lang/rust/pull/158720) Shrink `ast::Expr64` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 15)
- [#156220](https://github.com/rust-lang/rust/pull/156220) Implement `VecDeque::truncate_to_range` (reviewed by @nia-e; bors-approved by @nia-e; merged Jul 15)
- [#158608](https://github.com/rust-lang/rust/pull/158608) Implement `#[diagnostic::opaque]` attribute to hide backtraces of macros. (reviewed by @JonathanBrouwer, @bjorn3; merged Jul 15)
- [#156712](https://github.com/rust-lang/rust/pull/156712) Pointer authentication config and user facing options (reviewed by @bjorn3; merged Jul 15)
- [#158249](https://github.com/rust-lang/rust/pull/158249) Move fast paths around to gain a bit of new-solver perf (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Jul 16)
- [#159226](https://github.com/rust-lang/rust/pull/159226) Track extra\_lifetime\_params\_map per-owner (authored by @oli-obk; merged Jul 17)
- [#159357](https://github.com/rust-lang/rust/pull/159357) Add regression tests for two fixed issues (bors-approved by @folkertdev; merged Jul 17)
- [#156977](https://github.com/rust-lang/rust/pull/156977) interpret: properly check for inhabitedness of nested references (reviewed by @WaffleLapkin, @oli-obk; bors-approved by @WaffleLapkin; merged Jul 17)
- [#159266](https://github.com/rust-lang/rust/pull/159266) Overhaul `CfgTrace`/`CfgAttrTrace` handling (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 17)
- [#159340](https://github.com/rust-lang/rust/pull/159340) Rename `errors.rs` file to `diagnostics.rs` (14/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 17)
- [#159386](https://github.com/rust-lang/rust/pull/159386) add a fallback for `fmuladdf*` (authored by @folkertdev; merged Jul 17)
- [#159404](https://github.com/rust-lang/rust/pull/159404) \[aarch64\]\[win\] Pass oversized c-variadic args indirectly on Arm64EC (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 17)
- [#159408](https://github.com/rust-lang/rust/pull/159408) rustc\_data\_structures: Expand documentation for rustc jobserver APIs (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 17)
- [#158398](https://github.com/rust-lang/rust/pull/158398) Comment about empty run\_passes, fixup of \#158040 (authored by @jdonszelmann; merged Jul 17)
- [#158843](https://github.com/rust-lang/rust/pull/158843) Fix ICE in `write_interface` when the interface file can't be written (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 17)
- [#157514](https://github.com/rust-lang/rust/pull/157514) \[tiny\] Use multipart suggestion for finding ident when literal was expected in attr (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 18)
- [#158668](https://github.com/rust-lang/rust/pull/158668) `DeeplyNormalize` and `normalize_with_depth_to` take `Unnormalized<T>` as input (reviewed by @khyperia; merged Jul 18)
- [#159463](https://github.com/rust-lang/rust/pull/159463) triagebot: tweak wording for miri changes message (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 18)
- [#159175](https://github.com/rust-lang/rust/pull/159175) add a fallback for more `f16` intrinsics  (authored by @folkertdev; reviewed by @bjorn3, @folkertdev; merged Jul 18)
- [#159517](https://github.com/rust-lang/rust/pull/159517) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Jul 19)
- [#159010](https://github.com/rust-lang/rust/pull/159010) Simplify the unwind crate (authored by @bjorn3; reviewed by @bjorn3; merged Jul 19)
- [#159570](https://github.com/rust-lang/rust/pull/159570) fix ICE in opsem inhabitedness check (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 20)
- [#150732](https://github.com/rust-lang/rust/pull/150732) Convert `-Ctarget-cpu` into a target-modifier for AVR, AMDGCN and NVPTX  (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 20)
- [#158916](https://github.com/rust-lang/rust/pull/158916) Emit all borrowck errors at the end of borrowck (authored by @oli-obk; merged Jul 20)
- [#159586](https://github.com/rust-lang/rust/pull/159586) Separate `InterpCx` usage by `ConstAnalysis` phases (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 21)
- [#159602](https://github.com/rust-lang/rust/pull/159602) Remove `ItemLike` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 21)
- [#159000](https://github.com/rust-lang/rust/pull/159000) Small cleanups to the incr comp session code (authored by @bjorn3; reviewed by @bjorn3, @tiif; merged Jul 21)
- [#158496](https://github.com/rust-lang/rust/pull/158496) Move `check_rustc_pub_transparent` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 21)
- [#159578](https://github.com/rust-lang/rust/pull/159578) Extract coroutine closure helper functions (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 21)
- [#157270](https://github.com/rust-lang/rust/pull/157270) ergonomic\_clones\_dotuse\_capture\_by\_ref: Capture upvar by ref for `.use` in non-move closures (bors-approved by @oli-obk; merged Jul 21)
- [#159058](https://github.com/rust-lang/rust/pull/159058) implement \#!\[feature(macroless\_generic\_const\_args)\] (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jul 21)
- [#159590](https://github.com/rust-lang/rust/pull/159590) Remove some dead code (authored by @oli-obk; merged Jul 21)
- [#159527](https://github.com/rust-lang/rust/pull/159527) Bring runtime symbols statics on par with foreign functions (reviewed by @bjorn3; merged Jul 22)
- [#159582](https://github.com/rust-lang/rust/pull/159582) Sync from portable simd 2026 07 20 (authored by @folkertdev; bors-approved by @oli-obk; merged Jul 22)
- [#159647](https://github.com/rust-lang/rust/pull/159647) Remove `early_exit` closures (bors-approved by @bjorn3; merged Jul 22)
- [#159656](https://github.com/rust-lang/rust/pull/159656) define a `Simd` type in `minicore` (authored by @folkertdev; reviewed by @folkertdev; merged Jul 22)
- [#159609](https://github.com/rust-lang/rust/pull/159609) Optimize escape\_string\_symbol() (bors-approved by @folkertdev; merged Jul 22)
- [#155697](https://github.com/rust-lang/rust/pull/155697) Stabilize c-variadic function definitions (authored by @folkertdev; reviewed by @folkertdev; merged Jul 22)
- [#159596](https://github.com/rust-lang/rust/pull/159596) unify the AST repr of type const and const RHS (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jul 22)
- [#159707](https://github.com/rust-lang/rust/pull/159707) fix error when a dangling ref in a ManuallyDrop is used in a pattern (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Jul 22)
- [#159712](https://github.com/rust-lang/rust/pull/159712) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Jul 22)
- [#158738](https://github.com/rust-lang/rust/pull/158738) fatal error if both `-Znext-solver` and GCE are enabled (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 22)
- [#143208](https://github.com/rust-lang/rust/pull/143208) Apply RemoveNoopLandingPads post-monomorphization (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 23)
- [#157797](https://github.com/rust-lang/rust/pull/157797) codegen: skip stores for entirely-uninit constant aggregate fields (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 23)
- [#159504](https://github.com/rust-lang/rust/pull/159504) Abort const-eval queries early when there are generics in the type (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 23)
- [#159605](https://github.com/rust-lang/rust/pull/159605) Add fallback for `intrinsics::fabs` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 23)
- [#159653](https://github.com/rust-lang/rust/pull/159653) run `tests/assembly-llvm/asm/aarch64-types.rs` for `aarch64_be` (authored by @folkertdev; merged Jul 24)
- [#159764](https://github.com/rust-lang/rust/pull/159764) use `minicore::simd::Simd` more (authored by @folkertdev; merged Jul 24)
- [#150161](https://github.com/rust-lang/rust/pull/150161) Remove 'static requirement on try\_as\_dyn (authored by @oli-obk; reviewed by @BoxyUwU, @oli-obk; bors-approved by @BoxyUwU; merged Jul 24)
- [#158479](https://github.com/rust-lang/rust/pull/158479) Reject static item as direct const generic arg (reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Jul 24)
- [#159138](https://github.com/rust-lang/rust/pull/159138) doc: document wasm import symbol mangling (reviewed by @bjorn3; merged Jul 24)
- [#159466](https://github.com/rust-lang/rust/pull/159466) cmse: clear variant-dependent padding in `enum`s (authored by @folkertdev; reviewed by @folkertdev; merged Jul 24)
- [#155795](https://github.com/rust-lang/rust/pull/155795) constify `vec![1, 2, 3]` macro (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 24)
- [#158362](https://github.com/rust-lang/rust/pull/158362) trait solver: account for universes from replace\_bound\_vars (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 24)
- [#159173](https://github.com/rust-lang/rust/pull/159173) Add allowed list check on EII implementations attributes (reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; merged Jul 24)
- [#159781](https://github.com/rust-lang/rust/pull/159781) Update bootstrap to use -Zembed-metadata=no instead of -Zno-embed-metadata (reviewed by @bjorn3; merged Jul 24)
- [#159825](https://github.com/rust-lang/rust/pull/159825) codegen: handle OperandValue::Uninit in codegen\_return\_terminator (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 26)
- [#157962](https://github.com/rust-lang/rust/pull/157962) Lower paths to functions in const args as ConstKind::Error (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Jul 26)
- [#159174](https://github.com/rust-lang/rust/pull/159174) Fix implicit\_provenance\_casts warnings on Xous (authored by @bjorn3; reviewed by @bjorn3; merged Jul 26)
- [#159738](https://github.com/rust-lang/rust/pull/159738) implement `CovariantUnsafeCell` (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Jul 26)
- [#159740](https://github.com/rust-lang/rust/pull/159740) reuse regular exported\_non\_generic\_symbols logic in Miri (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 26)
- [#159780](https://github.com/rust-lang/rust/pull/159780) check `extern "custom"` function pointers (authored by @folkertdev; reviewed by @WaffleLapkin, @folkertdev; bors-approved by @WaffleLapkin; merged Jul 26)
- [#159809](https://github.com/rust-lang/rust/pull/159809) Avoid `#[target_features]` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 26)
- [#138618](https://github.com/rust-lang/rust/pull/138618) Support using const pointers in asm `const` operand (reviewed by @bjorn3, @oli-obk; bors-approved by @bjorn3; merged Jul 26)
- [#155388](https://github.com/rust-lang/rust/pull/155388) stepping into where-clauses during normalization may be productive (bors-approved by @BoxyUwU; merged Jul 26)
- [#155914](https://github.com/rust-lang/rust/pull/155914) when bailing on ambiguity, don't force other results to ambig (bors-approved by @BoxyUwU; merged Jul 26)
- [#159720](https://github.com/rust-lang/rust/pull/159720) Document `#[global_allocator]` constraints (reviewed by @nia-e; bors-approved by @nia-e; merged Jul 26)
- [#159617](https://github.com/rust-lang/rust/pull/159617) Fix up `#[linkage]` target checking (reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159633](https://github.com/rust-lang/rust/pull/159633) Improve workings of attribute suggestions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159783](https://github.com/rust-lang/rust/pull/159783) Check unsafe impls on safe EIIs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159826](https://github.com/rust-lang/rust/pull/159826) Remove redundant `#[rustc_paren_sugar]` feature gate (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159849](https://github.com/rust-lang/rust/pull/159849) rustc\_parse: Stop returning `Option` from statement parsing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159891](https://github.com/rust-lang/rust/pull/159891) Split multiline derives into std/rustc macros (bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159893](https://github.com/rust-lang/rust/pull/159893) Fix `find_attr` hygiene and `rustc_hir` cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159927](https://github.com/rust-lang/rust/pull/159927) Remove sve2 from the ImpliedFeatures of AArch64 v9a. (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 27)
- [#159950](https://github.com/rust-lang/rust/pull/159950) Add CFI tests for return types and never type (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 27)
- [#159317](https://github.com/rust-lang/rust/pull/159317) Fix `bool` calling convention for aarch64, etc. (reviewed by @bjorn3; merged Jul 27)
- [#159085](https://github.com/rust-lang/rust/pull/159085) Fix decoding attributes of `SyntheticCoroutineBody` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @folkertdev; bors-approved by @folkertdev; merged Jul 27)
- [#159253](https://github.com/rust-lang/rust/pull/159253) Add suggestions for using `#[export_name]` instead of `#[link_name]` on static (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 27)
- [#159967](https://github.com/rust-lang/rust/pull/159967) rustc\_target: callconv: mips64: Return structs with single f128 in FPRs (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 27)
- [#159996](https://github.com/rust-lang/rust/pull/159996) Detect when a macro without exclamation mark uses square brackets (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 27)
- [#159777](https://github.com/rust-lang/rust/pull/159777) Enforce that we don't generate code for comptime fns (authored by @oli-obk; reviewed by @oli-obk; merged Jul 27)
- [#159968](https://github.com/rust-lang/rust/pull/159968) Fix the const impl suggestion (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 27)
- [#159785](https://github.com/rust-lang/rust/pull/159785) Share \_Unwind\_Exception definition between native and wasm (authored by @bjorn3; reviewed by @bjorn3; merged Jul 27)
- [#160022](https://github.com/rust-lang/rust/pull/160022) Refactor rustc\_hir re-exports (bors-approved by @folkertdev; merged Jul 28)
- [#158038](https://github.com/rust-lang/rust/pull/158038) Split register\_tool into register\_attribute\_tool and register\_lint\_tool (reviewed by @JonathanBrouwer; merged Jul 29)
- [#159990](https://github.com/rust-lang/rust/pull/159990) Many "predicate"-to-"clause" renamings (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 29)
- [#160060](https://github.com/rust-lang/rust/pull/160060) codegen: skip stores for entirely-uninit constant aggregate fields, attempt \#2 (bors-approved by @oli-obk; merged Jul 29)
- [#160092](https://github.com/rust-lang/rust/pull/160092) miri ui tests: don't run native tests on stage 0 (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 29)
- [#159665](https://github.com/rust-lang/rust/pull/159665) Replace most `Ty::new_fn_def` calls with `type_of` queries directly (authored by @addiesh; reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 29)
- [#160049](https://github.com/rust-lang/rust/pull/160049) Use assert\_eq! in splat codegen tests (reviewed by @folkertdev; bors-approved by @folkertdev; merged Jul 29)
- [#157226](https://github.com/rust-lang/rust/pull/157226) Partially stabilize `box_vec_non_null` (bors-approved by @nia-e; merged Jul 29)
- [#158879](https://github.com/rust-lang/rust/pull/158879) simplify `slice::Iter[Mut]::next_chunk` implementation (authored by @WaffleLapkin; merged Jul 29)
- [#159850](https://github.com/rust-lang/rust/pull/159850) Add regression test for closure in array-length const generic (reviewed by @tiif; bors-approved by @tiif; merged Jul 29)
- [#158460](https://github.com/rust-lang/rust/pull/158460) Remove llvm\_enzyme feature outside of bootstrap (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 29)
- [#159509](https://github.com/rust-lang/rust/pull/159509) Generate `valid_range`s for enums sign-agnostically (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 29)
- [#159632](https://github.com/rust-lang/rust/pull/159632) CFI: Add support for the adt\_const\_params feature (reviewed by @bjorn3; bors-approved by @bjorn3; merged Jul 29)
- [#160110](https://github.com/rust-lang/rust/pull/160110) convert rustc\_hir::Target inherent methods to From impls (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 29)
- [#160087](https://github.com/rust-lang/rust/pull/160087) Add regression test for nested associated-type projection ICE (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 30)
- [#160148](https://github.com/rust-lang/rust/pull/160148) Rename `errors.rs` file to `diagnostics.rs` (15/N) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Jul 30)
- [#160178](https://github.com/rust-lang/rust/pull/160178) Remove unused `va_start` intrinsic (bors-approved by @folkertdev; merged Jul 30)
- [#160204](https://github.com/rust-lang/rust/pull/160204) Sync from portable simd 2026 07 30 (authored by @folkertdev; bors-approved by @folkertdev; merged Jul 31)
- [#160221](https://github.com/rust-lang/rust/pull/160221) Remove `Copy` supertrait from `VaList` (reviewed by @folkertdev, @nia-e; bors-approved by @nia-e; merged Jul 31)
- [#160223](https://github.com/rust-lang/rust/pull/160223) interpret: rename validate\_operand → validate\_place (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 31)
- [#160234](https://github.com/rust-lang/rust/pull/160234) Always use short ty path for call with missing arguments suggestion (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 31)
- [#159958](https://github.com/rust-lang/rust/pull/159958) Fix avoid cycle for self referential return type notation (reviewed by @oli-obk; bors-approved by @oli-obk; merged Jul 31)

</details>

<details>
<summary>August: 284 PRs</summary>

- [#154202](https://github.com/rust-lang/rust/pull/154202) rustfmt: Format `cfg_select!` (reviewed by @folkertdev; merged Aug 1)
- [#159520](https://github.com/rust-lang/rust/pull/159520) Suggest `Vec<T>` instead of `[T]` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 1)
- [#159675](https://github.com/rust-lang/rust/pull/159675) rustc: Support `--jobs` options for limiting parallelism in various parts of the compiler (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 1)
- [#159999](https://github.com/rust-lang/rust/pull/159999) Fix invalidation of stdlib in bootstrap when using non-LLVM codegen backends (bors-approved by @bjorn3; merged Aug 1)
- [#160034](https://github.com/rust-lang/rust/pull/160034) Move "macro only" check for `#[allow_internal_unsafe/unstable]` to attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 1)
- [#160085](https://github.com/rust-lang/rust/pull/160085) Remove various superfluous lint attributes (bors-approved by @JonathanBrouwer; merged Aug 1)
- [#160157](https://github.com/rust-lang/rust/pull/160157) Remove outdated comments from `va_list.rs` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 1)
- [#160079](https://github.com/rust-lang/rust/pull/160079) make atomic operations const (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 1)
- [#160124](https://github.com/rust-lang/rust/pull/160124) Structurally prevent zero-count `BackendRepr::SimdVector`s (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 1)
- [#160162](https://github.com/rust-lang/rust/pull/160162) Make `#[fundamental]` only apply to the first argument of `Box` (authored by @nia-e; reviewed by @nia-e; merged Aug 1)
- [#160282](https://github.com/rust-lang/rust/pull/160282) Improve diagnostic for patterns in function pointer types (authored by @JonathanBrouwer; merged Aug 1)
- [#160012](https://github.com/rust-lang/rust/pull/160012) miri: ensure validity of references and pointers we dereference and cast (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 1)
- [#160323](https://github.com/rust-lang/rust/pull/160323) Box::leak: tell people to avoid unleaking (bors-approved by @nia-e; merged Aug 1)
- [#160328](https://github.com/rust-lang/rust/pull/160328) Move `check_track_caller` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 1)
- [#158814](https://github.com/rust-lang/rust/pull/158814) Produce an error when `#[inline]` and `#[rust_force_inline]` are used together (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 1)
- [#157869](https://github.com/rust-lang/rust/pull/157869) bootstrap: update cc-rs to `1.2.62` (reviewed by @bjorn3; merged Aug 2)
- [#106643](https://github.com/rust-lang/rust/pull/106643) Allow only implementing `Read::read_buf` (authored by @WaffleLapkin; merged Aug 2)
- [#156527](https://github.com/rust-lang/rust/pull/156527) Move `std::io` tests to `alloctests` & add prelude (reviewed by @bjorn3; merged Aug 2)
- [#159525](https://github.com/rust-lang/rust/pull/159525) Stabilize passing 128-bit integers via vector registers with `asm!` on x86 (authored by @folkertdev; merged Aug 2)
- [#160191](https://github.com/rust-lang/rust/pull/160191) bootstrap: Don't pass `Kind` to some places that don't need it (reviewed by @bjorn3; merged Aug 3)
- [#160306](https://github.com/rust-lang/rust/pull/160306) Don't use exported generics from conditional dependencies (panic runtimes and profiler-builtins) (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 3)
- [#160380](https://github.com/rust-lang/rust/pull/160380) Improve the test for patterns in fn pointers (authored by @JonathanBrouwer; bors-approved by @khyperia; merged Aug 3)
- [#159844](https://github.com/rust-lang/rust/pull/159844) Subtree cg\_gcc sync (2026-07-24) (reviewed by @bjorn3; merged Aug 3)
- [#160468](https://github.com/rust-lang/rust/pull/160468) Revert \#159844 (bors-approved by @JonathanBrouwer; merged Aug 4)
- [#160165](https://github.com/rust-lang/rust/pull/160165) reject `...` without pattern post-expansion (authored by @folkertdev; bors-approved by @oli-obk; merged Aug 4)
- [#160305](https://github.com/rust-lang/rust/pull/160305) Linkify C-SKY targets in `platform-support.md` (bors-approved by @folkertdev; merged Aug 4)
- [#160322](https://github.com/rust-lang/rust/pull/160322) ElaborateBoxDeref: remove unnecessary projection (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 4)
- [#160412](https://github.com/rust-lang/rust/pull/160412) Move duplicate-names check for \#\[rustc\_must\_implement\_one\_of\] to attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 4)
- [#160424](https://github.com/rust-lang/rust/pull/160424) Use `thread::available_parallelism` as the default limit for backend parallelism (bors-approved by @bjorn3; merged Aug 4)
- [#159326](https://github.com/rust-lang/rust/pull/159326) Deny multiple EII impls on a single item (authored by @bjorn3; reviewed by @bjorn3; bors-approved by @jdonszelmann; merged Aug 4)
- [#160011](https://github.com/rust-lang/rust/pull/160011) remove InterpError::map\_err\_info (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 4)
- [#160399](https://github.com/rust-lang/rust/pull/160399) interpret: skip deref-projection validity checks when they are not needed (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 4)
- [#159403](https://github.com/rust-lang/rust/pull/159403) Next steps for FnDef binder changes (instantiate most FnDef binders) (authored by @addiesh; reviewed by @addiesh, @oli-obk; bors-approved by @oli-obk; merged Aug 4)
- [#159763](https://github.com/rust-lang/rust/pull/159763) Optimize crate resolution for large workspace (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 4)
- [#160472](https://github.com/rust-lang/rust/pull/160472) Minor fixes to `core::io` & `alloc::io` Documentation (bors-approved by @nia-e; merged Aug 5)
- [#146882](https://github.com/rust-lang/rust/pull/146882) fully deprecate the legacy integral modules (FCP-approved by @m-ou-se; merged Aug 5)
- [#159727](https://github.com/rust-lang/rust/pull/159727) Various steps in moving away from the big reflection enum to reflection functions (authored by @oli-obk; reviewed by @oli-obk; merged Aug 5)
- [#160372](https://github.com/rust-lang/rust/pull/160372) Derive the allocator used by tools from rustc's allocator (reviewed by @bjorn3, @folkertdev; merged Aug 5)
- [#160457](https://github.com/rust-lang/rust/pull/160457) implement -Zllvm-target-feature (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 5)
- [#160443](https://github.com/rust-lang/rust/pull/160443) normalize in relations, not generalize, when relating infer with alias (authored by @khyperia; reviewed by @khyperia; merged Aug 5)
- [#158734](https://github.com/rust-lang/rust/pull/158734) Update to LLVM 23 (reviewed by @JonathanBrouwer, @bjorn3; merged Aug 5)
- [#159026](https://github.com/rust-lang/rust/pull/159026) Type fallback refactorings (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Aug 5)
- [#160343](https://github.com/rust-lang/rust/pull/160343) Rename `OutlivesPredicate` to `OutlivesClause` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 5)
- [#160387](https://github.com/rust-lang/rust/pull/160387) rustc\_codegen\_ssa: Correctly apply the static `--jobs-backend` limit to backend parallelism (bors-approved by @bjorn3; merged Aug 5)
- [#160390](https://github.com/rust-lang/rust/pull/160390) autodiff: Handle slice-tailed DSTs in type trees (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 5)
- [#159225](https://github.com/rust-lang/rust/pull/159225) Split IncrCompSession out of Session (authored by @bjorn3; reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 5)
- [#159820](https://github.com/rust-lang/rust/pull/159820) Make the `rustc_unsafe_specialization_marker` attribute actually `unsafe` (bors-approved by @JonathanBrouwer; merged Aug 5)
- [#160522](https://github.com/rust-lang/rust/pull/160522) fix(bootstrap): Normalize the names of proc macro dependency crates (reviewed by @bjorn3; merged Aug 5)
- [#154585](https://github.com/rust-lang/rust/pull/154585) treat no\_mangle\_generic\_items as hard error instead of lint warning (reviewed by @folkertdev, @oli-obk; bors-approved by @oli-obk; merged Aug 6)
- [#160545](https://github.com/rust-lang/rust/pull/160545) Reorder the methods in `#[rustc_must_implement_one_of]` (bors-approved by @nia-e; merged Aug 6)
- [#160569](https://github.com/rust-lang/rust/pull/160569) Remove `OnDuplicate::Custom` (authored by @JonathanBrouwer; merged Aug 6)
- [#157489](https://github.com/rust-lang/rust/pull/157489) Add CoerceShared field-wise reborrow WF checks (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 6)
- [#159506](https://github.com/rust-lang/rust/pull/159506) Allow associated const equality constraints with GCA (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 6)
- [#159530](https://github.com/rust-lang/rust/pull/159530) Cap socket send length to c\_int::MAX on Apple targets (reviewed by @bjorn3; merged Aug 6)
- [#160156](https://github.com/rust-lang/rust/pull/160156) check\_consts: exhaustively match on CastKind (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 6)
- [#160398](https://github.com/rust-lang/rust/pull/160398) rustc\_abi: Add `LayoutData::is_variant_uninhabited` method (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 6)
- [#160464](https://github.com/rust-lang/rust/pull/160464) fix: Check the fallback map before queueing child in `visible_parent_map` breadth-first search (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 6)
- [#160568](https://github.com/rust-lang/rust/pull/160568) Use `VisitorResult` helper macros (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 6)
- [#160479](https://github.com/rust-lang/rust/pull/160479) Optimize `try_evaluate_obligations` (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 7)
- [#159643](https://github.com/rust-lang/rust/pull/159643) Add support for splatted function pointers (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 8)
- [#160103](https://github.com/rust-lang/rust/pull/160103) Add regression test for GAT bound mismatched type error (bors-approved by @tiif; merged Aug 8)
- [#160499](https://github.com/rust-lang/rust/pull/160499) rustc\_resolve: move diagnostic attribute linting to attr parsing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160504](https://github.com/rust-lang/rust/pull/160504) cleanup borrowck, improve c-variadic handling (reviewed by @folkertdev, @oli-obk; bors-approved by @oli-obk; merged Aug 8)
- [#160577](https://github.com/rust-lang/rust/pull/160577) expand: Feature gate AST-based attribute macros on expressions and statements (bors-approved by @khyperia; merged Aug 8)
- [#160644](https://github.com/rust-lang/rust/pull/160644) Clean up some manual debug impls (bors-approved by @khyperia; merged Aug 8)
- [#160649](https://github.com/rust-lang/rust/pull/160649) move naked function ui tests (authored by @folkertdev; merged Aug 8)
- [#160696](https://github.com/rust-lang/rust/pull/160696) rustc\_codegen\_llvm: handle sm\_101\* features being an alias (bors-approved by @folkertdev; merged Aug 8)
- [#158904](https://github.com/rust-lang/rust/pull/158904) Fix FutureDropPoll shim for by-move async closures (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 8)
- [#157641](https://github.com/rust-lang/rust/pull/157641) Do not promote extern statics (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 8)
- [#160713](https://github.com/rust-lang/rust/pull/160713) Add regression test for \#135287 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160715](https://github.com/rust-lang/rust/pull/160715) ignore tests with the GCC backend if we can't find `libgccjit.so` for the target (authored by @folkertdev; reviewed by @folkertdev; merged Aug 8)
- [#160747](https://github.com/rust-lang/rust/pull/160747) rustc\_errors: remove unused code (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160751](https://github.com/rust-lang/rust/pull/160751) Add regression test for incremental borrowck ICE with generic const exprs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160753](https://github.com/rust-lang/rust/pull/160753) rustc\_lint: remove unused rustc\_attrs feature (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160336](https://github.com/rust-lang/rust/pull/160336) Move attributes out of rustc\_hir (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#160658](https://github.com/rust-lang/rust/pull/160658) miri: implement more restrictive trivial-ABI checks (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 8)
- [#160704](https://github.com/rust-lang/rust/pull/160704) sort lint names in lint pass declarations (authored by @folkertdev; reviewed by @JonathanBrouwer, @folkertdev; bors-approved by @JonathanBrouwer; merged Aug 8)
- [#158835](https://github.com/rust-lang/rust/pull/158835) rustc\_passes: lint unused `#[path]` attributes on inline modules (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 9)
- [#160754](https://github.com/rust-lang/rust/pull/160754) Rename more diagnostic files to `diagnostics.rs` (authored by @JonathanBrouwer; merged Aug 9)
- [#160755](https://github.com/rust-lang/rust/pull/160755) Merge `rustc_lint/lints.rs` into `diagnostics.rs` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Aug 9)
- [#160757](https://github.com/rust-lang/rust/pull/160757) Merge `rustc_attr_parsing/session_diagnostics.rs` into `diagnostics.rs` (authored by @JonathanBrouwer; merged Aug 9)
- [#158517](https://github.com/rust-lang/rust/pull/158517) Initial implementation of named `Fn` trait parameters (authored by @JonathanBrouwer; merged Aug 9)
- [#160768](https://github.com/rust-lang/rust/pull/160768) Fix autodiff\_illegal.rs test (authored by @JonathanBrouwer; merged Aug 9)
- [#160674](https://github.com/rust-lang/rust/pull/160674) Usually avoid the sort in `WrappingRange::smallest_range_containing` (bors-approved by @folkertdev; merged Aug 9)
- [#160779](https://github.com/rust-lang/rust/pull/160779) arm64ec: `f128` is supported since LLVM 23 (authored by @folkertdev; merged Aug 9)
- [#160796](https://github.com/rust-lang/rust/pull/160796) Change .expect message to follow precondition style (bors-approved by @nia-e; merged Aug 9)
- [#159746](https://github.com/rust-lang/rust/pull/159746) stabilize `c_variadic_naked_functions` (authored by @folkertdev; reviewed by @folkertdev, @tiif; bors-approved by @tiif; merged Aug 9)
- [#160744](https://github.com/rust-lang/rust/pull/160744) make more diagnostic structs pub(crate) (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 9)
- [#160778](https://github.com/rust-lang/rust/pull/160778) Add regression test for cycle error on guaranteed unsized self type (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 9)
- [#160782](https://github.com/rust-lang/rust/pull/160782) rustc\_attr\_ir: fix up `lang_items` imports (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 9)
- [#160535](https://github.com/rust-lang/rust/pull/160535) Increase the default stack size to 16 MiB and remove `ensure_sufficient_stack` (reviewed by @bjorn3; bors-approved by @oli-obk; merged Aug 10)
- [#160608](https://github.com/rust-lang/rust/pull/160608) normalization rework: clean up projection\_ty\_core (authored by @khyperia; reviewed by @khyperia; merged Aug 10)
- [#160805](https://github.com/rust-lang/rust/pull/160805) `extern "custom"`: add tests (authored by @folkertdev; reviewed by @folkertdev; merged Aug 10)
- [#160816](https://github.com/rust-lang/rust/pull/160816) Mark const ptr methods and free functions as inline(always) to match \*mut (bors-approved by @nia-e; merged Aug 10)
- [#160820](https://github.com/rust-lang/rust/pull/160820) Stabilize fs\_set\_times (bors-approved by @nia-e; merged Aug 10)
- [#158447](https://github.com/rust-lang/rust/pull/158447) Shallow resolve ty and const vars to their root vars, attempt 2 (authored by @jdonszelmann; FCP-approved by @BoxyUwU, @oli-obk; merged Aug 10)
- [#160840](https://github.com/rust-lang/rust/pull/160840) Rename `SmallCopyList` to `SmallCopySet` (authored by @jdonszelmann; merged Aug 10)
- [#160216](https://github.com/rust-lang/rust/pull/160216) clean up handling of paths in mgca (authored by @khyperia; reviewed by @khyperia; bors-approved by @BoxyUwU; merged Aug 10)
- [#160836](https://github.com/rust-lang/rust/pull/160836) Fix swapped documentation lines on `io::Read` (bors-approved by @nia-e; merged Aug 10)
- [#160846](https://github.com/rust-lang/rust/pull/160846) use rustc\_attr\_ir imports more (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 10)
- [#158404](https://github.com/rust-lang/rust/pull/158404) trait\_solver: normalize next-gen region constraints (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 11)
- [#160500](https://github.com/rust-lang/rust/pull/160500) Fix inaccurate description for crate and pathroot (reviewed by @bjorn3; merged Aug 11)
- [#160590](https://github.com/rust-lang/rust/pull/160590) Docs & bors: Replace mentions of libs-api with libs (authored by @nia-e; merged Aug 11)
- [#160642](https://github.com/rust-lang/rust/pull/160642) mir: prohibit projection into scalable vec (reviewed by @folkertdev, @oli-obk; bors-approved by @folkertdev; merged Aug 11)
- [#160749](https://github.com/rust-lang/rust/pull/160749) MaybeDangling: ensure references fit inside the address space (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Aug 11)
- [#160801](https://github.com/rust-lang/rust/pull/160801) Optimize new solver unification table ops (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 11)
- [#157841](https://github.com/rust-lang/rust/pull/157841) Ensure inferred let pattern types are well-formed (FCP-approved by @BoxyUwU, @oli-obk; merged Aug 11)
- [#160629](https://github.com/rust-lang/rust/pull/160629) \[Priroda\] Add bootstrap test and check steps (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 11)
- [#160811](https://github.com/rust-lang/rust/pull/160811) Fix `visible_parent_map` fallback map merging perf regression (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 11)
- [#160864](https://github.com/rust-lang/rust/pull/160864) Rename `HostEffectPredicate` to `HostEffectClause` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 11)
- [#160775](https://github.com/rust-lang/rust/pull/160775) interpret: treat pattern and unsafe-binder as ABI-transparent (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 11)
- [#156338](https://github.com/rust-lang/rust/pull/156338) Implement derives for Reborrow and CoerceShared (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 11)
- [#159839](https://github.com/rust-lang/rust/pull/159839) point at closure return expression in non-`FnOnce` E0271 errors (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 11)
- [#158436](https://github.com/rust-lang/rust/pull/158436) Use `TyOrConstInferVar` in the next solver, fix \#158441 (authored by @jdonszelmann; merged Aug 12)
- [#160620](https://github.com/rust-lang/rust/pull/160620) Do not pass `-no-pie` on Windows (bors-approved by @bjorn3; merged Aug 12)
- [#160854](https://github.com/rust-lang/rust/pull/160854) Add -Zwasm-proc-macros flag (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 12)
- [#160924](https://github.com/rust-lang/rust/pull/160924) split up `rustc_session` (bors-approved by @JonathanBrouwer; merged Aug 12)
- [#160934](https://github.com/rust-lang/rust/pull/160934) Ensure TLS accesses don't call the global allocator through panic (bors-approved by @nia-e; merged Aug 12)
- [#160937](https://github.com/rust-lang/rust/pull/160937) Store the names of `Fn` trait parameters in the AST, fix rustfmt bug (authored by @JonathanBrouwer; merged Aug 12)
- [#160605](https://github.com/rust-lang/rust/pull/160605) Three new-solver speedups (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 12)
- [#160926](https://github.com/rust-lang/rust/pull/160926) sve: add addl. passing test for field projection (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 12)
- [#160925](https://github.com/rust-lang/rust/pull/160925) Add `TypeId::is_signed` method (authored by @yara-blue; reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 12)
- [#160953](https://github.com/rust-lang/rust/pull/160953) Enforce more library clippy lints in CI (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 13)
- [#160999](https://github.com/rust-lang/rust/pull/160999) doc changes to expect messages in process.rs (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 13)
- [#159566](https://github.com/rust-lang/rust/pull/159566) Add support for generics in `offload`and remove `no_mangle` attribute (reviewed by @bjorn3; merged Aug 13)
- [#160958](https://github.com/rust-lang/rust/pull/160958) Remove unused `#[non_exhaustive]` in library (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 13)
- [#160976](https://github.com/rust-lang/rust/pull/160976) Ensure TLS accesses don't call the global allocator through panic (part 2) (bors-approved by @nia-e; merged Aug 13)
- [#160990](https://github.com/rust-lang/rust/pull/160990) Remove old cfg parser which is now dead code (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 13)
- [#160975](https://github.com/rust-lang/rust/pull/160975) Remove target argument from get\_proc\_macros (authored by @bjorn3; merged Aug 13)
- [#159593](https://github.com/rust-lang/rust/pull/159593) merge ambiguity errors that blame the same inference variable (reviewed by @khyperia; bors-approved by @khyperia; merged Aug 13)
- [#160687](https://github.com/rust-lang/rust/pull/160687) Experiment: Add `core::cmp::smallest` and `core::cmp::largest` (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 13)
- [#161045](https://github.com/rust-lang/rust/pull/161045) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Aug 14)
- [#157428](https://github.com/rust-lang/rust/pull/157428) allocator: refactor for stabilisation (authored by @nia-e; reviewed by @nia-e; merged Aug 14)
- [#158885](https://github.com/rust-lang/rust/pull/158885) Add `core::num::Complex` (authored by @folkertdev; reviewed by @folkertdev; merged Aug 14)
- [#158918](https://github.com/rust-lang/rust/pull/158918) x86\_64-win: Enable f128 on LLVM 23+ (bors-approved by @folkertdev; merged Aug 14)
- [#160077](https://github.com/rust-lang/rust/pull/160077) Don't compute FnAbi for LLVM intrinsics (authored by @bjorn3; reviewed by @bjorn3; merged Aug 14)
- [#160440](https://github.com/rust-lang/rust/pull/160440) Couple of misc improvements to the unwind infrastructure (authored by @bjorn3; merged Aug 14)
- [#160969](https://github.com/rust-lang/rust/pull/160969) give layout errors from `size_of_val` and `align_of_val` a span (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 14)
- [#160984](https://github.com/rust-lang/rust/pull/160984) Fix ICE on { \_ } const args in bodies by tracking const-only infer args (reviewed by @khyperia; bors-approved by @khyperia; merged Aug 14)
- [#161002](https://github.com/rust-lang/rust/pull/161002) disallow `#[cold]` on `extern "custom"` functions (authored by @folkertdev; merged Aug 14)
- [#161016](https://github.com/rust-lang/rust/pull/161016) Fix invalid suggestion from try unlabled block (bors-approved by @folkertdev; merged Aug 14)
- [#160982](https://github.com/rust-lang/rust/pull/160982) stop using fully\_perform\_locally with the next solver, it's worse (perf fix for unic-ucd) (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Aug 14)
- [#160441](https://github.com/rust-lang/rust/pull/160441) PowerPC inline ASM: Fix scalar floats being in the wrong vector lane on little endian (reviewed by @folkertdev; merged Aug 14)
- [#160760](https://github.com/rust-lang/rust/pull/160760) Miri: give the incremental session a chance to finish (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 14)
- [#160892](https://github.com/rust-lang/rust/pull/160892) Inline some hot new-solver functions (bors-approved by @jdonszelmann; merged Aug 14)
- [#161077](https://github.com/rust-lang/rust/pull/161077) Avoid allocations when canonicalizing (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 14)
- [#161083](https://github.com/rust-lang/rust/pull/161083) Revert "Add regression test for const fn returning Vec of boxed dyn Any" (bors-approved by @JonathanBrouwer; merged Aug 15)
- [#158504](https://github.com/rust-lang/rust/pull/158504) Stabilize `extern "custom"` (authored by @folkertdev; reviewed by @folkertdev; merged Aug 15)
- [#161030](https://github.com/rust-lang/rust/pull/161030) mailmap: fix nia's gazillion emails (authored by @nia-e; merged Aug 15)
- [#160529](https://github.com/rust-lang/rust/pull/160529) Upgrade and deduplicate dependencies (reviewed by @bjorn3; merged Aug 16)
- [#161017](https://github.com/rust-lang/rust/pull/161017) Library: enforce clippy deref lints in CI (bors-approved by @nia-e; merged Aug 17)
- [#161099](https://github.com/rust-lang/rust/pull/161099) Add regression test for unstable def\_ident\_span fingerprint with incremental recompilation (bors-approved by @folkertdev; merged Aug 17)
- [#161136](https://github.com/rust-lang/rust/pull/161136) Add BPF test for Rust ABI stack arguments (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 17)
- [#161150](https://github.com/rust-lang/rust/pull/161150) add crashtests \[4/N\] (bors-approved by @folkertdev; merged Aug 17)
- [#161191](https://github.com/rust-lang/rust/pull/161191) Improve `powerpc-types.rs` test (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 17)
- [#155942](https://github.com/rust-lang/rust/pull/155942) Stabilize `-Zprofile-sample-use` (reviewed by @folkertdev; bors-approved by @folkertdev; FCP-approved by @oli-obk; merged Aug 17)
- [#160845](https://github.com/rust-lang/rust/pull/160845) Better comments on small copy lists, explaining the limitations better (authored by @jdonszelmann; merged Aug 17)
- [#161230](https://github.com/rust-lang/rust/pull/161230) rename `#[rustc_dump_predicates]` to `#[rustc_dump_clauses]` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 18)
- [#161232](https://github.com/rust-lang/rust/pull/161232) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Aug 18)
- [#161240](https://github.com/rust-lang/rust/pull/161240) mailmap: Add Wilfred (bors-approved by @JonathanBrouwer; merged Aug 18)
- [#161076](https://github.com/rust-lang/rust/pull/161076) update bpf abi to match Clang 23 (authored by @folkertdev; reviewed by @folkertdev; merged Aug 18)
- [#160668](https://github.com/rust-lang/rust/pull/160668) enable next solver by default in orphanck (FCP-approved by @oli-obk; merged Aug 18)
- [#161129](https://github.com/rust-lang/rust/pull/161129) Avoid ICE when recovering parenthesized type parameters (bors-approved by @khyperia; merged Aug 18)
- [#161239](https://github.com/rust-lang/rust/pull/161239) Fix `#[repr(transparent)]` wrapper types not working with `Complex<T>` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 18)
- [#161278](https://github.com/rust-lang/rust/pull/161278) Add regression test for normalization failure on erased closure in async block (bors-approved by @folkertdev; merged Aug 18)
- [#161318](https://github.com/rust-lang/rust/pull/161318) Doc: clarify how `Read::bytes` handling Interrupted errors (bors-approved by @nia-e; merged Aug 19)
- [#156176](https://github.com/rust-lang/rust/pull/156176) Initial implementation of `FnPtr` trait (reviewed by @nia-e; merged Aug 19)
- [#161088](https://github.com/rust-lang/rust/pull/161088) suppress projection errors already covered by a trait error (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 19)
- [#161114](https://github.com/rust-lang/rust/pull/161114) Remove fields from TypeKind: Struct, Enum, Union and Tuple (authored by @yara-blue; reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 19)
- [#161115](https://github.com/rust-lang/rust/pull/161115) Assorted allocator nitpicks (authored by @nia-e; reviewed by @nia-e; merged Aug 19)
- [#161297](https://github.com/rust-lang/rust/pull/161297) std: use UNIX's `Instant` and `SystemTime` on Hermit (bors-approved by @nia-e; merged Aug 19)
- [#161309](https://github.com/rust-lang/rust/pull/161309) `allow(non_camel_case_types)` in `minicore.rs` (authored by @folkertdev; merged Aug 19)
- [#160526](https://github.com/rust-lang/rust/pull/160526) Make const eval return normalized ty (reviewed by @khyperia; bors-approved by @khyperia; merged Aug 19)
- [#161367](https://github.com/rust-lang/rust/pull/161367) Reflect current PR title names for subtree syncs in triagebot no-merges (bors-approved by @bjorn3; merged Aug 20)
- [#150931](https://github.com/rust-lang/rust/pull/150931) rustdoc: Always document `#[repr(transparent)]` if `#[rustc_pub_transparent]` is applied (reviewed by @JonathanBrouwer; merged Aug 20)
- [#160927](https://github.com/rust-lang/rust/pull/160927) Enhance EII UI tests (reviewed by @bjorn3; merged Aug 20)
- [#161068](https://github.com/rust-lang/rust/pull/161068) Ensure TLS accesses don't call the global allocator through panic (part 3)  (bors-approved by @nia-e; merged Aug 20)
- [#161070](https://github.com/rust-lang/rust/pull/161070) fix arm homogeneous aggregate ABI (authored by @folkertdev; reviewed by @folkertdev; merged Aug 20)
- [#161190](https://github.com/rust-lang/rust/pull/161190) fix crash in async-drop and async-gen (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 20)
- [#161291](https://github.com/rust-lang/rust/pull/161291) Rename `ProjectionPredicate` and `TraitPredicate` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 20)
- [#161293](https://github.com/rust-lang/rust/pull/161293) add relnotes 1.98.0 (authored by @BoxyUwU; merged Aug 20)
- [#161299](https://github.com/rust-lang/rust/pull/161299) Remove a bunch of unnecessary explicit lifetimes (authored by @oli-obk; reviewed by @oli-obk; merged Aug 20)
- [#161346](https://github.com/rust-lang/rust/pull/161346) Don't rely on std traits not being const in tests (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 20)
- [#161360](https://github.com/rust-lang/rust/pull/161360) vec: fixup the name that i forgot (authored by @nia-e; merged Aug 20)
- [#161366](https://github.com/rust-lang/rust/pull/161366) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Aug 20)
- [#152617](https://github.com/rust-lang/rust/pull/152617) std: implement `sleep_until` for Fuchsia (bors-approved by @nia-e; merged Aug 21)
- [#160981](https://github.com/rust-lang/rust/pull/160981) Partially support building and locating wasm proc-macros (authored by @bjorn3; reviewed by @bjorn3; merged Aug 21)
- [#161302](https://github.com/rust-lang/rust/pull/161302) Add regression test for inconsistent import resolution from issue 147208 (bors-approved by @khyperia; merged Aug 21)
- [#161351](https://github.com/rust-lang/rust/pull/161351) Cleanup: Move impl of `#[rustc_dump_object_lifetime_defaults]` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 21)
- [#161355](https://github.com/rust-lang/rust/pull/161355) Add file path to some archive build errors (authored by @bjorn3; merged Aug 21)
- [#161368](https://github.com/rust-lang/rust/pull/161368) Double-word align `_Unwind_Exception` (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 21)
- [#161373](https://github.com/rust-lang/rust/pull/161373) Allow running EC2 jobs locally (authored by @JonathanBrouwer; merged Aug 21)
- [#161429](https://github.com/rust-lang/rust/pull/161429) Tighten allocator `Send`/`Sync` requirements for `Arc` in preparation for refactor (bors-approved by @nia-e; merged Aug 21)
- [#160619](https://github.com/rust-lang/rust/pull/160619) Enable `-Znext-solver` on nightly by default (bors-approved by @jdonszelmann; merged Aug 21)
- [#161317](https://github.com/rust-lang/rust/pull/161317) LLVM 24: configure float-abi via module flag (bors-approved by @khyperia; merged Aug 21)
- [#161415](https://github.com/rust-lang/rust/pull/161415) Update expect messages in path docs to better follow guidelines (bors-approved by @nia-e; merged Aug 21)
- [#161438](https://github.com/rust-lang/rust/pull/161438) Change triagebot backport to ping T-libs-fcp (bors-approved by @nia-e; merged Aug 21)
- [#161442](https://github.com/rust-lang/rust/pull/161442) Add regression test for dead code on type alias used in impl self type (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 21)
- [#159899](https://github.com/rust-lang/rust/pull/159899)  `GenericArgs::types` triage + possible fixes (reviewed by @khyperia; bors-approved by @khyperia; merged Aug 21)
- [#160459](https://github.com/rust-lang/rust/pull/160459) Use attribute parser for `deprecated` attribute checking (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 21)
- [#161259](https://github.com/rust-lang/rust/pull/161259) move some attribute related structs out of rustc\_attr\_ir (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 21)
- [#161260](https://github.com/rust-lang/rust/pull/161260) chore: bump to cc@1.4.3 for rustc\_llvm and library (reviewed by @bjorn3; merged Aug 22)
- [#151061](https://github.com/rust-lang/rust/pull/151061) Build rustc and codegen backends with -Zembed-metadata=no (authored by @bjorn3; reviewed by @bjorn3; merged Aug 22)
- [#154992](https://github.com/rust-lang/rust/pull/154992) Error on projection of dyn noncompat type in old trait solver (FCP-approved by @oli-obk; merged Aug 22)
- [#158588](https://github.com/rust-lang/rust/pull/158588) trait\_selection: fix assumptions-on-binders diagnostics (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 22)
- [#161048](https://github.com/rust-lang/rust/pull/161048) Improve the ABI between the panic runtime and libstd (authored by @bjorn3; reviewed by @bjorn3; merged Aug 22)
- [#161401](https://github.com/rust-lang/rust/pull/161401) Remove fields from TypeKind: Bool, Char, Float and Int (authored by @yara-blue; reviewed by @bjorn3, @oli-obk, @yara-blue; bors-approved by @oli-obk; merged Aug 22)
- [#161476](https://github.com/rust-lang/rust/pull/161476) Use bitset for locals\_with\_use\_data (bors-approved by @folkertdev; merged Aug 22)
- [#157949](https://github.com/rust-lang/rust/pull/157949) Allow self in const generics (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 22)
- [#161428](https://github.com/rust-lang/rust/pull/161428) Install cargo tools with locked dependencies (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 22)
- [#161507](https://github.com/rust-lang/rust/pull/161507) Remove useless `!fields.is_empty()` check (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Aug 22)
- [#161211](https://github.com/rust-lang/rust/pull/161211) Optimize `DeepRejectCtxt` (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 22)
- [#157513](https://github.com/rust-lang/rust/pull/157513) Reject non-constructor self types in const-arg tuple-call lowering (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 23)
- [#160914](https://github.com/rust-lang/rust/pull/160914) Derive `GenericTypeVisitable` for `RegionConstraint` \_correctly\_ (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 23)
- [#160949](https://github.com/rust-lang/rust/pull/160949) Add floating point inline ASM support for SPARC (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 23)
- [#161530](https://github.com/rust-lang/rust/pull/161530) Add regression test for gce dependency ICE in non-gce crate (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 23)
- [#161558](https://github.com/rust-lang/rust/pull/161558) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Aug 23)
- [#160229](https://github.com/rust-lang/rust/pull/160229) Extend `dropping_{references,copy_types}` lints to `drop_in_place` (reviewed by @oli-obk; merged Aug 23)
- [#160452](https://github.com/rust-lang/rust/pull/160452) -Ctarget-feature is not unsafe (any more) (bors-approved by @bjorn3; merged Aug 24)
- [#161187](https://github.com/rust-lang/rust/pull/161187) add `Complex<T>` layout tests for straightforward targets (authored by @folkertdev; reviewed by @folkertdev; merged Aug 24)
- [#161592](https://github.com/rust-lang/rust/pull/161592) core: refactor tests/pattern.rs tests (bors-approved by @nia-e; merged Aug 24)
- [#161604](https://github.com/rust-lang/rust/pull/161604) coretests: Add a few tests for backward multibyte predicate (bors-approved by @nia-e; merged Aug 24)
- [#161615](https://github.com/rust-lang/rust/pull/161615) interpret: make validate\_c\_variadic\_compatible\_ty public (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 24)
- [#159940](https://github.com/rust-lang/rust/pull/159940) Eliminate some buggy `unreachable!()`s in `expand_[option_]env()` (authored by @bal-e; merged Aug 24)
- [#160428](https://github.com/rust-lang/rust/pull/160428) Add more context to dyn-compatibility diagnostic for receiver-less associated functions (bors-approved by @khyperia; merged Aug 24)
- [#161653](https://github.com/rust-lang/rust/pull/161653) Add codegen test for Vec::clear lowering to an unconditional store (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 24)
- [#160132](https://github.com/rust-lang/rust/pull/160132) make `pad_i32` of `PassMode::cast` an integer (authored by @folkertdev; reviewed by @bjorn3, @folkertdev; bors-approved by @bjorn3; merged Aug 24)
- [#160705](https://github.com/rust-lang/rust/pull/160705) Remove `From<!> for T` \*reservation\* impl (authored by @WaffleLapkin; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; FCP-approved by @BoxyUwU, @oli-obk; merged Aug 24)
- [#155499](https://github.com/rust-lang/rust/pull/155499) stabilize never type (authored by @WaffleLapkin; reviewed by @JonathanBrouwer, @WaffleLapkin; bors-approved by @JonathanBrouwer; merged Aug 25)
- [#161591](https://github.com/rust-lang/rust/pull/161591) run `classify-runtime-const` test for `f128` (authored by @folkertdev; reviewed by @folkertdev; merged Aug 25)
- [#160533](https://github.com/rust-lang/rust/pull/160533) dirfd dir operations (3/4) (reviewed by @bjorn3; merged Aug 25)
- [#161204](https://github.com/rust-lang/rust/pull/161204) core: Make funnel shifts panic only if overflow checks are enabled (bors-approved by @nia-e; merged Aug 25)
- [#158874](https://github.com/rust-lang/rust/pull/158874) hir\_ty\_lowering: fix anon const type recovery (bors-approved by @BoxyUwU; merged Aug 25)
- [#160871](https://github.com/rust-lang/rust/pull/160871) Remove `#[rustc_reservation_impl]` (authored by @WaffleLapkin; reviewed by @oli-obk; bors-approved by @JonathanBrouwer, @oli-obk; merged Aug 25)
- [#161443](https://github.com/rust-lang/rust/pull/161443) add internal DSL for testing binders (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Aug 25)
- [#161522](https://github.com/rust-lang/rust/pull/161522) test `f16::mul_add` not double-rounding the result (authored by @folkertdev; merged Aug 25)
- [#161617](https://github.com/rust-lang/rust/pull/161617) Add custom allocators to `(try_)map` on `Box`, `Rc`, `Arc` (bors-approved by @nia-e; merged Aug 25)
- [#161631](https://github.com/rust-lang/rust/pull/161631) Add two comments relating to new-solver performance (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 25)
- [#161750](https://github.com/rust-lang/rust/pull/161750) vector ABI check: reword so it makes more sense for non-obviously-vector types (bors-approved by @folkertdev; merged Aug 25)
- [#161328](https://github.com/rust-lang/rust/pull/161328) Enforce even more library clippy lints in CI (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 26)
- [#161684](https://github.com/rust-lang/rust/pull/161684) Replace `Allocator + Clone` with `AllocatorClone` in btree (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 26)
- [#161774](https://github.com/rust-lang/rust/pull/161774) Add codegen test for disjunction fed to unreachable\_unchecked (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 26)
- [#160183](https://github.com/rust-lang/rust/pull/160183) panic\_unwind: Use global\_asm! for IMGREL relocations (reviewed by @bjorn3; merged Aug 26)
- [#157036](https://github.com/rust-lang/rust/pull/157036) lint against repeated repr attributes (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Aug 26)
- [#160007](https://github.com/rust-lang/rust/pull/160007) allow `-Ldependency` search paths for panic runtimes (reviewed by @bjorn3; merged Aug 26)
- [#158370](https://github.com/rust-lang/rust/pull/158370) rewrite never type documentation (authored by @WaffleLapkin; reviewed by @JonathanBrouwer, @WaffleLapkin; bors-approved by @JonathanBrouwer; merged Aug 26)
- [#161447](https://github.com/rust-lang/rust/pull/161447) Construct paramenvs from an iterator (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Aug 26)
- [#161690](https://github.com/rust-lang/rust/pull/161690) Deny \#\[inline\] on EII declarations (bors-approved by @bjorn3; merged Aug 26)
- [#161701](https://github.com/rust-lang/rust/pull/161701) Rename dlltool helper function (bors-approved by @bjorn3; merged Aug 26)
- [#161736](https://github.com/rust-lang/rust/pull/161736) Tidy: show todo reason when lint fails (and fix the lint's tidy allow statement which was weird and broken...) (authored by @jdonszelmann; reviewed by @WaffleLapkin, @jdonszelmann; bors-approved by @WaffleLapkin; merged Aug 27)
- [#161818](https://github.com/rust-lang/rust/pull/161818) Fix long type on diagnostics for conditionally implemented traits (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 27)
- [#161813](https://github.com/rust-lang/rust/pull/161813) Change `is_eligible_for_coverage` from a hook to a query (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 27)
- [#161398](https://github.com/rust-lang/rust/pull/161398) Rename extern "unadjusted" to extern "llvm-intrinsic" (authored by @bjorn3; reviewed by @bjorn3; merged Aug 28)
- [#161859](https://github.com/rust-lang/rust/pull/161859) Do not optimize MIR for comptime ConstFns (reviewed by @khyperia; bors-approved by @khyperia; merged Aug 28)
- [#161862](https://github.com/rust-lang/rust/pull/161862) Put data segment in specified section with link\_section on wasm (authored by @bjorn3; merged Aug 28)
- [#157218](https://github.com/rust-lang/rust/pull/157218) Track items behind `cfg_select` in the same way we do for `cfg` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 28)
- [#159103](https://github.com/rust-lang/rust/pull/159103) fix(reborrow): recursive implementation (reviewed by @oli-obk; bors-approved by @oli-obk; merged Aug 28)
- [#160562](https://github.com/rust-lang/rust/pull/160562) add target feature ABI checks for SPARC (reviewed by @bjorn3; merged Aug 28)
- [#160848](https://github.com/rust-lang/rust/pull/160848) std: avoid aliasing violations when wrapping opaque C types (bors-approved by @nia-e; merged Aug 28)
- [#161421](https://github.com/rust-lang/rust/pull/161421) Include startup crt objects on WASI for more outputs (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 28)
- [#161528](https://github.com/rust-lang/rust/pull/161528) Add regression test to ensure optimal compilation (bors-approved by @khyperia; merged Aug 28)
- [#161666](https://github.com/rust-lang/rust/pull/161666) Print vendor instructions in `x vendor` (bors-approved by @bjorn3; merged Aug 28)
- [#161730](https://github.com/rust-lang/rust/pull/161730) Improve type mismatch annotation for lets with block-wrapped initializers (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 28)
- [#161828](https://github.com/rust-lang/rust/pull/161828) Never type after-stabilization cleanup (authored by @WaffleLapkin; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 28)
- [#161914](https://github.com/rust-lang/rust/pull/161914) Retroactively add relnotes for `bool::{ok_or,ok_or_else}` (1.98.0) (bors-approved by @BoxyUwU; merged Aug 29)
- [#160594](https://github.com/rust-lang/rust/pull/160594) attach global target features to module-level assembly (authored by @folkertdev; reviewed by @folkertdev; merged Aug 29)
- [#161577](https://github.com/rust-lang/rust/pull/161577) implement \[u8\]::split\_ascii\_whitespace (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 29)
- [#161804](https://github.com/rust-lang/rust/pull/161804) Document PartialOrd behavior for Option\<T\> where T: PartialOrd (bors-approved by @nia-e; merged Aug 29)
- [#161858](https://github.com/rust-lang/rust/pull/161858) fix ICE in generic\_const\_parameter\_types with inherents (authored by @khyperia; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Aug 29)
- [#161865](https://github.com/rust-lang/rust/pull/161865) loongarch: support passing `u128`/`i128` to inline assembly (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 29)
- [#161880](https://github.com/rust-lang/rust/pull/161880) fix rustc\_lint\_defs doctest issues (reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; merged Aug 29)
- [#161883](https://github.com/rust-lang/rust/pull/161883) better deal with internal features being injected into doctests (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 29)
- [#159988](https://github.com/rust-lang/rust/pull/159988) On arm, only require fpregs instead of vfp2 to allow s0-s15, s0-s31, and d0-15 register classes (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 29)
- [#160851](https://github.com/rust-lang/rust/pull/160851) Add MSA and `f16` inline ASM support for MIPS (reviewed by @folkertdev; bors-approved by @folkertdev; merged Aug 29)
- [#160941](https://github.com/rust-lang/rust/pull/160941) Enforce safety comments on `alloc` (authored by @nia-e; reviewed by @nia-e; merged Aug 30)
- [#161514](https://github.com/rust-lang/rust/pull/161514) rework handling of doc attributes on macro calls (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 30)
- [#161975](https://github.com/rust-lang/rust/pull/161975) Abort instead of unwinding out of an inconsistent BTreeMap::split\_off (reviewed by @nia-e; bors-approved by @nia-e; merged Aug 30)
- [#161977](https://github.com/rust-lang/rust/pull/161977) update target-cpus test (bors-approved by @JonathanBrouwer; merged Aug 30)
- [#161931](https://github.com/rust-lang/rust/pull/161931) Revert "Add rustc\_test\_entrypoint\_marker" (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Aug 31)
- [#162015](https://github.com/rust-lang/rust/pull/162015) touch up "get attribute" docs. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 31)
- [#162019](https://github.com/rust-lang/rust/pull/162019) remove a couple of redundant clones, thanks clippy (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Aug 31)
- [#160923](https://github.com/rust-lang/rust/pull/160923) Handle multiple action records in EH personality function (reviewed by @bjorn3; bors-approved by @bjorn3; merged Aug 31)
- [#161956](https://github.com/rust-lang/rust/pull/161956) Remove unused `perform_locally_with_next_solver` (bors-approved by @khyperia; merged Aug 31)
- [#162054](https://github.com/rust-lang/rust/pull/162054) Refine InferCtxtInner docs (bors-approved by @BoxyUwU; merged Aug 31)

</details>

<details>
<summary>September: 237 PRs</summary>

- [#160989](https://github.com/rust-lang/rust/pull/160989) Make sin, cos, exp, exp2, log, log2, log10 generic (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Sep 1)
- [#161929](https://github.com/rust-lang/rust/pull/161929) explicitly track inherent const generic args kind (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 1)
- [#162051](https://github.com/rust-lang/rust/pull/162051) `rustc_feature` cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 1)
- [#162055](https://github.com/rust-lang/rust/pull/162055) remove `_{style}` recovery for diagnostic structs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 1)
- [#162075](https://github.com/rust-lang/rust/pull/162075) Move track\_caller on closures gating to attribute parsing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 1)
- [#162097](https://github.com/rust-lang/rust/pull/162097) Deduplicate `InstrumentFnAttr` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 1)
- [#162115](https://github.com/rust-lang/rust/pull/162115) fix typo in feature documentation (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 1)
- [#137720](https://github.com/rust-lang/rust/pull/137720) support `#[target_feature(enable = ...)]` on `#[naked]` functions (authored by @folkertdev; reviewed by @bjorn3, @folkertdev; merged Sep 1)
- [#159628](https://github.com/rust-lang/rust/pull/159628) CI experiments (reviewed by @bjorn3; merged Sep 1)
- [#160534](https://github.com/rust-lang/rust/pull/160534) stabilize smart pointer map functions (bors-approved by @nia-e; merged Sep 1)
- [#161971](https://github.com/rust-lang/rust/pull/161971) Remove -Zsaturating-float-casts flag (reviewed by @bjorn3; merged Sep 2)
- [#162071](https://github.com/rust-lang/rust/pull/162071) Fix ICE of getting item name from RPITIT (reviewed by @BoxyUwU; merged Sep 2)
- [#162086](https://github.com/rust-lang/rust/pull/162086) Remove `gate_check` from `AttributeStability::Unstable` (authored by @JonathanBrouwer; merged Sep 2)
- [#162110](https://github.com/rust-lang/rust/pull/162110) make it clear that Range cannot represent arbitrary ranges (bors-approved by @nia-e; merged Sep 2)
- [#162119](https://github.com/rust-lang/rust/pull/162119) compiler-builtins subtree update (bors-approved by @folkertdev; merged Sep 2)
- [#161306](https://github.com/rust-lang/rust/pull/161306) abby: always store nextgen region constraints in canonical form (authored by @BoxyUwU; reviewed by @BoxyUwU, @khyperia; bors-approved by @khyperia; merged Sep 3)
- [#162162](https://github.com/rust-lang/rust/pull/162162) Don't special-case `!` in stability checks anymore (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Sep 3)
- [#162168](https://github.com/rust-lang/rust/pull/162168) fix ICE in project\_goals/inherent (authored by @khyperia; bors-approved by @BoxyUwU; merged Sep 3)
- [#162171](https://github.com/rust-lang/rust/pull/162171) Explain LoongArch f16 NaN-boxing in inline asm (bors-approved by @folkertdev; merged Sep 3)
- [#161135](https://github.com/rust-lang/rust/pull/161135) Add `f16` and `f128` inline ASM support for PowerPC (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 3)
- [#161694](https://github.com/rust-lang/rust/pull/161694) add `Complex` ABI run-make test (authored by @folkertdev; merged Sep 3)
- [#162044](https://github.com/rust-lang/rust/pull/162044) coverage: Resolve spans to file-coordinates in a separate step (bors-approved by @folkertdev; merged Sep 3)
- [#162151](https://github.com/rust-lang/rust/pull/162151) Test itanium mangling of `f16` and `f128` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 3)
- [#162152](https://github.com/rust-lang/rust/pull/162152) Revert "retrieve supported GCC targets from the sysroot" (authored by @folkertdev; merged Sep 3)
- [#162187](https://github.com/rust-lang/rust/pull/162187) Rename `thir::ExprKind::Use` to `ValueExpr` (bors-approved by @BoxyUwU; merged Sep 3)
- [#161893](https://github.com/rust-lang/rust/pull/161893) Add custom allocator support to `(try_)map` on `UniqueArc` and `UniqueRc` (reviewed by @nia-e; bors-approved by @nia-e; merged Sep 4)
- [#162173](https://github.com/rust-lang/rust/pull/162173) fix supposedly unreachable `bug!` being reachable (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 4)
- [#161227](https://github.com/rust-lang/rust/pull/161227) implement `Add` and `Sub` for `Complex` (authored by @folkertdev; reviewed by @folkertdev; bors-approved by @nia-e; merged Sep 4)
- [#160660](https://github.com/rust-lang/rust/pull/160660) c-variadic: use `emit_ptr_va_arg` for `va_arg` on `sparc` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 4)
- [#162174](https://github.com/rust-lang/rust/pull/162174) Update internal docs & tests to use `!` rather than `Infallible` in relation to `Try` (reviewed by @WaffleLapkin; merged Sep 4)
- [#161394](https://github.com/rust-lang/rust/pull/161394) fix `is_homogeneous_aggregate`: use unit size, not total size  (authored by @folkertdev; reviewed by @folkertdev; merged Sep 5)
- [#162179](https://github.com/rust-lang/rust/pull/162179) type system const items via direct rhs (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 5)
- [#162255](https://github.com/rust-lang/rust/pull/162255) let people change rustc-dev-guide in-tree (bors-approved by @BoxyUwU; merged Sep 5)
- [#162262](https://github.com/rust-lang/rust/pull/162262) Avoid manually instantiating some binders in error reporting with `-Znext-solver` (bors-approved by @BoxyUwU; merged Sep 5)
- [#162285](https://github.com/rust-lang/rust/pull/162285) box: fixup map/try\_map deallocate calls (authored by @nia-e; merged Sep 5)
- [#162286](https://github.com/rust-lang/rust/pull/162286) string: don't unwind prematurely (authored by @nia-e; reviewed by @nia-e; merged Sep 5)
- [#162289](https://github.com/rust-lang/rust/pull/162289) alloc: a bunch of safety comments (authored by @nia-e; merged Sep 5)
- [#162290](https://github.com/rust-lang/rust/pull/162290) abby test DSL: AliasTyOutlivesViaEnv (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 5)
- [#160745](https://github.com/rust-lang/rust/pull/160745) make closures act like MaybeDangling (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Sep 5)
- [#161263](https://github.com/rust-lang/rust/pull/161263) break rustc\_expand-rustc\_middle dependency (reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; merged Sep 5)
- [#162341](https://github.com/rust-lang/rust/pull/162341) add regression test for packus\_epi16 issue (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 7)
- [#162383](https://github.com/rust-lang/rust/pull/162383) Add a hint for using `nolimit` to the limiting error message (authored by @JonathanBrouwer; merged Sep 7)
- [#161697](https://github.com/rust-lang/rust/pull/161697) make `Complex` ABI-compatible on sparc64 and powerpc64 (authored by @folkertdev; reviewed by @folkertdev; merged Sep 7)
- [#162367](https://github.com/rust-lang/rust/pull/162367) Use `reason` for tracked item diagnostics from `cfg_select!` (authored by @JonathanBrouwer; merged Sep 7)
- [#162294](https://github.com/rust-lang/rust/pull/162294) Reflection refactor ptrs (authored by @yara-blue; reviewed by @oli-obk, @yara-blue; bors-approved by @oli-obk; merged Sep 7)
- [#162354](https://github.com/rust-lang/rust/pull/162354) Make comptime functions ineligible for coverage (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 7)
- [#162379](https://github.com/rust-lang/rust/pull/162379) add test ensuring we refuse to const-eval the body of a rustc\_do\_not\_const\_check function (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 7)
- [#162386](https://github.com/rust-lang/rust/pull/162386) Add a regression test for trailing attributes in doctests (authored by @JonathanBrouwer; merged Sep 7)
- [#161896](https://github.com/rust-lang/rust/pull/161896) Remove fields from TypeKind: Array, Slice (authored by @yara-blue; reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 8)
- [#161806](https://github.com/rust-lang/rust/pull/161806) Add tests and docs for `#[derive(GenericTypeVisitable)]` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 8)
- [#161912](https://github.com/rust-lang/rust/pull/161912) run `extern "tail"` with `byval` argument test (authored by @folkertdev; reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Sep 8)
- [#162465](https://github.com/rust-lang/rust/pull/162465) Fix my duplicate thanks entry (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 8)
- [#162461](https://github.com/rust-lang/rust/pull/162461) limit the api of `fold_predicate` and `visit_predicate` (authored by @jdonszelmann; reviewed by @BoxyUwU, @jdonszelmann; bors-approved by @BoxyUwU; merged Sep 8)
- [#162475](https://github.com/rust-lang/rust/pull/162475) Fix unsoundness bug on next trait solver for dyn const generics placeholder (bors-approved by @BoxyUwU; merged Sep 8)
- [#161423](https://github.com/rust-lang/rust/pull/161423) trait\_selection: Keep type-op region constraints in borrowck (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 8)
- [#162238](https://github.com/rust-lang/rust/pull/162238) trait solver: Include implied outlives assumptions (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 9)
- [#162473](https://github.com/rust-lang/rust/pull/162473) Small `x perf` improvements (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 9)
- [#162495](https://github.com/rust-lang/rust/pull/162495) Reserve items in `Extend` implementations (authored by @JonathanBrouwer; merged Sep 9)
- [#162500](https://github.com/rust-lang/rust/pull/162500) Move the `expect-item-after-attribute.rs` test to the correct directory (authored by @JonathanBrouwer; merged Sep 9)
- [#160219](https://github.com/rust-lang/rust/pull/160219) Implement `Thread::os_id` (reviewed by @nia-e; bors-approved by @nia-e; merged Sep 9)
- [#162489](https://github.com/rust-lang/rust/pull/162489) Clean up on upvar\_tys (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 9)
- [#162494](https://github.com/rust-lang/rust/pull/162494) Ignore `self-in-const-generics` test for parallel frontend (authored by @JonathanBrouwer; merged Sep 9)
- [#162528](https://github.com/rust-lang/rust/pull/162528) Add a mention to docs about promoting and demoting platform support (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 9)
- [#161734](https://github.com/rust-lang/rust/pull/161734) miri: enforce proper types for c-variadic arguments in shims (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 9)
- [#161821](https://github.com/rust-lang/rust/pull/161821) Add missing option to `-Zself-profile-event` help message as well as information about what the default options are (reviewed by @tiif; bors-approved by @tiif; merged Sep 9)
- [#162453](https://github.com/rust-lang/rust/pull/162453) Minimize `DiagCtxt` methods (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 9)
- [#162470](https://github.com/rust-lang/rust/pull/162470) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Sep 9)
- [#160651](https://github.com/rust-lang/rust/pull/160651) mir: validate `Move` call arguments are locals or box derefs (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Sep 10)
- [#161946](https://github.com/rust-lang/rust/pull/161946) Generalise (most) impls on `Box` (authored by @nia-e; merged Sep 10)
- [#162521](https://github.com/rust-lang/rust/pull/162521) Don't explicitly specify `OnDuplicate::Error` as it is the default (authored by @JonathanBrouwer; bors-approved by @khyperia; merged Sep 10)
- [#162523](https://github.com/rust-lang/rust/pull/162523) Revert "trait\_selection: Keep type-op region constraints in borrowck" (bors-approved by @BoxyUwU; merged Sep 10)
- [#162122](https://github.com/rust-lang/rust/pull/162122) Put manual calls of Enzyme intrinsics behind a feature gate (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 10)
- [#162553](https://github.com/rust-lang/rust/pull/162553) Revert "Skip rustc book on i686" (authored by @JonathanBrouwer; merged Sep 10)
- [#162057](https://github.com/rust-lang/rust/pull/162057) Some cleanups around fatal errors and delayed bugs (authored by @bjorn3; reviewed by @bjorn3; merged Sep 10)
- [#162534](https://github.com/rust-lang/rust/pull/162534) Fix run-make/prune-link-args to work with MinGW (bors-approved by @oli-obk; merged Sep 10)
- [#162554](https://github.com/rust-lang/rust/pull/162554) Attemped fix for home dir problem on `dist-aarch64-llvm-mingw` (authored by @JonathanBrouwer; merged Sep 10)
- [#162581](https://github.com/rust-lang/rust/pull/162581) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Sep 10)
- [#162531](https://github.com/rust-lang/rust/pull/162531) fix perf regression from abby canonical form (authored by @khyperia; bors-approved by @BoxyUwU; merged Sep 10)
- [#161334](https://github.com/rust-lang/rust/pull/161334) Fix soundness issues in std::sys::pal::sgx::waitqueue::unsafe\_list (reviewed by @nia-e; bors-approved by @nia-e; merged Sep 11)
- [#162542](https://github.com/rust-lang/rust/pull/162542) Gate ELF code in metadata.rs for ELF only (bors-approved by @khyperia; merged Sep 11)
- [#162514](https://github.com/rust-lang/rust/pull/162514) Simplify diagnostic levels (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 11)
- [#154373](https://github.com/rust-lang/rust/pull/154373) Skip linting unused braces for FunctionArg and MethodArg context for 2024 later  (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 11)
- [#160023](https://github.com/rust-lang/rust/pull/160023) Refactor the way cg\_ssa handles indirect returns (returns via `sret`) — Take 2 (reviewed by @bjorn3; merged Sep 11)
- [#160860](https://github.com/rust-lang/rust/pull/160860) Implement arbitrary casts in custom mir (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 11)
- [#161482](https://github.com/rust-lang/rust/pull/161482) Use attribute parser for `#[non_exhaustive]` attribute check (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 11)
- [#162099](https://github.com/rust-lang/rust/pull/162099) small refactor of doc attribute arguments warnings (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 11)
- [#162541](https://github.com/rust-lang/rust/pull/162541) split `macroless_generic_const_args` in two (authored by @BoxyUwU; reviewed by @BoxyUwU; bors-approved by @khyperia; merged Sep 11)
- [#162549](https://github.com/rust-lang/rust/pull/162549) The fuchsia team maintains `riscv64gc-unknown-fuchsia` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 11)
- [#162577](https://github.com/rust-lang/rust/pull/162577) Fix `i686-pc-windows-msvc` platform support docs and target spec metadata (reviewed by @khyperia; bors-approved by @khyperia; merged Sep 11)
- [#162126](https://github.com/rust-lang/rust/pull/162126) Rename various resolving functions for consistency, and document them (authored by @jdonszelmann; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 11)
- [#162517](https://github.com/rust-lang/rust/pull/162517) yeet `type const` (authored by @khyperia; reviewed by @BoxyUwU, @JonathanBrouwer, @khyperia; bors-approved by @BoxyUwU; merged Sep 12)
- [#162641](https://github.com/rust-lang/rust/pull/162641) Remove unused arguments of functions (authored by @JonathanBrouwer; bors-approved by @BoxyUwU; merged Sep 12)
- [#161520](https://github.com/rust-lang/rust/pull/161520) Stabilize `core::mem::DropGuard` (bors-approved by @nia-e; merged Sep 13)
- [#162717](https://github.com/rust-lang/rust/pull/162717) prevent ICE from `derive` on `repr(packed)` enum (bors-approved by @folkertdev; merged Sep 14)
- [#162240](https://github.com/rust-lang/rust/pull/162240) Garbage-collect old incremental compilation sessions (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 14)
- [#162610](https://github.com/rust-lang/rust/pull/162610) fix tailcall indirect return (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 14)
- [#162630](https://github.com/rust-lang/rust/pull/162630) Simplify the `G` in `Diag<'a, G>` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 14)
- [#162634](https://github.com/rust-lang/rust/pull/162634) Implement semantic analysis for named `Fn` trait params (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @folkertdev; bors-approved by @folkertdev; merged Sep 14)
- [#162762](https://github.com/rust-lang/rust/pull/162762) Subtree sync for rustc\_codegen\_cranelift (authored by @bjorn3; bors-approved by @bjorn3; merged Sep 14)
- [#162409](https://github.com/rust-lang/rust/pull/162409) Fix gap in const stability checks around intrinsics (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 14)
- [#162654](https://github.com/rust-lang/rust/pull/162654) Improve Armv7-R documentation (bors-approved by @khyperia; merged Sep 15)
- [#162463](https://github.com/rust-lang/rust/pull/162463) Fix ICE in GVN that interns allocation containing provenance (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 15)
- [#162806](https://github.com/rust-lang/rust/pull/162806) wasm: correctly implement `union` trivial aggregates (authored by @folkertdev; merged Sep 15)
- [#161873](https://github.com/rust-lang/rust/pull/161873) move bug and span\_bug macros to rustc\_span (reviewed by @bjorn3, @tiif; bors-approved by @tiif; merged Sep 16)
- [#162584](https://github.com/rust-lang/rust/pull/162584) Use File::\*lock\*() in rustc\_data\_structures::flock when possible (authored by @bjorn3; reviewed by @bjorn3; merged Sep 16)
- [#162813](https://github.com/rust-lang/rust/pull/162813) Pre lint port cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 16)
- [#161432](https://github.com/rust-lang/rust/pull/161432) Improve `Session`/`CodegenBackend` construction (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 16)
- [#156216](https://github.com/rust-lang/rust/pull/156216) implement const Iterator for Range (reviewed by @oli-obk; merged Sep 16)
- [#159359](https://github.com/rust-lang/rust/pull/159359) \[rustc\_public\] Enhance PassMode API (reviewed by @bjorn3; merged Sep 16)
- [#162769](https://github.com/rust-lang/rust/pull/162769) Yeet the `DeepRegionResolver` (earlier called `OpportunisticRegionResolver`) (authored by @jdonszelmann; merged Sep 16)
- [#162826](https://github.com/rust-lang/rust/pull/162826) wasm: fix ABI for enums with integer layout and ZST fields (authored by @folkertdev; reviewed by @bjorn3; merged Sep 16)
- [#160697](https://github.com/rust-lang/rust/pull/160697) rustc: Tweak the effect of `--jobs` on frontend parallelism (bors-approved by @bjorn3; merged Sep 16)
- [#161596](https://github.com/rust-lang/rust/pull/161596) coretests: Add more pattern tests. (bors-approved by @nia-e; merged Sep 17)
- [#162312](https://github.com/rust-lang/rust/pull/162312) core: Rewrite docs for try\_as\_dyn (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 17)
- [#162760](https://github.com/rust-lang/rust/pull/162760) yeet alias new\_from\_def\_id (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 17)
- [#162785](https://github.com/rust-lang/rust/pull/162785) Avoid creating overlapping assignments in MatchBranchSimplification (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 17)
- [#162796](https://github.com/rust-lang/rust/pull/162796) libtest: do not early exit from test runners (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 17)
- [#162842](https://github.com/rust-lang/rust/pull/162842) reintroduce check RibKind::ConstParamTy did in direct consts (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 17)
- [#162845](https://github.com/rust-lang/rust/pull/162845) mgca: fix issue with mismatched array valtree/valtree tys (authored by @khyperia; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 17)
- [#162865](https://github.com/rust-lang/rust/pull/162865) Complex conjugate, negation and default (authored by @folkertdev; bors-approved by @nia-e; merged Sep 17)
- [#162874](https://github.com/rust-lang/rust/pull/162874) Add support for `annotate_snippets::snippet::AnnotationKind::Visible` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 17)
- [#162909](https://github.com/rust-lang/rust/pull/162909) Destabilize `VaArgSafe` (reviewed by @folkertdev; merged Sep 18)
- [#161987](https://github.com/rust-lang/rust/pull/161987) fix `is_single_fp_element` for `s390x` and `x86` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 18)
- [#162366](https://github.com/rust-lang/rust/pull/162366) Replace hard linked `metadata.rmeta` with a copy when finalizing the incremental compilation session dir fails (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 18)
- [#162602](https://github.com/rust-lang/rust/pull/162602) Ensure concurrent rustc instances in the same process correctly lock the session dir (authored by @bjorn3; reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Sep 18)
- [#162606](https://github.com/rust-lang/rust/pull/162606) c-b: Export `fmaf16` now that we have an implementation (bors-approved by @folkertdev; merged Sep 18)
- [#162899](https://github.com/rust-lang/rust/pull/162899) Error on invalid placements of the `cfi_encoding` attribute. (bors-approved by @JonathanBrouwer; merged Sep 18)
- [#161583](https://github.com/rust-lang/rust/pull/161583) x86: on targets that requires SSE, use those registers for ABI (reviewed by @bjorn3; merged Sep 18)
- [#162905](https://github.com/rust-lang/rust/pull/162905) c-variadic: add checks for windows i686 (authored by @folkertdev; reviewed by @folkertdev; merged Sep 19)
- [#160401](https://github.com/rust-lang/rust/pull/160401) sparc: make ABI consistent with clang (authored by @folkertdev; reviewed by @folkertdev; merged Sep 19)
- [#161005](https://github.com/rust-lang/rust/pull/161005) fix: unfulfilled nested dead code lint (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 19)
- [#162661](https://github.com/rust-lang/rust/pull/162661) simplify `Target::GenericParam` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 19)
- [#162666](https://github.com/rust-lang/rust/pull/162666) Tidy footnote in `platform-support.md` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 19)
- [#162715](https://github.com/rust-lang/rust/pull/162715) don't calculate dtors if the self ty has impossible bounds (bors-approved by @oli-obk; merged Sep 19)
- [#162740](https://github.com/rust-lang/rust/pull/162740) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Sep 19)
- [#162960](https://github.com/rust-lang/rust/pull/162960) Guard types with unstable `Allocator` params ahead of partial stabilization (reviewed by @nia-e; merged Sep 19)
- [#161424](https://github.com/rust-lang/rust/pull/161424) implement `VaArgSafe` for `f128` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 19)
- [#162733](https://github.com/rust-lang/rust/pull/162733) Add useful APIs to `Unique(Arc|Rc)` (bors-approved by @nia-e; merged Sep 19)
- [#162797](https://github.com/rust-lang/rust/pull/162797) yeet AliasConstKind::opt\_def\_id (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 19)
- [#162979](https://github.com/rust-lang/rust/pull/162979) mark `f128` as reliable on `powerpc64` with `+vsx` (authored by @folkertdev; merged Sep 19)
- [#162985](https://github.com/rust-lang/rust/pull/162985) Error on invalid placements for unstable attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 19)
- [#162956](https://github.com/rust-lang/rust/pull/162956) Add missing `#[repr(C)]` in UI, codegen and assembly tests (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 19)
- [#162705](https://github.com/rust-lang/rust/pull/162705) Trigger "C array" parse error recovery in far fewer cases (bors-approved by @JonathanBrouwer; merged Sep 20)
- [#163006](https://github.com/rust-lang/rust/pull/163006) Use `end_point` for trailing brace in `let...else` diagnostics (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 20)
- [#162098](https://github.com/rust-lang/rust/pull/162098) Tweak `Infallible` docs (reviewed by @WaffleLapkin; merged Sep 21)
- [#163015](https://github.com/rust-lang/rust/pull/163015) add `minicore::ffi::VaList` (authored by @folkertdev; merged Sep 21)
- [#163021](https://github.com/rust-lang/rust/pull/163021) `va_arg`: pass in `TyAndLayout` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 21)
- [#163046](https://github.com/rust-lang/rust/pull/163046) Use verbose suggestion for `const _` (bors-approved by @folkertdev; merged Sep 21)
- [#163050](https://github.com/rust-lang/rust/pull/163050) Use verbose suggestion for similarly named label suggestion (bors-approved by @folkertdev; merged Sep 21)
- [#163052](https://github.com/rust-lang/rust/pull/163052) Use verbose suggestion for wrong primitive type names (bors-approved by @folkertdev; merged Sep 21)
- [#163055](https://github.com/rust-lang/rust/pull/163055) Use the full path of `bug_impl` to avoid bogus errors in rust-analyzer (bors-approved by @khyperia; merged Sep 21)
- [#163066](https://github.com/rust-lang/rust/pull/163066) don't mark `f128` as reliable on AIX (authored by @folkertdev; merged Sep 21)
- [#162939](https://github.com/rust-lang/rust/pull/162939) Declare multi-kind constants for MacroKinds (bors-approved by @khyperia; merged Sep 21)
- [#162952](https://github.com/rust-lang/rust/pull/162952) Depend on lockfiles to prevent GC of the current session (authored by @bjorn3; bors-approved by @khyperia; merged Sep 21)
- [#163062](https://github.com/rust-lang/rust/pull/163062) Use x30 register name with LLVM 23+ (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 21)
- [#163075](https://github.com/rust-lang/rust/pull/163075) Fix ArgAttributes mismatches in ABI UI tests for LoongArch64 and RiscV64 (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 21)
- [#163079](https://github.com/rust-lang/rust/pull/163079) enable `f128` from `u64`/`i64` test (authored by @folkertdev; merged Sep 21)
- [#160679](https://github.com/rust-lang/rust/pull/160679) Staticlib rename internal symbols: add COFF support (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 21)
- [#160859](https://github.com/rust-lang/rust/pull/160859) `core::num::f16b` Rust's 16bit Brain Float (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Sep 21)
- [#163057](https://github.com/rust-lang/rust/pull/163057) Use span context for enclosing item(s) of unmet bound (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 21)
- [#163070](https://github.com/rust-lang/rust/pull/163070) label the path segment that is not an associated item of the trait (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 21)
- [#163083](https://github.com/rust-lang/rust/pull/163083) Remove `G` generic param from `Diag<'_, G>` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 21)
- [#163108](https://github.com/rust-lang/rust/pull/163108) remove old solver use of `SolverRelating` (bors-approved by @oli-obk; merged Sep 21)
- [#163054](https://github.com/rust-lang/rust/pull/163054) Use verbose suggestion for method written as function (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 21)
- [#163051](https://github.com/rust-lang/rust/pull/163051) Make CovariantUnsafeCell actually covariant (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Sep 22)
- [#162998](https://github.com/rust-lang/rust/pull/162998) Avoid generating overlapping assignments in DSE (bors-approved by @oli-obk; merged Sep 22)
- [#163102](https://github.com/rust-lang/rust/pull/163102) remove unnecessary restriction with next-solver (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 22)
- [#163106](https://github.com/rust-lang/rust/pull/163106) emit the constant pattern note for raw identifier bindings (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 22)
- [#163118](https://github.com/rust-lang/rust/pull/163118) add `feature(field_projections)` fixme (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 22)
- [#163148](https://github.com/rust-lang/rust/pull/163148) Clean up diagnostic hashing (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 22)
- [#147876](https://github.com/rust-lang/rust/pull/147876) Check tainted\_by\_error in LateLint (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 22)
- [#147790](https://github.com/rust-lang/rust/pull/147790) constify comparison traits on sliced types (reviewed by @oli-obk; merged Sep 22)
- [#163159](https://github.com/rust-lang/rust/pull/163159) treat inductive cycles as ambig (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 23)
- [#161667](https://github.com/rust-lang/rust/pull/161667) Add `f16` inline ASM support for `nvptx64-nvidia-cuda` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 23)
- [#163097](https://github.com/rust-lang/rust/pull/163097) OpenBSD/sparc64 has switched from GCC to Clang (bors-approved by @folkertdev; merged Sep 23)
- [#163126](https://github.com/rust-lang/rust/pull/163126) Skip redundant storage-conflict updates during coroutine layout (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 23)
- [#163170](https://github.com/rust-lang/rust/pull/163170) Update deprecated rustc\_hir imports (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 23)
- [#163171](https://github.com/rust-lang/rust/pull/163171) Make it clear what the alignment needs to be for `deallocate` (bors-approved by @nia-e; merged Sep 23)
- [#156882](https://github.com/rust-lang/rust/pull/156882) alloc: stabilise `Allocator` (authored by @nia-e; reviewed by @nia-e; merged Sep 23)
- [#162177](https://github.com/rust-lang/rust/pull/162177) Properly implement the gpu-kernel ABI for amdgpu (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 23)
- [#162702](https://github.com/rust-lang/rust/pull/162702) regression test for unconstrained const args (bors-approved by @BoxyUwU; merged Sep 23)
- [#163179](https://github.com/rust-lang/rust/pull/163179) Cleanup offload build steps (bors-approved by @bjorn3; merged Sep 23)
- [#163194](https://github.com/rust-lang/rust/pull/163194) Remove unused `StashKey::UnderscoreForArrayLengths` (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 23)
- [#163198](https://github.com/rust-lang/rust/pull/163198) rename direct\_const\_arg! to gca! (authored by @khyperia; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 23)
- [#163205](https://github.com/rust-lang/rust/pull/163205) Remove `suggestion_for_allocator_api` (reviewed by @nia-e; merged Sep 23)
- [#161988](https://github.com/rust-lang/rust/pull/161988) trait solver: Handle reflexive region constraints (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 24)
- [#163181](https://github.com/rust-lang/rust/pull/163181) revert \#162715 due to \#163149 (bors-approved by @oli-obk; merged Sep 24)
- [#163207](https://github.com/rust-lang/rust/pull/163207) Update deprecated rustc\_hir imports 2 (bors-approved by @BoxyUwU; merged Sep 24)
- [#163188](https://github.com/rust-lang/rust/pull/163188) Adjust for Arm64EC name mangling when checking for exported symbols (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 24)
- [#163214](https://github.com/rust-lang/rust/pull/163214) revert r14 register names for arm (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 24)
- [#163096](https://github.com/rust-lang/rust/pull/163096) Don't suggest `std::` rustfix paths in `#![no_std]` crates (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 24)
- [#159287](https://github.com/rust-lang/rust/pull/159287) Build a new incr comp session dir from scratch every time (authored by @bjorn3; reviewed by @bjorn3; merged Sep 24)
- [#162937](https://github.com/rust-lang/rust/pull/162937) do generic\_const\_args Const::Ty hack only on projection consts (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Sep 24)
- [#163218](https://github.com/rust-lang/rust/pull/163218) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Sep 24)
- [#163222](https://github.com/rust-lang/rust/pull/163222) Enable EII tests for cg\_gcc (bors-approved by @BoxyUwU; merged Sep 24)
- [#163238](https://github.com/rust-lang/rust/pull/163238) Fix incorrect use of await in parser suggestion (bors-approved by @khyperia; merged Sep 24)
- [#161349](https://github.com/rust-lang/rust/pull/161349) Unflatten `use` statements in HIR (authored by @oli-obk; reviewed by @oli-obk; merged Sep 25)
- [#163025](https://github.com/rust-lang/rust/pull/163025) make `Complex` ABI GCC-compatible on sparc (authored by @folkertdev; reviewed by @folkertdev; merged Sep 25)
- [#163076](https://github.com/rust-lang/rust/pull/163076) powerpc64: don't pass unions in FPRs on ELFv1 (reviewed by @folkertdev; bors-approved by @folkertdev; merged Sep 25)
- [#163037](https://github.com/rust-lang/rust/pull/163037) fix and test `va_arg` on `f128` on `x86` (authored by @folkertdev; merged Sep 25)
- [#163255](https://github.com/rust-lang/rust/pull/163255) Check the entire library and cg\_clif workspaces for permitted deps in tidy (authored by @bjorn3; reviewed by @bjorn3; merged Sep 25)
- [#163130](https://github.com/rust-lang/rust/pull/163130) Fix provisional cache invalidation in the old trait solver (ran into probing ICE issue) (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 25)
- [#163302](https://github.com/rust-lang/rust/pull/163302) Use get to avoid ICE on unresolved imports (bors-approved by @oli-obk; merged Sep 25)
- [#163308](https://github.com/rust-lang/rust/pull/163308) ty::CoroutineClosure is more a closure than a coroutine (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 25)
- [#163306](https://github.com/rust-lang/rust/pull/163306) rename GCA features (authored by @khyperia; reviewed by @khyperia; bors-approved by @BoxyUwU; merged Sep 25)
- [#154724](https://github.com/rust-lang/rust/pull/154724) Computing crate\_hash from metadata encoding instead of HIR (implements \#94878)  (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Sep 26)
- [#163274](https://github.com/rust-lang/rust/pull/163274) Support -Z merge-functions with gcc and add stack-protector asm tests (reviewed by @bjorn3; merged Sep 26)
- [#163290](https://github.com/rust-lang/rust/pull/163290) Merge `ForceWarning`/`Allow`/`Expect` into `Warning` (reviewed by @oli-obk; merged Sep 26)
- [#162672](https://github.com/rust-lang/rust/pull/162672) Remove some code duplication in coerce\_shared.rs (bors-approved by @tiif; merged Sep 27)
- [#163394](https://github.com/rust-lang/rust/pull/163394) Use StaticAllocator in more places (bors-approved by @nia-e; merged Sep 27)
- [#163250](https://github.com/rust-lang/rust/pull/163250) Remove rustc\_hir's attribute re-exports (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 27)
- [#162536](https://github.com/rust-lang/rust/pull/162536) Implement Default for NumBuffer (reviewed by @nia-e; merged Sep 28)
- [#163307](https://github.com/rust-lang/rust/pull/163307) Less `SpanData` in diagnostics (reviewed by @bjorn3; bors-approved by @bjorn3; merged Sep 28)
- [#163413](https://github.com/rust-lang/rust/pull/163413) mailmap: add Matilde Morrone (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 28)
- [#163418](https://github.com/rust-lang/rust/pull/163418) Tweak "expected/found" indentation for runtime symbols (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 28)
- [#163209](https://github.com/rust-lang/rust/pull/163209) x perf takes database path (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Sep 28)
- [#162373](https://github.com/rust-lang/rust/pull/162373) Move the foreign module \#\[link\] ABI check to attribute parsing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 28)
- [#162829](https://github.com/rust-lang/rust/pull/162829) regression test for inherent associated const ICE (bors-approved by @folkertdev; merged Sep 28)
- [#162935](https://github.com/rust-lang/rust/pull/162935) Yeet `propagate_ambiguity` (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 28)
- [#163289](https://github.com/rust-lang/rust/pull/163289) Ensure llvm worker threads have sufficient stack space (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Sep 28)
- [#163303](https://github.com/rust-lang/rust/pull/163303) Remove `PartialOrd`/`Ord` impls for `Span`/`SpanData` (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Sep 28)
- [#162683](https://github.com/rust-lang/rust/pull/162683) Use attribute parser for `#[inline()]` attribute check (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Sep 28)
- [#163009](https://github.com/rust-lang/rust/pull/163009) dont store arbitrary parsed attributes in thir (reviewed by @JonathanBrouwer; merged Sep 28)
- [#163429](https://github.com/rust-lang/rust/pull/163429) lint on `Ident::from_str_and_span` taking a string literal (bors-approved by @folkertdev; merged Sep 28)
- [#163431](https://github.com/rust-lang/rust/pull/163431) Allow `#[repr(simd)]` with `f16b` (reviewed by @folkertdev; merged Sep 28)
- [#129036](https://github.com/rust-lang/rust/pull/129036) Additional NonZero conversions (bors-approved by @nia-e; merged Sep 29)
- [#161015](https://github.com/rust-lang/rust/pull/161015) Stabilize `funnel_shifts` (including `const`) (bors-approved by @nia-e; merged Sep 29)
- [#161712](https://github.com/rust-lang/rust/pull/161712) Stabilize `Result::into_{ok,err}` (bors-approved by @nia-e; merged Sep 29)
- [#162493](https://github.com/rust-lang/rust/pull/162493) Add support for -Zsanitizer-cfi-minimal-runtime (reviewed by @bjorn3; merged Sep 29)
- [#163427](https://github.com/rust-lang/rust/pull/163427) implement \#!\[feature(gca\_adts)\] (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; merged Sep 29)
- [#162832](https://github.com/rust-lang/rust/pull/162832) add `Div` and `Mul` for `Complex<{float}>` (authored by @folkertdev; reviewed by @folkertdev; merged Sep 29)
- [#163200](https://github.com/rust-lang/rust/pull/163200) make `RustaceansAreAwesome` satisfy trait bounds (bors-approved by @oli-obk; merged Sep 29)
- [#163450](https://github.com/rust-lang/rust/pull/163450) Force the correct type variable to never for method resolution on an adjusted never type (authored by @JonathanBrouwer; merged Sep 29)
- [#163471](https://github.com/rust-lang/rust/pull/163471) do not suggest capturing `'_` twice in `use<...>` for E0700 (reviewed by @oli-obk; bors-approved by @oli-obk; merged Sep 30)
- [#158936](https://github.com/rust-lang/rust/pull/158936) Add `std::fs::{Home|Media}Dirs` (reviewed by @JonathanBrouwer; merged Sep 30)
- [#163412](https://github.com/rust-lang/rust/pull/163412) Apply LTO to Cranelift and GCC codegen backends (bors-approved by @bjorn3; merged Sep 30)
- [#163435](https://github.com/rust-lang/rust/pull/163435) add relnotes 1.99.0 (authored by @BoxyUwU; reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Sep 30)

</details>
