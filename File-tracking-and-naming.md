# Guide: File Tracking & Naming

This guide explains how Readwise Mirror tracks and names your note files. Properly configuring these settings is the most important step to ensure a stable and predictable library in Obsidian.

## What is File Tracking?

File tracking is the mechanism the plugin uses to uniquely identify each item from your Readwise library. When enabled, the plugin embeds a unique Readwise URL (`highlights_url`) into each note's frontmatter.

**It is highly recommended that you enable File Tracking immediately after installing the plugin.**

### Why is File Tracking Essential?

1.  **Prevents Duplicates:** If you change an article's title in Readwise, the plugin will recognize it's the same item and simply rename the existing file in Obsidian instead of creating a new, duplicate one.
2.  **Maintains Internal Links:** Because the plugin renames files instead of creating new ones, all your internal `[[wikilinks]]` pointing to that note are automatically updated by Obsidian and will not break.
3.  **Enables Advanced Features:** Powerful features like Frontmatter Protection and the "Update all frontmatter" command depend on file tracking to work correctly.

> [!IMPORTANT]
> File tracking currently works **across your entire vault**. If you move a tracked note out of the Readwise library folder, the plugin will still find and overwrite it during the next sync. To stop a note from being tracked, you must manually remove the tracking property (e.g., `uri`) from its frontmatter.

---

## Customizing Filenames

You can define a custom filename template in the "File tracking and naming" settings tab using Nunjucks variables.

### Basic Template Variables
You can use any of the [Document Variables](./Templating-Guide#document-variables) in your template. The most common are:

| Variable | Description |
|---|---|
| `{{ title }}` | The title of the document. |
| `{{ sanitized_title }}` | A filesystem-safe version of the title. |
| `{{ author }}` | The author's name. |
| `{{ id }}` | The unique Readwise ID for the item. |
| `{{ category }}` | The category (e.g., `books`, `articles`). |

### Example Filename Templates

*   **Default (Title only):**
    ```nunjucks
    {{ title }}
    ```
    *Result:* `The Psychology of Money.md`

*   **Title and Author:**
    ```nunjucks
    {{ title }} - {{ author }}
    ```
    *Result:* `The Psychology of Money - Morgan Housel.md`

*   **Prefix with Category:**
    ```nunjucks
    {{ category }}/{{ title }}
    ```
    *Result:* `books/The Psychology of Money.md` (This will create subfolders for each category).

*   **Unique ID with Timestamp:**
    ```nunjucks
    {{ created | date("YYYYMMDD") }}-{{ title }}
    ```
    *Result:* `20230115-The Psychology of Money.md`

> [!IMPORTANT]
> To avoid creating duplicates, enable file tracking and run a full sync **before** you change your filename template.

### Slugify Filenames

This option converts filenames into a URL-friendly format by replacing spaces and special characters.

*   **Example:** `My Book: An Awesome Title`
*   **Becomes:** `my-book-an-awesome-title`

You can customize the separator character (default is `-`) and choose whether to convert the entire filename to lowercase.

### Colon Replacement

Since colons (`:`) are not allowed in filenames on most operating systems, the plugin allows you to specify a replacement character.

*   **Example Title:** `My Book: A Great Story`
*   **With `⁝` as the replacement:** `My Book⁝ A Great Story.md`

---

## Processing Logic Explained

As outlined above, a number of factors define how the filename of a note created from a Readwise item is computed. One key element is that the plugin's behavior changes depending on whether file tracking is enabled.

### With File Tracking (Recommended)

1.  **Existing files with a matching `highlights_url`**:
    *   The plugin finds the note with the matching URL, no matter its current filename or location, and updates its content and frontmatter.

2.  **Filename collision (different `highlights_url` but same desired filename)**:
    *   If two different Readwise items would result in the same filename (e.g., two articles with the same title), the plugin creates the first note with the normal filename and appends a unique hash to the second filename to prevent it from overwriting the first.
    *   Example: `My Article.md` and `My Article-a1b2c3d.md`.

### Without File Tracking

*   The plugin relies solely on matching filenames. If you change a title in Readwise, the plugin will see it as a completely new item and create a new file, resulting in duplicates.
*   This mode is not recommended and should only be used if you have a specific reason to avoid adding tracking keys to your frontmatter.


### For tracked files (file tracking enabled)

1. **Existing files with matching `highlights_url`**

   ```shell
   📄 "My Article.md" (primary, matching highlights_url)
   └── Updates content and frontmatter
   📄 "Same Article.md" (duplicate, matching highlights_url)
   └── Either deleted or marked as duplicate: true
   ```

2. **Filename collision (different `highlights_url` but same filename)**

   ```shell
   📄 "My Article.md" (existing file)
   📄 "My Article <hash>.md" (new file)
   └── Creates new file with hash suffix
   ```

### For untracked files (file tracking Disabled)

When multiple files share the same path:

```shell
📄 "My Article.md" (first file)
📄 "My Article <hash1>.md" (second file)
📄 "My Article <hash2>.md" (third file)
└── First file keeps original name, others get unique hashes added to it.
```
