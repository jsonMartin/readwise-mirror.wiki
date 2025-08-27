# Guide: Installation & Setup

This guide will walk you through installing the Readwise Mirror plugin, authenticating your Readwise account, and performing your first sync.

## Installation

You can install the plugin either directly from Obsidian's community plugin browser or manually from GitHub.

### Method 1: From the Community Plugins Browser (Recommended)

This is the simplest and most direct way to install the plugin.

1.  In Obsidian, open **Settings**.
2.  Go to the **Community plugins** tab.
3.  Ensure that "Restricted mode" is **off**.
4.  Click the **Browse** button to open the community plugins gallery.
5.  Search for `Readwise Mirror`.
6.  Click the **Install** button.
7.  Once installation is complete, click the **Enable** button to activate the plugin.

### Method 2: Manual Installation

Use this method if you want to install a specific version or a pre-release that is not yet available in the community browser.

1.  Navigate to the [**latest release page**](https://github.com/jsonMartin/readwise-mirror/releases/latest) on GitHub.
2.  Download the `main.js`, `manifest.json`, and `styles.css` files from the "Assets" section.
3.  In your Obsidian vault, go to the `.obsidian/plugins/` directory. If this folder doesn't exist, create it.
4.  Create a new folder inside `plugins` named `readwise-mirror`.
5.  Move the three downloaded files into this new `readwise-mirror` folder.
6.  Restart Obsidian.
7.  In **Settings** -> **Community plugins**, find "Readwise Mirror" and enable it.

---

## Initial Setup: Authentication and First Sync

After installing and enabling the plugin, you need to connect it to your Readwise account.

1.  **Open Plugin Settings:** In Obsidian, go to **Settings** and scroll down to the "Community Plugins" section. Click on **"Readwise Mirror"**.

2.  **Authenticate Your Account:** Click the prominent **"Authenticate with Readwise"** button at the top of the settings page. A new browser window will open, prompting you to log in to your Readwise account and authorize the plugin.

3.  **Confirm a Successful Connection:** Once authorized, the settings page will update to show your Readwise username, confirming that the connection was successful.

4.  **Perform the First Sync:** To ensure your entire library is downloaded correctly, you must perform a full sync.
    *   Open the Command Palette (`Ctrl+P` or `Cmd+P`).
    *   Search for and run the command: **`Readwise Mirror: Download entire Readwise library (force)`**.

> [!IMPORTANT]
> Always use the **`(force)`** command for your very first sync. This ensures that the plugin builds its cache and correctly tracks all your items from the start, which is critical for preventing future issues with duplicate files.

The sync process will begin. Depending on the size of your library, this may take a few minutes. You will see a notice in the top-right corner of Obsidian when it is complete.

---

## Overview of General Settings

Before you start customizing templates, it's a good idea to review these core settings.

*   **Readwise library folder:** This defines the folder where all your synced notes will be saved. The default is `Readwise`.