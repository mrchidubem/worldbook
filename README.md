# The World Book reader

**[worldbook.josephokafor.workers.dev](https://worldbook.josephokafor.workers.dev)**

A web reader for *The Chidubem World Book*, a 631-page engineering field guide I wrote: 448 checks across 22 areas of building software, 330 of them proven by running the tool live, and 1,846 internal links added to the finished PDF with every page proven pixel-identical to the original.

<img alt="The World Book reader: contents, search and every link drawn" src="docs/screens/worldbook-window.webp" width="100%">

## What it does

- **Reads like a book, searches like an app.** Back and forward through your own path, a contents panel, and full-text search across all 631 pages.
- **By request only.** A visitor asks for access with a name, an email and a reason, and gets a private link once approved. Every new request reaches my phone as a push notification.
- **The book never leaves the gate.** Every file of the reader, the PDF included, is served only to an approved visitor.

## How it is built

| Part | Choice |
|:--|:--|
| The book | Generated from data by a Node build that stops on any broken cross-reference or any code line too wide for the page |
| Links | Placed by matching the text of the exported PDF (Python, PyMuPDF), then all 631 pages rendered again and compared |
| Reader | A static app on PDF.js |
| Gate | One Cloudflare Worker that runs before every file, with requests and approvals in Cloudflare KV |

## Source code

The code lives in a private repository. I'm glad to walk an engineering team through it, live and in detail.

**[mrchidubem8@gmail.com](mailto:mrchidubem8@gmail.com)** · [Portfolio](https://portfolio.josephokafor.workers.dev) · [LinkedIn](https://www.linkedin.com/in/dubicventures)
