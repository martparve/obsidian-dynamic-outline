# Dynamic Outline

This [Obsidian](https://obsidian.md/) plugin displays a floating table of contents for quicker navigation within your notes.

> **This is a fork** of [theopavlove/obsidian-dynamic-outline](https://github.com/theopavlove/obsidian-dynamic-outline) with added editing features. The outline is no longer read-only: you can collapse/expand everything at once, drag sections to reorder them in the document, and drag headings sideways to change their level. See [Fork additions](#fork-additions) for details.

![](./assets/dynamic-outline-cover-light.png)

## Features

Enjoy a seamless experience from the start, or customize it precisely to your needs with features like:

-   **Active heading indication:** See your current position in the document within the outline.

-   **Search and navigation:** Click a search result to jump directly to that section in the note.

-   **Collapsible headings:** Hide or show sections for better organization.

-   **Keyboard control:** Navigate the outline using the keyboard for an efficient workflow.

-   **Adaptive behavior:** Reveal on file open, toggle on hover, auto-hide, and more.

-   **Rich personalization:** Customize colors, layout, and more using the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

## Fork additions

These features were added in this fork on top of the original plugin. They turn the outline from a navigation-only panel into a lightweight structure editor:

-   **Collapse / expand all:** A single toolbar toggle in the outline window folds or unfolds every heading at once, so you can switch between a high-level map and the full structure in one click.

-   **Drag to reorder sections:** Drag a heading in the outline to move its entire section (the heading and everything under it) to a new position. The reorder is applied to the underlying note, not just the outline view.

-   **Drag to change heading level:** Drag a heading horizontally to promote or demote it. An alignment ruler shows the target level as you drag, and the heading level is updated in the document.

-   **Scroll position preserved on rearrange:** After reordering a section, the outline keeps its scroll position instead of jumping back to the top.

-   **Drag affordance:** Headings show a grab cursor so it is clear they can be dragged, while collapse icons stay reliably clickable and are not intercepted by drag detection.

The single-top-level detection used for level changes is hardened against notes with mixed or stray heading levels.

## Usage

Click the icon in the top right of your current note to instantly open the Dynamic Outline and get a clear view of your note's structure. For an even faster workflow, you can bind the plugin command to a hotkey.

![](./assets/demo-usage-light.gif)

## How to install

The plugin [is available](https://obsidian.md/plugins?id=dynamic-outline) in the Obsidian Community plugins collection.

## Contribution

Feel free to [report a bug](https://github.com/theopavlove/obsidian-dynamic-outline/issues/new?template=bug_report.md), [request a feature](https://github.com/theopavlove/obsidian-dynamic-outline/issues/new?template=feature_request.md) or [submit a pull request](https://github.com/theopavlove/obsidian-dynamic-outline/pulls).

If you find this plugin helpful, consider [buying me a coffee](https://www.buymeacoffee.com/theopavlove) to support its continued development.

<a href="https://www.buymeacoffee.com/theopavlove" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
