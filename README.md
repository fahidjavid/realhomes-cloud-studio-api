# RealHomes Cloud Studio - API

> _Internal developer documentation I wrote for my team at InspiryThemes, shared here as a writing sample. It explains how the RealHomes Cloud Studio template library is structured, built, and deployed._

This repository holds the template library data that powers the Cloud Studio plugin. It is designed to be served as a static file host (S3 server).

**Never edit `manifest.json` by hand.** Always run `php build.php` to regenerate it from the source files.

---

## Directory Structure

```
realhomes-cloud-studio-api/
│
├── build.php                        ← Run this to regenerate manifest.json
├── manifest.json                    ← AUTO-GENERATED - do not edit manually
│
├── config/
│   ├── manifest-meta.json           ← version + updated date
│   ├── categories.json              ← master category list
│   ├── styles.json                  ← master style list
│   └── types.json                   ← master type list
│
└── templates/
    └── {template-id}/               ← one directory per template
        ├── config.json              ← template metadata
        ├── template.json            ← Elementor export JSON
        └── thumbnail.jpg            ← preview image
```

---

## Adding a New Template

### 1. Create the template directory

Use the template's unique ID as the directory name (lowercase, hyphens only):

```
templates/
└── my-new-template/
    ├── config.json
    ├── template.json
    └── thumbnail.jpg
```

### 2. Write `config.json`

Only metadata goes here - **do not add `thumbnail` or `template_url`** paths (the build script derives those automatically from the directory name).

```json
{
  "id":          "my-new-template",
  "title":       "My New Template",
  "preview_url": "https://ultra.realhomes.io/my-preview/",
  "type":        "section",
  "category":    "header",
  "style":       "ultra"
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `id` | Yes | Must match the directory name exactly |
| `title` | Yes | Display name shown in the library UI |
| `preview_url` | No | Link to a live demo of the template |
| `type` | Yes | Must match an `id` in `config/types.json` |
| `category` | Yes | Must match an `id` in `config/categories.json` |
| `style` | Yes | Must match an `id` in `config/styles.json` |

> `thumbnail` and `template_url` are **never stored here** - `build.php` derives them from the directory name automatically.

### 3. Add `template.json`

Export Elementor design via **Elementor → My Templates → Export** and place the resulting JSON file here as `template.json`.

### 4. Add `thumbnail.jpg`

| Property | Recommendation |
|----------|---------------|
| Dimensions | 1200 × 750 px (16:10) |
| Format | JPEG |
| File size | Under 200 KB |

### 5. Regenerate the manifest

```bash
php build.php
```

Output: `✓ Built N templates → manifest.json`

---

## Editing Taxonomy (Categories / Styles / Types)

All taxonomy lists live in `config/`. Edit the relevant file, then re-run `php build.php`.

### `config/categories.json`
```json
[
  { "id": "header", "name": "Headers" },
  { "id": "footer", "name": "Footers" }
]
```

### `config/styles.json`
```json
[
  { "id": "ultra",   "name": "Ultra" },
  { "id": "modern",  "name": "Modern" },
  { "id": "classic", "name": "Classic" }
]
```

### `config/types.json`
```json
[
  { "id": "section",          "name": "Sections" },
  { "id": "page",             "name": "Pages" },
  { "id": "single-template",  "name": "Single Template" },
  { "id": "listings-template","name": "Listings Template" }
]
```

> The `icon` field is optional on all taxonomy items. `count` is never stored - `build.php` computes it from actual templates.

---

## Updating an Existing Template

1. Edit `templates/{id}/config.json` as needed
2. Replace `templates/{id}/template.json` and/or `templates/{id}/thumbnail.jpg` if the design changed
3. Bump `version` in `config/manifest-meta.json` and update `updated`
4. Run `php build.php`

---

## Updating the Library Version

Open `config/manifest-meta.json` and bump the values:

```json
{
  "version": "1.0.2",
  "updated": "2026-05-04"
}
```

Then run `php build.php`. Users will see the new version when they click **Sync Templates** in the plugin.

---

## Deploying to S3

Upload the entire repository (excluding `.git/`) to bucket, preserving the directory structure. The plugin fetches:

| Resource | Path |
|----------|------|
| Manifest | `{base_url}/manifest.json` |
| Template JSON | `{base_url}/templates/{id}/template.json` |
| Thumbnail | `{base_url}/templates/{id}/thumbnail.jpg` |

---

## `manifest.json` Output Format

The generated `manifest.json` matches exactly what the plugin expects:

```json
{
  "version": "1.0.1",
  "updated": "2026-05-04",
  "categories": [
    { "id": "header", "name": "Headers", "count": 1 }
  ],
  "styles": [
    { "id": "ultra", "name": "Ultra", "count": 2 }
  ],
  "types": [
    { "id": "section", "name": "Sections", "count": 2 }
  ],
  "templates": [
    {
      "id":           "fusion-header",
      "title":        "Fusion Header",
      "preview_url":  "https://ultra.realhomes.io/fusion/",
      "type":         "section",
      "category":     "header",
      "style":        "ultra",
      "thumbnail":    "templates/fusion-header/thumbnail.jpg",
      "template_url": "templates/fusion-header/template.json"
    }
  ]
}
```

> `thumbnail` and `template_url` are always relative paths. The plugin's `build_asset_url()` helper prepends the configured base URL at runtime.
