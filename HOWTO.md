# Adding a New Entry

## Quick workflow

```bash
# 1. Create the post file
# Filename format: YYYY-MM-DD-short-title.md
# Example: 2026-04-02-the-first-feeding.md

# 2. Write the post (see template below)

# 3. Push
git add .
git commit -m "new entry: Entry II — The First Feeding"
git push
```

The GitHub Actions workflow builds and deploys automatically. Allow ~60 seconds after push.

---

## Front matter template

```yaml
---
layout: post
title: "Your Entry Title"
entry_number: "II"
date: 2026-04-02
in_game_date: "Late-Lexadian, year 17 AM"
---
```

| Field | Required | Notes |
|-------|----------|-------|
| `layout` | Yes | Always `post` |
| `title` | Yes | Shown in the header and entry lists |
| `entry_number` | Yes | Roman numeral, shown as "Entry II — Title" |
| `date` | Yes | Controls sort order. Format: YYYY-MM-DD |
| `in_game_date` | Yes | Displayed as the in-character date |

---

## Post body

Write in Markdown. The first paragraph's first letter will automatically receive a drop cap.

```markdown
Opening paragraph here. The drop cap will appear on the first letter of this paragraph.

Second paragraph. Em dashes with three hyphens --- or use — directly.

Third paragraph.
```

---

## OOC block

Add the OOC mechanics note at the end of the post using a plain HTML div:

```html
<div class="ooc">
Your mechanics note here. Supports **Markdown** and `inline code`.
</div>
```

This renders with a left gold border, an "Out of Character" label, and muted styling.

---

## Entry numbering

Keep `entry_number` sequential in Roman numerals:

```
I, II, III, IV, V, VI, VII, VIII, IX, X, XI, XII ...
```

---

## File naming

Jekyll requires the format `YYYY-MM-DD-slug.md`. The slug becomes part of the URL:

```
_posts/2026-04-02-the-first-feeding.md
→ bloodandink.co/entries/the-first-feeding/
```

Use lowercase, hyphens only, no special characters in the slug.

---

## Local preview (optional)

If you have Ruby installed:

```bash
bundle install       # first time only
bundle exec jekyll serve
# → http://localhost:4000
```
