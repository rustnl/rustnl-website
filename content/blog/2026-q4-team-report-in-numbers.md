+++
title = "Rust Maintainers Team in numbers: merged PRs in Q4 2026"
date = 2026-12-22
authors = ["Erik Jonkers"]
draft = false # drafts are only rendered with `zola serve --drafts`

[taxonomies]
tags = ["team update"]

[extra]
# image = "/images/blog/example.png"  # Optional share image (og:image).
+++

In Q4 2026, members of RustNL's [Rust Maintainers Team](https://rustnl.org/maintainers/) were either the author or a reviewer of **32% of all merged PRs** on rust-lang/rust.

<!-- more -->

If we give more weight to larger PRs (by number of lines changed or number of comments), we get an average of **roughly 39% of weighted PRs**.

*Please note that these statistics only cover pull requests on rust-lang/rust. They don't capture contributions in other repositories, or important work such as mentoring contributors.*

### Team updates

In Q4 we welcomed [JonathanBrouwer](https://github.com/JonathanBrouwer) as a staff maintainer, [tiif](https://github.com/tiif) and [Camelid](https://github.com/Camelid) as a grantee and [Tess4552](https://github.com/Tess4552) as an intern.

For the work in this quarter we thank all the Staff maintainers, Partner maintainers, Interns and Grantees of RustNL's Rust Maintainers Team:\
[oli-obk](https://github.com/oli-obk), [WaffleLapkin](https://github.com/WaffleLapkin), [JonathanBrouwer](https://github.com/JonathanBrouwer), [tiif](https://github.com/tiif), [BoxyUwU](https://github.com/BoxyUwU), [jdonszelmann](https://github.com/jdonszelmann), [nia-e](https://github.com/nia-e), [khyperia](https://github.com/khyperia), [m-ou-se](https://github.com/m-ou-se), [bjorn3](https://github.com/bjorn3), [folkertdev](https://github.com/folkertdev), [bal-e](https://github.com/bal-e), [yara-blue](https://github.com/yara-blue), [Tess4552](https://github.com/Tess4552), [Camelid](https://github.com/Camelid).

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
      <td align="left">Oct</td>
      <td align="right">768</td>
      <td align="right" style="border-left: 3px solid;"><b>226 (29%)</b></td>
      <td align="right">65 (8%)</td>
      <td align="right">143 (19%)</td>
      <td align="right">141 (18%)</td>
    </tr>
    <tr>
      <td align="left">Nov</td>
      <td align="right">791</td>
      <td align="right" style="border-left: 3px solid;"><b>242 (31%)</b></td>
      <td align="right">93 (12%)</td>
      <td align="right">166 (21%)</td>
      <td align="right">131 (17%)</td>
    </tr>
    <tr>
      <td align="left">Dec**</td>
      <td align="right">531</td>
      <td align="right" style="border-left: 3px solid;"><b>199 (37%)</b></td>
      <td align="right">69 (13%)</td>
      <td align="right">139 (26%)</td>
      <td align="right">117 (22%)</td>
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
    * Excluding rollups.<br>
    ** So far, until December 21st.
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
      <td align="left">Oct</td>
      <td align="right" style="border-left: 3px solid;"><b>31%</b></td>
      <td align="right">9%</td>
      <td align="right">23%</td>
      <td align="right">21%</td>
    </tr>
    <tr>
      <td align="left">Nov</td>
      <td align="right" style="border-left: 3px solid;"><b>34%</b></td>
      <td align="right">16%</td>
      <td align="right">26%</td>
      <td align="right">16%</td>
    </tr>
    <tr>
      <td align="left">Dec**</td>
      <td align="right" style="border-left: 3px solid;"><b>47%</b></td>
      <td align="right">16%</td>
      <td align="right">36%</td>
      <td align="right">31%</td>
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
      <td align="left">Oct</td>
      <td align="right" style="border-left: 3px solid;"><b>39%</b></td>
      <td align="right">8%</td>
      <td align="right">31%</td>
      <td align="right">24%</td>
    </tr>
    <tr>
      <td align="left">Nov</td>
      <td align="right" style="border-left: 3px solid;"><b>41%</b></td>
      <td align="right">15%</td>
      <td align="right">34%</td>
      <td align="right">21%</td>
    </tr>
    <tr>
      <td align="left">Dec**</td>
      <td align="right" style="border-left: 3px solid;"><b>48%</b></td>
      <td align="right">14%</td>
      <td align="right">37%</td>
      <td align="right">26%</td>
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
<summary>October: 226 PRs</summary>

- [#163532](https://github.com/rust-lang/rust/pull/163532) rustc\_codegen\_cranelift subtree update (authored by @bjorn3; merged Oct 1)
- [#163470](https://github.com/rust-lang/rust/pull/163470) Miscellaneous attr error stuff (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 1)
- [#163492](https://github.com/rust-lang/rust/pull/163492) x86 and x86\_64: cleanup some callconv code (authored by @folkertdev; reviewed by @folkertdev, @oli-obk; bors-approved by @oli-obk; merged Oct 1)
- [#163520](https://github.com/rust-lang/rust/pull/163520) Cast cleanups (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 1)
- [#163568](https://github.com/rust-lang/rust/pull/163568) remove dead cfg\_select! arm (reviewed by @JonathanBrouwer; merged Oct 1)
- [#162921](https://github.com/rust-lang/rust/pull/162921) make mips64 `Complex` GCC-compatible (authored by @folkertdev; reviewed by @folkertdev; merged Oct 1)
- [#163455](https://github.com/rust-lang/rust/pull/163455) Don't use the metadata based crate\_hash for rustdoc runs (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 1)
- [#163551](https://github.com/rust-lang/rust/pull/163551) Add libs-nominated triagebot config (bors-approved by @nia-e; merged Oct 1)
- [#161380](https://github.com/rust-lang/rust/pull/161380) only rerun const eval in next-solver if the const actually references opaques (reviewed by @khyperia; bors-approved by @jdonszelmann; merged Oct 2)
- [#162900](https://github.com/rust-lang/rust/pull/162900) Some refactorings around metadata encoding (reviewed by @bjorn3; merged Oct 2)
- [#163281](https://github.com/rust-lang/rust/pull/163281) Add `f16` inline ASM support to `spirv.rs` (bors-approved by @folkertdev; merged Oct 2)
- [#163314](https://github.com/rust-lang/rust/pull/163314) move `#[macro_export]` on declarative macro check to `rustc_attr_parsing` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 2)
- [#163385](https://github.com/rust-lang/rust/pull/163385) GVN transmutes of Immediate::Uninit to Immediate::Uninit (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 2)
- [#163405](https://github.com/rust-lang/rust/pull/163405) Remove some \#\[linkage\] options (authored by @bjorn3; reviewed by @bjorn3; merged Oct 2)
- [#163461](https://github.com/rust-lang/rust/pull/163461) Improve diagnostic deduplication (reviewed by @JonathanBrouwer; merged Oct 2)
- [#163483](https://github.com/rust-lang/rust/pull/163483) Bump bootstrap compiler to 1.100.0 beta (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Oct 2)
- [#163530](https://github.com/rust-lang/rust/pull/163530) `const impl PartialEq` for `f16b` (bors-approved by @folkertdev; merged Oct 2)
- [#163581](https://github.com/rust-lang/rust/pull/163581) do not suggest precise capturing when the opaque span is in a macro expansion (reviewed by @oli-obk; merged Oct 2)
- [#163590](https://github.com/rust-lang/rust/pull/163590) Make `AllocatorNightly` less clever (reviewed by @nia-e; merged Oct 2)
- [#163537](https://github.com/rust-lang/rust/pull/163537) remove unnecessary panic from opsem inhabitedness calculation (authored by @WaffleLapkin; merged Oct 2)
- [#163144](https://github.com/rust-lang/rust/pull/163144) Add Tier 3 targets for Hyperlight guests (reviewed by @bjorn3; merged Oct 2)
- [#158863](https://github.com/rust-lang/rust/pull/158863) Emit llvm dereferenceable in more cases on newer LLVM versions (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Oct 2)
- [#151793](https://github.com/rust-lang/rust/pull/151793) Add mul\_add\_relaxed methods for floating-point types (reviewed by @folkertdev; merged Oct 2)
- [#163603](https://github.com/rust-lang/rust/pull/163603) Reorganise reflection intrinsics (authored by @yara-blue; reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 2)
- [#163612](https://github.com/rust-lang/rust/pull/163612) fix `ValidateBoundVars` (bors-approved by @oli-obk; merged Oct 2)
- [#163647](https://github.com/rust-lang/rust/pull/163647) Rename `rustc_driver::run_compiler` to `compiler_entrypoint` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 2)
- [#163628](https://github.com/rust-lang/rust/pull/163628) Add a single-entry parent `SpanData` cache (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 3)
- [#159924](https://github.com/rust-lang/rust/pull/159924) Send -fno-lto when linker plugin LTO is not requested to avoid having GCC do LTO when using rustc\_codegen\_gcc (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 3)
- [#163638](https://github.com/rust-lang/rust/pull/163638) avoid trivial `fn map_bound` validations (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 3)
- [#163454](https://github.com/rust-lang/rust/pull/163454) Improve suggestion for lifetime preceding type in generics (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 3)
- [#163663](https://github.com/rust-lang/rust/pull/163663) reflection: fix ICE when TypeId::info called on ADT (authored by @yara-blue; reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 3)
- [#162761](https://github.com/rust-lang/rust/pull/162761) Lower attributes for functions without bodies (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @jdonszelmann; merged Oct 4)
- [#163613](https://github.com/rust-lang/rust/pull/163613) Tweak the rendering of "not general enough" errors on the old trait solver (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 4)
- [#163627](https://github.com/rust-lang/rust/pull/163627) Add documentation for the `no_main` and `repr` attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 4)
- [#163653](https://github.com/rust-lang/rust/pull/163653) callconv: mips64: Match GCC for alignment of 16-byte scalars (reviewed by @folkertdev; bors-approved by @folkertdev; merged Oct 5)
- [#161491](https://github.com/rust-lang/rust/pull/161491) Rip out old solver coherence (reviewed by @khyperia; bors-approved by @khyperia; merged Oct 5)
- [#163533](https://github.com/rust-lang/rust/pull/163533) Run cg\_gcc tests with the correct compiler (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 5)
- [#163622](https://github.com/rust-lang/rust/pull/163622) x86: c-variadic functions don't use registers with `-Zregparm` (authored by @folkertdev; merged Oct 5)
- [#163742](https://github.com/rust-lang/rust/pull/163742) Add the `movdir64b` and `movdiri` x86 target features (bors-approved by @folkertdev; merged Oct 5)
- [#163755](https://github.com/rust-lang/rust/pull/163755) fix -Z track-diagnostics for errors and lints emitted from rustc\_attr\_parsing (reviewed by @JonathanBrouwer; merged Oct 5)
- [#163610](https://github.com/rust-lang/rust/pull/163610) optimize empty `NestedGoals::extend_from_child` (reviewed by @oli-obk; merged Oct 5)
- [#163750](https://github.com/rust-lang/rust/pull/163750) lower spans of error const args and test binder bounds (bors-approved by @oli-obk; merged Oct 5)
- [#163646](https://github.com/rust-lang/rust/pull/163646) Get `inputs_hir` directly from `decl` (authored by @JonathanBrouwer; bors-approved by @BoxyUwU; merged Oct 5)
- [#163770](https://github.com/rust-lang/rust/pull/163770) document the rustc\_comptime attribute (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 5)
- [#163787](https://github.com/rust-lang/rust/pull/163787) moves rustc\_legacy\_const\_generics checks into attribute parsing (reviewed by @JonathanBrouwer; merged Oct 5)
- [#160915](https://github.com/rust-lang/rust/pull/160915) \[rustdoc\] Fix how `Deref` items is handled. (reviewed by @Camelid; bors-approved by @Camelid; merged Oct 6)
- [#163267](https://github.com/rust-lang/rust/pull/163267) fix `VisibleForLeakCheck` in `RegionOutlives` fast path (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; FCP-approved by @BoxyUwU, @oli-obk; merged Oct 6)
- [#163673](https://github.com/rust-lang/rust/pull/163673) Move \#\[doc(inline)\] and \#\[doc(no\_inline)\] validation into rustc\_attr\_parsing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 6)
- [#163854](https://github.com/rust-lang/rust/pull/163854) Include offset in the alignment check when creating ConstValue::Indirect in GVN (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 7)
- [#163921](https://github.com/rust-lang/rust/pull/163921) abby DSL: implement ambiguity (authored by @khyperia; merged Oct 7)
- [#163927](https://github.com/rust-lang/rust/pull/163927) abby DSL: change `where` syntax to `predicates` (authored by @khyperia; reviewed by @BoxyUwU; merged Oct 7)
- [#163937](https://github.com/rust-lang/rust/pull/163937) Abby test DSL: dont ICE on foralls with unused bound vars (authored by @BoxyUwU; bors-approved by @khyperia; merged Oct 7)
- [#162156](https://github.com/rust-lang/rust/pull/162156) add IBM f128 type (authored by @folkertdev; reviewed by @folkertdev; merged Oct 7)
- [#163874](https://github.com/rust-lang/rust/pull/163874) explicitly check for fresh vars in canonicalize (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 7)
- [#157273](https://github.com/rust-lang/rust/pull/157273) Stabilize `optimize` attribute (FCP-approved by @jdonszelmann, @oli-obk; merged Oct 8)
- [#162000](https://github.com/rust-lang/rust/pull/162000) peel\_transparent\_wrappers only works on non-1ZST (reviewed by @folkertdev; bors-approved by @folkertdev; merged Oct 8)
- [#163343](https://github.com/rust-lang/rust/pull/163343) `unit` and `[1 x unit]` layouts are incompatible on big-endian targets (authored by @folkertdev; reviewed by @folkertdev; merged Oct 8)
- [#163508](https://github.com/rust-lang/rust/pull/163508) Document the `rustc_on_unimplemented` attribute. (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Oct 8)
- [#163794](https://github.com/rust-lang/rust/pull/163794) Use `target_family = "wasm"` instead of `target_arch = "wasm32"` (reviewed by @bjorn3; merged Oct 8)
- [#163807](https://github.com/rust-lang/rust/pull/163807) Add `has_reliable_f16b` for Arm (bors-approved by @folkertdev; merged Oct 8)
- [#156674](https://github.com/rust-lang/rust/pull/156674) bootstrap: add bootstrap step to run stdarch-gen checks in CI (reviewed by @folkertdev; merged Oct 8)
- [#162758](https://github.com/rust-lang/rust/pull/162758) Split PassMode::IndirectUnsized out of PassMode::Indirect (authored by @bjorn3; merged Oct 8)
- [#163257](https://github.com/rust-lang/rust/pull/163257) abby DSL: sanity checks on forall where clauses (authored by @khyperia; reviewed by @khyperia; bors-approved by @BoxyUwU; merged Oct 8)
- [#163951](https://github.com/rust-lang/rust/pull/163951) relax\_elf\_relocations is x86-only (reviewed by @bjorn3; merged Oct 8)
- [#163321](https://github.com/rust-lang/rust/pull/163321) Use `LocalDefId` as an index in metadata encoding (reviewed by @bjorn3, @oli-obk; merged Oct 8)
- [#156112](https://github.com/rust-lang/rust/pull/156112) Distinguish `repr(C)` ZSTs from others in ABI computation (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 9)
- [#163462](https://github.com/rust-lang/rust/pull/163462) Fix COFF renaming of decorated (stdcall/fastcall/vectorcall) exports (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 9)
- [#163538](https://github.com/rust-lang/rust/pull/163538) Add `rustc::missing_generic_type_visitable` lint (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 9)
- [#163617](https://github.com/rust-lang/rust/pull/163617) mips: make `Complex<T>` ABI match GCC (authored by @folkertdev; reviewed by @folkertdev; merged Oct 9)
- [#163913](https://github.com/rust-lang/rust/pull/163913)  Silence redundant failed obligations on the same statement (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 9)
- [#163958](https://github.com/rust-lang/rust/pull/163958) only make `RustaceansAreAwesome` satisfy trait clauses (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 9)
- [#163974](https://github.com/rust-lang/rust/pull/163974) Condense AdtDef lang item checks into one match (authored by @oli-obk; merged Oct 9)
- [#163979](https://github.com/rust-lang/rust/pull/163979) Add `bf16` to arm features (reviewed by @folkertdev; merged Oct 9)
- [#163995](https://github.com/rust-lang/rust/pull/163995) m68k-unknown-none-elf: Remove code model (bors-approved by @folkertdev; merged Oct 9)
- [#163938](https://github.com/rust-lang/rust/pull/163938) -Zassumptions-on-binders: rewrite alias outlives constraints more goodly (authored by @BoxyUwU; reviewed by @khyperia; bors-approved by @khyperia; merged Oct 10)
- [#163939](https://github.com/rust-lang/rust/pull/163939) Better debug impls for some assumptions on binders types (authored by @BoxyUwU; merged Oct 10)
- [#163972](https://github.com/rust-lang/rust/pull/163972) const-eval: ICE when we hit a non-const fn (reviewed by @oli-obk; merged Oct 10)
- [#161998](https://github.com/rust-lang/rust/pull/161998)  Support type-relative assoc item paths in generic param defaults & const param types (FCP-approved by @BoxyUwU, @oli-obk; merged Oct 10)
- [#162908](https://github.com/rust-lang/rust/pull/162908) Fix - const parameters rejected when identical (reviewed by @khyperia; merged Oct 10)
- [#154170](https://github.com/rust-lang/rust/pull/154170) Stabilize `ptr::try_cast_aligned` (FCP-approved by @nia-e; merged Oct 10)
- [#160904](https://github.com/rust-lang/rust/pull/160904) Error on non-literal expressions in doc attributes on macro calls (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 10)
- [#164091](https://github.com/rust-lang/rust/pull/164091) Triagebot: Subscribe myself to AST/HIR size changes (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 10)
- [#160877](https://github.com/rust-lang/rust/pull/160877) rustc: Stabilize the WebAssembly `wide-arithmetic` feature (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; FCP-approved by @jdonszelmann, @oli-obk; merged Oct 10)
- [#164110](https://github.com/rust-lang/rust/pull/164110) callconv: mips64: Clarify why padding floats with integer args is correct (bors-approved by @folkertdev; merged Oct 11)
- [#164120](https://github.com/rust-lang/rust/pull/164120) tests: Update duplicated-path-in-error message on musl hosts (bors-approved by @folkertdev; merged Oct 11)
- [#164047](https://github.com/rust-lang/rust/pull/164047) Remove indirection for `Expr` in `Body` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Oct 11)
- [#159744](https://github.com/rust-lang/rust/pull/159744) Allow unary operand types to be inferred later (FCP-approved by @oli-obk; merged Oct 12)
- [#164088](https://github.com/rust-lang/rust/pull/164088) const-check: clarify when and how we can rely on non-UB assumptions (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 12)
- [#164105](https://github.com/rust-lang/rust/pull/164105) Remove unnecessary indirection around `hir::ConstArg` (authored by @JonathanBrouwer; merged Oct 12)
- [#164181](https://github.com/rust-lang/rust/pull/164181) Tweak output on unused/unaccessible local macro (bors-approved by @khyperia; merged Oct 12)
- [#163981](https://github.com/rust-lang/rust/pull/163981) New solver opts for `diesel` (reviewed by @jdonszelmann; bors-approved by @jdonszelmann; merged Oct 12)
- [#163832](https://github.com/rust-lang/rust/pull/163832) reject non-async coroutine closures as async callables (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 12)
- [#163990](https://github.com/rust-lang/rust/pull/163990) `AliasConstKind`: add intra-doc links to `AliasTyKind` (bors-approved by @khyperia; merged Oct 12)
- [#164045](https://github.com/rust-lang/rust/pull/164045) -Zassumptions-on-binders: replace region vars with bound vars when handling alias outlives' (authored by @BoxyUwU; reviewed by @BoxyUwU, @khyperia; merged Oct 12)
- [#164126](https://github.com/rust-lang/rust/pull/164126) tests: Ignore dynamic-loading-cdylib on musl hosts (bors-approved by @folkertdev; merged Oct 13)
- [#164127](https://github.com/rust-lang/rust/pull/164127) core: Ignore explicit\_tail\_calls doc tests on PowerPC (bors-approved by @folkertdev; merged Oct 13)
- [#164205](https://github.com/rust-lang/rust/pull/164205) cg\_llvm: Assorted cleanups to LLVM diagnostic handling (bors-approved by @folkertdev; merged Oct 13)
- [#160230](https://github.com/rust-lang/rust/pull/160230) CFI: Cover each InstanceKind explicitly (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 13)
- [#164173](https://github.com/rust-lang/rust/pull/164173) don't drop `AnyOpaqueHasInferAsHidden` when merging with `OpaqueInStorageOrAnyOpaqueHasInferAsHidden` (bors-approved by @jdonszelmann; merged Oct 13)
- [#163857](https://github.com/rust-lang/rust/pull/163857) Overhaul span compression (reviewed by @bjorn3; merged Oct 13)
- [#162811](https://github.com/rust-lang/rust/pull/162811) port lint attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 14)
- [#160050](https://github.com/rust-lang/rust/pull/160050) Fix a splat legacy demangling display bug (reviewed by @Camelid; bors-approved by @Camelid; merged Oct 14)
- [#163383](https://github.com/rust-lang/rust/pull/163383) Provide context span pointing at trait/item when talking about assoc items (reviewed by @Camelid, @bjorn3; bors-approved by @Camelid; merged Oct 14)
- [#164041](https://github.com/rust-lang/rust/pull/164041) Add regression test for dead-code with external trait impl (reviewed by @Camelid; bors-approved by @Camelid; merged Oct 14)
- [#162727](https://github.com/rust-lang/rust/pull/162727) Support function args const generics (reviewed by @khyperia; bors-approved by @khyperia; merged Oct 14)
- [#163442](https://github.com/rust-lang/rust/pull/163442) Fix fudging (authored by @jdonszelmann; merged Oct 15)
- [#164255](https://github.com/rust-lang/rust/pull/164255) test DSL eagerly handle false constraints (reviewed by @khyperia; bors-approved by @khyperia; merged Oct 15)
- [#164301](https://github.com/rust-lang/rust/pull/164301) fix issue number for feature(unsized\_const\_params) (authored by @khyperia; merged Oct 15)
- [#164313](https://github.com/rust-lang/rust/pull/164313) Abby: rename and move solver constraint storage to be constraint data (authored by @BoxyUwU; merged Oct 15)
- [#163132](https://github.com/rust-lang/rust/pull/163132) Test panics and wasm32-wasip3 in CI, not wasip1 (reviewed by @bjorn3; merged Oct 15)
- [#164308](https://github.com/rust-lang/rust/pull/164308) format abby dsl errors better (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU; merged Oct 15)
- [#164314](https://github.com/rust-lang/rust/pull/164314) Abby: use a smallvec for `And`/`Or` constraints (authored by @BoxyUwU; merged Oct 15)
- [#164327](https://github.com/rust-lang/rust/pull/164327) \[coff\] Symbol renaming stored the original name, not the undecorated name (bors-approved by @bjorn3; merged Oct 15)
- [#148413](https://github.com/rust-lang/rust/pull/148413) Mangle personality symbol (reviewed by @bjorn3; merged Oct 15)
- [#164351](https://github.com/rust-lang/rust/pull/164351) Print exit code if rustc fails in compiletest (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 15)
- [#164318](https://github.com/rust-lang/rust/pull/164318) Fix check with `is_impl_trait_in_trait()` before expecting local id (bors-approved by @khyperia; merged Oct 16)
- [#163224](https://github.com/rust-lang/rust/pull/163224) \[rustdoc\] Add tabs to settings popover (FCP-approved by @Camelid; merged Oct 16)
- [#162467](https://github.com/rust-lang/rust/pull/162467) handle trait solver overflow in `codegen_select_candidate` (reviewed by @bjorn3; merged Oct 16)
- [#164111](https://github.com/rust-lang/rust/pull/164111) Fix: Construct byte string valtree array type using literal length (bors-approved by @khyperia; merged Oct 16)
- [#164227](https://github.com/rust-lang/rust/pull/164227) refine: respect recursion limit in RPITIT collector to prevent stack overflow (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 16)
- [#160285](https://github.com/rust-lang/rust/pull/160285) Add `codeview_annotation` intrinsic (reviewed by @folkertdev; bors-approved by @folkertdev; merged Oct 17)
- [#162809](https://github.com/rust-lang/rust/pull/162809) Remap local def ids for deterministic metadata encoding (reviewed by @oli-obk; merged Oct 17)
- [#163862](https://github.com/rust-lang/rust/pull/163862) Collect all limit attributes during TyCtxt creation (authored by @oli-obk; reviewed by @bjorn3, @oli-obk; merged Oct 17)
- [#164004](https://github.com/rust-lang/rust/pull/164004) c-variadic: support ppcf128 (authored by @folkertdev; reviewed by @folkertdev; merged Oct 18)
- [#163029](https://github.com/rust-lang/rust/pull/163029) make ice reporter respect color config (reviewed by @tiif; bors-approved by @tiif; merged Oct 18)
- [#164486](https://github.com/rust-lang/rust/pull/164486) improve diagnostic for literals in lint attributes (reviewed by @JonathanBrouwer, @jdonszelmann; bors-approved by @JonathanBrouwer; merged Oct 18)
- [#164518](https://github.com/rust-lang/rust/pull/164518) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Oct 18)
- [#163436](https://github.com/rust-lang/rust/pull/163436) Stabilize `-Zembed-metadata` (FCP-approved by @oli-obk; merged Oct 19)
- [#164539](https://github.com/rust-lang/rust/pull/164539) Remove `rest` in `LintCheck` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 19)
- [#164581](https://github.com/rust-lang/rust/pull/164581) Revert "Remove indirection for `Expr` in `Body`" (authored by @JonathanBrouwer; merged Oct 20)
- [#161163](https://github.com/rust-lang/rust/pull/161163) windows: stabilise inherit\_handles (authored by @nia-e; merged Oct 20)
- [#164509](https://github.com/rust-lang/rust/pull/164509) layout invariant: turn delayed bug back into proper assertion (bors-approved by @oli-obk; merged Oct 21)
- [#164540](https://github.com/rust-lang/rust/pull/164540) Minor optimizations around macro parsing (authored by @bal-e; merged Oct 21)
- [#163317](https://github.com/rust-lang/rust/pull/163317) Stop useless caching of post-LTO artifact caching for fat LTO (authored by @bjorn3; reviewed by @bjorn3; merged Oct 21)
- [#164595](https://github.com/rust-lang/rust/pull/164595) Allow attributes in function trait parameters (authored by @Tess4552; reviewed by @JonathanBrouwer, @Tess4552; bors-approved by @JonathanBrouwer; merged Oct 21)
- [#164329](https://github.com/rust-lang/rust/pull/164329) use default\_field\_values in declare\_lint (reviewed by @Camelid; bors-approved by @Camelid; merged Oct 21)
- [#164660](https://github.com/rust-lang/rust/pull/164660) Touch up attribute docs (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 21)
- [#161253](https://github.com/rust-lang/rust/pull/161253) Implement `AsMut<T>` and `AsRef<T>` for `!`. (reviewed by @WaffleLapkin; FCP-approved by @nia-e; merged Oct 21)
- [#162840](https://github.com/rust-lang/rust/pull/162840) tier 3 target policy: target CPU and features must be supported by upstream backend (reviewed by @bjorn3; FCP-approved by @jdonszelmann, @oli-obk; merged Oct 21)
- [#162535](https://github.com/rust-lang/rust/pull/162535) Reland debug impl for fieldless enums with concatenated string without using discriminant\_value (reviewed by @folkertdev; merged Oct 22)
- [#164307](https://github.com/rust-lang/rust/pull/164307) Rename `PostTypeckUntilBorrowck` -\> `PostTypeckThroughBorrowck` (bors-approved by @jdonszelmann; merged Oct 23)
- [#162395](https://github.com/rust-lang/rust/pull/162395) Make more float intrinsics generic (reviewed by @bjorn3, @folkertdev, @oli-obk; bors-approved by @folkertdev; merged Oct 23)
- [#164624](https://github.com/rust-lang/rust/pull/164624) make `RustaceansAreAwesome` satisfy projection clauses (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 23)
- [#164695](https://github.com/rust-lang/rust/pull/164695) \[tiny\] Include trait definition line when pointing at assoc function in E0308 (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 23)
- [#164744](https://github.com/rust-lang/rust/pull/164744) some `Attribute`/`AttributeExt` cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 23)
- [#160902](https://github.com/rust-lang/rust/pull/160902) borrowck dataflow: respect borrow shallowness when killing borrows that conflict with assignments (reviewed by @oli-obk; bors-approved by @oli-obk; FCP-approved by @oli-obk; merged Oct 23)
- [#163684](https://github.com/rust-lang/rust/pull/163684) suggest named lifetimes instead of `'_` in `use<...>` for E0700 (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 23)
- [#164167](https://github.com/rust-lang/rust/pull/164167) Account for `use foo as bar;` on resolution error suggestions (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 23)
- [#164438](https://github.com/rust-lang/rust/pull/164438) Make async drop shim proxy pinned (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 23)
- [#164792](https://github.com/rust-lang/rust/pull/164792) rustc\_codegen\_cranelift subtree update (authored by @bjorn3; merged Oct 23)
- [#164796](https://github.com/rust-lang/rust/pull/164796) miri: fix ICE when caller signature is c-variadic but callee is not (reviewed by @oli-obk; merged Oct 23)
- [#162927](https://github.com/rust-lang/rust/pull/162927) stabilize ptr\_cast\_slice (reviewed by @nia-e; bors-approved by @nia-e; FCP-approved by @nia-e; merged Oct 24)
- [#164643](https://github.com/rust-lang/rust/pull/164643) Const-stabilize `{BinaryHeap, BTreeMap, BTreeSet, LinkedList, VecDeque)::{len, is_empty}` (bors-approved by @nia-e; merged Oct 24)
- [#164698](https://github.com/rust-lang/rust/pull/164698) Remove FCP from libs tracking checklist (bors-approved by @nia-e; merged Oct 24)
- [#164520](https://github.com/rust-lang/rust/pull/164520) powerpc: implement c-variadic correctly for softfloat targets (authored by @folkertdev; merged Oct 24)
- [#164855](https://github.com/rust-lang/rust/pull/164855) Stop mangling rust\_eh\_personality again for now (authored by @bjorn3; merged Oct 24)
- [#153679](https://github.com/rust-lang/rust/pull/153679) When multiple traits are applicable for method, do not specialize main message to the first one that applied (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 24)
- [#164880](https://github.com/rust-lang/rust/pull/164880) Add context span showing item that can't be annotated (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 25)
- [#164260](https://github.com/rust-lang/rust/pull/164260) create fast path for attributes created in builtin macro expansions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 26)
- [#164929](https://github.com/rust-lang/rust/pull/164929) Revert "rustc\_codegen\_gcc subtree update" (authored by @JonathanBrouwer; merged Oct 26)
- [#163458](https://github.com/rust-lang/rust/pull/163458) stabilize {Rc, Arc}::is\_unique (FCP-approved by @nia-e; merged Oct 26)
- [#163499](https://github.com/rust-lang/rust/pull/163499) vec: stabilise allocators for into\_iter (authored by @nia-e; FCP-approved by @nia-e; merged Oct 26)
- [#163847](https://github.com/rust-lang/rust/pull/163847) add regression test for reborrow-invariant-type (bors-approved by @tiif; merged Oct 26)
- [#164834](https://github.com/rust-lang/rust/pull/164834) miri subtree update (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 26)
- [#164899](https://github.com/rust-lang/rust/pull/164899) Only recover if we may in `parse_expr_tuple_parens` (authored by @JonathanBrouwer; bors-approved by @folkertdev; merged Oct 26)
- [#163816](https://github.com/rust-lang/rust/pull/163816) stabilize String::into\_chars (FCP-approved by @nia-e; merged Oct 26)
- [#164926](https://github.com/rust-lang/rust/pull/164926) Remove `type_array` from `rustc_codegen_ssa` (bors-approved by @folkertdev; merged Oct 26)
- [#164790](https://github.com/rust-lang/rust/pull/164790) Split `LintLevelsBuilder::add` into `add_ast` and `add_hir` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Oct 26)
- [#164674](https://github.com/rust-lang/rust/pull/164674) Use a NoSpan marker for region constraints without spans (bors-approved by @khyperia; merged Oct 26)
- [#164954](https://github.com/rust-lang/rust/pull/164954) Reduce `SpanData` use (reviewed by @bjorn3; merged Oct 26)
- [#161521](https://github.com/rust-lang/rust/pull/161521) Replace check\_attr\_crate\_level with check\_target for \#\[doc\] (reviewed by @JonathanBrouwer; merged Oct 26)
- [#163219](https://github.com/rust-lang/rust/pull/163219) assumptions\_on\_binders: Test mixed ambiguous ORs (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Oct 26)
- [#164103](https://github.com/rust-lang/rust/pull/164103) trait solver: Resolve region vars before eager placeholder handling (bors-approved by @BoxyUwU; merged Oct 26)
- [#164692](https://github.com/rust-lang/rust/pull/164692) move `ppcf128` lang item to `core::num::imp` (authored by @folkertdev; reviewed by @folkertdev; merged Oct 26)
- [#164776](https://github.com/rust-lang/rust/pull/164776) Account for trait object with implicit `'static` lifetime in field type being returned (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 26)
- [#164791](https://github.com/rust-lang/rust/pull/164791) Self param after const param (reviewed by @khyperia; bors-approved by @khyperia; merged Oct 26)
- [#164985](https://github.com/rust-lang/rust/pull/164985) Only recover if we may for `recover_missing_dot` (authored by @JonathanBrouwer; merged Oct 26)
- [#162530](https://github.com/rust-lang/rust/pull/162530) Move \#\[naked\] attribute check to attribute parsing stage (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 26)
- [#164895](https://github.com/rust-lang/rust/pull/164895) Disable recovery when attribute parser shouldn't emit (authored by @JonathanBrouwer; merged Oct 27)
- [#153893](https://github.com/rust-lang/rust/pull/153893) Lex lifetimes as identifiers, recover from emoji and emit appropriate error (bors-approved by @jdonszelmann; merged Oct 27)
- [#162808](https://github.com/rust-lang/rust/pull/162808) Enable `--generate-link-to-definition` rustdoc option on std docs (reviewed by @bjorn3; merged Oct 28)
- [#164188](https://github.com/rust-lang/rust/pull/164188) Suggest adding lifetime for `dyn Trait` in return type (bors-approved by @oli-obk; merged Oct 28)
- [#164345](https://github.com/rust-lang/rust/pull/164345) fix: handle `false` in root contexts (reviewed by @BoxyUwU; merged Oct 28)
- [#164494](https://github.com/rust-lang/rust/pull/164494) drop ands which are a superset of other ands (reviewed by @BoxyUwU; merged Oct 28)
- [#164648](https://github.com/rust-lang/rust/pull/164648) parse inline and rustc\_force\_inline with same parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 28)
- [#164871](https://github.com/rust-lang/rust/pull/164871) Refactor call argument codegen (reviewed by @bjorn3; bors-approved by @bjorn3; merged Oct 28)
- [#164900](https://github.com/rust-lang/rust/pull/164900) make tool\_attrs method to retrieve tool attributes. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 28)
- [#164993](https://github.com/rust-lang/rust/pull/164993) copy\_nonoverlapping: dont skip ovelrap check when src is fully uninit (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 28)
- [#164996](https://github.com/rust-lang/rust/pull/164996) miri: add missing alignment check in write\_bytes (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 28)
- [#164028](https://github.com/rust-lang/rust/pull/164028) Add a future incompat warning for \#\[no\_link\] (authored by @bjorn3; reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; merged Oct 28)
- [#164953](https://github.com/rust-lang/rust/pull/164953) Avoid stdlib's `impl Hash for Discriminant` for stable hashing (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 29)
- [#164965](https://github.com/rust-lang/rust/pull/164965) Avoid unnecessary numeric type vars (bors-approved by @BoxyUwU; merged Oct 29)
- [#161418](https://github.com/rust-lang/rust/pull/161418) give next-solver's `evaluate_const` its own `try_evaluate_const` logic (reviewed by @BoxyUwU; bors-approved by @BoxyUwU, @khyperia; merged Oct 29)
- [#162342](https://github.com/rust-lang/rust/pull/162342) More stdarch regression tests (reviewed by @folkertdev; merged Oct 29)
- [#164315](https://github.com/rust-lang/rust/pull/164315) make powerpc `Complex` ABI GCC-compatible (authored by @folkertdev; reviewed by @folkertdev; merged Oct 29)
- [#164766](https://github.com/rust-lang/rust/pull/164766) Unstably introduce MVP edition migration lint `unmarked_unchecked_type_aliases` together with bikeshed attribute `#[rustc_unchecked_type_alias]` (reviewed by @JonathanBrouwer; merged Oct 29)
- [#164924](https://github.com/rust-lang/rust/pull/164924) Remove `TypeKind` from `rustc_codegen_ssa` (reviewed by @bjorn3, @folkertdev; bors-approved by @bjorn3; merged Oct 29)
- [#165032](https://github.com/rust-lang/rust/pull/165032) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Oct 29)
- [#165066](https://github.com/rust-lang/rust/pull/165066) skip max\_repr\_align in Layout::eq\_abi (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 29)
- [#165072](https://github.com/rust-lang/rust/pull/165072) Submodule update of rustc-perf (authored by @JonathanBrouwer; merged Oct 29)
- [#165080](https://github.com/rust-lang/rust/pull/165080) Syntactically allow C-variadics in parenthesized argument lists (authored by @JonathanBrouwer; merged Oct 29)
- [#165081](https://github.com/rust-lang/rust/pull/165081) move `#[rustc_allow_const_fn_unstable]` attr check to attr parsing stage (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Oct 29)
- [#165082](https://github.com/rust-lang/rust/pull/165082) Remove stability note from `rust_splat` (authored by @JonathanBrouwer; merged Oct 29)
- [#165087](https://github.com/rust-lang/rust/pull/165087) Fix flaky CI test `named_temp_file_new_creates_file` (authored by @JonathanBrouwer; merged Oct 29)
- [#165123](https://github.com/rust-lang/rust/pull/165123) Temporarily drop macos-26 jobs (authored by @JonathanBrouwer; merged Oct 29)
- [#144090](https://github.com/rust-lang/rust/pull/144090) Make `IoSlice` and `IoSliceMut` methods unstably const (FCP-approved by @m-ou-se; merged Oct 29)
- [#161131](https://github.com/rust-lang/rust/pull/161131) Check associated const binding types (reviewed by @BoxyUwU, @khyperia; bors-approved by @BoxyUwU, @khyperia; merged Oct 29)
- [#164476](https://github.com/rust-lang/rust/pull/164476) Avoid ICE on None from prepare\_vtable\_segments (reviewed by @oli-obk; merged Oct 29)
- [#165079](https://github.com/rust-lang/rust/pull/165079) Remove GenericArgRef (authored by @jdonszelmann; bors-approved by @khyperia; merged Oct 31)
- [#165104](https://github.com/rust-lang/rust/pull/165104) Use getrandom instead of /scheme/rand on Redox OS (authored by @bjorn3; merged Oct 31)
- [#165114](https://github.com/rust-lang/rust/pull/165114) use native interpreter impl for funnel shifts intrinsics (reviewed by @oli-obk; merged Oct 31)
- [#165119](https://github.com/rust-lang/rust/pull/165119) remove unnecessary fast path from borrowck (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 31)
- [#165122](https://github.com/rust-lang/rust/pull/165122) fix MaybeDangling validity logic for ZST at usize::MAX (reviewed by @oli-obk; merged Oct 31)
- [#165128](https://github.com/rust-lang/rust/pull/165128) Move `doc(keyword)` and `doc(attribute)` attributes checks from `rustc_passes` to `rustc_attr_parsing` (reviewed by @JonathanBrouwer; merged Oct 31)
- [#165129](https://github.com/rust-lang/rust/pull/165129) Fix ICE in prelude edition lint (authored by @oli-obk; merged Oct 31)
- [#165233](https://github.com/rust-lang/rust/pull/165233) Remove test-aarch64-apple-\* jobs temporarily (authored by @JonathanBrouwer; merged Oct 31)
- [#163252](https://github.com/rust-lang/rust/pull/163252) Remove windows-targets dependency from the root workspace (authored by @bjorn3; merged Oct 31)
- [#164290](https://github.com/rust-lang/rust/pull/164290) virtual function elimination: only use `type.checked.load` for function pointers (authored by @folkertdev; merged Oct 31)
- [#165035](https://github.com/rust-lang/rust/pull/165035) Suggest `gca!` for path const args that use generic params (bors-approved by @khyperia; merged Oct 31)
- [#165158](https://github.com/rust-lang/rust/pull/165158) Tiny optimization to `TypeErrCtxt::report_inference_failure()` (bors-approved by @khyperia; merged Oct 31)
- [#165184](https://github.com/rust-lang/rust/pull/165184) GCI: Check where-clauses of associated constants for well-formedness (bors-approved by @khyperia; merged Oct 31)
- [#165190](https://github.com/rust-lang/rust/pull/165190) Improve delayed bug comment and message on first\_method\_vtable\_slot (reviewed by @oli-obk; bors-approved by @oli-obk; merged Oct 31)
- [#165196](https://github.com/rust-lang/rust/pull/165196) inhabitedness: use try\_normalize\_erasing\_regions on ADT fields (reviewed by @oli-obk; merged Oct 31)
- [#165225](https://github.com/rust-lang/rust/pull/165225) LoongArch: Restore `feature(stdarch_loongarch)` for bootstrap (bors-approved by @folkertdev; merged Oct 31)
- [#165235](https://github.com/rust-lang/rust/pull/165235) two LLVM backend cleanups (authored by @folkertdev; merged Oct 31)
- [#165197](https://github.com/rust-lang/rust/pull/165197) Inline usages of `is_doc_keyword_or_attribute` and `is_rustc_doc_primitive` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Oct 31)

</details>

<details>
<summary>November: 242 PRs</summary>

- [#163525](https://github.com/rust-lang/rust/pull/163525) Move lang item collection to the resolver (authored by @oli-obk; merged Nov 1)
- [#163928](https://github.com/rust-lang/rust/pull/163928) do not prefer trivially true candidates with `-Znext-solver`  (reviewed by @BoxyUwU; merged Nov 1)
- [#164607](https://github.com/rust-lang/rust/pull/164607) destringlyfy lint infrastructure (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 1)
- [#160370](https://github.com/rust-lang/rust/pull/160370) rustdoc: notable trait badge and popover enhancements (reviewed by @Camelid; merged Nov 1)
- [#165077](https://github.com/rust-lang/rust/pull/165077) Fix alloctests for panic=abort (authored by @bjorn3; reviewed by @bjorn3; merged Nov 1)
- [#160180](https://github.com/rust-lang/rust/pull/160180) Provide more context when an expected type was a type parameter (reviewed by @tiif; merged Nov 1)
- [#165251](https://github.com/rust-lang/rust/pull/165251) Restore aarch64-apple-1 jobs with free disk space (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 1)
- [#165266](https://github.com/rust-lang/rust/pull/165266) Revert recent changes to async\_drop (bors-approved by @oli-obk; merged Nov 1)
- [#162018](https://github.com/rust-lang/rust/pull/162018) Recover inner attributes in algebraic data types (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 2)
- [#165160](https://github.com/rust-lang/rust/pull/165160) New solver opts for diesel (part 3) (bors-approved by @jdonszelmann; merged Nov 2)
- [#165162](https://github.com/rust-lang/rust/pull/165162) \[beta\] backports (bors-approved by @JonathanBrouwer; merged Nov 2)
- [#165198](https://github.com/rust-lang/rust/pull/165198) expand the docs of `Complex<T>` (authored by @folkertdev; reviewed by @folkertdev; merged Nov 2)
- [#165231](https://github.com/rust-lang/rust/pull/165231) Remove redundant parameter from `AttributeParser::parse_attribute_list()` & `AttributeParser::parse_single_args()` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 2)
- [#165271](https://github.com/rust-lang/rust/pull/165271) Re-enable most of `test-aarch64-apple-macos-26-2` (authored by @JonathanBrouwer; merged Nov 2)
- [#165279](https://github.com/rust-lang/rust/pull/165279) explicitly test the win32 symbol byte count suffix (authored by @folkertdev; merged Nov 2)
- [#165298](https://github.com/rust-lang/rust/pull/165298) Improve diagnostics for notable-trait color arguments (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 2)
- [#165336](https://github.com/rust-lang/rust/pull/165336) Refactor `analyze_attr` to use a match (authored by @JonathanBrouwer; merged Nov 2)
- [#165070](https://github.com/rust-lang/rust/pull/165070) create mir for direct-rhs consts (authored by @khyperia; reviewed by @BoxyUwU, @khyperia; merged Nov 2)
- [#165121](https://github.com/rust-lang/rust/pull/165121) test DSL evaluate sequentially (reviewed by @khyperia; bors-approved by @khyperia; merged Nov 2)
- [#165288](https://github.com/rust-lang/rust/pull/165288) Add assembly test for masked index without redundant shifts (bors-approved by @khyperia; merged Nov 2)
- [#163333](https://github.com/rust-lang/rust/pull/163333) va\_arg: force right-adjust on `aarch64_be` (authored by @folkertdev; merged Nov 3)
- [#163399](https://github.com/rust-lang/rust/pull/163399) Support `cfg_version` in `doc_cfg` (reviewed by @JonathanBrouwer; merged Nov 3)
- [#165193](https://github.com/rust-lang/rust/pull/165193) Do attribute target checking on parameters with the new system (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 3)
- [#165356](https://github.com/rust-lang/rust/pull/165356) portable-simd subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Nov 3)
- [#165371](https://github.com/rust-lang/rust/pull/165371) Don't use `llvm_type` as the type of `static`s. (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 4)
- [#165401](https://github.com/rust-lang/rust/pull/165401) Add codegen test for step\_by(1) loop vectorization (bors-approved by @folkertdev; merged Nov 4)
- [#165416](https://github.com/rust-lang/rust/pull/165416) fix unsoundness when compiling `[diverging_const; 0]` (authored by @WaffleLapkin; reviewed by @BoxyUwU, @WaffleLapkin, @oli-obk; bors-approved by @oli-obk; merged Nov 4)
- [#149245](https://github.com/rust-lang/rust/pull/149245) Make inline attributes apply to the generated `poll` in async fn (reviewed by @JonathanBrouwer; merged Nov 4)
- [#164258](https://github.com/rust-lang/rust/pull/164258) clarify when `Vec::into_boxed_slice()` is in-place (authored by @folkertdev; FCP-approved by @nia-e; merged Nov 4)
- [#165029](https://github.com/rust-lang/rust/pull/165029) Use `MalformedLintAttributeInput` in more places (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 4)
- [#165374](https://github.com/rust-lang/rust/pull/165374) Refactorings in preparation for the move trait (authored by @jdonszelmann; merged Nov 4)
- [#165451](https://github.com/rust-lang/rust/pull/165451) \[beta\] backports (authored by @JonathanBrouwer; merged Nov 5)
- [#165201](https://github.com/rust-lang/rust/pull/165201) Move a bunch of methods out of `AttributeExt` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 5)
- [#165257](https://github.com/rust-lang/rust/pull/165257) Revert FCW on lint attributes on macro calls (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 5)
- [#165376](https://github.com/rust-lang/rust/pull/165376) Add `Forget` trait feature gate (authored by @jdonszelmann; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 5)
- [#164752](https://github.com/rust-lang/rust/pull/164752) Apply the Cortex-A53 843419 CC mitigation to aarch64 targets  (reviewed by @bjorn3; bors-approved by @bjorn3; merged Nov 5)
- [#165001](https://github.com/rust-lang/rust/pull/165001) Document allocator swap in BinaryHeap::append (bors-approved by @nia-e; merged Nov 5)
- [#163477](https://github.com/rust-lang/rust/pull/163477) Fancy paramenv accessors that communicate the access pattern better. (authored by @jdonszelmann; merged Nov 5)
- [#164653](https://github.com/rust-lang/rust/pull/164653) Deprecate internal function `vec::from_elem` (reviewed by @folkertdev; FCP-approved by @nia-e; merged Nov 5)
- [#165491](https://github.com/rust-lang/rust/pull/165491) Remove unused compiler types and associated helpers (reviewed by @JonathanBrouwer; merged Nov 5)
- [#165467](https://github.com/rust-lang/rust/pull/165467) Use `emit_ptr_va_arg` for `va_arg` on MSP430 (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 5)
- [#165497](https://github.com/rust-lang/rust/pull/165497) fix unsoundness when compiling `[diverging_const; _]` (authored by @WaffleLapkin; reviewed by @BoxyUwU, @WaffleLapkin; bors-approved by @BoxyUwU; merged Nov 5)
- [#165513](https://github.com/rust-lang/rust/pull/165513) \[beta\] backports (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 6)
- [#165034](https://github.com/rust-lang/rust/pull/165034) allow configuring rustc\_perf's path for out-of-tree uses of rustc\_perf (authored by @jdonszelmann; reviewed by @JonathanBrouwer, @jdonszelmann; merged Nov 7)
- [#165373](https://github.com/rust-lang/rust/pull/165373) use correct span for lifetimes with attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 7)
- [#165539](https://github.com/rust-lang/rust/pull/165539) lint: do not emit unreachable\_code on become with diverging callee (reviewed by @JonathanBrouwer; merged Nov 7)
- [#159374](https://github.com/rust-lang/rust/pull/159374) Lower \#\[no\_mangle\] to \#\[symbol\_name\]/\#\[link\_name\] (authored by @bjorn3; reviewed by @bjorn3; merged Nov 7)
- [#165037](https://github.com/rust-lang/rust/pull/165037) Drop array elements in order after a partial move (bors-approved by @oli-obk; merged Nov 7)
- [#165335](https://github.com/rust-lang/rust/pull/165335) Fallible type ops (authored by @jdonszelmann; reviewed by @jdonszelmann; merged Nov 7)
- [#165494](https://github.com/rust-lang/rust/pull/165494) fix Miri ICE on exit with () return type (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 7)
- [#163284](https://github.com/rust-lang/rust/pull/163284) feat(Reborrow): Allow multiple lifetimes (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 7)
- [#165194](https://github.com/rust-lang/rust/pull/165194) name elided lifetimes in `use<...>` suggestion when `impl Trait` params are present (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 7)
- [#165570](https://github.com/rust-lang/rust/pull/165570) fix `-Zvirtual-function-elimination` error message (authored by @folkertdev; merged Nov 7)
- [#147696](https://github.com/rust-lang/rust/pull/147696) Implement `bit` and `set_bit` for integral types. (reviewed by @folkertdev; merged Nov 7)
- [#164784](https://github.com/rust-lang/rust/pull/164784) Introduce OptimizationObjective and fix the entry shim's size attributes (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 7)
- [#165482](https://github.com/rust-lang/rust/pull/165482) apply `-Zcrate-attr` attributes before the crate attributes (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 7)
- [#165517](https://github.com/rust-lang/rust/pull/165517) Migrate basic block ctors to require Terminator where possible (bors-approved by @folkertdev; merged Nov 7)
- [#165552](https://github.com/rust-lang/rust/pull/165552) use lang item instead of name when assembling builtin `Clone::clone` instances (authored by @WaffleLapkin; bors-approved by @folkertdev; merged Nov 7)
- [#165593](https://github.com/rust-lang/rust/pull/165593) Replace the name of a removed MIR pass used in a test (reviewed by @JonathanBrouwer; merged Nov 8)
- [#165462](https://github.com/rust-lang/rust/pull/165462) Use `emit_ptr_va_arg` for `va_arg` on AVR (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 8)
- [#165274](https://github.com/rust-lang/rust/pull/165274) make `improper_ctypes` accept `ppcf128` (authored by @folkertdev; reviewed by @tiif; bors-approved by @tiif; merged Nov 8)
- [#165249](https://github.com/rust-lang/rust/pull/165249) Fix unused attribute duplication for lint attributes (authored by @JonathanBrouwer; merged Nov 9)
- [#164990](https://github.com/rust-lang/rust/pull/164990) declare\_tool\_lint: allow use without `default_field_values` feature (reviewed by @tiif; bors-approved by @tiif; merged Nov 9)
- [#165658](https://github.com/rust-lang/rust/pull/165658) get rid of InterpCx::get\_alloc\_bytes\_unchecked\_raw(\_mut) (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 9)
- [#165666](https://github.com/rust-lang/rust/pull/165666) Error on `macro_use` attribute on decl macro (bors-approved by @JonathanBrouwer; merged Nov 9)
- [#165672](https://github.com/rust-lang/rust/pull/165672) Restore the fast path of `QueryTypeOp` (bors-approved by @jdonszelmann; merged Nov 9)
- [#165674](https://github.com/rust-lang/rust/pull/165674) Add regression test for issue 118449 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 9)
- [#165695](https://github.com/rust-lang/rust/pull/165695) Add regression test for unsafe diagnostic attributes (authored by @JonathanBrouwer; merged Nov 9)
- [#164712](https://github.com/rust-lang/rust/pull/164712) Reject unexpanded attributes in attributes (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 9)
- [#165404](https://github.com/rust-lang/rust/pull/165404) Next solver unsize coercion diagnostics (reviewed by @jdonszelmann; merged Nov 9)
- [#165713](https://github.com/rust-lang/rust/pull/165713) \[beta\] prepare Rust 1.101.0-beta (reviewed by @JonathanBrouwer; merged Nov 10)
- [#164014](https://github.com/rust-lang/rust/pull/164014) Don't emit no-op `&T` → `&T` reborrows (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 10)
- [#153261](https://github.com/rust-lang/rust/pull/153261) Partially stabilize `ptr_alignment_type` as `alignment_type` (FCP-approved by @nia-e; merged Nov 10)
- [#163992](https://github.com/rust-lang/rust/pull/163992) add `core::arch::{x86, x86_64}::x87_f80` (authored by @folkertdev; reviewed by @folkertdev; merged Nov 10)
- [#165458](https://github.com/rust-lang/rust/pull/165458) fix incorrect byte count suffix on MSVC (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Nov 10)
- [#165562](https://github.com/rust-lang/rust/pull/165562) stop using gce in a test (authored by @WaffleLapkin; bors-approved by @BoxyUwU; merged Nov 10)
- [#165569](https://github.com/rust-lang/rust/pull/165569) `Move` trait feature gate (bors-approved by @jdonszelmann; merged Nov 10)
- [#165586](https://github.com/rust-lang/rust/pull/165586) Remove `backend_optimization_level`. (reviewed by @bjorn3; merged Nov 10)
- [#165682](https://github.com/rust-lang/rust/pull/165682) interpret: ensure newly created unions have uninit in their padding (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 10)
- [#165693](https://github.com/rust-lang/rust/pull/165693) Move `check_attr` to attribute parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 10)
- [#163241](https://github.com/rust-lang/rust/pull/163241) Add enclosing item context when pointing at `FnMut` bound (bors-approved by @BoxyUwU; merged Nov 10)
- [#165611](https://github.com/rust-lang/rust/pull/165611) Avoid terminator: None in MIR building (reviewed by @oli-obk; merged Nov 11)
- [#165749](https://github.com/rust-lang/rust/pull/165749) Improve duplicate attribute diagnostics for active built-in attributes (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 11)
- [#165762](https://github.com/rust-lang/rust/pull/165762) Fix `x bench library/std` (reviewed by @bjorn3; merged Nov 11)
- [#164218](https://github.com/rust-lang/rust/pull/164218) Tweak private re-export errors to point at correct span and have more context (reviewed by @tiif; bors-approved by @tiif; merged Nov 11)
- [#165772](https://github.com/rust-lang/rust/pull/165772) Remove unnecessary mut from HirIdValidator::check\_nested\_id (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 11)
- [#165779](https://github.com/rust-lang/rust/pull/165779) make improper\_ctypes accept `x87_f80` (authored by @folkertdev; merged Nov 11)
- [#164582](https://github.com/rust-lang/rust/pull/164582) Properly feature gate doc(rust\_logo) (reviewed by @JonathanBrouwer, @bjorn3; bors-approved by @JonathanBrouwer; FCP-approved by @Camelid; merged Nov 11)
- [#165522](https://github.com/rust-lang/rust/pull/165522) Add relnotes for 1.100 (authored by @BoxyUwU; reviewed by @BoxyUwU, @JonathanBrouwer; merged Nov 11)
- [#165801](https://github.com/rust-lang/rust/pull/165801) Revert \#164014 (noop &T -\> &T reborrows) (authored by @oli-obk; merged Nov 11)
- [#165809](https://github.com/rust-lang/rust/pull/165809) Update to ar\_archive\_writer 0.5.5 (authored by @bjorn3; merged Nov 11)
- [#165412](https://github.com/rust-lang/rust/pull/165412) Implement `core::ops::FnAddr` (reviewed by @WaffleLapkin; merged Nov 12)
- [#165856](https://github.com/rust-lang/rust/pull/165856) Revert "fix incorrect byte count suffix on MSVC" (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 12)
- [#165871](https://github.com/rust-lang/rust/pull/165871) Cleanup: Remove `name` from `AttributeExt` (authored by @JonathanBrouwer; merged Nov 12)
- [#164077](https://github.com/rust-lang/rust/pull/164077) replace `TypingEnv::post_analysis()` with `mir::Body::typing_env()` (reviewed by @bjorn3, @jdonszelmann; bors-approved by @jdonszelmann; merged Nov 12)
- [#165305](https://github.com/rust-lang/rust/pull/165305) hexagon: pass small aggregates on the stack when registers run out (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 12)
- [#161922](https://github.com/rust-lang/rust/pull/161922) Tie extern "llvm-intrinsics" and llvm.\* symbol names together (authored by @bjorn3; merged Nov 12)
- [#165565](https://github.com/rust-lang/rust/pull/165565) view-types: lower view types from HIR (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 13)
- [#165771](https://github.com/rust-lang/rust/pull/165771) tests: cover MSVC ThinLTO exported symbol preservation (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 13)
- [#165869](https://github.com/rust-lang/rust/pull/165869) Cleanup: Remove `path_matches` and `value_str` from `AttributeExt` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 13)
- [#165872](https://github.com/rust-lang/rust/pull/165872) Some attribute related cleanups (reviewed by @JonathanBrouwer; merged Nov 13)
- [#165810](https://github.com/rust-lang/rust/pull/165810) reflection: reflect attributes from adts, fields, and variants (authored by @Tess4552; reviewed by @JonathanBrouwer, @Tess4552, @oli-obk; bors-approved by @oli-obk; merged Nov 13)
- [#165928](https://github.com/rust-lang/rust/pull/165928) Replace most uses of `type_array` with `type_byte_array` in `rustc_codegen_llvm` (bors-approved by @bjorn3; merged Nov 16)
- [#160618](https://github.com/rust-lang/rust/pull/160618) require a consistent codegen backend when -Zllvm-target-feature is present (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Nov 16)
- [#161950](https://github.com/rust-lang/rust/pull/161950) Ensure floats are returned losslessly by the C ABI on 32-bit x86 (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 16)
- [#164043](https://github.com/rust-lang/rust/pull/164043) alloc: Unstably add `Vec::repeat` and `Vec::repeat_in` (bors-approved by @nia-e; merged Nov 16)
- [#164808](https://github.com/rust-lang/rust/pull/164808) asm const ptr: move name generation to asm-specific logic (authored by @folkertdev; merged Nov 16)
- [#165825](https://github.com/rust-lang/rust/pull/165825) make `Complex<x87_f80>` ABI-compatible with C (authored by @folkertdev; reviewed by @folkertdev; merged Nov 16)
- [#165879](https://github.com/rust-lang/rust/pull/165879) Add `#[rustc_test_entrypoint_marker]` back ! (reviewed by @JonathanBrouwer; merged Nov 16)
- [#163696](https://github.com/rust-lang/rust/pull/163696) Stabilize `int_from_ascii` (FCP-approved by @nia-e; merged Nov 16)
- [#165475](https://github.com/rust-lang/rust/pull/165475) Add a `!type` annotation to a vtable for every supertrait that is a prefix of the vtable (authored by @folkertdev; reviewed by @WaffleLapkin, @folkertdev; bors-approved by @WaffleLapkin; merged Nov 16)
- [#165613](https://github.com/rust-lang/rust/pull/165613) Handle trait default values in `mir_for_direct_const` (reviewed by @khyperia; bors-approved by @khyperia; merged Nov 16)
- [#165677](https://github.com/rust-lang/rust/pull/165677) Rewrite relaxed bound policy code (authored by @jdonszelmann; reviewed by @JonathanBrouwer, @jdonszelmann; merged Nov 16)
- [#165881](https://github.com/rust-lang/rust/pull/165881) fix MSVC calling convention byte counts (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 16)
- [#165882](https://github.com/rust-lang/rust/pull/165882) Add a separate feature gate for EIIs with default impls (authored by @bjorn3; reviewed by @JonathanBrouwer, @bjorn3; merged Nov 16)
- [#166005](https://github.com/rust-lang/rust/pull/166005) add ABI compat checks for new float types (reviewed by @folkertdev; merged Nov 16)
- [#166021](https://github.com/rust-lang/rust/pull/166021) Correct and expand E0225 error explanation. (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 16)
- [#166031](https://github.com/rust-lang/rust/pull/166031) Split packed structs out of `const_struct` (bors-approved by @folkertdev; merged Nov 16)
- [#166032](https://github.com/rust-lang/rust/pull/166032) Normalize the simd field type before reading its length (bors-approved by @khyperia; merged Nov 16)
- [#166034](https://github.com/rust-lang/rust/pull/166034) Three LLVM-type-related cleanups (bors-approved by @bjorn3; merged Nov 16)
- [#157984](https://github.com/rust-lang/rust/pull/157984) -Zassumptions-on-binders: Emit new-style region constraints from type relations (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Nov 16)
- [#162414](https://github.com/rust-lang/rust/pull/162414) Make min/max and copysign intrinsics generic (reviewed by @bjorn3; merged Nov 16)
- [#166072](https://github.com/rust-lang/rust/pull/166072) simplify Appearances iter (reviewed by @JonathanBrouwer; merged Nov 17)
- [#166075](https://github.com/rust-lang/rust/pull/166075) Remove dead code emitting `UnusedBuiltinAttribute` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 17)
- [#165200](https://github.com/rust-lang/rust/pull/165200) fix abi kind of thumb windows targets (authored by @folkertdev; reviewed by @folkertdev; merged Nov 17)
- [#166054](https://github.com/rust-lang/rust/pull/166054) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Nov 17)
- [#165090](https://github.com/rust-lang/rust/pull/165090) Check type alignment is \<= type size in data layout parser (bors-approved by @bjorn3; merged Nov 18)
- [#160291](https://github.com/rust-lang/rust/pull/160291) Add new target: `i686-unknown-none` (reviewed by @Camelid; merged Nov 18)
- [#163516](https://github.com/rust-lang/rust/pull/163516) Update std\_detect support for AArch64 Darwin (reviewed by @folkertdev; merged Nov 18)
- [#164544](https://github.com/rust-lang/rust/pull/164544) Add an optional `llvm = ` argument to rustc\_intrinsic. (reviewed by @bjorn3; merged Nov 18)
- [#165524](https://github.com/rust-lang/rust/pull/165524) Cleanup, Get emitting metadata out of codegen (reviewed by @bjorn3; merged Nov 18)
- [#165893](https://github.com/rust-lang/rust/pull/165893) Prune un/under used methods of `ast::Attribute` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 18)
- [#166093](https://github.com/rust-lang/rust/pull/166093) Move doc attribute and doc comment target checking to attribute parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 18)
- [#166098](https://github.com/rust-lang/rust/pull/166098) Actually test ABI for C ZSTs and fix Rust ZST ABI for SPARC (authored by @bjorn3; reviewed by @bjorn3; merged Nov 18)
- [#163556](https://github.com/rust-lang/rust/pull/163556) arm: only f32 and f64 are valid HFA bases (authored by @folkertdev; merged Nov 18)
- [#166127](https://github.com/rust-lang/rust/pull/166127) Add tests from failed attempt at implementing `hir::Param` move (authored by @JonathanBrouwer; merged Nov 18)
- [#165465](https://github.com/rust-lang/rust/pull/165465) Use `emit_ptr_va_arg` for `va_arg` on M68k (bors-approved by @folkertdev; merged Nov 18)
- [#166037](https://github.com/rust-lang/rust/pull/166037) reflection: enable tool attributes to be reflectable (authored by @Tess4552; reviewed by @JonathanBrouwer, @Tess4552, @oli-obk; bors-approved by @oli-obk; merged Nov 18)
- [#166083](https://github.com/rust-lang/rust/pull/166083) Record seeds in the appropriate order (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 18)
- [#165774](https://github.com/rust-lang/rust/pull/165774) Auto trait finder: Avoid recomputing `ParamEnv` if nothing changed (authored by @jdonszelmann; reviewed by @JonathanBrouwer; merged Nov 18)
- [#165863](https://github.com/rust-lang/rust/pull/165863) Avoid instantiating `FnSig` when not necessary (reviewed by @bjorn3; bors-approved by @bjorn3; merged Nov 18)
- [#165935](https://github.com/rust-lang/rust/pull/165935) Duplicate attribute diagnostic cleanups (reviewed by @JonathanBrouwer; merged Nov 19)
- [#165948](https://github.com/rust-lang/rust/pull/165948) lint: Avoid unused\_parens warning for ref patterns binding an identifier (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 19)
- [#166081](https://github.com/rust-lang/rust/pull/166081) test `feature(asm_const_ptr)` with a vtable (authored by @folkertdev; bors-approved by @JonathanBrouwer; merged Nov 19)
- [#166157](https://github.com/rust-lang/rust/pull/166157) Don't recover invalid literals in attribute parsing (authored by @JonathanBrouwer; merged Nov 19)
- [#166165](https://github.com/rust-lang/rust/pull/166165) Fix spurious parallel frontend test failure + Fix link (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 19)
- [#165460](https://github.com/rust-lang/rust/pull/165460) Compressed `ParamEnv`s for common marker traits (authored by @jdonszelmann; reviewed by @WaffleLapkin, @jdonszelmann; FCP-approved by @oli-obk; merged Nov 19)
- [#165094](https://github.com/rust-lang/rust/pull/165094) reflection: doc attributes from adts, fields, and variants (authored by @Tess4552; reviewed by @Tess4552, @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#165694](https://github.com/rust-lang/rust/pull/165694) view-types: make sure view types are !Sized (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#165883](https://github.com/rust-lang/rust/pull/165883) Report a recursion limit error instead of delaying a bug in RPITIT collector (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#165934](https://github.com/rust-lang/rust/pull/165934) Avoid using Terminator:None in simplify\_cfg (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#166050](https://github.com/rust-lang/rust/pull/166050) Use attribute parser for lang attributes in `LateResolutionVisitor` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 20)
- [#166064](https://github.com/rust-lang/rust/pull/166064) Add const generic transmute min support (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#166166](https://github.com/rust-lang/rust/pull/166166) Don't recover if not allowed in `parse_seq_to_before_tokens` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#165216](https://github.com/rust-lang/rust/pull/165216) Clearer diagnostics when `&FnOnce` was provided when `FnOnce` was expected (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#166237](https://github.com/rust-lang/rust/pull/166237) Add crash test for const param ty unchecked (bors-approved by @khyperia; merged Nov 20)
- [#165814](https://github.com/rust-lang/rust/pull/165814) diag: Fix source location for macro diagnostic message (reviewed by @oli-obk; merged Nov 20)
- [#166091](https://github.com/rust-lang/rust/pull/166091) Abby: make the fields of `And/Or` private (reviewed by @khyperia; bors-approved by @khyperia; merged Nov 20)
- [#166150](https://github.com/rust-lang/rust/pull/166150) Reflection: refactor Type and TypeKind (authored by @Tess4552; reviewed by @oli-obk, @yara-blue; bors-approved by @oli-obk; merged Nov 20)
- [#166233](https://github.com/rust-lang/rust/pull/166233) Allow `#[derive(StableHash)]` for enums with \>256 variants (bors-approved by @oli-obk; merged Nov 20)
- [#164378](https://github.com/rust-lang/rust/pull/164378) RISC-V: enable relax target feature by default (reviewed by @bjorn3; bors-approved by @bjorn3; merged Nov 20)
- [#166241](https://github.com/rust-lang/rust/pull/166241) view-types: better documentation for View variant (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 20)
- [#166160](https://github.com/rust-lang/rust/pull/166160) refactor CTFE-specific intrinsics to different file (authored by @Tess4552; reviewed by @oli-obk; merged Nov 20)
- [#166260](https://github.com/rust-lang/rust/pull/166260) \[PAC\] Ignore run-make tests that expect static linking on `pauthtest` (reviewed by @JonathanBrouwer; merged Nov 20)
- [#164485](https://github.com/rust-lang/rust/pull/164485) Stabilize unchecked `nonzero_ops` (FCP-approved by @nia-e; merged Nov 22)
- [#164878](https://github.com/rust-lang/rust/pull/164878) Don't require `extern "llvm-intrinsic"` return structs to be `#[repr(packed)]` (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Nov 22)
- [#165782](https://github.com/rust-lang/rust/pull/165782) Make unsafe unknown diagnostic attributes an error again (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 22)
- [#166216](https://github.com/rust-lang/rust/pull/166216) Stop using \#!\[no\_core\] in profiler\_builtins (authored by @bjorn3; merged Nov 22)
- [#165366](https://github.com/rust-lang/rust/pull/165366) Add lint against duplicate parameter names in fns without body (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 23)
- [#166287](https://github.com/rust-lang/rust/pull/166287) Use `core::ptr` in `implicit_provenance_casts` help for `no_std` crates (bors-approved by @folkertdev; merged Nov 23)
- [#163315](https://github.com/rust-lang/rust/pull/163315) s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers (FCP-approved by @jdonszelmann, @oli-obk; merged Nov 23)
- [#166142](https://github.com/rust-lang/rust/pull/166142) Lower to `hir::Param`s for extern functions (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 23)
- [#165434](https://github.com/rust-lang/rust/pull/165434) Stabilize `char::is_case_ignorable`, `char::is_cased`, and the `titlecase` feature (FCP-approved by @nia-e; merged Nov 23)
- [#166249](https://github.com/rust-lang/rust/pull/166249) Tidy-sort and use more of `GeneratedAttr` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 23)
- [#166270](https://github.com/rust-lang/rust/pull/166270) Output type refactors & change analysis query into required\_analysis (reviewed by @bjorn3; merged Nov 23)
- [#166370](https://github.com/rust-lang/rust/pull/166370) Disallow duplicates of `rustc_const_stable_indirect` and `allow_internal_unsafe` attributes (reviewed by @JonathanBrouwer; merged Nov 23)
- [#166169](https://github.com/rust-lang/rust/pull/166169) reflection: erase bound regions in function\_ptr() (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 23)
- [#165600](https://github.com/rust-lang/rust/pull/165600) Fix ICE when converting dangling aggregate references to valtrees (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 23)
- [#165971](https://github.com/rust-lang/rust/pull/165971) fix: non-deterministic temporary object paths in linker maps (reviewed by @bjorn3, @oli-obk; bors-approved by @oli-obk; merged Nov 23)
- [#166356](https://github.com/rust-lang/rust/pull/166356) Abby nested alias rigidness (bors-approved by @khyperia; merged Nov 23)
- [#164918](https://github.com/rust-lang/rust/pull/164918) Move lint validation to attribute parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 23)
- [#165764](https://github.com/rust-lang/rust/pull/165764) view-types: handle field accesses (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 23)
- [#166191](https://github.com/rust-lang/rust/pull/166191) Enable static-pie on all Musl targets (authored by @bjorn3; merged Nov 23)
- [#166250](https://github.com/rust-lang/rust/pull/166250) Add a reason suggestion for malformed lint attributes (reviewed by @JonathanBrouwer; merged Nov 23)
- [#164537](https://github.com/rust-lang/rust/pull/164537) Parser: Clean up `parse_expr_dot_or_call_with` & simplify `parse_expr_prefix` (reviewed by @Camelid; bors-approved by @Camelid; merged Nov 23)
- [#165481](https://github.com/rust-lang/rust/pull/165481) Separate `Primitive::Bool` and make `#[repr($int)]` enums always use the ABI of $int (reviewed by @folkertdev; merged Nov 23)
- [#165865](https://github.com/rust-lang/rust/pull/165865) Move more rustc lint attributes to lint helpers. (reviewed by @JonathanBrouwer, @oli-obk; bors-approved by @oli-obk; merged Nov 23)
- [#165769](https://github.com/rust-lang/rust/pull/165769) Fix invalid instantiation of fake intrinsic bodies (authored by @oli-obk; reviewed by @bjorn3, @oli-obk; merged Nov 24)
- [#166374](https://github.com/rust-lang/rust/pull/166374) Undo accidental duplication checking for attributes on macro calls (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 24)
- [#166386](https://github.com/rust-lang/rust/pull/166386) Replace manual `AttributeParser` construction by `parse_limited_all` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @jdonszelmann; merged Nov 24)
- [#166405](https://github.com/rust-lang/rust/pull/166405) Check for errors before encoding metadata (reviewed by @Camelid; bors-approved by @Camelid; merged Nov 24)
- [#166385](https://github.com/rust-lang/rust/pull/166385) \[PERF\] Inline some attribute parsing code (authored by @JonathanBrouwer; merged Nov 24)
- [#166445](https://github.com/rust-lang/rust/pull/166445) fix test enum-repr-abi (bors-approved by @khyperia; merged Nov 24)
- [#166013](https://github.com/rust-lang/rust/pull/166013) make `ReturnsVisitor` more accurate  (authored by @folkertdev; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 24)
- [#166340](https://github.com/rust-lang/rust/pull/166340) Revert "implement const Iterator for Range - \#156216" (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 24)
- [#163187](https://github.com/rust-lang/rust/pull/163187) add `scalbn` and `ilogb` methods on floats (authored by @folkertdev; reviewed by @folkertdev; merged Nov 24)
- [#165794](https://github.com/rust-lang/rust/pull/165794) `consider_impl_candidate` tweaks (bors-approved by @jdonszelmann; merged Nov 24)
- [#165920](https://github.com/rust-lang/rust/pull/165920) Introduce compute\_abi helper and ComputeCallConv trait (authored by @bjorn3; reviewed by @bjorn3; merged Nov 24)
- [#166485](https://github.com/rust-lang/rust/pull/166485) Allow passing `--exact-match` and `--purge` to `x perf` (reviewed by @JonathanBrouwer; merged Nov 24)
- [#166429](https://github.com/rust-lang/rust/pull/166429) 1.100.1 relnotes (bors-approved by @JonathanBrouwer; merged Nov 25)
- [#166147](https://github.com/rust-lang/rust/pull/166147) Lower to `hir::Param`s for required trait functions (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 25)
- [#166448](https://github.com/rust-lang/rust/pull/166448) triagebot: Send "in progress" message when nomination is in progress (authored by @JonathanBrouwer; merged Nov 25)
- [#166497](https://github.com/rust-lang/rust/pull/166497) Integrate doc comment target checking on parameters & where bounds (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 25)
- [#165791](https://github.com/rust-lang/rust/pull/165791) Sync tier 3 addition policy with Forge (bors-approved by @BoxyUwU; merged Nov 25)
- [#164693](https://github.com/rust-lang/rust/pull/164693) rustc\_symbol\_mangling: use core's disambiguator for internal symbols (reviewed by @bjorn3; bors-approved by @bjorn3; merged Nov 25)
- [#166527](https://github.com/rust-lang/rust/pull/166527) \[stable\] prepare Rust 1.100.1 (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Nov 25)
- [#165145](https://github.com/rust-lang/rust/pull/165145) Various incr comp session refactors (authored by @bjorn3; reviewed by @bjorn3; merged Nov 26)
- [#165721](https://github.com/rust-lang/rust/pull/165721) avoid Terminator:None in coroutine drop shim building (reviewed by @oli-obk; merged Nov 26)
- [#165732](https://github.com/rust-lang/rust/pull/165732) feat: rename region obligations (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Nov 26)
- [#166557](https://github.com/rust-lang/rust/pull/166557) \[beta\] backports (authored by @JonathanBrouwer; merged Nov 26)
- [#166008](https://github.com/rust-lang/rust/pull/166008) fix inconsistent precedence of -Ctarget-feature wrt -Zllvm-target-feature (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 26)
- [#166156](https://github.com/rust-lang/rust/pull/166156) tests: cover proc-macro metadata path remapping (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 26)
- [#166562](https://github.com/rust-lang/rust/pull/166562) docs: add backticks around `!` in primitive docs  (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 26)
- [#166248](https://github.com/rust-lang/rust/pull/166248) Make terminator not optional in BasicBlockData (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 26)
- [#166492](https://github.com/rust-lang/rust/pull/166492) rustc-lint: avoid allocation and Ident reconstruction in find\_duplicated\_parameters (reviewed by @JonathanBrouwer; merged Nov 26)
- [#165489](https://github.com/rust-lang/rust/pull/165489) Add two extra early return checks to `is_recursive_terminator` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 26)
- [#165572](https://github.com/rust-lang/rust/pull/165572) Run the `FatLtoCleanup` pass to lower `llvm.type.checked.load` (authored by @folkertdev; reviewed by @bjorn3, @folkertdev; merged Nov 27)
- [#166435](https://github.com/rust-lang/rust/pull/166435) Encode direct const mir (bors-approved by @khyperia; merged Nov 27)
- [#166447](https://github.com/rust-lang/rust/pull/166447) Document allocator behaviour of BTreeMap::append and BTreeSet::append (bors-approved by @nia-e; merged Nov 27)
- [#166558](https://github.com/rust-lang/rust/pull/166558) triagebot: Send "in progress" message when nomination is in progress pt. 2 (authored by @JonathanBrouwer; merged Nov 27)
- [#166584](https://github.com/rust-lang/rust/pull/166584) Arg pos const mismatch ice (bors-approved by @khyperia; merged Nov 27)
- [#166586](https://github.com/rust-lang/rust/pull/166586) abby test dsl: one binder to rule them all (authored by @khyperia; reviewed by @BoxyUwU; merged Nov 27)
- [#164628](https://github.com/rust-lang/rust/pull/164628) callconv: mips64: handle repr(transparent) (reviewed by @folkertdev; merged Nov 27)
- [#164783](https://github.com/rust-lang/rust/pull/164783) callconv: mips64: match gcc for "alignment" of 16-byte-aligned ZSTs (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 27)
- [#166564](https://github.com/rust-lang/rust/pull/166564) miri: support statx syscall (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 27)
- [#166583](https://github.com/rust-lang/rust/pull/166583) abby dsl tests: the passing test should check-pass (authored by @khyperia; bors-approved by @BoxyUwU; merged Nov 27)
- [#166646](https://github.com/rust-lang/rust/pull/166646) Fix reversed argument counts in Fn trait mismatch note (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Nov 27)
- [#166649](https://github.com/rust-lang/rust/pull/166649) abby dsl: minor refactor/cleanup (authored by @khyperia; merged Nov 27)
- [#163895](https://github.com/rust-lang/rust/pull/163895) Stabilize `--remap-path-scope` in rustdoc and the `documentation` scope (FCP-approved by @Camelid; merged Nov 27)
- [#166377](https://github.com/rust-lang/rust/pull/166377) fix: ignore format literal source availability in stable hashes (reviewed by @JonathanBrouwer; merged Nov 27)
- [#166510](https://github.com/rust-lang/rust/pull/166510) add c-variadic support for `x87_f80` (authored by @folkertdev; reviewed by @folkertdev; merged Nov 27)
- [#166650](https://github.com/rust-lang/rust/pull/166650) Don't round the number of bits passed to `{Size,Align}::from_bits` (bors-approved by @folkertdev; merged Nov 27)
- [#166655](https://github.com/rust-lang/rust/pull/166655) Submodule update of rustc-perf (authored by @JonathanBrouwer; merged Nov 27)
- [#163910](https://github.com/rust-lang/rust/pull/163910) debugger: stabilize trim-paths unremap file loading (FCP-approved by @jdonszelmann, @oli-obk; merged Nov 27)
- [#166232](https://github.com/rust-lang/rust/pull/166232) Fix considering `[u8; 0]` to have trivial ABI in layout (reviewed by @bjorn3; merged Nov 28)
- [#166663](https://github.com/rust-lang/rust/pull/166663) optimize `ArrayWindows::nth` (authored by @folkertdev; merged Nov 28)
- [#166693](https://github.com/rust-lang/rust/pull/166693) Make function signatures a separate type in `rustc_codegen_llvm` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Nov 28)
- [#166555](https://github.com/rust-lang/rust/pull/166555) switch AllowListWarnRest uses to AllowList (reviewed by @JonathanBrouwer; merged Nov 28)
- [#166670](https://github.com/rust-lang/rust/pull/166670) Add regression test for f16 to 128-bit integer casts (reviewed by @folkertdev; merged Nov 29)
- [#165911](https://github.com/rust-lang/rust/pull/165911) const generics: explain that exprs must be valid in a gca!​ macro when gca\_macroless\_items​ is on (reviewed by @khyperia; bors-approved by @khyperia; merged Nov 30)
- [#166363](https://github.com/rust-lang/rust/pull/166363) respect the win32 vector register budget (authored by @folkertdev; reviewed by @folkertdev; merged Nov 30)
- [#166760](https://github.com/rust-lang/rust/pull/166760) Use data driven tests to tests dominators (reviewed by @oli-obk; bors-approved by @oli-obk; merged Nov 30)

</details>

<details>
<summary>December**: 199 PRs</summary>

- [#166592](https://github.com/rust-lang/rust/pull/166592) Add setting `prepare-jobs` in `bootstrap.toml` (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @jdonszelmann; merged Dec 1)
- [#166679](https://github.com/rust-lang/rust/pull/166679) \[Priroda\] bootstrap ci combined (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 1)
- [#166720](https://github.com/rust-lang/rust/pull/166720) Few perf tweaks and cleanups in simplify\_cfg (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 1)
- [#166794](https://github.com/rust-lang/rust/pull/166794) Ensure the data layout required aggregate alignment is 1 byte (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Dec 1)
- [#166804](https://github.com/rust-lang/rust/pull/166804) Simplify `asm_const_to_str` (authored by @WaffleLapkin; merged Dec 1)
- [#166815](https://github.com/rust-lang/rust/pull/166815) Split MIR construction failure tests into panic=unwind and panic=abort variants (bors-approved by @oli-obk; merged Dec 1)
- [#164829](https://github.com/rust-lang/rust/pull/164829) Use `rustc_parse::Parser` for building `mbe::TokenStream` (authored by @bal-e; bors-approved by @oli-obk; merged Dec 1)
- [#164981](https://github.com/rust-lang/rust/pull/164981) Reflection add TypeId::name (authored by @yara-blue; reviewed by @oli-obk, @yara-blue; bors-approved by @oli-obk; merged Dec 1)
- [#166164](https://github.com/rust-lang/rust/pull/166164) VFE: set `!type` for vtables in constants (authored by @folkertdev; reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Dec 1)
- [#166713](https://github.com/rust-lang/rust/pull/166713) use default field values for `TargetOptions` (authored by @folkertdev; reviewed by @folkertdev; merged Dec 1)
- [#164350](https://github.com/rust-lang/rust/pull/164350) Support leak check for new style region constraint (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Dec 1)
- [#164627](https://github.com/rust-lang/rust/pull/164627) Raw handle macros for field projection experiments (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 1)
- [#166211](https://github.com/rust-lang/rust/pull/166211) Use ComputeCallConv on 32bit x86 (authored by @bjorn3; merged Dec 1)
- [#166610](https://github.com/rust-lang/rust/pull/166610) perf: remove cache in `Marker` (reviewed by @bal-e; merged Dec 1)
- [#166808](https://github.com/rust-lang/rust/pull/166808) Make `Align::from_bytes(0)` an error (reviewed by @bjorn3; merged Dec 1)
- [#166809](https://github.com/rust-lang/rust/pull/166809) run-make-cargo: Override `build.build-dir` in relevant tests (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 1)
- [#166821](https://github.com/rust-lang/rust/pull/166821) Prepare for splitting LTO into a new codegen backend (authored by @bjorn3; merged Dec 1)
- [#166832](https://github.com/rust-lang/rust/pull/166832) Add regression test for \#159557 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 1)
- [#165831](https://github.com/rust-lang/rust/pull/165831) `aarch64-unknown-qtee`: Add unwinding support and target specific libraries required as self-contained (bors-approved by @oli-obk; merged Dec 1)
- [#165870](https://github.com/rust-lang/rust/pull/165870) Improve how we handle builtin `FnAddr` impls (authored by @WaffleLapkin; reviewed by @WaffleLapkin; bors-approved by @oli-obk; merged Dec 1)
- [#164055](https://github.com/rust-lang/rust/pull/164055) don't ignore ambiguity during MIR type check (reviewed by @bjorn3, @oli-obk; FCP-approved by @BoxyUwU, @oli-obk; merged Dec 2)
- [#165525](https://github.com/rust-lang/rust/pull/165525) Add Vega OS target (Tier 3) (reviewed by @bjorn3; merged Dec 2)
- [#158424](https://github.com/rust-lang/rust/pull/158424) Auto-assign, label, and CC lang-docs (+FLS) and edition (bors-approved by @nia-e; merged Dec 2)
- [#166735](https://github.com/rust-lang/rust/pull/166735) Add tests to check Error and Warn on Where Predicates (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 2)
- [#166801](https://github.com/rust-lang/rust/pull/166801) perf: remove cache in `CodegenUnitNameBuilder` (reviewed by @bjorn3; merged Dec 2)
- [#166893](https://github.com/rust-lang/rust/pull/166893) Handle projected APIT bounds when naming anonymous lifetimes in borrowck (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 2)
- [#164898](https://github.com/rust-lang/rust/pull/164898) Don't emit diagnostics during pre-expansion lint attribute parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer, @jdonszelmann; merged Dec 2)
- [#165006](https://github.com/rust-lang/rust/pull/165006) reject Reborrow impls on types with &'static mut fields (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 2)
- [#165852](https://github.com/rust-lang/rust/pull/165852) Make emitting early lints late a delayed bug, rather than an ICE (authored by @JonathanBrouwer; reviewed by @jdonszelmann; merged Dec 2)
- [#164840](https://github.com/rust-lang/rust/pull/164840) report unresolved dyn associated const evaluation during CTFE (bors-approved by @oli-obk; merged Dec 2)
- [#163495](https://github.com/rust-lang/rust/pull/163495) Parallelize AST -\> HIR lowering (reviewed by @oli-obk; merged Dec 3)
- [#166757](https://github.com/rust-lang/rust/pull/166757) use `cfg_select!` for clearer docs (authored by @folkertdev; reviewed by @folkertdev; merged Dec 3)
- [#166933](https://github.com/rust-lang/rust/pull/166933) Add arm64ec-pc-windows-gnullvm target (bors-approved by @folkertdev; merged Dec 3)
- [#166959](https://github.com/rust-lang/rust/pull/166959) Tweak errors when parsing block as statement that was intended as expression (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 3)
- [#166932](https://github.com/rust-lang/rust/pull/166932) Make `TargetOptions::c_int_width` store a `rustc_abi::Integer` (authored by @folkertdev; reviewed by @folkertdev; merged Dec 3)
- [#166980](https://github.com/rust-lang/rust/pull/166980) Add regression test for function-local extern crate suggestions (reviewed by @JonathanBrouwer; merged Dec 3)
- [#166691](https://github.com/rust-lang/rust/pull/166691) `RerunCondition` cleanup (reviewed by @jdonszelmann; merged Dec 4)
- [#166885](https://github.com/rust-lang/rust/pull/166885) Bump rustc-perf + update cargo benchmark for PGO (authored by @JonathanBrouwer; merged Dec 4)
- [#166896](https://github.com/rust-lang/rust/pull/166896) optimize `Layout::repeat_packed` (authored by @folkertdev; reviewed by @folkertdev; merged Dec 4)
- [#166904](https://github.com/rust-lang/rust/pull/166904) Make `allow_self_ty`'s argument lazy (bors-approved by @jdonszelmann; merged Dec 4)
- [#166944](https://github.com/rust-lang/rust/pull/166944) stdarch subtree update (authored by @folkertdev; bors-approved by @folkertdev; merged Dec 4)
- [#166960](https://github.com/rust-lang/rust/pull/166960) \[tiny\] Avoid ICE in suggestion (reviewed by @folkertdev; merged Dec 4)
- [#166983](https://github.com/rust-lang/rust/pull/166983) Use `InterpResult` instead of `InterpErrorKind` (authored by @JonathanBrouwer; merged Dec 4)
- [#167003](https://github.com/rust-lang/rust/pull/167003) remove `CodegenUnitNameBuilder` (bors-approved by @bjorn3; merged Dec 4)
- [#164209](https://github.com/rust-lang/rust/pull/164209) stabilize `-Znext-solver=globally` (FCP-approved by @BoxyUwU, @oli-obk; merged Dec 4)
- [#165862](https://github.com/rust-lang/rust/pull/165862) Implement `core::ops::FnStatic` (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Dec 5)
- [#166531](https://github.com/rust-lang/rust/pull/166531) Add regression test for ICE in method autoderef (reviewed by @folkertdev; bors-approved by @folkertdev; merged Dec 5)
- [#167006](https://github.com/rust-lang/rust/pull/167006) remove AllowListWarnRest completely (reviewed by @JonathanBrouwer; merged Dec 5)
- [#167017](https://github.com/rust-lang/rust/pull/167017) Inline ModuleCodegen::into\_compiled\_module (authored by @bjorn3; merged Dec 5)
- [#167026](https://github.com/rust-lang/rust/pull/167026) Move `check_linkage` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 5)
- [#166800](https://github.com/rust-lang/rust/pull/166800) distingish cross-instance exceptions (reviewed by @bjorn3; merged Dec 5)
- [#164021](https://github.com/rust-lang/rust/pull/164021) add `ppcf128` library API (authored by @folkertdev; reviewed by @folkertdev; merged Dec 5)
- [#166543](https://github.com/rust-lang/rust/pull/166543) feat: unanonymized bound vars in region (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Dec 5)
- [#166908](https://github.com/rust-lang/rust/pull/166908) fix repr\_c\_enums\_larger\_than\_int on repr(C, int) (reviewed by @JonathanBrouwer, @WaffleLapkin; merged Dec 5)
- [#165054](https://github.com/rust-lang/rust/pull/165054) Add Clone, PartialEq and Eq to FromUtf16Error to match FromUtf8Error (FCP-approved by @nia-e; merged Dec 5)
- [#166934](https://github.com/rust-lang/rust/pull/166934) Check for no bound vars earlier to skip some work to anonymize (authored by @jdonszelmann; merged Dec 5)
- [#166608](https://github.com/rust-lang/rust/pull/166608) Split LTO out into a new CodegenBackend method with separate incr comp cache (authored by @bjorn3; reviewed by @bjorn3; merged Dec 5)
- [#167023](https://github.com/rust-lang/rust/pull/167023) Add `cfg(target_c_int = "...")` (authored by @folkertdev; reviewed by @folkertdev; merged Dec 5)
- [#166835](https://github.com/rust-lang/rust/pull/166835) c-variadic: use `PlaceValue` in `va_arg`  (authored by @folkertdev; reviewed by @folkertdev; merged Dec 7)
- [#166957](https://github.com/rust-lang/rust/pull/166957) test that Rust target specifications match clang (authored by @folkertdev; merged Dec 7)
- [#166499](https://github.com/rust-lang/rust/pull/166499) Use lld by default on loongarch64-unknown-linux-gnu on all channels (FCP-approved by @jdonszelmann, @oli-obk; merged Dec 7)
- [#167182](https://github.com/rust-lang/rust/pull/167182) Revert "bump libffi and cc" (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 7)
- [#167140](https://github.com/rust-lang/rust/pull/167140) Bump the rustc-perf submodule (bors-approved by @JonathanBrouwer; merged Dec 7)
- [#167172](https://github.com/rust-lang/rust/pull/167172) Add DragonFly BSD target documentation and maintainer (bors-approved by @oli-obk; merged Dec 7)
- [#167184](https://github.com/rust-lang/rust/pull/167184) interpret: correctly handle check\_ptr\_access for all Size values (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 7)
- [#161943](https://github.com/rust-lang/rust/pull/161943) Only suggest intrinsics when the core\_intrinsics feature is enabled (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 7)
- [#167186](https://github.com/rust-lang/rust/pull/167186) Add `is_unit` to `rustc_type_ir::inherent::Ty` (reviewed by @JonathanBrouwer; merged Dec 7)
- [#167198](https://github.com/rust-lang/rust/pull/167198) Add regression comments to target lists (reviewed by @JonathanBrouwer; merged Dec 7)
- [#166791](https://github.com/rust-lang/rust/pull/166791) Check privacy in anon const bodies (authored by @oli-obk; merged Dec 7)
- [#167002](https://github.com/rust-lang/rust/pull/167002) Fix x86 argument passing ABI for small integers (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Dec 7)
- [#163936](https://github.com/rust-lang/rust/pull/163936) trait\_selection: Restore type-op solver constraints (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Dec 7)
- [#167168](https://github.com/rust-lang/rust/pull/167168) \[tiny\] Point at `include!` on macro expansion errors (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#167196](https://github.com/rust-lang/rust/pull/167196) tests: Move the only benchmark test from `ui/bench` to `ui/iterators` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 8)
- [#166175](https://github.com/rust-lang/rust/pull/166175) Use `__fastfail()` for `crash()` on Windows (reviewed by @bjorn3; merged Dec 8)
- [#167185](https://github.com/rust-lang/rust/pull/167185) upgrade cc to version 1.7 (bors-approved by @JonathanBrouwer; merged Dec 8)
- [#166937](https://github.com/rust-lang/rust/pull/166937) reflection: querying non-generic inherent items from adts (authored by @Tess4552; reviewed by @Tess4552, @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#167173](https://github.com/rust-lang/rust/pull/167173) std\_detect: Recognize feature stability gates on all architectures (reviewed by @folkertdev; bors-approved by @folkertdev; merged Dec 8)
- [#166550](https://github.com/rust-lang/rust/pull/166550) remove unreferenced locals in mir\_promoted (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#166683](https://github.com/rust-lang/rust/pull/166683) resolve relative paths in `-Zcrate-attr` attributes from the crate root (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#167061](https://github.com/rust-lang/rust/pull/167061) Lint against `NonNull<Code>` comparisons with fn-ptr comparison lint (authored by @WaffleLapkin; reviewed by @WaffleLapkin, @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#167213](https://github.com/rust-lang/rust/pull/167213) Taint mir bodies when normalizing types or constants fails (authored by @oli-obk; bors-approved by @folkertdev; merged Dec 8)
- [#167222](https://github.com/rust-lang/rust/pull/167222) \[Debugger Visualizers\] Force array formatting for `[u8; N]` and `[i8; N]` on LLDB (reviewed by @folkertdev; merged Dec 8)
- [#166298](https://github.com/rust-lang/rust/pull/166298) Move `va_arg` handling to `rustc_codegen_ssa` (reviewed by @bjorn3, @folkertdev; bors-approved by @folkertdev; merged Dec 8)
- [#167135](https://github.com/rust-lang/rust/pull/167135) view-types: implement the missing bits for `next-trait-solver` (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 8)
- [#166602](https://github.com/rust-lang/rust/pull/166602) Detect invalid discriminants/repr combinations early (authored by @oli-obk; merged Dec 9)
- [#166930](https://github.com/rust-lang/rust/pull/166930) Add benchmark\_jobs to bootstrap.toml (authored by @JonathanBrouwer; reviewed by @jdonszelmann; merged Dec 9)
- [#167214](https://github.com/rust-lang/rust/pull/167214) Don't ICE if normalization failed due to previous errors (authored by @oli-obk; merged Dec 9)
- [#167256](https://github.com/rust-lang/rust/pull/167256) Remove -Znext-solver=coherence to doctests run through cargo (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 9)
- [#167271](https://github.com/rust-lang/rust/pull/167271) Add Ahmad as maintainer for hexagon QuRT (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 9)
- [#165845](https://github.com/rust-lang/rust/pull/165845) Change the return type of `Ty::kind` from `&TyKind` to `TyKind` (attempt 2) (reviewed by @BoxyUwU; merged Dec 9)
- [#163593](https://github.com/rust-lang/rust/pull/163593) Print const types in E0308 when values look identical (reviewed by @khyperia; bors-approved by @khyperia; merged Dec 9)
- [#166938](https://github.com/rust-lang/rust/pull/166938) Fix reparsing expressions as meta-items (authored by @JonathanBrouwer; merged Dec 9)
- [#166927](https://github.com/rust-lang/rust/pull/166927) clean up default obligations, and maybe speed it up a little (authored by @jdonszelmann; merged Dec 9)
- [#167288](https://github.com/rust-lang/rust/pull/167288) add missing 'public counterpart' docs for some intrinsics (reviewed by @JonathanBrouwer; merged Dec 9)
- [#167223](https://github.com/rust-lang/rust/pull/167223) Improve 'configured out' diagnostic for multiple features (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 9)
- [#167293](https://github.com/rust-lang/rust/pull/167293) split-dwarf-out-dir: exclude from crate SVH hashing (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 9)
- [#165745](https://github.com/rust-lang/rust/pull/165745) Don't ICE when a guard condition is a place of type `!` (reviewed by @WaffleLapkin; bors-approved by @WaffleLapkin; merged Dec 9)
- [#166911](https://github.com/rust-lang/rust/pull/166911) Refactor data layout parsing to reject duplicate entries (reviewed by @bjorn3; bors-approved by @bjorn3; merged Dec 9)
- [#166077](https://github.com/rust-lang/rust/pull/166077) Always use CTFE to evaluate const patterns (reviewed by @khyperia; merged Dec 10)
- [#167346](https://github.com/rust-lang/rust/pull/167346) Drop DepGraph together with TyCtxt (authored by @bjorn3; merged Dec 10)
- [#166881](https://github.com/rust-lang/rust/pull/166881) Move `check_diagnostic_on_move` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 10)
- [#167344](https://github.com/rust-lang/rust/pull/167344) const intrinsic calls: do not require feature gates for local definitions (bors-approved by @oli-obk; merged Dec 10)
- [#167387](https://github.com/rust-lang/rust/pull/167387) Use `7zip` instead of `unzip` to extract `mingw.zip` (authored by @JonathanBrouwer; merged Dec 11)
- [#163555](https://github.com/rust-lang/rust/pull/163555) Refactor how lints define future incompatibility (authored by @WaffleLapkin; reviewed by @WaffleLapkin, @jdonszelmann; merged Dec 11)
- [#165089](https://github.com/rust-lang/rust/pull/165089) std: stabilize windows\_unix\_domain\_sockets (FCP-approved by @nia-e; merged Dec 11)
- [#165461](https://github.com/rust-lang/rust/pull/165461) `x setup`: ask if warnings should (not) be denied (authored by @WaffleLapkin; reviewed by @WaffleLapkin; merged Dec 11)
- [#166978](https://github.com/rust-lang/rust/pull/166978) Skip creating WF obligations for trivially well-formed terms (bors-approved by @jdonszelmann; merged Dec 11)
- [#167010](https://github.com/rust-lang/rust/pull/167010) Fix grammar in map\_unit\_fn lint message (bors-approved by @jdonszelmann; merged Dec 11)
- [#167084](https://github.com/rust-lang/rust/pull/167084) Move `check_doc_fake_variadic` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 11)
- [#167127](https://github.com/rust-lang/rust/pull/167127) Add `internal` flag in `#[unstable]` attribute to distinguish experim… (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 11)
- [#167137](https://github.com/rust-lang/rust/pull/167137) Add `enum Signedness` to `rustc_abi` (reviewed by @folkertdev; bors-approved by @folkertdev; merged Dec 11)
- [#167380](https://github.com/rust-lang/rust/pull/167380) Fix ICE when rustc gets interrupted between main and LTO incr comp session finalization (authored by @bjorn3; merged Dec 11)
- [#159843](https://github.com/rust-lang/rust/pull/159843) Rename symbols rather than add symbol aliases for EIIs when possible (authored by @bjorn3; reviewed by @bjorn3; merged Dec 11)
- [#167204](https://github.com/rust-lang/rust/pull/167204) Improve the precision for the fast path through bound var anonymization (authored by @jdonszelmann; merged Dec 11)
- [#165141](https://github.com/rust-lang/rust/pull/165141) Reflection: get VariantId at runtime (authored by @yara-blue; reviewed by @oli-obk, @yara-blue; bors-approved by @oli-obk; merged Dec 11)
- [#167433](https://github.com/rust-lang/rust/pull/167433) reflection: filter empty name in associated item query (authored by @Tess4552; reviewed by @oli-obk; merged Dec 11)
- [#162159](https://github.com/rust-lang/rust/pull/162159) trait\_solver: Add minimal coroutine binder assumptions (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Dec 12)
- [#167050](https://github.com/rust-lang/rust/pull/167050) CI: Use the latest MSVC for aarch64 and i686 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 12)
- [#167438](https://github.com/rust-lang/rust/pull/167438) remove `#[doc(cfg(true))]` from `core::ffi` primitives (authored by @folkertdev; reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 12)
- [#166715](https://github.com/rust-lang/rust/pull/166715) vfe: annotate non-prefix vtables (authored by @folkertdev; reviewed by @WaffleLapkin, @folkertdev; bors-approved by @WaffleLapkin; merged Dec 12)
- [#167455](https://github.com/rust-lang/rust/pull/167455) Remove docs for removed param (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 12)
- [#167450](https://github.com/rust-lang/rust/pull/167450) \[beta\] backports (authored by @JonathanBrouwer; merged Dec 12)
- [#167469](https://github.com/rust-lang/rust/pull/167469) Fix error code extraction to include E prefix (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 12)
- [#162425](https://github.com/rust-lang/rust/pull/162425) coverage: Migrate branch coverage to use CoveragePoint and HIR analysis (reviewed by @BoxyUwU; bors-approved by @BoxyUwU; merged Dec 12)
- [#167445](https://github.com/rust-lang/rust/pull/167445) Enable EII tests without default impls on MinGW (authored by @bjorn3; reviewed by @JonathanBrouwer; merged Dec 13)
- [#166351](https://github.com/rust-lang/rust/pull/166351) Error when `#[export_name]` is used on invalid targets (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Dec 13)
- [#166107](https://github.com/rust-lang/rust/pull/166107) Support reborrow and coerce-shared for enums (reviewed by @oli-obk; merged Dec 13)
- [#167468](https://github.com/rust-lang/rust/pull/167468) Add 1024 to sigstack\_size() until we get \_SC\_MINSIGSTKSZ (reviewed by @JonathanBrouwer; merged Dec 13)
- [#164294](https://github.com/rust-lang/rust/pull/164294) Add a regression test for mgca ICE when direct consts are of unsized enum types (bors-approved by @khyperia; merged Dec 14)
- [#167098](https://github.com/rust-lang/rust/pull/167098) Suggest `else if` for `elseif`, `elsif` and `elif` (reviewed by @khyperia; bors-approved by @khyperia; merged Dec 14)
- [#167116](https://github.com/rust-lang/rust/pull/167116) Make `vtable_entries` fallible for erroneous impls (bors-approved by @oli-obk; merged Dec 14)
- [#167506](https://github.com/rust-lang/rust/pull/167506) Fix `gca!(Unit)` bypassing the `gca_adts` feature (bors-approved by @khyperia; merged Dec 14)
- [#167519](https://github.com/rust-lang/rust/pull/167519) Reject splat with fn arg const params (bors-approved by @khyperia; merged Dec 14)
- [#167555](https://github.com/rust-lang/rust/pull/167555) rustc\_codegen\_cranelift subtree update (authored by @bjorn3; merged Dec 14)
- [#157914](https://github.com/rust-lang/rust/pull/157914) compiler-builtins: make compiler-rt archives reproducible on Windows (reviewed by @bjorn3; merged Dec 14)
- [#167458](https://github.com/rust-lang/rust/pull/167458)   Do not write long type paths to disk for `expect`ed lints  (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 14)
- [#167495](https://github.com/rust-lang/rust/pull/167495) Move `check_diagnostic_on_type_error` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 14)
- [#167541](https://github.com/rust-lang/rust/pull/167541) Add regression test for incomplete expression in global\_asm (reviewed by @JonathanBrouwer; merged Dec 14)
- [#167546](https://github.com/rust-lang/rust/pull/167546) Inline `check_lint_name` (authored by @JonathanBrouwer; merged Dec 14)
- [#167538](https://github.com/rust-lang/rust/pull/167538) gca const item where bound unchecked (reviewed by @khyperia; merged Dec 14)
- [#167517](https://github.com/rust-lang/rust/pull/167517) Add `target_c_*` cfgs (authored by @folkertdev; reviewed by @folkertdev; merged Dec 15)
- [#166846](https://github.com/rust-lang/rust/pull/166846) Fix ICE when the first fn parameter is a TAIT whose hidden type is a closure (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 15)
- [#167559](https://github.com/rust-lang/rust/pull/167559) Check clauses before evaluating const (authored by @khyperia; reviewed by @khyperia, @oli-obk; bors-approved by @oli-obk; merged Dec 15)
- [#167570](https://github.com/rust-lang/rust/pull/167570) miri: fn ptr casts should only require validity (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 15)
- [#167599](https://github.com/rust-lang/rust/pull/167599) Assorted AST cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 15)
- [#167444](https://github.com/rust-lang/rust/pull/167444) support creating `ProbeContext` with `InferCtxt` instead of `FnCtxt` (authored by @Tess4552; reviewed by @oli-obk; merged Dec 15)
- [#167578](https://github.com/rust-lang/rust/pull/167578) Suggest Rust format for Python `!r` and `!s` conversions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 15)
- [#161154](https://github.com/rust-lang/rust/pull/161154) Fix known alias liveness issues (reviewed by @oli-obk; FCP-approved by @BoxyUwU, @oli-obk; merged Dec 16)
- [#167381](https://github.com/rust-lang/rust/pull/167381) reflection: add fn\_def\_to\_code method on TypeId (authored by @Tess4552; reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 16)
- [#167615](https://github.com/rust-lang/rust/pull/167615) Fix some incorrect hir visitors (authored by @khyperia; reviewed by @oli-obk; merged Dec 16)
- [#167625](https://github.com/rust-lang/rust/pull/167625) Find the dereferenced argument by span in the remove-deref suggestion (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 16)
- [#165126](https://github.com/rust-lang/rust/pull/165126) Handle repr(transparent) unions like inner type for KCFI (reviewed by @bjorn3; bors-approved by @bjorn3; merged Dec 16)
- [#167668](https://github.com/rust-lang/rust/pull/167668) fix: Constant is being evaluated despite failing const\_precise\_live\_drops (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 16)
- [#165921](https://github.com/rust-lang/rust/pull/165921) Allocator: Document memory ownership, remove disjointness (FCP-approved by @nia-e; merged Dec 17)
- [#165932](https://github.com/rust-lang/rust/pull/165932) std: Add initial support for the `wasm32-webp2` target (bors-approved by @JonathanBrouwer; merged Dec 17)
- [#167231](https://github.com/rust-lang/rust/pull/167231) Pass c variadic complex float (authored by @folkertdev; reviewed by @folkertdev; merged Dec 17)
- [#167497](https://github.com/rust-lang/rust/pull/167497) Fix ICE in `min_specialization` on inherent associated types in impl headers (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 17)
- [#167677](https://github.com/rust-lang/rust/pull/167677) Remove `rustc_ast::util` (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 17)
- [#167705](https://github.com/rust-lang/rust/pull/167705) test that zeroing a fresh allocation optimizes to `__rust_alloc_zeroed` (authored by @folkertdev; merged Dec 17)
- [#167745](https://github.com/rust-lang/rust/pull/167745) \[beta\] backports (authored by @JonathanBrouwer; merged Dec 17)
- [#167611](https://github.com/rust-lang/rust/pull/167611) Abby: Add an option to enable the new constraints but not assumptions (bors-approved by @khyperia; merged Dec 18)
- [#167633](https://github.com/rust-lang/rust/pull/167633) Check generic params in const args of TAIT hidden types (bors-approved by @khyperia; merged Dec 18)
- [#167669](https://github.com/rust-lang/rust/pull/167669) fix(cfi): Don't transform methods of uncallable trait objects (bors-approved by @oli-obk; merged Dec 18)
- [#167065](https://github.com/rust-lang/rust/pull/167065) run-make-cargo/panic-strategies: use vendored sources if available (reviewed by @bjorn3; merged Dec 18)
- [#167206](https://github.com/rust-lang/rust/pull/167206) va\_arg: code cleanup (authored by @folkertdev; reviewed by @folkertdev; merged Dec 18)
- [#167395](https://github.com/rust-lang/rust/pull/167395) f16b constants (reviewed by @folkertdev; bors-approved by @folkertdev; merged Dec 18)
- [#167557](https://github.com/rust-lang/rust/pull/167557) Fix ICE with invalid param patterns in bodyless functions (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#167616](https://github.com/rust-lang/rust/pull/167616) Move `check_doc_masked` to attribute parser (reviewed by @JonathanBrouwer; merged Dec 18)
- [#167722](https://github.com/rust-lang/rust/pull/167722) Attr path cleanups (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#164436](https://github.com/rust-lang/rust/pull/164436) \[PAC\] Allow mangled rust\_eh\_personality in pauth-attr-special-funcs test (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 18)
- [#166587](https://github.com/rust-lang/rust/pull/166587) view-types: add a `view_projection!()` macro (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 18)
- [#166922](https://github.com/rust-lang/rust/pull/166922) Add test showing forced keywords survive translation between libproc\_macro's & rustc's `TokenStream` (reviewed by @Camelid; bors-approved by @Camelid; merged Dec 18)
- [#167491](https://github.com/rust-lang/rust/pull/167491) Tweak non-const method errors in const context (reviewed by @khyperia; bors-approved by @khyperia; merged Dec 18)
- [#167550](https://github.com/rust-lang/rust/pull/167550) Make a target group for expressions (authored by @JonathanBrouwer; merged Dec 18)
- [#167699](https://github.com/rust-lang/rust/pull/167699) Remove redundant layout variant fields (authored by @oli-obk; reviewed by @oli-obk; merged Dec 18)
- [#167746](https://github.com/rust-lang/rust/pull/167746) Avoid trying to improve diagnostics when enough other diagnostics have already pointed at the issue (authored by @oli-obk; merged Dec 18)
- [#167785](https://github.com/rust-lang/rust/pull/167785) \[tiny\] Use verbose suggestion for \`pat\_param (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#167787](https://github.com/rust-lang/rust/pull/167787) \[tiny\] Use verbose suggestion for missing type in const or static (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#167594](https://github.com/rust-lang/rust/pull/167594) Move `check_diagnostic_on_const` into the attribute parser (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#167617](https://github.com/rust-lang/rust/pull/167617) BinaryHeap: make clone\_from match clone, drop AllocatorNightly bound … (bors-approved by @nia-e; merged Dec 18)
- [#167786](https://github.com/rust-lang/rust/pull/167786) \[tiny\] Make some fn\_ctxt suggestions explicitly verbose (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#166247](https://github.com/rust-lang/rust/pull/166247) global\_allocator attribute macro: add global allocator intrinsic calls for miri (reviewed by @bjorn3; merged Dec 18)
- [#167547](https://github.com/rust-lang/rust/pull/167547) Do not leak inference from where-clause candidates (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 18)
- [#167792](https://github.com/rust-lang/rust/pull/167792) \[tiny\] Use verbose suggestions in lints (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#167801](https://github.com/rust-lang/rust/pull/167801) interpret: remove unused after\_stack\_frame\_init hook (reviewed by @oli-obk; merged Dec 18)
- [#167813](https://github.com/rust-lang/rust/pull/167813) Bump the version number to 1.103.0 (authored by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 18)
- [#164200](https://github.com/rust-lang/rust/pull/164200) Guarantee that the global allocator never unwinds (reviewed by @bjorn3; FCP-approved by @nia-e; merged Dec 19)
- [#167562](https://github.com/rust-lang/rust/pull/167562) atomics: clarify mixed-size-access description (bors-approved by @m-ou-se; merged Dec 19)
- [#167765](https://github.com/rust-lang/rust/pull/167765) Use `short_string` instead of custom type shortening in overflow errors (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 19)
- [#166501](https://github.com/rust-lang/rust/pull/166501) Add unstable flag for emitting debuginfo for constant integer items up to 64 bits⁠ (reviewed by @oli-obk; bors-approved by @oli-obk; merged Dec 19)
- [#165714](https://github.com/rust-lang/rust/pull/165714) rustdoc: Simplify tabs handling in "settings" popover (FCP-approved by @Camelid; merged Dec 19)
- [#167884](https://github.com/rust-lang/rust/pull/167884) Avoid automatic `try_into` fixes for integers before Rust 2021 (reviewed by @JonathanBrouwer; bors-approved by @JonathanBrouwer; merged Dec 20)
- [#167858](https://github.com/rust-lang/rust/pull/167858) fix aarch64 c-variadic ABI for HFAs (authored by @folkertdev; reviewed by @folkertdev; merged Dec 20)
- [#167549](https://github.com/rust-lang/rust/pull/167549) Move lint `CrateLevelOnly` diagnostic to attr parsing (authored by @JonathanBrouwer; reviewed by @JonathanBrouwer; merged Dec 20)
- [#166965](https://github.com/rust-lang/rust/pull/166965) fix incremental tracking of compiler options (reviewed by @bjorn3; merged Dec 20)
- [#167552](https://github.com/rust-lang/rust/pull/167552) Remove lint attribute `cx.parse_filter` hack (authored by @JonathanBrouwer; merged Dec 20)
- [#167741](https://github.com/rust-lang/rust/pull/167741) Categorize recursive static errors as invalid program errors (authored by @oli-obk; merged Dec 20)
- [#167706](https://github.com/rust-lang/rust/pull/167706) complex numbers: add c-variadic support on x86 and x86\_64 (authored by @folkertdev; reviewed by @folkertdev; merged Dec 20)
- [#167904](https://github.com/rust-lang/rust/pull/167904) reflection: add TypeId::align (authored by @yara-blue; reviewed by @oli-obk, @yara-blue; merged Dec 20)

</details>
