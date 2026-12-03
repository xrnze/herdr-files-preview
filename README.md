# Herdr Files Preview

Read rendered Markdown, open images, and see Go indentation in the Files panel of the **Herdr desktop app for Windows**. This package adds a mod and a separate layout. It does not replace Herdr's built-in Files panel or require a rebuild.

![Markdown, image, and Go previews in Herdr](preview.png)

## Install

Tested with [Herdr App 0.1.18](https://github.com/herdrdev/herdr-app/releases/tag/v0.1.18) on Windows. This is for the desktop app, not the `herdr` terminal multiplexer.

1. Launch Herdr once to create its config folders. On GitHub, choose **Code > Download ZIP** and extract it.
2. In File Explorer, open Herdr's config folder: `%HERDR_APP_HOME%` if set, otherwise `%XDG_CONFIG_HOME%\herdr-app` if set, otherwise `%USERPROFILE%\.config\herdr-app`. Copy `mods/rich-files-preview/` into `mods/` and `layouts/rich-files-preview.json` into `layouts/`. If either name is already in use, do not overwrite it.
3. In Herdr, press **Ctrl+Shift+P**, choose **Layout: Rich-files-preview**, then click **Files** in the top-right.

To switch back, select **Layout: Herdr**. To uninstall, switch back first and delete only the mod folder and layout file you copied.

## What it previews

- Markdown opens as formatted text. Relative images embedded in Markdown are not rendered. Herdr's renderer can request images that use absolute web URLs.
- PNG, JPEG, GIF (first frame) and BMP files open in the panel from Windows drive paths and supported local WSL connections. Previews are limited to 4 MiB and 16 megapixels. Image previews over SSH are not supported.
- `.go` files display leading tabs as four spaces. The source file stays unchanged; copy from the original if you need exact whitespace.

Text previews show up to 400,000 UTF-16 code units.

**Trust:** The mod reads files from the active workspace, runs local PowerShell and Git, and uses `herdr-core` and shell commands for WSL. It stages temporary image previews under Herdr's app data directory. Install mods only from sources you trust.

Adapted from the [Herdr App 0.1.18 Files mod and main layout](https://github.com/herdrdev/herdr-app/tree/v0.1.18/defaults). See [LICENSE](LICENSE), [NOTICE](NOTICE), and [Lucide's license](LICENSE-Lucide.txt).
