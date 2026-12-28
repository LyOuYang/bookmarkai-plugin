# BookmarkAI

[中文](jetbrains-zh.md) · **English**

**Turn code into sequence diagrams and bookmarks with AI. Double-click a node or bookmark to jump to the exact line.**

In BookmarkAI, select **Install Skill** and initialize your project. Use the commands below in Claude Code. In Codex, replace `/` with `$`.

| Skill | What you get |
| --- | --- |
| `/bookmarkai-sequence` | A sequence diagram with a flowchart view |
| `/bookmarkai-workflow` | Bookmarks for key steps in a workflow |
| `/bookmarkai-full` | Project bookmarks grouped by module |
| `/bookmarkai-changes` | Bookmarks for reviewing uncommitted changes |

## Checkout example

### Sequence diagram

Follow the calls from checkout to payment in the order they happen.

![Checkout reserves stock, charges the card and confirms the order](sequence.png)

### Flowchart

Switch views on the same diagram to compare three outcomes — out of stock, payment declined, and order confirmed.

![Flowchart showing the three checkout paths](flow.png)

### Bookmarks

Double-click **Release stock** to jump to `releaseStock(hold)` on line 11 of `checkout.ts`.

![The Release stock bookmark points to the line that releases inventory after a declined payment](bookmarks-jetbrains.png)

---

Branch-specific bookmarks and diagrams · Markdown notes · Shared project data across VS Code and JetBrains IDEs · Diagram export (Pro)

[GitHub Issues](https://github.com/LyOuYang/bookmarkai-plugin/issues) · [bookmarkai@outlook.com](mailto:bookmarkai@outlook.com) · QQ Group 613256990
