# Bindery: in-house PDF tools

FastAPI does the PDF work with pypdf (structure), reportlab (stamps), Pillow (images) and pypdfium2 (rendering, for redaction; BSD-3/Apache-2.0). Next.js 16 runs the bench UI with Tailwind 4, shadcn (Base UI), TanStack Query, Zustand, dnd-kit, motion and pdf.js.

## Run it

```bash
# API (http://127.0.0.1:8000, docs at /docs)
cd api
python -m venv venv
venv/Scripts/python -m pip install -r requirements.txt     # macOS/Linux: venv/bin/python
venv/Scripts/python -m app                                 # run from api/, not api/app/

# Web (http://localhost:3000)
cd web
npm install
npm run dev
```

The web app calls the API directly at `NEXT_PUBLIC_API_URL` (default `http://127.0.0.1:8000`). The API allows CORS from `PDFT_CORS_ORIGINS`.
API limits are set with `PDFT_MAX_FILE_MB` (200), `PDFT_MAX_FILES` (60) and `PDFT_MAX_OUTPUT_PAGES` (5000).

Tests: `cd api && venv/Scripts/python -m pytest -q`. Web checks: `npm run lint`, `npx tsc --noEmit`, `npm run format`.

## Structure (MVC on both sides)

Dependencies point one way only: controllers use services, services use models, and views receive data.

```
api/app/
  models/       data shapes + pure domain rules (PageRange, MergeManifest, SourceDocument, ToolInfo)
  services/     PDF work. PdfService base class -> MergeService; PdfLoader reads uploads
  controllers/  HTTP only. ToolController base class -> MergeController; ToolRegistry mounts them
  views/        response rendering. View base class -> PdfDownloadView
  core/         settings + the one error shape {detail: {code, message, field}}
  __main__.py   wiring, no logic (`python -m app` starts uvicorn)

web/src/
  models/       types + pure logic (PageRange class, sequence/collation, merge plan, tool catalogue)
  services/     I/O. ApiClient -> ToolClient -> MergeClient; PdfDocumentService (pdf.js thumbnails)
  controllers/  state + orchestration (Zustand store, useMergeBench, useBind, useThumbnail, queries)
  views/        components that render; they never import services
  app/          routes only, composing views
  lib/          motion presets, formatting, cn
```

## Tools

| Tool | Runs on | What it does |
|---|---|---|
| Merge | API | Several PDFs into one; pick pages, set the order, bookmark each file |
| Split | API | Click between pages to cut; each part becomes a file (zip). Cut every N pages or at bookmarks. One kept part comes back as a PDF via Extract |
| Extract pages | API | Chosen pages, in click order, as a new PDF |
| Rotate | API | Quarter turns per page (click, or hover arrows) or for a range: odd, even, landscape, portrait. Sets `/Rotate` only, so text stays selectable |
| Extract assets | API | Images (JPEGs byte-for-byte), attachments and embedded fonts, sorted into folders in a zip. Repeats saved once, specks skipped |
| Edit text | API | Click a line and type, add new lines anywhere, or find and replace across pages. Replaced glyphs are removed from the file (PDFium), not covered; text sharing a PDF object with them is rebuilt glyph by glyph in its own font. New text is set in Helvetica, Times or Courier matched to the original's family, weight, slant, size and colour. Every touched page is re-rendered and checked; a rewrite that disturbs anything else is refused |
| Page numbers | API | `{n}` / `{total}` labels in one of six header/footer slots; start, zero-padding (Bates), page range |
| Watermark | API | Text or an image (PNG/JPEG, sized as a share of the page width), once or tiled, any angle, opacity |
| Redact | API | Drag to mark, or find text / emails / phone and card numbers / dates. Marked pages are re-drawn as pictures (PDFium) with the boxes painted in, so nothing under a box survives; "remove hidden information" also drops bookmarks, metadata, comments, form fields, attachments and scripts |
| Compress | API | Resamples large images and re-encodes as JPEG; never returns a bigger file |
| Compare | Browser | Two versions diffed page by page from raw pdf.js pixels; side by side, swipe, onion skin, difference. Pages pair up by content (a diff-style alignment over each page's words, or ink layout for scans), so an inserted page doesn't shift every later pair |
| Recipes | API | Merge (if several files), then any chain of Extract, Rotate, Page numbers, Watermark and Compress. Saved in localStorage (versioned; older recipes are upgraded on load) |

The stamp previews draw in an SVG whose viewBox is the page in points, using the same geometry as the API
(`api/app/models/stamp.py`, mirrored in `web/src/models/stamp.ts`). The API draws with the PDF base-14 fonts; the
preview uses Arimo, Tinos and Cousine, which have the same advance widths as Helvetica, Times and Courier, so text
lengths and alignment match exactly (kerning and ligatures are off on both sides).

Image watermarks travel as a data URL inside the JSON options field. Starlette caps a form field at 1 MiB, so the
browser downscales the image to fit `MAX_IMAGE_CHARS` (900k characters) before storing or sending it.

## Adding a tool

**API**
1. Add the request model (`models/<tool>.py`, or `models/single.py` for one-file tools). Results live in `models/result.py`.
2. Add a service. One PDF in, one PDF out: subclass `SinglePdfService` and implement `apply(source, request, at)`;
   it then works on its own and as a recipe step. Otherwise subclass `PdfService[Request, Result]`.
   Helpers: `pick_source`, `only_source`, `resolve_pages`, `ensure_page_budget`, `pdf_result`, `safe_filename`.
3. Add a `ToolController` subclass that declares `slug`, `name`, `summary`, `request_model`, `service`, `view`
   (and `payload_field` if not `options`). The route is generated.
4. Add it to `TOOL_CONTROLLERS` in `controllers/registry.py`. Any new response header goes in `EXPOSED_HEADERS` (`views/pdf_response.py`).
5. To make it a recipe step, add a `<Tool>Step` to `models/pipeline.py` and the service to `PipelineService.steps`.

**Web**
1. Add a client instance to `services/tool-clients.ts`: `new ToolClient<Payload>("<slug>")`.
2. One-file tools: `createSingleFileStore(defaults)` for state and `useToolRun` for the run. Lay the page out with
   `ToolLayout` + `Inspector` + `RunFooter` from `views/shared/`.
3. Add a route at `app/<tool>/page.tsx`, mark the tool `live` in `models/tool.ts` and give it an icon in `views/shared/tool-icons.ts`.

## Page ranges

The grammar is shared by every tool and implemented the same way in Python and TypeScript:
`7`, `3-9`, `9-3` (reversed), `5-` (to the end), `-4`, `all`, `odd`, `even`. Pages are 1-based, and repeats are allowed.
# pdf_tools
