+++
title = "Example blog post with a decent length title"
date = 2026-11-25
authors = ["Erik Jonkers"]
draft = true # drafts are only rendered with `zola serve --drafts`

[taxonomies]
tags = ["announcement"]

[extra]
# image = "/images/blog/example.png"  # Optional share image (og:image).
# externalLink = "https://blog.rust-lang.org/..."  # Optional: list a post hosted elsewhere.
# source = "Rust Blog"  # Name of the external site, shown with externalLink.
+++

This first paragraph is the summary shown on the blog overview page.

<!-- more -->

Everything after the `<!-- more -->` marker is only shown on the post itself.

### Code

```rust
fn main() {
    println!("Hello, RustNL!");
}
```

### Table

| Month          | Total merged PRs¹ | Authored  | Reviewed   | Approved   | **Combined**   |
| :------------- | ----------------: | --------: | ---------: | ---------: | -------------: |
| October        |               768 |  65 (8%)  | 143 (19%)  | 141 (18%)  | **226 (29%)**  |
| November       |               791 |  93 (12%) | 166 (21%)  | 131 (17%)  | **242 (31%)**  |
| December²      |               401 |  53 (13%) | 102 (25%)  |  84 (21%)  | **147 (37%)**  |
