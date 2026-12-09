# ObviousPDF — Changelog

All notable changes to this project are documented in this file.  
This project adheres to [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Changed

- **License** — License changed to MIT (copyright (c) 2024-2026 Alan Frans). The earlier paid dual-tier license is withdrawn.

---

## [1.6.0] — 2026-10-26

### Added

- **Watermark annotations** (ISO 32000 §12.5.6.22) — `/Subtype /Watermark` with a generated appearance stream, optional `/FixedPrint` dictionary, rotation, opacity, and stroke/fill rendering. Available from the C# API (`PdfPageBuilder.AddWatermarkAnnotation`), JSON (`watermarkAnnotation`), XML (`<WatermarkAnnotation>`), and CSV.

### Fixed

- **PDF/UA font embedding in one-line accessibility mode** — `EnableAccessibility()` (and JSON/XML/CSV `accessible: true` auto-tag) now renders standard 14 text, including the implicit Helvetica default, with the corresponding SIL OFL bundled font (Sora / CMU Serif / CMU Typewriter). The substitute is subset-embedded with a ToUnicode CMap so `PdfAccessibilityChecker` no longer reports Matterhorn 31-001 / ISO 14289-1 §7.21 failures. Non-accessible output is unchanged.

---

## [1.5.0] — 2026-07-22

### Added

- **Automatic pagination** — Enable continuous top-down Y coordinates on any page with automatic page creation at the bottom margin. JSON: `"pagination": { "topMargin": 72, "bottomMargin": 72 }`. XML: `<Pagination topMargin="72" bottomMargin="72" />` or inline `paginate="true"` on `<Page>`. CSV: `paginate=true topmargin=72 bottommargin=72` in `[PAGE n]` header. Works identically across all three input pipelines.
- **Rich text support** — New `PdfRichTextRun` class and `PdfPageBuilder.AddRichText` / `AddTaggedRichText` methods. Mix fonts, sizes, colours, and decorations within a single line. JSON: `"richText"` element with `runs` array. XML: `<RichText>` with `<Run>` children. CSV: `richText` / `richTextRun` multi-row pattern. C library: `opdf_rich_text_run_t` + `opdf_page_add_rich_text()`. Python: `Page.add_rich_text()`.

---

## [1.4.0] — 2026-07-15

### Added

- **ObviousPDF.Csv Project** — New `ObviousPDF.Csv` NuGet package: CSV-to-PDF rendering pipeline. Accepts section-based CSV documents conforming to the ObviousPDF CSV Format and produces tagged, accessible PDFs. Full API: `PdfCsvRenderer`, `PdfCsvValidator`, `PdfCsvRendererOptions`, `PdfCsvValidationResult`, `PdfCsvRenderResult`, `PdfCsvRenderException`. Supports all 26 content element types, fonts, images, FormXObjects, shadings, patterns, layers, attachments, outlines, page labels, structure tree, role mappings, encryption, and digital signatures. RFC 4180 compliant parsing with auto-detection of comma or tab delimiters.

---

## [1.3.0] — 2026-04-04

### Added

- **ObviousPDF.Xml Project** — New `ObviousPDF.Xml` NuGet package: XML-to-PDF rendering pipeline. Accepts XML documents conforming to the ObviousPDF XML Schema and produces tagged, accessible PDFs. Full API: `PdfXmlRenderer`, `PdfXmlValidator`, `PdfXmlRendererOptions`, `PdfXmlValidationResult`, `PdfXmlRenderResult`, `PdfXmlRenderException`. Supports all 26 content element types, fonts, images, FormXObjects, shadings, patterns, layers, attachments, outlines, page labels, structure tree, role mappings, encryption, and digital signatures.

---

## [1.2.0] — 2026-04-04

### Added

- **One-Line Accessibility Enablement** — `PdfDocument.EnableAccessibility()` configures PDF/UA-1 conformance with a single call, enabling auto-tagging for text and images.
- **`PdfPageBuilder.AddImage(... altText)`** — New overload with alternative text and auto-tagging support.
- **`PdfPageBuilder.AddImageScaled(... altText)`** — Scaled image variant with alt text and auto-tagging.
- **JSON `"accessible": true`** — JSON documents can enable full PDF/UA accessibility with a single property.
- **`JsonImageElement.AltText`** — Alt text property on JSON image elements.

### Fixed

- **Form structure element placement** — `/Form` elements now wrapped in `/P` to avoid PAC "Possibly inappropriate use of a Form structure element" warning (ISO 32000-2 Annex L, ISO 14289-1 §7.18.4).
- **Auto-tag form field parent** — Form fields in `"accessible": true` mode now correctly attach to per-page `/Sect` instead of `/Document` root.
- **Unicode mapping error** — Replaced unsupported `▶` (U+25B6) with `>` in form-1040ea.json (Matterhorn 10/31).
- **JSON conformance token** — Fixed `"pdfUa"` value from `"1"` to `"PdfUA1"` in accessible mode.
- **Stale outline items on page removal** — `RemovePage()` now removes bookmarks pointing to the deleted page and promotes their children (ISO 32000 §12.3.3).

---

## [1.1.0] — 2026-04-03

### Added

- **PDF Document Manipulation** — `Merge`, `Split`, `InsertPages`, `RemovePage`, `MovePage` on `PdfDocument` with full tagged PDF/PDF/UA accessibility preservation (ISO 32000-2 §14.8, ISO 14289-1 §7.1).
- **`PdfPageRange` struct** — Represents a contiguous page range for use with `Split`.
- **`PdfDocument.PageCount`** — New property returning the number of pages.

---

## [1.0.6] — 2026-04-03

### Added

- **Expanded Accessibility Checker** — Enhanced PDF/UA-1 and PDF/UA-2 compliance validation with additional checks for obscure accessibility requirements and Matterhorn Protocol 1.1 alignment.
- **ObviousPDF.Json Project** — JSON-to-PDF rendering pipeline with schema-driven validation, automatic structure tagging, and XML/CSV merge components for data-driven generation.

### Fixed

- Accessibility issue detection for WCAG 2.2 compatibility with improved diagnostics.

---

## [1.0.5] — 2026-03-26

### Added

- **Signature Certificate Details** — Enhanced digital signature support with improved certificate information capture and display.

### Fixed

- Signature feature issue preventing proper certificate embedding.
- Updated API reference with signature certificate details.

---

## [1.0.4] — 2026-03-23

### Added

- **JSON-to-PDF Renderer** — Initial release of ObviousPDF.Json component with schema validation and full PDF/UA-1 support.

### Fixed

- Encryption issues (AES-128 and AES-256 edge cases).
- Font embedding refinements for better compatibility.
- Text rotation implementation consistency across all text methods.
- Licensing reference updates to enterprise.obviouspdf.com.

### Changed

- Deployed build optimizations for both .NET 8 and .NET 6 targets.

---

## [1.0.3] — 2025-07-13

### Added

- **Text decorations** — Underline, strikethrough, overline, superscript, subscript, text outline, text background (highlight), and drop shadow. All decorations work with standard and embedded fonts, all four text methods, and text alignment. New `PdfTextDecoration` flags enum and new properties on `PdfTextOptions`: `Decoration`, `DecorationColor`, `DecorationThickness`, `Superscript`, `Subscript`, `OutlineColor`, `OutlineWidth`, `BackgroundColor`, `ShadowColor`, `ShadowOffsetX`, `ShadowOffsetY`.

- **Text rotation** — Arbitrary counter-clockwise rotation for all text rendering methods (`AddText`, `AddTextBlock`, `AddTaggedText`, `AddTaggedTextBlock`). Background rectangles, drop shadows, and decoration lines rotate together with the text. New `Rotation` property on `PdfTextOptions` (degrees CCW, default `0`). Implemented via PDF CTM `cm` operator (ISO 32000 §8.3.4).

---

## [1.0.1] — 2025-07-12

### Added

- **Text alignment and width properties** (ISO 32000-2 §9.3, §14.8.5.4)
  - New `Alignment` property on `PdfTextOptions` — `Left` (default), `Center`, `Right`, `Justify`.
  - New `Width` property on `PdfTextOptions` — defines the text box width for alignment calculations.
  - Center and right alignment shift the text x-coordinate; justify uses the Tw (word spacing) operator per ISO 32000-2 §9.3.3.
  - `AddTextBlock()` applies per-line alignment with justified text leaving the last line left-aligned.
  - New `MeasureTextWidth()` method on `PdfPageBuilder` and `PdfEmbeddedFont` for glyph-level text measurement.
  - New `PdfTextAlignment` enum: `Left`, `Center`, `Right`, `Justify`.
  - New accessibility layout attributes on `PdfStructureElement`: `TextAlign`, `Placement`, `LayoutWidth`, `LayoutHeight` — conforming to ISO 14289-1 and ISO 14289-2 §8.2.6.2.
  - New `PdfLayoutTextAlign` enum (`Start`, `Center`, `End`, `Justify`) and `PdfPlacement` enum (`Block`, `Inline`, `Before`, `Start`, `End`).

- **Document parts** (ISO 32000-2 §14.12, PDF 2.0)
  - Organize a single PDF into logical sub-documents for variable-data printing (VDP) workflows.
  - `PdfDocument.CreateDocumentPartRoot()` creates the root DPart node.
  - `PdfDocumentPart` supports leaf nodes (page ranges) and intermediate grouping nodes with key-value metadata.

- **Associated files / file attachments** (ISO 32000-2 §14.13, PDF 2.0)
  - Embed any file inside a PDF using `PdfDocument.AddAssociatedFile()` or `PdfPageBuilder.AddAssociatedFile()`.
  - Supports all relationship types: `Source`, `Data`, `Alternative`, `Supplement`, `Schema`, `EncryptedPayload`, `Unspecified`.
  - Compatible with PDF/A-3 archival workflows (ZUGFeRD / Factur-X).

- **Pronunciation hints** (ISO 32000-2 §14.9.6, PDF 2.0)
  - `PdfStructureElement.Phoneme` and `PhoneticAlphabet` properties for IPA and X-SAMPA pronunciation annotations.
  - Screen readers can correctly pronounce proper names, technical terms, and foreign words.

- **Linearization / fast web view** (ISO 32000 Annex F)
  - `PdfDocument.Linearize = true` reorganizes the PDF so the first page displays before the full file downloads.
  - Linearization parameter dictionary, primary hint stream, and two-phase serialization with post-write patching.

- **Patterns and shadings** (ISO 32000 §8.7)
  - Axial (linear) and radial gradient shadings via `PdfShadingPattern`.
  - Coloured tiling patterns via `PdfTilingPattern`.
  - `FillWithShading()`, `FillWithPattern()`, `FillRectangleWithShading()` methods on `PdfPageBuilder`.

- **Optional content layers** (ISO 32000 §8.11)
  - Named layers that can be shown/hidden in viewer layer panels.
  - `PdfDocument.CreateOptionalContentGroup()`, `PdfPageBuilder.BeginOptionalContent()` / `EndOptionalContent()`.

- **Digital signatures**
  - `PdfDigitalSignature` — sign PDFs with X.509 certificates (PKCS #7 / CMS detached signatures).
  - `PdfDocument.Sign()` produces a verifiable signed PDF.

- **Colour spaces** — DeviceRGB, DeviceGray, DeviceCMYK, CalGray, CalRGB, ICCBased, Lab, and Indexed colour support.

- **PDF/A archival** — PDF/A-1b, PDF/A-2b, PDF/A-3b conformance levels with XMP metadata and output intent.

- **PDF/UA compliance** — PDF/UA-1 and PDF/UA-2 tagged PDF generation with structure tree, alt text, and reading order.

- **Encryption** — AES-128 and AES-256 encryption with owner/user passwords and permission flags.

- **Compact serialization** — Object streams and cross-reference streams for smaller file sizes.

- **CJK text support** — Chinese, Japanese, and Korean text rendering with embedded TrueType fonts.

### Fixed

- **PdfString: UTF-16BE encoding for non-Latin-1 text strings** (ISO 32000 §7.3.4.2)
  - Characters above U+00FF are now correctly encoded as UTF-16BE with BOM prefix, preserving IPA, CJK, and other non-Latin text.

- **PdfString: octal escape codes** — Fixed decimal-instead-of-octal encoding for non-printable bytes in literal strings.

---

## [1.0.0] — 2025-06-01

Initial release.

- PDF generation from scratch conforming to ISO 32000-2:2020.
- Tagged PDF with full structure tree (PDF/UA-1 and PDF/UA-2 support).
- Standard 14 fonts with bundled open-source TrueType substitutes (SIL OFL).
- TrueType/OpenType font embedding with subsetting.
- Vector graphics: lines, rectangles, circles, Bézier curves, clipping paths.
- Images: JPEG, PNG (with alpha), and CCITT Fax (Group 4) embedding.
- Hyperlinks, bookmarks, and named destinations.
- Interactive AcroForm fields: text fields, checkboxes, radio buttons, dropdowns.
- Page labels with Roman, Arabic, and alphabetic numbering.
- Form XObjects (reusable templates).
- Zero external dependencies — pure .NET 8.
