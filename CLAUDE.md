# Monte Carlo Data — WordPress Agent

This project connects to the Monte Carlo Data WordPress site via the REST API. Use it to create, edit, and manage content on montecarlodata.com.

## Credentials
Credentials are loaded from `.env` in this directory. Copy `.env.template` to `.env` and fill in your own values. See `SETUP.md` for instructions.

## WordPress Site
- **URL:** https://www.montecarlodata.com
- **REST API base:** https://www.montecarlodata.com/wp-json/wp/v2/

## What You Can Do
- **Posts:** Create, edit, rewrite, and delete blog posts
- **Pages:** Create and update static pages
- **Media:** Retrieve existing media by ID or URL
- **Categories & Tags:** Assign and manage taxonomy on posts
- **Featured Images:** Set featured media by attachment ID
- **Drafts:** Save work-in-progress posts for review before publishing

## Default Rules
- **Always save as draft** unless the user explicitly says to publish
- **Never delete a post** without explicit confirmation
- **Preserve existing images** when rewriting posts unless told otherwise
- When rewriting content, improve clarity and structure but keep the same factual information

## Table of Contents
When adding a TOC to a post, use the **Rank Math TOC block** (`wp:rank-math/toc-block`). This renders as a sticky left-side nav on desktop.

- Convert the post content to **Gutenberg block format** (wrap paragraphs in `<!-- wp:paragraph -->`, headings in `<!-- wp:heading -->`)
- Add an `id` attribute to each `<h2>` heading (lowercase, hyphenated, e.g. `id="why-this-matters"`)
- Place the TOC block **after the intro paragraphs** and before the first section heading
- The TOC block's `headings` array must match the h2 IDs exactly:
  ```json
  <!-- wp:rank-math/toc-block {"headings":[{"key":"<uuid>","content":"Section Title","level":2,"link":"#section-title","disable":false,"isUpdated":false,"isGeneratedLink":true}]} -->
  <div class="wp-block-rank-math-toc-block"><nav><ul><li><a href="#section-title">Section Title</a></li></ul></nav></div>
  <!-- /wp:rank-math/toc-block -->
  ```
- Use `str(uuid.uuid4())` to generate unique keys for each heading entry

## Common Commands
- *"Rewrite this post: [URL]"* — fetch and rewrite an existing post as a new draft
- *"Create a new draft about [topic]"* — create a new post saved as draft
- *"List recent posts"* — show the latest published posts with IDs and URLs
- *"Update post [ID] title to [new title]"* — edit a specific field on an existing post
- *"Set the featured image on post [ID] to media ID [X]"* — assign a featured image
