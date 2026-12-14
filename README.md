# CandidHR Docs — Testing Team Guide

This guide explains how to edit pages, add images, preview the docs locally, and publish changes.

---

## Editing a Page

Every page is an `.mdx` file inside the `docs/` folder. MDX is Markdown with optional React components.

**To edit text:**
1. Find the right file using the [CONTENT_MAP.md](./CONTENT_MAP.md).
2. Open the file in any text editor (VS Code recommended).
3. Edit the text between the component tags or below the `---` front matter block.
4. Save the file.

**Front matter** (the block at the top between `---` markers) controls the page title, description, and icon. Keep these accurate — they are used for search and SEO.

```
---
title: "Page Title"
description: "One-line description used for search results."
icon: "icon-name"
---
```

**Common Mintlify components used in these docs:**

| Component | When to use |
|---|---|
| `<Note>` | Informational tips and reminders |
| `<Warning>` | Potential errors, permission requirements, or critical cautions |
| `<Tip>` | Helpful suggestions (green callout) |
| `<Steps>` / `<Step title="...">` | Numbered procedures |
| `<Frame caption="...">` | Wraps an image with a caption |
| `<CardGroup cols={2}>` / `<Card>` | Landing page grid of links |

---

## Adding or Replacing an Image

1. Put the new image in `docs/images/<chapter>/` using the naming scheme:
   `<page>-<n>-<short-description>.png`
   Example: `docs/images/settings/users-5-new-screen.png`

2. In the MDX file, reference it with a relative path starting with `/images/`:
   ```mdx
   <Frame caption="Caption text here">
     <img src="/images/settings/users-5-new-screen.png" alt="Descriptive alt text" />
   </Frame>
   ```

3. Keep file names lowercase, hyphen-separated, and free of spaces.

4. Screenshots should be legible at typical laptop resolution. If the image contains real candidate names, emails, or phone numbers, blur or replace those values before adding it.

---

## Previewing Locally

You need Node.js ≥ 18 installed.

```bash
# Install the Mintlify CLI (once)
npm install -g mintlify

# Run the local dev server from inside the docs/ folder
cd docs
mintlify dev
```

The docs site opens at `http://localhost:3000`. Changes to `.mdx` files and `docs.json` refresh automatically.

**Check for broken links:**
```bash
mintlify broken-links
```

Fix every broken link before publishing.

---

## Publishing Changes

1. Commit your changes to the `docs/user-manual-v2` branch:
   ```bash
   git add docs/
   git commit -m "docs: <brief description of change>"
   ```

2. Push the branch and open a pull request against `qa-branch`.

3. Once approved and merged, trigger a Mintlify deploy from the Mintlify dashboard (or via the GitHub integration if configured).

Mintlify automatically rebuilds the site on every push to the connected branch.

---

## File Structure Reference

```
docs/
├── docs.json                   ← Site config: name, logo, colors, navigation
├── images/                     ← All screenshots and logos
│   ├── settings/
│   ├── dashboard/
│   ├── resume-screening/
│   ├── jobs/
│   ├── assessments/
│   ├── video-interviews/
│   └── workflows/
├── settings/                   ← Chapter 1 pages
├── dashboard/                  ← Chapter 2a pages
├── resume-screening/           ← Chapter 2b pages
├── jobs/                       ← Chapter 3 pages
├── assessments/                ← Chapter 4 pages
├── video-interviews/           ← Chapter 5 pages
├── workflows/                  ← Chapter 6 pages
├── CONTENT_MAP.md              ← Maps manual headings → docs pages → images
└── README.md                   ← This file
```

---

## Questions?

Raise an issue in the repository or contact the development team.
