# Monte Carlo WordPress Publishing Agent — Team Guide

Use this guide to set up and use the Claude-powered WordPress publishing agent for montecarlodata.com.

---

## What This Is

This is a Claude Code project that connects to the Monte Carlo WordPress site via the REST API. Instead of logging into WordPress to create or edit posts, you work directly with Claude in natural language. Claude handles formatting, block structure, categories, TOC generation, and more.

---

## One-Time Setup

### 1. Install Claude Code

Download and install Claude Code from [claude.ai/download](https://claude.ai/download). Sign in with your Monte Carlo Claude for Teams account.

### 2. Download the project files

You'll use the **Terminal** app (built into every Mac) to download the project. Don't worry — you only need to run two short commands and you won't need to understand them in depth.

**Open Terminal:**
- Press **Command + Space** to open Spotlight search
- Type `Terminal` and press **Enter**
- A window with a black or white background and a blinking cursor will open — that's the Terminal

**Run these two commands** (copy and paste each line, then press **Enter** after each one):

```
git clone https://github.com/wjin-star/blog-claude-publish.git
```

```
cd blog-claude-publish
```

What this does: the first command downloads the project folder to your computer (into your home folder by default). The second command navigates into that folder. You'll use this same Terminal window for step 3.

> If you see an error that says `git: command not found`, you need to install Git first. Go to [git-scm.com/download/mac](https://git-scm.com/download/mac) and follow the installer, then come back and repeat the two commands above.

### 3. Set up your credentials

The project needs your personal WordPress login details to post on your behalf. These are stored in a private file called `.env` that lives only on your computer and is never shared.

**Step 3a — Create your credentials file**

In the same Terminal window from step 2, run:

```
cp .env.template .env
```

This creates your private credentials file from a template.

**Step 3b — Open the file to edit it**

```
open -e .env
```

This opens the `.env` file in TextEdit. You'll see three lines that look like this:

```
WP_URL=https://montecarlodata.com
WP_USERNAME=
WP_APP_PASSWORD=
```

Fill in your WordPress username after `WP_USERNAME=` and your application password after `WP_APP_PASSWORD=` (you'll get this in the next step). Leave `WP_URL` as-is.

**Step 3c — Get your WordPress Application Password**

An Application Password is a special password just for Claude — it's separate from your regular WordPress login password.

1. Log in to [montecarlodata.com/wp-admin](https://www.montecarlodata.com/wp-admin)
2. Click your name in the top-right corner, then click **Edit Profile**
3. Scroll all the way down to the **Application Passwords** section
4. In the "New Application Password Name" field, type `Claude Agent`
5. Click **Add New Application Password**
6. WordPress will show you a password like `xxxx xxxx xxxx xxxx xxxx xxxx` — **copy it immediately** (it won't be shown again)
7. Paste it after `WP_APP_PASSWORD=` in your `.env` file in TextEdit

Save the TextEdit file (**Command + S**) and close it.

> Your `.env` file is excluded from the shared repository and will never be uploaded to GitHub. Your credentials stay on your machine only.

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

When Wayne updates the agent instructions, you'll need to pull the latest version before your session. This takes 10 seconds.

1. Open **Terminal** (Command + Space, type Terminal, press Enter)
2. Navigate to the project folder:
   ```
   cd blog-claude-publish
   ```
3. Download the latest instructions:
   ```
   git pull
   ```

That's it. The next time you open the folder in Claude Code, it will use the updated instructions automatically.

---

## Tips

- **Always review drafts before publishing.** Claude saves as draft by default — check the post in wp-admin before going live.
- **Reference posts by ID.** When asking Claude to edit a specific post, use the numeric post ID (e.g. `post 19157`). Claude can look up IDs by listing recent posts.
- **Be specific about categories and authors.** Claude will use the exact names you provide to match WordPress taxonomy and user records.
- **Featured images must exist in WordPress media.** Claude can assign a featured image by media ID but cannot upload new images from scratch.

---

## Getting Help

Ask Claude anything about the WordPress site — it can look up posts, categories, users, and media. If something goes wrong, describe what you were trying to do and Claude will troubleshoot.
