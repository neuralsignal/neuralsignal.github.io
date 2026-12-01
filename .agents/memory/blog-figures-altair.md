---
name: blog-figures-altair
description: "Writing plotting code for a blog post or web page → Altair/Vega-Lite with the blog theme, transparent background, `#6B7280` axis labels; matplotlib only for exploratory notebooks and print papers"
type: feedback
status: active
verified: true
evidence:
- migrated from Claude auto-memory feedback_plotting_library.md (2026-12-01)
- _includes/scripts/vega.html
as_of: 2026-12-01
valid_to: null
---

**Make blog and web figures with Altair / Vega-Lite, not matplotlib or Plotly.**

**When it applies:** a figure for `_posts/` or any page of this site. Exploratory notebooks and
academic papers (static print figures) may use matplotlib.

- Use the custom blog theme from `notebook_ideas/WRITING_STYLE_GUIDE.md` (sibling repo
  `neuralsignal/notebook_ideas`): `transparent` background, `#6B7280` for axis labels, the
  `BLOG_COLORS` palette.
- Diagrams: inline SVG with `currentColor`, or Mermaid.
- The page loads Vega through `_includes/scripts/vega.html`.

**Why:** the site has a dark mode (`data-theme='dark'`). A white-background PNG breaks on dark
pages; Altair renders SVG whose text the CSS can restyle.

Dropped on migration: a note that posts render inside a homepage accordion
(`_includes/homepage_blog.html`); that include no longer exists.
