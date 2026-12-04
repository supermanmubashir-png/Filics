# FILICS

**Your files. Your memories. One place.**

FILICS is a local-first, installable Progressive Web App that combines a file explorer and a photo/video gallery in one responsive interface with a persistent One UI-inspired bottom navigation bar on desktop and mobile. It is built with vanilla HTML, CSS and JavaScript; it does not require a backend, account, framework, package manager or build step.

## Project files

The project contains exactly four application files:

- index.html — complete interface, styling and application logic
- manifest.json — installable PWA metadata
- sw.js — offline app-shell caching
- readme.md — project documentation

icon.png is an external project asset referenced by both index.html and manifest.json. Add your own icon to the repository root; it is intentionally not included in this project file set.

## Features

### Home
- Overview of files imported into the FILICS Library
- Quick access to images, videos and documents
- Recently opened files
- Browser storage usage and estimated quota

### File Explorer
- Import a selected folder once and keep the selected root folder and its nested directory structure in FILICS Library
- Import multiple files or an entire folder, including nested and empty subfolders when the directory picker is available
- Folder import uses the browser directory picker where supported, with a folder-input fallback that preserves relative paths and folders containing selected files
- Folder imports show progress and skip per-file hashing to make large imports less memory-intensive; the browser's storage quota still applies
- Browse a user-selected folder in browsers that support the File System Access API
- Create folders, rename, copy, move, share, download and delete; folder operations include nested library contents
- Multi-selection, search, sorting and grid/list layouts
- Images, videos, audio, PDF, archive and document categories
- Favourites, a private collection and Recently Deleted for app-managed items
- File details and previews for browser-supported formats

### Gallery
- Photo and video grid
- Photos, videos, albums, favourites, recently added and private views
- Full-screen, edge-to-edge photo viewer with mobile safe-area layout
- Swipe between photos, pinch to zoom, rotate, share, favourite, view details and download
- Full-screen image, video and audio viewing
- Image rotation, zoom controls, sharing, favourites, details and delete actions
- Manual photo slideshow with previous/next controls
- PDF and text previews are available from the File Explorer
- Imported folder structure is retained for album grouping

### Utilities and preferences
- One UI 9-inspired floating navigation dock, refreshed surfaces and softer card styling
- Ten selectable themes, including AMOLED, Midnight, Emerald, Ocean, Sunset, Lavender, Rose, Gold and Simple
- Custom accent colour, adjustable gallery thumbnail sizes, Simple Mode and animation controls
- Storage usage display, duplicate scan and cleanup suggestions
- ZIP listing and extraction for supported stored/DEFLATE entries when the browser supports DecompressionStream
- Install prompt and offline app shell

## Publish with GitHub Pages

1. Open the repository on GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the main branch and root folder, then save.
5. Add your icon.png file to the repository root.
6. Open the published Pages URL over HTTPS and install FILICS from the browser's install or add-to-home-screen option.

The app is static. GitHub Pages can host it without a server-side runtime or build workflow.

## File access and browser support

FILICS does not silently scan your device. The user chooses what it can access.

- **FILICS Library:** Imported files are stored in this browser's IndexedDB storage. Folder imports retain their relative folder grouping.
- **Connected folder:** Where supported, the user can choose a directory and grant access. The browser may remember that permission, but it can be revoked at any time. Some browsers and mobile platforms do not expose directory picking.
- **Fallback:** When direct directory browsing is unavailable, use Import or Import folder. These create app-managed copies in the FILICS Library; they do not modify the source files.
- Browser support for file sharing, persistent folder permissions, previews, ZIP extraction and installation varies.
- The storage meter describes FILICS browser storage, not total device storage.

FILICS can only preview file types supported by the browser. Unsupported files can still be downloaded. Direct folder changes in Device folder mode affect the real selected folder. Deleting items from a connected folder is permanent from within FILICS; the browser or operating system may provide its own recovery options.

## Privacy and data

- No account, analytics service, advertising SDK or application backend is included.
- Imported file contents and app metadata are stored locally in the browser's IndexedDB database.
- Connected-folder access is permission-based and remains under browser control.
- The Private Collection is an organizational view, **not encryption or a secure vault**. It hides selected imported items from normal FILICS views but does not protect them from someone with access to the same browser profile.
- Recently Deleted stores app-managed imported items. It cannot restore files that were permanently deleted from a connected folder.
- Browser storage can be cleared by the user, browser or operating system. Keep separate backups of important files.

## Development notes

- No React, Vue, Angular, external framework, Node.js, npm or bundler is required.
- Keep the four project files at the repository root.
- Keep the icon file named icon.png at the repository root.
- The service worker caches the app shell and same-origin assets after successful requests. Imported file data remains in IndexedDB, separate from the service-worker cache.

## Credits

**FILICS — Made by Mubashir.**
