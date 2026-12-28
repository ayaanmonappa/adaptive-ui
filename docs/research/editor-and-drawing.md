# Editor and drawing libraries for block notes with inline diagrams

Research for [issue #4](https://github.com/ayaanmonappa/adaptive-ui/issues/4). All versions, licences and prices were checked on **2026-12-28**. This was desk research: nothing was installed or run on a device.

## Short answer

Use **BlockNote** for the note and **Excalidraw** for the diagram block, with Excalidraw's own **Mermaid converter** for turning text into an editable diagram. Save everything in **IndexedDB**. Licence cost is $0, provided BlockNote's `xl-*` packages are avoided.

| Role | First choice | Runner-up | Switch if |
| --- | --- | --- | --- |
| Block editor | BlockNote (MPL-2.0) | Plate (MIT) | A canvas inside a BlockNote custom block misbehaves on iPad, or its built-in interface is too hard to rearrange for Prompted Changes |
| Drawing | Excalidraw (MIT) | tldraw (needs a licence key) | Stylus writing in Excalidraw feels too slow, and tldraw grants a licence in writing |
| Handwriting only | None in v1 | js-draw (MIT) | Students mostly handwrite rather than draw boxes and arrows |
| Text to diagram | `@excalidraw/mermaid-to-excalidraw` (MIT) | BlockNote's diagram block, which draws Mermaid but not as movable shapes | Editing the source text is enough |
| Storage | IndexedDB, for example through Dexie (Apache-2.0) | None | Sync enters scope |

**Suggested design (a judgement, not a sourced claim):** show a still SVG of the diagram in the note, and open the full Excalidraw canvas when the Student taps it. That keeps only one live canvas on the page and avoids most scrolling, keyboard and touch conflicts between canvas and editor.

**Test before committing:** a throwaway prototype on a real iPad with a stylus. Drawing feel is the largest unknown and documentation cannot settle it.

## Block editors

| | BlockNote | Plate | Tiptap | Lexical |
| --- | --- | --- | --- | --- |
| Latest version | [0.59.0, 22 Dec 2026](https://github.com/TypeCellOS/BlockNote/releases) | [53.6.4, 23 Dec 2026](https://github.com/udecode/plate/releases) | [3.35.3, 18 Dec 2026](https://github.com/ueberdosis/tiptap/releases) | [0.54.0, 2 Dec 2026](https://github.com/facebook/lexical/releases) |
| Licence | [MPL-2.0 core; `xl-*` packages GPL-3.0 or commercial](https://github.com/TypeCellOS/BlockNote/blob/main/README.md) | [MIT](https://github.com/udecode/plate/blob/main/LICENSE) | [MIT](https://github.com/ueberdosis/tiptap/blob/main/LICENSE.md) | [MIT](https://registry.npmjs.org/lexical/latest) |
| Cost for this app | $0 without `xl-*`. [Business is $195 a month, billed yearly](https://www.blocknotejs.org/pricing) | $0 for the open source packages. Paid "Plus" extras [are not currently on sale](https://pro.platejs.org/pricing) | $0 for the editor. [Platform plans start at $49 a month billed yearly, $59 monthly](https://tiptap.dev/pricing) | $0 |
| Notion-style interface | [Included](https://github.com/TypeCellOS/BlockNote/blob/main/README.md): slash menu, drag handles, nesting, format menu | [Components on top of shadcn/ui](https://platejs.org/docs/installation/next), which you add and own | Build it yourself. The ready-made one [needs a paid Start plan in production](https://tiptap.dev/docs/ui-components/templates/notion-like-editor) | Build it yourself. [Drag-handle plugin](https://github.com/facebook/lexical/blob/main/packages/lexical-react/src/LexicalDraggableBlockPlugin.tsx) supplied |
| Equations | [Block and inline LaTeX](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/blocks/math.mdx), MPL-2.0 | [Block and inline LaTeX](https://github.com/udecode/plate/blob/main/content/docs/(plugins)/(elements)/equation.mdx) | [MIT mathematics extension using KaTeX](https://registry.npmjs.org/@tiptap%2fextension-mathematics/latest) | [Playground example only](https://github.com/facebook/lexical/blob/main/packages/lexical-playground/src/nodes/EquationNode.tsx) |
| Code | [Yes, highlighting optional](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/blocks/code-blocks.mdx) | [`code-block` package](https://github.com/udecode/plate/tree/main/packages) | [Yes, MIT extension](https://registry.npmjs.org/@tiptap%2fextension-code-block/latest) | [Yes](https://github.com/facebook/lexical/blob/main/README.md) |
| Images | [Yes](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/react/components/image-toolbar.mdx) | [`media` package](https://github.com/udecode/plate/tree/main/packages) | [Yes, MIT extension](https://registry.npmjs.org/@tiptap%2fextension-image/latest) | [Yes](https://github.com/facebook/lexical/blob/main/README.md) |
| Editable canvas in a note | [Custom React block](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/custom-schemas/custom-blocks.mdx); we write it | **[Ready-made Excalidraw block](https://github.com/udecode/plate/blob/main/content/docs/(plugins)/(elements)/excalidraw.mdx)** | [React node view](https://tiptap.dev/docs/editor/extensions/custom-extensions/node-views/react); we write it | [Playground Excalidraw node](https://github.com/facebook/lexical/tree/main/packages/lexical-playground/src/nodes/ExcalidrawNode) to copy |
| Mermaid block | [Yes](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/blocks/diagrams.mdx) | [Yes, `code-drawing`](https://github.com/udecode/plate/tree/main/packages/code-drawing) | None found | None found |
| Next.js | [Client-only; documented](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/getting-started/nextjs.mdx) | [Documented](https://platejs.org/docs/installation/next) | React package supports [React 17 to 19](https://registry.npmjs.org/@tiptap%2freact/latest) | [React 18+](https://registry.npmjs.org/@lexical%2freact/latest) |
| Saving | [JSON, lossless; official example uses localStorage](https://github.com/TypeCellOS/BlockNote/blob/main/examples/02-backend/02-saving-loading/src/App.tsx) | [Editor value to localStorage in the guide](https://platejs.org/docs/installation/next) | [JSON via `getJSON`](https://github.com/ueberdosis/tiptap/blob/main/packages/core/src/Editor.ts) | [JSON](https://github.com/facebook/lexical/blob/main/README.md) |
| Main drawback | Before 1.0, with frequent breaking releases | More interface code to own; major version 54 is coming | Block interface is ours to build, or paid | Most assembly overall |

### Why BlockNote first

It covers every required block with the least interface code, which matters most for one builder. The only significant piece to write is the Excalidraw block.

- **The canvas should be able to receive its own input.** For blocks marked non-selectable, BlockNote [stops the editor handling events inside the block](https://github.com/TypeCellOS/BlockNote/blob/main/packages/core/src/schema/blocks/createSpec.ts). Whether that is enough for a live canvas needs the prototype.
- **Block properties hold only text, numbers and true/false values** ([docs](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/custom-schemas/custom-blocks.mdx)). Store a drawing ID in the block and keep the drawing itself in its own IndexedDB record.

### Why Plate is a close second

It already has the Excalidraw block, is MIT-licensed and fits Tailwind and shadcn/ui. Because its components are copied into the project, it may suit Prompted Changes better than BlockNote. The price is more code to maintain.

### Others looked at

- **BlockSuite** combines pages and a whiteboard, but calls itself [early stage](https://github.com/toeverything/blocksuite/blob/main/README.md), and its [latest release is from July 2025](https://github.com/toeverything/blocksuite/releases). Too risky here.
- **Milkdown** ([MIT, active](https://github.com/Milkdown/milkdown)) is a Markdown editor first. **Editor.js** ([Apache-2.0](https://github.com/codex-team/editor.js)) and **Yoopta** ([MIT](https://github.com/yoopta-editor/Yoopta-Editor)) were checked only for licence and activity.

## Drawing

| | Excalidraw | tldraw | js-draw | perfect-freehand | signature_pad |
| --- | --- | --- | --- | --- | --- |
| What it is | Whiteboard component | Whiteboard toolkit | Handwriting and sketch editor | Function that shapes pen strokes | Signature box |
| Latest version | [0.18.1, 21 Apr 2026](https://github.com/excalidraw/excalidraw/releases) | [5.7.0, 2 Dec 2026](https://github.com/tldraw/tldraw/releases) | [1.33.0, 26 Dec 2025](https://github.com/personalizedrefrigerator/js-draw/releases) | [1.2.3, 1 Feb 2026](https://github.com/steveruizok/perfect-freehand/releases) | [5.1.11, 27 Dec 2026](https://github.com/szimek/signature_pad/releases) |
| Licence | [MIT](https://registry.npmjs.org/@excalidraw%2fexcalidraw/latest) | [Proprietary; production use needs a key](https://github.com/tldraw/tldraw/blob/main/LICENSE.md) | [MIT](https://github.com/personalizedrefrigerator/js-draw/blob/main/LICENSE) | [MIT](https://registry.npmjs.org/perfect-freehand/latest) | [MIT](https://registry.npmjs.org/signature_pad/latest) |
| Cost | $0 | [No public price: "Talk to sales"](https://tldraw.dev/pricing) | $0 | $0 | $0 |
| Shapes, arrows, text | Yes | Yes | Sketch-focused; not a flowchart tool | No | No |
| Pen pressure | [Yes](https://github.com/excalidraw/excalidraw/blob/v0.18.1/packages/excalidraw/components/App.tsx) | [Yes](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/sdk-features/draw-shape.mdx) | [Reads it](https://github.com/personalizedrefrigerator/js-draw/blob/main/packages/js-draw/src/Pointer.ts) | [Yes, if you pass it in](https://github.com/steveruizok/perfect-freehand/blob/main/README.md) | Not mentioned in its README |
| Palm rejection | [Pen mode turns on at first pen contact](https://github.com/excalidraw/excalidraw/blob/v0.18.1/packages/excalidraw/components/App.tsx), with [reported failures](https://github.com/excalidraw/excalidraw/issues/6088) | [Pen mode ignores finger drawing; two-finger pan and zoom still work](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/sdk-features/pen-mode.mdx) | [Touch drawing can be turned off](https://github.com/personalizedrefrigerator/js-draw/blob/main/README.md) | Build it | None documented |
| Text to editable diagram | [Yes, from Mermaid](https://github.com/excalidraw/mermaid-to-excalidraw/blob/master/README.md) | [Yes, from Mermaid](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/docs/mermaid.mdx) | None found | No | No |
| Browser saving | [`onChange` gives the scene; you store it](https://github.com/excalidraw/excalidraw/blob/master/dev-docs/docs/@excalidraw/excalidraw/api/props/props.mdx) | [Built in to IndexedDB, or JSON snapshots](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/docs/persistence.mdx) | [SVG](https://github.com/personalizedrefrigerator/js-draw/blob/main/README.md) | Store your own points | [Points or SVG](https://github.com/szimek/signature_pad/blob/master/README.md) |

Konva ([MIT](https://github.com/konvajs/konva/blob/master/LICENSE)) and Fabric.js ([MIT](https://github.com/fabricjs/fabric.js)) are general canvas toolkits. Either would mean building the drawing tools ourselves.

### tldraw's licence

- The default licence [allows development only](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/community/license.mdx). Production needs a trial, commercial or hobby key.
- Without a valid key, the editor [stops rendering after five seconds in production](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/sdk-features/license-key.mdx).
- The trial lasts 100 days, once. The free hobby licence is for [student work, side projects and ideas that are not a business yet](https://tldraw.dev/get-a-license/hobby). The pilot may well qualify, but each request is [reviewed at tldraw's discretion](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/sdk-features/license-key.mdx) and the watermark must stay.
- Trial and hobby keys [send tldraw the full page address](https://github.com/tldraw/tldraw/blob/main/apps/docs/content/community/license.mdx), though not the drawing. That would have to be disclosed to Students, and note titles kept out of URLs.

tldraw has the better documented pen support. Its unknown price after a pilot is what rules it out as the default.

### Excalidraw's release gap

The project is active, but the npm package moves slowly. Version 0.18.0 came out in March 2025, and 0.18.1 thirteen months later was [a security patch for a Mermaid flaw](https://github.com/excalidraw/excalidraw/releases/tag/v0.18.1). Newer work exists only as [unreleased changes](https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/CHANGELOG.md), some breaking. Start on 0.18.1, never 0.18.0, and avoid the `next` builds.

## Turning text into an editable diagram

There are two separate steps:

1. **Plain words to Mermaid.** This needs AI or a custom form. It is not something these libraries do on their own. Excalidraw exports a [text-to-diagram dialog](https://github.com/excalidraw/excalidraw/blob/v0.18.1/packages/excalidraw/components/TTDDialog/TTDDialog.tsx), but the app must supply the function that answers the prompt.
2. **Mermaid to movable shapes.** This runs in the browser with no AI and no cost.

The map currently puts AI-generated features outside v1, so v1 can do step 2 only: type or paste Mermaid, then edit the shapes.

**Converter versions matter.** Excalidraw 0.18.1 [bundles converter 2.2.2](https://registry.npmjs.org/@excalidraw%2fexcalidraw/0.18.1), while the newest is [3.6.0](https://registry.npmjs.org/@excalidraw%2fmermaid-to-excalidraw/latest).

- By 2.2.2 the [changelog](https://github.com/excalidraw/mermaid-to-excalidraw/blob/master/CHANGELOG.md) shows flowchart, sequence, class and entity-relationship support.
- The 3.x docs list [flowchart, sequence, class, entity-relationship and state diagrams](https://plus.excalidraw.com/docs/mermaid-to-excalidraw/supported-diagrams) as editable. Its README also lists Gantt, quadrant and timeline, which that docs page does not.
- Other types are inserted as a picture.
- In flowcharts, hexagons, cylinders and parallelograms become rectangles.
- Using 3.6.0 alongside 0.18.1 is untested here.

I found no converter back from Excalidraw shapes to Mermaid. Treat conversion as one-way: once shapes are moved, the text no longer matches.

**BlockNote's own diagram block is not a substitute.** It stores Mermaid text and [draws it as a picture](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/blocks/diagrams.mdx); Students edit the text, not the shapes.

## Saving in the browser

- **Use IndexedDB, not localStorage.** localStorage is limited to [5 MiB per site](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria), which drawings and images could fill. IndexedDB allows far more, with limits that depend on disk size.
- **Safari can delete everything.** It removes a site's script-written data, including IndexedDB, [after seven days of Safari use without interaction with the site](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/). A Student who skips a week or two could lose their notes. Apps added to the Home Screen keep their own counter, and WebKit does not expect their data to be deleted.
- **Ask for persistent storage.** `navigator.storage.persist()` helps, but [WebKit decides by its own rules](https://webkit.org/blog/14403/updates-to-storage-policy/), such as whether the site is a Home Screen app.
- **Images need a local home too.** BlockNote image blocks [hold a URL, with an upload function the app supplies](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/react/components/image-toolbar.mdx). That function would save the file to IndexedDB instead of a server.
- **Export matters from day one.** BlockNote's JSON is lossless; its [Markdown and standard HTML exports lose some content](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/foundations/supported-formats.mdx). PDF and DOCX export are `xl-*` packages, so use the browser's print function instead.

## Risks

1. **Stylus feel in Excalidraw.** Users report [delayed, choppy strokes on iPad compared with Goodnotes](https://github.com/excalidraw/excalidraw/issues/11323), still open. This is the most likely reason to change the choice.
2. **BlockNote on touch devices.** Mobile support is recent: the mobile toolbar was [promoted to supported in 0.55, September 2026](https://github.com/TypeCellOS/BlockNote/releases/tag/v0.55.0). [Dragging blocks by the handle on phones](https://github.com/TypeCellOS/BlockNote/issues/1693) is still an open issue.
3. **Custom blocks froze iOS Safari** in [an earlier BlockNote version](https://github.com/TypeCellOS/BlockNote/issues/2994). Maintainers point to a fix in 0.53, and the reporter's test passed on 0.54. The issue was closed for lack of a reproduction on the latest version, so test it.
4. **BlockNote breaking changes.** Versions 0.56, 0.57 and 0.59 [all had some](https://github.com/TypeCellOS/BlockNote/releases). Pin versions and store a format version with each note.
5. **Accidental GPL.** Multi-column layout, AI and PDF/DOCX export are `xl-*` packages. [Layout blocks](https://github.com/TypeCellOS/BlockNote/blob/main/docs/content/docs/features/custom-schemas/layout-blocks.mdx) in the main package may cover columns, but are a preview feature.
6. **Fonts from a third party.** Excalidraw [downloads fonts from a CDN by default](https://github.com/excalidraw/excalidraw/blob/master/dev-docs/docs/@excalidraw/excalidraw/installation.mdx). Host them ourselves for privacy and offline use.
7. **Bundler change.** Next.js 17 will [drop webpack in early 2027](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack). Build the prototype with Turbopack.

## Open questions

- Is Excalidraw's handwriting good enough on an iPad, or do Students need a separate handwriting block?
- Will Students write Mermaid? If not, should v1 offer a simple form or indented list that produces it, or should AI be allowed for this one step?
- Should the diagram open in a larger view, as suggested, or be edited in place?
- How will Safari users be protected from the seven-day deletion: Home Screen install, export reminders, or both?
- Is the app ever meant to earn money? That decides whether tldraw's hobby licence is a real fallback.

## Not verified

- No library was run, so stylus delay, palm rejection and canvas-in-editor behaviour are from documentation, source code and user reports.
- Download sizes were not measured; the size-checking service blocked automated requests. Load Excalidraw only when a diagram is opened.
- tldraw's commercial price and startup discount, BlockNote's small-company discount and Plate Plus prices are not published on the pages opened.
- Accessibility of the editors and canvases was not assessed.
