# Herdr Files Preview

The normal Herdr window, with a Files panel that shows Markdown as a document, displays images next to the terminal, and preserves visible Go indentation. The screenshot shows three sample files side by side to demonstrate the three preview types; the layout displays one at a time.

![Herdr Files Preview](preview.png)

## What you see

The layout keeps Herdr's spaces and agents on the left, terminals in the center, and the status bar at the bottom. The Files and Changes buttons are in the top bar. Files opens a 368 px right panel, resizable from 280 to 900 px. The panel uses the active Herdr theme, with a 42 px header and a scrollable 28 px-per-row file tree. A preview replaces the tree and puts the file name and a back arrow in the header.

## How it behaves

The tree follows the focused terminal's folder. Click folders to expand them and files to preview them. The back arrow returns to the tree. Git badges mark added, changed, deleted, and unmerged files when Git status is available. Markdown is scrollable and selectable; code keeps syntax highlighting and line numbers. Images fit within the panel without cropping. Existing tabs, terminal controls, agent statuses, and Changes behavior are unchanged.

## Built from

Start from Herdr App 0.1.18's Apache-2.0 `main` layout and `files` mod. In the layout, point only the `files` block's `content.mod` to `rich-files-preview` so the shipped tab bar still recognizes the panel. Keep the folder and file icons, which are Lucide artwork. Use `herdr.readTextFile` and `TextView.markdown` for Markdown (raw HTML disabled), and read-only `EditorState` for other text. Expand leading tabs into four spaces only for `.go` previews on Windows. Keep the original bytes on disk.

For Windows image previews, use PowerShell and System.Drawing to decode a single frame and save a bounded PNG under the app's data directory. A named machine must be a local WSL launcher according to `hc machine ls --json`; use WSL's `wslpath` and `head` to stage a bounded copy on the shared Windows drive. Render the PNG with Herdr's native `image()` element and remove temporary files when finished, where possible. The original folder scan uses Git, PowerShell or `sh`, and the Herdr file watcher. See the code before installing: it runs commands and reads from the active workspace.

## Watch out

- Never replace the built-in layout or Files mod. Keep layout node IDs such as `files`, `panel`, and `panel-body` so the existing tabs control them.
- The image limit is 4 MiB and 16 megapixels. The displayed snapshot is at most 1600 px on its longest side. PNG, JPEG, GIF, and BMP are supported for Windows drive paths and local WSL machines. Other remotes and embedded relative Markdown images are not supported.
- Leading Go tabs become spaces in the preview buffer, including when copying from the preview. Exact source bytes remain in the file on disk. Text previews show up to 400,000 UTF-16 code units.

## Done when

- The mod passes `herdr-app check`, and its layout opens without errors while the original layout remains available.
- A Markdown heading, list, and code span display as formatted text; an image opens beside the terminal; a tab-indented Go function shows both indentation levels.
- Folder expansion and returning to the file list still work. Invalid or oversized images show an error instead of opening.
