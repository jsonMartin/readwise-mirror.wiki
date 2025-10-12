## Atomic Highlights

The atomizer transforms your Readwise highlights and notes into individual, atomic files. Instead of keeping all highlights in a single document, each highlight becomes a separate note file.

>[!WARNING]
>This function is currently alpha (if at all) and highy experimental. Expect things to break when enabling it, and use it only on a test Vault for the time being.

## How It Works

When enabled, the atomizer:

1. Parses your highlights for special comments and extracts those blocks as separate files
2. Places embedded references (`![[filename]]`) in the original document
3. Maintains bi-directional links between parent note and atomic (highlight) notes by adding special properties to each atomic file that links back to the original note (TBC)

## How To Use It

The atomizer works like a second nunjucks template dialect with two available blocks: `atomizer` and `frontmatter`.

- With `atomizer`, you encapsulate a template block into a separate file. It has three parameters, `id`, `basename`, and `embed`. `id` must be set to the `{{ id }}` variable[^1], `basename` should be used to construct the filename of the highlights (can simply be `{{ id }}`, or something more complicated like the following), and `embed` controls whether a link to the *atom* will be included in the parent node.
- With `frontmatter`, you can create dedicated frontmatter for the atomized file which will overwrite the parent notes' values. We will always add the tracking property (default key: `uri`), and a new `parent` property which both link to the respective `readwise_url` value of the note or a highlight.

>[!warning]
>The atomizer can break things. If you use it outside the scope of a highlight, unexpected things might happen.

The following is a rather complex example which will add both the highlight and the note to the frontmatter, as well as render both in meaningful ways in the body of the note.

```markdown+nunjucks
%%! atomize id={{ id }}, basename="hl-{{ doc.id }}-{{ id }}", embed=true !%%
%%! frontmatter !%%
title: {{ doc.title | fme(true) }} %%% This would render the title of the parent book %%%
type: {{ ["highlight", "foo:bar"] | fme(true) }}
note: {{ note | qa | fme(true) }}
highlight:{{ text | replace('__', '==') | fme(true) }} 
%%! endfrontmatter !%%

{#- Highlight template that does a few things:
  - Convert Readwise's "Highlight" syntax (__Highlight__) to Obsidian Highlight Syntax (==Highlight==)
  - Link to the Source and to the Highlight in Readwise 
  - Add block-id's both for the highlight and the note (Please be aware that line breaks, lists etc. in a note might create multiple blocks and referencing the "block-id-note" block might only link to the last block of the note.
#}
{#- Example template using both filters #}
{%- if note | is_qa %}
{{ note | qa }}
^{{ id }}-note

**Original Highlight:** 
> [!quote]
> {{ text | bq | replace('__', '==') }}  
{%- if locationUrl %}
> (*Original*: [{{ location }}]({{ locationUrl }})){%- endif %}
{%- if location_url %}
> (*Original*: [{{ location }}]({{ location_url }})){%- endif %}
^{{ id }}

{%- else %}
> [!quote]
> {{ text | bq | replace('__', '==') }}  
{%- if locationUrl %}
> (*Original*: [{{ location }}]({{ locationUrl }}))
{%- endif %}
{%- if location_url %}
> (*Original*: [{{ location }}]({{ location_url }})){%- endif %}
^{{ id }}
{%- if note %}
{{ note }}
^{{ id }}-note
{%- endif %}
{%- endif %}

```

>[!important]
>Enabling this feature will create new files in your vault. Consider testing with a small subset first to understand the workflow and impact.

[^1]: We might eventually find a better way to create these, e.g. by using a macro or another tag for the first `nunjucks` pass. Right now, you have to ensure you set these properly. Otherwise, things will break.
