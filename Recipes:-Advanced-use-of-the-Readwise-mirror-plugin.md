This is a selection of small recipes to show what's possible with the Readwise mirror plugin. You can navigate the examples in the sidebar of the Wiki.


# Creating persistent and protected links from your Readwise notes

Local changes to your notes in Obsidian are overwritten during a sync whenever a change is made to an item in Readwise. This complicates a number of things, including safely creating links from Readwise notes in Obsidian to other notes.

By using the plugin's frontmatter protection feature, you can weave the web of Obsidian notes safely, and confidently. Simply enable frontmatter management and add a `connections` property (you can name it differently) as a protected field. 

<img width="791" height="429" alt="image" src="https://github.com/user-attachments/assets/0b4d501a-5777-448b-9b23-127b8205d42d" />

If you want to add multiple links, make sure the property type is defined as a list in Obsidian. Change this by clicking the property's icon in a note:
<img width="791" height="429" alt="image" src="https://github.com/user-attachments/assets/5d359ed1-9f35-4af3-9293-fc044e278b7f" />

Now you can manually add links to this property. Since the property is protected, it won't be overwritten by the Readwise mirror plugin when the note changes. 

You can also use the [Meta Bind](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/) plugin to add an interactive element on all your notes to add these links more comfortably (The following assumes you have the "Meta Bind" plugin installed in Obsidian).

In your "Header template" in Readwise mirror, add a block like the following (The `optionQuery` will fetch all notes matching the respective criteria. In the following case, notes with one of the three tags will be proposed in the list suggester. You can modify this according to your needs and setup. Please consult the [Meta Bind documentation](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/) for details):

````markdown
## Connections
```meta-bind
INPUT[listSuggester(optionQuery(#permanent_note), optionQuery(#literature_note), optionQuery(#fleeting_note)):connections]
```
<!-- remainder of your Header template --> 
````
Once added to your notes, this will create an interactive element in your notes. Clicking on "Add new item" will present a suggester list based on the chosen configuration. Any note you select will be added to  the `connections` property. You can remove entries by right clicking (Desktop) or "tap-and-hold" (Mobile) on the item.

<img width="764" height="152" alt="image" src="https://github.com/user-attachments/assets/1c6bdf14-b62c-46d2-abbe-35c1ce07152e" />

# Add a cover image to Obsidian notes - but only if you have set a specific one in Readwise

Since all Readwise items expose a cover image url, it makes sense to use this as a cover image. However, if the Readwise item's cover is not defined (i.e. Readwise is displaying a generic image), this cover url might be of little use.

<img width="541" height="200" alt="image" src="https://github.com/user-attachments/assets/0f7ef9dd-27f8-4ddf-9388-30ef36d9727a" />
<img width="541" height="199" alt="image" src="https://github.com/user-attachments/assets/aa5d3497-d019-4a76-a312-2ce6c63fa93f" />

Luckily, the templating engine used in Readwise mirror allows us to create properties conditionally. And since the generic cover images from Readwise share a common URL which is different from the *real* cover images, we can use this to filter them out.

If you use the following code in your Frontmatter template in Readwise mirror, the `cover` property will only be set in a note if its Readwise item has a properly set cover image.

```markdown+nunjucks
{%- set re = r/readwise-assets\.s3\.amazonaws\.com\/static\/images/g %}
{%- if cover_image_url and not re.test(cover_image_url) %}
cover: {{ cover_image_url }}
{%- endif%}
```
 
