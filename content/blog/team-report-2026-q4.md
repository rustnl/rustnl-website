+++
title = "Rust Maintainers Team report Q4 2026"
date = 2026-12-15
authors = ["Erik Jonkers"]
draft = true # drafts are only rendered with `zola serve --drafts`

[taxonomies]
tags = ["report"]

[extra]
# image = "/images/blog/example.png"  # Optional share image (og:image).
# externalLink = "https://blog.rust-lang.org/..."  # Optional: list a post hosted elsewhere.
# source = "Rust Blog"  # Name of the external site, shown with externalLink.
+++

## RustNL and partners

### Merged pull requests on [rust-lang/rust](https://github.com/rust-lang/rust)

Contributions by RustNL's Rust Maintainers.

| Month          | Total merged PRs¹ | Authored  | Reviewed   | Approved   | **Combined**   |
| :------------- | ----------------: | --------: | ---------: | ---------: | -------------: |
| October        |               768 |  65 (8%)  | 143 (19%)  | 141 (18%)  | **226 (29%)**  |
| November       |               791 |  93 (12%) | 166 (21%)  | 131 (17%)  | **242 (31%)**  |
| December²      |               401 |  53 (13%) | 102 (25%)  |  84 (21%)  | **147 (37%)**  |

### Percentages weighted by change size¹

| Month     | Authored | Reviewed | Approved | **Combined** |
| :-------- | -------: | -------: | -------: | -----------: |
| October   |       9% |      23% |      21% |      **31%** |
| November  |      16% |      26% |      16% |      **34%** |
| December² |      17% |      35% |      30% |      **47%** |

### Percentages weighted by number of comments¹

| Month     | Authored | Reviewed | Approved | **Combined** |
| :-------- | -------: | -------: | -------: | -----------: |
| October   |       8% |      31% |      24% |      **39%** |
| November  |      15% |      34% |      21% |      **41%** |
| December² |      15% |      37% |      24% |      **48%** |

---

¹ Excluding rollups.<br>
² So far, until December 16th.

**Methodology**

- **Change-size weight** = `min(2000, max(additions, deletions))`
- **Comment weight** = GitHub's total comment count for the PR
- Each percentage is the covered weight divided by all non-rollup PR weight that month.
