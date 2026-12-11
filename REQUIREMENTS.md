# Requirements: pdfcraft

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| pdfcraft | T2 | desktop app shell | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-cli | T2 | command-line product binary | MS-5, MS-6, MS-8, MS-12: no hot path, service, numeric output or telemetry |
| pdfcraft-web | T2 | browser frontend (wasm32) | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-ui-egui | T2 | egui shell | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-platform | T2 | OS services shared by app and automation | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-engine | T2 | engine facade: sessions, commands, tools | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-automation | T2 | headless tool set and MCP server | MS-5, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-cos | T2 | PDF object layer: parsing, copy-on-write edits | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-content | T2 | content stream operators and parsing | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-filters | T2 | stream filters and predictors | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-crypt | T2 | security handler, RC4 and AES revisions 2 to 6 | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-fonts | T2 | font metrics and text encoding | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-model | T2 | typed views over the object graph | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-annot | T2 | annotations and appearance streams | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-audit | T2 | verification tooling for faux redactions | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-edit | T2 | page content editing | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-compare | T2 | word-level text diff between documents | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-create | T2 | document creation from blank, images, text | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-export | T2 | export to HTML, Word, RTF | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-forms | T2 | AcroForm field model and appearances | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-geom | T2 | geometry primitives | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-js | T2 | sandboxed Acrobat JavaScript interpreter | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-measure | T2 | calibrated 2D measurements (numbers others consume) | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-ocr | T2 | OCR and invisible text layer | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-optimize | T2 | image downsampling and object clean-up | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-render | T2 | page rendering and document inspection | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-organize | T2 | page and document-structure edits | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-preflight | T2 | PDF/A verification and conversion | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-print | T2 | printing: page selection, sizing, imposition | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-redact | T2 | redaction marks and application | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-xfa | T2 | XFA form layout | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-sign | T2 | digital signatures and validation | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-xfdf | T2 | XFDF and FDF import/export | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| pdfcraft-a11y | T2 | accessibility checker and fixes | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| pdfcraft-oracle | T1 | external oracle processes for tests | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| pdfcraft-testkit | T1 | synthetic PDF fixtures for tests | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| xtask | T1 | workspace task runner | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
