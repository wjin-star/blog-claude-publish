# Monte Carlo WordPress Publishing Agent — Team Guide

Use this guide to set up and use the Claude-powered WordPress publishing agent for montecarlodata.com.

---

## What This Is

This is a Claude Code project that connects to the Monte Carlo WordPress site via the REST API. Instead of logging into WordPress to create or edit posts, you work directly with Claude in natural language. Claude handles formatting, block structure, categories, TOC generation, and more.

---

## One-Time Setup

### 1. Install Claude Code

Download and install Claude Code from [claude.ai/download](https://claude.ai/download). Sign in with your Monte Carlo Claude for Teams account.

### 2. Clone the repository

```bash
git clone https://github.com/wjin-star/blog-claude-publish.git
cd blog-claude-publish
```

### 3. Set up your credentials

```bash
cp .env.template .env
```

Open `.env` and fill in your personal WordPress credentials:

```
WP_URL=https://montecarlodata.com
WP_USERNAME=your-wp-username
WP_APP_PASSWORD=your-app-password
```

**How to get your WordPress Application Password:**
1. Log in to [montecarlodata.com/wp-admin](https://www.montecarlodata.com/wp-admin)
2. Go to **Users → Profile**
3. Scroll down to **Application Passwords**
4. Enter a name (e.g. "Claude Agent") and click **Add New Application Password**
5. Copy the generated password into your `.env` file

> Your `.env` file is excluded from git and will never be committed. Keep your app password private.

### 4. Open the project in Claude Code

Open the `blog-claude-publish` folder in Claude Code. The agent loads automatically — you'll see the WordPress instructions ready to use.

### 5. Verify your connection

Ask Claude: *"List recent posts"*

You should see a list of recent published posts with IDs and URLs. If you get a 401 error, double-check your username and app password in `.env`.

---

## Day-to-Day Usage

### Publishing a blog post from a Google Doc

```
Post this blog: [Google Doc URL]
```

Claude will fetch the content, convert it to WordPress block format, and save it as a draft. It will never publish without you explicitly asking.

### Adding a table of contents

```
Add a table of contents to post [ID]
```

Claude adds a Rank Math TOC block that renders as a sticky left-side nav on desktop, with links to each H2 section.

### Changing post details

```
Change the author to [Name]
Change the category to [Category]
Set the featured image to media ID [X]
Update post [ID] title to [New Title]
```

### Rewriting an existing post

```
Rewrite this post: [URL]
```

Claude fetches the post, rewrites it for clarity and structure, and saves a new draft. The original post is not touched.

### Publishing a draft

```
Publish post [ID]
```

By default everything is saved as a draft. You must explicitly ask to publish.

### Listing recent posts

```
List recent posts
```

Returns the latest published posts with their IDs and URLs.

---

## Keeping Your Instructions Up to Date

When Wayne updates `CLAUDE.md` with new instructions or patterns, pull the latest before your session:

```bash
git pull
```

This ensures you're always using the current agent behavior.

---

## Tips

- **Always review drafts before publishing.** Claude saves as draft by default — check the post in wp-admin before going live.
- **Reference posts by ID.** When asking Claude to edit a specific post, use the numeric post ID (e.g. `post 19157`). Claude can look up IDs by listing recent posts.
- **Be specific about categories and authors.** Claude will use the exact names you provide to match WordPress taxonomy and user records.
- **Featured images must exist in WordPress media.** Claude can assign a featured image by media ID but cannot upload new images from scratch.

---

## Getting Help

Ask Claude anything about the WordPress site — it can look up posts, categories, users, and media. If something goes wrong, describe what you were trying to do and Claude will troubleshoot.
