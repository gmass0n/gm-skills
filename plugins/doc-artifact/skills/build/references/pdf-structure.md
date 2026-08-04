# Paginated PDF structure

Disclosed reference for [doc-artifact:plan](../../plan/SKILL.md) (page-count/density questions) and [doc-artifact:build](../SKILL.md) (rendering and export). Applies only when the plan's scope includes PDF output.

## Page mechanics

- Each page is a `<div class="page">` at a fixed pixel size — `1170×827` (≈ A4 landscape) is a proven default, not a requirement.
- `@page { size: <same size>; margin: 0 }` plus `page-break-after: always` on every `.page`.
- Fixed pagination means the layout decision happens before content is written — settle page size during planning, not mid-build.

## Page types

- **Cover**: eyebrow/badge, large title, subtitle (lede), divider, 3–4 stat cards highlighting key numbers from the document. Logo is optional — the plan should record whether the brand appears on the cover; a "clean" cover without it is a legitimate choice.
- **Content pages**: header with section number (`01`, `02`, …) and title on the left, italic gray subtitle on the right, footer with small logo + product name + page number.
- **Closing page**: logo + one or two sentences + footer. No sequential page number — use a date instead.

## Density

Default to one idea/section per page, generously spaced, unless the plan records a denser, fewer-page preference.

Consolidate naturally repetitive content into one page when it reads better that way — e.g. an FAQ with many short entries fits a 3-column grid on a single page better than spreading across several 2-column pages.

## Export

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=<destination>.pdf --no-sandbox "file://<source>.html"
```

The HTML's `@page`/`page-break-after` CSS drives the resulting PDF's pagination automatically — no extra pagination step needed. Don't assume `pandoc` or `wkhtmltopdf` are installed; check with `which pandoc wkhtmltopdf` before reaching for either.
