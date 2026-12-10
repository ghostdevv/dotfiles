---
name: pdf
description: Search and extract content from PDF files using text extraction tools
---

## When to use

Load this skill when the user:

- Mentions a PDF file (e.g. `@report.pdf`) and asks a question about its content
- Asks to search, find, or check something inside a PDF
- References a PDF with `@pdf` or asks about a document's contents

## Workflow

### 1. Extract text from the PDF

Use `pdftotext` (from poppler-utils) to extract clean text. This is preferred over `pdfgrep` because it produces more readable, reliable output.

```bash
pdftotext <file.pdf> -
```

The `-` outputs to stdout so you can pipe or capture it. If the PDF is large or you need to search multiple times, extract to a temp file instead:

```bash
pdftotext <file.pdf> /tmp/pdf-extract-<hash>.txt
```

### 2. Handle edge cases

- **Scanned/image PDFs**: `pdftotext` will return nothing or garbage. Try `ocrmypdf` first, or fall back to telling the user the PDF appears to be scanned and needs OCR.
- **Encrypted PDFs**: `pdftotext` will fail. Ask the user for the password.
- **Very large PDFs**: Extract to a file rather than piping to avoid shell buffer issues. Consider extracting page ranges with `pdftotext -f <start> -l <end>`.
- **Multi-column layouts**: `pdftotext` handles most cases reasonably, but be aware text may not be perfectly linearised. Note this to the user if the output looks interleaved.

### 3. Search and answer

Once you have the extracted text:

- Use `grep`, `rg` (ripgrep), or `head`/`tail` to find relevant sections
- Use `sed`, `awk`, or shell pipelines to extract context around matches
- If the user asked a specific question, search for key terms and summarise what you find
- If the user wants a summary, extract the full text and read it

### 4. Clean up

Remove temp files when done. Do not leave extracted text lying around.

## Tips

- Show the user a brief preview of what you found before diving deep
- If the extraction quality is poor, mention it — do not pretend the garbled text is accurate
- For questions about specific pages, use `pdftotext -f <n> -l <n>` to extract just that page
