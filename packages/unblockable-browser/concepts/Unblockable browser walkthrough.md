---
name: Unblockable browser walkthrough
description: The walkthrough workflow, an agent that goes through a site or a flow in the unblockable browser and returns its screenshots in order, each with a caption.
parents:
  - Unblockable browser
---
`conceptive/unblockable-browser/walkthrough` makes a captioned walkthrough: a series of screenshots that shows a person a site or a flow, step by step, each with a caption written from what the frame shows.

Its input is where to start (`url`), what to walk through in plain words (`flow`, such as "the pricing page, then each plan's details") and the most frames to keep (`max_frames`, 8 by default). An `agent` whose only tools are the [[Unblockable browser steps]] (`toolFilter: ["none"]`, `mcp: false`, as in `explore`) opens the page, follows the flow by refs, and takes a frame with `browser/screenshot` at the start and after each step worth showing. It waits for each new page before photographing it and retakes a frame that came out blank. The model sees each frame it takes, so each caption says what the page is, what was just done to get there and what to notice.

It answers:

| Field | What it holds |
| --- | --- |
| `frames` | The frames in the order taken, each `{ caption, path, url, page }`: `path` and `url` exactly as `browser/screenshot` returned them (`shots/NNN.png` and its served link), `page` the address in the frame. |
| `summary` | The walkthrough in a few sentences, and where the flow could not be followed to its end. |
| `pages` | Every address visited, in order. |
| `blocked` | The address of a CAPTCHA or block page that stopped it, else empty (see [[CAPTCHA help]]). |
| `error`, `cost` | The agent's error, if any, and what the run cost. |

It clicks, scrolls and navigates, but never signs in, creates an account, types anyone's personal details, buys, posts or changes a setting: where a flow would need one of these, it stops there and says so in `summary`. The `model` (one that reads images) and `maxSteps` are params.

Strut's own `browser/walkthrough` step needs a browser that keeps its own recording, which the unblockable browser refuses; this workflow makes the same kind of result from the fifteen steps the browser does.
