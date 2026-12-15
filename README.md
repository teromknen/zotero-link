# zotero-link

A static page that turns an ordinary `https://` link into a `zotero://` link. Useful in apps that do not open custom URL schemes, such as Claude Desktop.

| Action | Link |
|---|---|
| Select an item in a group library | `https://teromknen.github.io/zotero-link/#select/groups/<group id>/items/<item key>` |
| Select an item in My Library | `https://teromknen.github.io/zotero-link/#select/library/items/<item key>` |
| Open a PDF | `https://teromknen.github.io/zotero-link/#open-pdf/groups/<group id>/items/<attachment key>` |

`open-pdf` needs the key of the PDF attachment, not of its parent item. Add `?page=<number>` to open a specific page.

## Privacy and safety

- The part after `#` is not sent to the web server. The page has no analytics and loads no external resources.
- Only the `select` and `open-pdf` forms above are accepted. The page cannot redirect anywhere else.

## Requirements

Zotero Desktop must be installed on the computer where the link is opened. The browser asks for permission to open Zotero.
