# Google Takeout Navigator (Quick Guide)

This project provides an `index.html` that lets you explore and preview the files in this repository (including a large MBOX) in your browser.

## Features

It solves the problem of navigating a large Google Takeout without installing extra software. In a single page it lets you:

- Browse a file tree with search.
- Preview images, audio, video, PDF, and HTML.
- Index and paginate MBOX email with global search.
- Download email attachments.

## Requirements

- A modern browser (Chrome, Firefox, Edge).
- Files must be in the same folder as `index.html`.

## How to use it (step by step)

1. Open `index.html` with a double click.
2. In the left column (Library) you will see the file tree.
3. Click a file to preview it in the **Preview** panel.

### If you open an MBOX file (email)

1. Click the `.mbox` file in the tree.
2. In the preview panel, use the file picker and select the same `.mbox`.
   - This is required due to browser permissions for large files.
3. Wait for indexing to finish (you will see the message counter).
4. Use:
   - **Page size** to set how many emails to show per page.
   - **Page** or **Prev/Next** to navigate.
   - **Search all** to search by subject/sender/recipient.
5. When you select an email, attachments appear below for download.

## Useful notes

- If you see read errors, select the file again with the picker.
- Very large files can take several minutes to index.
- For PDF/HTML, the preview fits the panel width.

## Screenshots

![MBOX preview](images/mbox-preview.png)
![PDF preview](images/pdf-preview.png)

## Important files

- `index.html`: main UI.
- `index-data.js`: repository file index.
