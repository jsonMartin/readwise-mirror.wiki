## Atomic Highlights

The atomizer transforms your Readwise highlights and notes into individual, atomic files. Instead of keeping all highlights in a single document, each highlight becomes a separate note file.

>[!WARNING]
>This function is currently alpha (if at all) and highy experimental. Expect things to break when enabling it, and use it only on a test Vault for the time being. 

## How It Works

When enabled, the atomizer:
1. Parses your highlights for special comments and extracts those blocks as separate files
2. Places embedded references (`![[filename]]`) in the original document
3. Maintains bi-directional links between parent note and atomic (highlight) notes by adding special properties to each atomic file that links back to the original note (TBC)


Note: Enabling this feature will create new files in your vault. Consider testing with a small subset first to understand the workflow.