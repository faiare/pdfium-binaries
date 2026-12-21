# Fude PDF fork

This fork of [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries)
builds the PDFium binaries that the Fude PDF desktop app ships, with a few patches to
PDFium itself in `patches/fude/`. Everything else is upstream.

## Patches

- `content_generation_batch.patch`: adds `FPDF_BeginContentGenerationBatch()` and
  `FPDF_EndContentGenerationBatch()` (`public/fpdf_edit.h`).
  `FPDFPage_GenerateContent()` traverses the whole document to find shared objects every
  time it is called, so generating the content of every page takes time proportional to
  the square of the page count. In a batch, the traversal is done once, and content
  generation keeps the reference counts up to date itself. Outside of a batch, nothing
  changes. Includes embedder tests (`FPDFEditEmbedderTest.ContentGenerationBatch*`) that
  check that a batch saves the same document as calling `FPDFPage_GenerateContent()`
  alone.

The patches only add functions: an app that looks them up at run time keeps working with
the upstream binaries.

## Branches and releases

- One branch per PDFium version, `fude/NNNN`, based on the upstream tag `chromium/NNNN`.
- Releases are tagged `chromium/NNNN-fude.N` and contain `pdfium-mac-univ.tgz`,
  `pdfium-win-arm64.tgz` and `pdfium-win-x64.tgz`. They are built by the `Fude build`
  workflow (`.github/workflows/fude.yml`).

## Moving to a newer PDFium

1. `git fetch upstream --tags` and create `fude/NNNN` from the tag `chromium/NNNN`.
2. Bring over `patches/fude/`, the line in `steps/03-patch.sh`, `fude.yml` and this
   file, and check that the patches still apply (`patch -p1 --dry-run` in a checkout of
   PDFium `chromium/NNNN`). Fix them if they do not.
3. Build and run the embedder tests locally if the patched code changed upstream.
4. Run `Fude build` with `release` on, and update the URL and SHA-256 values in the app.
