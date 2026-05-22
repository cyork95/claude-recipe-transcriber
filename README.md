# Recipe Card Archive

A growing collection of vintage and modern recipe cards — transcribed, modernized, and formatted as Markdown by a [Claude Code](https://claude.ai/code) assistant workflow. 81 recipes and counting.

---

## The Collection

| Category | Recipes | Source |
|----------|---------|--------|
| Beef & Pork | 16 | Coca-Cola® recipe cards, © 2015 |
| Poultry & Seafood | 19 | Coca-Cola® recipe cards, © 2015 |
| Sides, Salads & Sauces | 18 | Coca-Cola® recipe cards, © 2015 |
| Pies & Desserts | 5 | Hershey's / Coca-Cola® recipe cards |
| Cocktails | 7 | Cocktail recipe cards |
| Coffee | 5 | Ninja® Specialty Coffee & Tea Maker guide |
| Tea | 3 | Ninja® Specialty Coffee & Tea Maker guide |
| Ninja Oven | 8 | Ninja® Foodi XL Pro Air Oven guide |

All recipes are in [`recipes/`](recipes/) as individual `.md` files with YAML front matter for easy parsing or import.

---

## Recipe Format

Every file follows a consistent structure:

```markdown
---
title: Recipe Title
source: Brand/cookbook name, © year
category: Category · Subcategory
---

# Recipe Title

Short description.

**Prep Time:** X min | **Cook Time:** X min | **Total Time:** X min | **Yield:** X

## Ingredients
## Instructions
## Notes / Original Card Details
## Modern Tips
```

Ingredients include metric conversions in italics. OCR transcription artifacts (garbled fractions, word-order scrambles) are corrected and documented in each file's `Transcription notes` section.

---

## How This Works

This repo is also a **Claude Code assistant project**. The [`CLAUDE.md`](CLAUDE.md) file configures Claude to act as a recipe transcription assistant — drop it in a folder with Google Drive MCP access and Claude will:

1. Discover new recipe card photos in Google Drive
2. Transcribe them using OCR via `read_file_content`
3. Correct common scan artifacts (fraction garbling, scrambled word order)
4. Write formatted `.md` files to `recipes/` in parallel

### Requirements to run the workflow yourself

- [Claude Code](https://claude.ai/code) CLI
- Google Drive MCP server connected (`mcp__ec259c4f-*` or your own instance)
- Recipe card photos uploaded to a Google Drive folder

Point Claude at the folder ID, type `list_recent_files()`, and it handles the rest.

---

## Browsing the Recipes

All recipes are plain Markdown — open any file in a text editor, GitHub, Obsidian, or paste into any note-taking app. YAML front matter makes them easy to filter by `category` or `source`.

**Sample recipes:**
- [Seafood Gumbo](recipes/seafood-gumbo.md)
- [Coca-Cola Pecan Pie](recipes/coca-cola-pecan-pie.md)
- [Sweet and Sour Glazed Beef Kebobs](recipes/sweet-and-sour-glazed-beef-kebobs.md)
- [Mojito](recipes/mojito.md)
- [Cajun Prime Rib Roast](recipes/cajun-prime-rib-roast-with-baby-yellow-potatoes.md)
- [Matcha Green Tea Latte](recipes/matcha-green-tea-latte.md)

---

## Notes on Sources

Recipes are transcribed from physical recipe cards and appliance guides for personal archival and reference purposes. Original copyright belongs to their respective owners (Coca-Cola/Publications International, Hershey's, Ninja/SharkNinja, etc.).
