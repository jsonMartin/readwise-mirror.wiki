This guide will walk you through installing the Readwise Mirror plugin, authenticating your Readwise account, and performing your first sync.

# Installation

You can install the plugin either directly from Obsidian's community plugin browser or manually from GitHub.

## Method 1: From the Community Plugins Browser (Recommended)

This is the simplest and most direct way to install the plugin.

1.  In Obsidian, open **Settings**.
2.  Go to the **Community plugins** tab.
3.  Ensure that "Restricted mode" is **off**.
4.  Click the **Browse** button to open the community plugins gallery.
5.  Search for `Readwise Mirror`.
6.  Click the **Install** button.
7.  Once installation is complete, click the **Enable** button to activate the plugin.

## Method 2: Manual Installation

Use this method if you want to install a specific version or a pre-release that is not yet available in the community browser.

### Using BRAT for Beta Testing

The current recommended way to test beta features is by using BRAT:

1. Install the [BRAT](https://github.com/TfTHacker/obsidian42-brat) plugin in Obsidian
2. Open BRAT settings and add the beta repository:
   - Click "Add Beta Plugin"
   - Enter `jsonMartin/readwise-mirror`
   - Select the preferred (pre-)release or `latest` in the version dropdown (available from BRAT `1.1.0`)
   - Click "Add Plugin"

### Fully Manual Download

- Browse to [releases](https://github.com/jsonMartin/readwise-mirror/releases)
- Download `main.js` and `manifest.json` of the latest release
- Create a `readwise-mirror` subdirectory in your Obsidian plug-in directory (in `.obsidian/plugins` in your Obsidian vault)
- Move the two downloaded files there
- In Obsidian, go to Settings, scroll down to Community Plug-ins, and activate it.
  - If it refuses to activate with an error message, open the developer console (with Ctrl-Shift-I) and check for error messages.
---

# Initial Setup: Authentication and First Sync

After installing and enabling the plugin, you need to connect it to your Readwise account.

1.  **Open Plugin Settings:** In Obsidian, go to **Settings** and scroll down to the "Community Plugins" section. Click on **"Readwise Mirror"**.

2.  **Authenticate Your Account:** Click the prominent **"Authenticate with Readwise"** button at the top of the settings page. A new browser window will open, prompting you to log in to your Readwise account. You can also authorize the plugin by copy-pasting the API key manually from [this page](http://readwise.io/access_token) into the token field, and then click "Verify". Once authorized,  the settings page will update, confirming that the API key was successfully retrieved. (Please note that the Readwise website will display an error message if you "Authenticate with Readwise". You can normally discard this, the plugin will indicate on its settings page if it has successfully retrieved the API key from Readwise.)

3.  **Review the Settings:** Readwise Mirror offers a comprehensive set of settings to modify how it interacts with your Readwise library, how it creates and tracks the file names of your notes in Obsidian, and how notes and their highlights are formatted. 
4.  **Customize the Templates:** (Optional): modify the templates according to the quick [**Templating Guide**](https://github.com/jsonMartin/readwise-mirror/wiki/Templating-guide) to format your notes exactly how you want them.
5.  **Perform the First Sync:** To ensure your entire library is downloaded correctly, you must perform a full sync.
    *   Open the Command Palette (`Ctrl+P` or `Cmd+P`).
    *   Search for and run the command: **`Readwise Mirror: Download entire Readwise library (force)`**.

The sync process will begin. Depending on the size of your library, this may take a few minutes. You will see a notice in the top-right corner of Obsidian when it is complete.

---

# Overview of General Settings

Before you start customizing templates, it's a good idea to review these core settings.

*   **Readwise library folder:** This defines the folder where all your synced notes will be saved. The default is `Readwise`. You can change this to fit your vault's structure (e.g., `_sources/readwise`).

*   **Sync on startup:** If enabled, the plugin will automatically check for new highlights every time you open Obsidian.

*   **Filter by Tag:** You can specify one or more tags (comma-separated) to sync only the items from Readwise that have those tags. This is useful for selectively importing a subset of your library.

*   **Debug mode:** If you encounter issues, enabling this option will write a detailed log to the developer console, which can help with troubleshooting.

## Filter by tag

When this setting is enabled, you can specify a comma-separated list of tags which will be used to filter items which are written to your Obsidian library. Any readwise item which has a document tag matching any of the defined tags will be sycned. This applies to a full download and updates.

>[!CAUTION]
>**Enabling or disabling this setting might have wide reaching consequences**. Please maker sure you are fully aware of the effects filtering by tags might have. If you plan to use this feature you should consider recreating your Readwise library folder in Obsidian from scratch or make sure you delete all *unwanted* Readwise items manually. Enabling or disabling between update syncs might leave your library in an undefined state with missing highlights. You should be particularly cautios if you use features like protected frontmatter, e.g. to create persistent links in readwise notes.

# What's Next?

Your library is now synced! The next step is to customize the plugin's output to match your personal workflow. We highly recommend reviewing the following guides:


*   [**Guide: File Tracking & Naming**](https://github.com/jsonMartin/readwise-mirror/wiki/Guide:-File-tracking-and-naming): Learn how to configure filenames and prevent broken links.
*   [**Guide: Templating**](https://github.com/jsonMartin/readwise-mirror/wiki/Guide:-Templating): Format your notes exactly how you want them.
*   [**Guide: Frontmatter Management**](https://github.com/jsonMartin/readwise-mirror/wiki/Guide:-Frontmatter-management): Advanced features for a better experience in Obsidian.

You also might want to check out some of the advanced [**Recipes**](https://github.com/jsonMartin/readwise-mirror/wiki/Recipes:-Advanced-use-of-the-Readwise-mirror-plugin) to make the best use of the plugin. 