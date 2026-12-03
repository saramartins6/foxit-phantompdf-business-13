<h1 align="center">Foxit Phantompdf Business 13 - Enterprise PDF Editing Suite on Windows 10/11</h1>

<p align="center"><i>Foxit Phantompdf Business 13 is a professional PDF workstation for offices that need editing, OCR, forms, and signing in one place. It suits administrators, legal teams, and paperless-workflow staff who handle contracts, scans, and fillable documents daily.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Foxit Phantompdf Business 13 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://saramartins6.github.io/foxit-phantompdf-business-13/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Foxit Phantompdf Business 13

Foxit Phantompdf Business 13 is an enterprise PDF editing suite from Foxit Software, built for Windows desktops that need more than a reader. It combines direct text and object editing, OCR conversion of scanned pages, form authoring, and certificate-based digital signatures behind a single application window. Where free viewers stop at displaying pages, Phantompdf lets you change them, and where consumer editors focus on single users, this edition adds shared review, redaction, and policy controls aimed at teams.

The program was built for the paperless office, where documents arrive as scans, email attachments, and signed contracts that all have to be read, corrected, approved, and filed without printing. On Windows it lives alongside the usual productivity stack: it opens PDFs from Outlook, SharePoint, and network shares, can output to Office formats and images, and keeps its tools in a ribbon that experienced Office users will recognize. Installation is a standard MSI package, so IT departments can deploy it through Group Policy or a management console and keep licenses tracked centrally.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1.3 GHz dual-core | 2.0 GHz quad-core or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Internet access for activation and license check | Wired or stable Wi-Fi for cloud and e-signature features |
| Storage | 2 GB free disk space | 4 GB free on an SSD |
| Display | 1024 x 768 resolution | 1920 x 1080 or higher for multi-panel editing |

## What It Does

* Edits paragraphs, images, and vector objects directly inside a PDF without converting it to another format first.
* Converts scanned pages into searchable text using built-in OCR in over 40 languages.
* Creates fillable forms from scratch or converts existing documents into interactive fields.
* Applies and validates digital signatures with certificate support and timestamping.
* Redacts sensitive content so that hidden text and metadata are permanently removed.
* Compares two versions of a document and highlights additions, deletions, and moved content.
* Exports PDFs to Word, Excel, PowerPoint, and image formats while preserving layout.

## Why It's Useful

A scanned contract that arrives as an image-only PDF is useless for search, copy, or editing until someone runs it through OCR. Phantompdf turns those pages into selectable text in a single pass, so you can search a folder of old agreements for a clause name instead of reading them page by page.

Form-heavy workflows slow down when every document has to be printed, filled in by hand, and scanned back. Building a fillable form once in Phantompdf means the same document can be completed on screen, signed, and returned without leaving the office, and the fields stay consistent across every copy you send out.

Legal and HR teams deal with documents that must be redacted before they leave the building. Doing that with a marker pen or a screenshot leaves recoverable text underneath; Phantompdf's redaction tool removes the content itself, which is the difference between a document that looks safe and one that is.

## Getting Started

1. Run the installer from your deployment share or download, accept the license terms, and choose the Business edition during setup.
2. Launch Phantompdf and sign in or enter your license key when the activation dialog appears.
3. Open File > Preferences > General and set the default save location and auto-save interval to match your team's file server.
4. Open a sample PDF, switch to the Edit tab, and click a paragraph to confirm that text editing is active.
5. Save the edited file to a test folder, close it, and reopen it to verify that the changes persisted.

## Common Tasks

**Make a scanned document searchable.** Open the file, go to Convert > Recognize Text, choose the page range and language, and run OCR. Save the result to keep the searchable text layer.

**Create a fillable form.** Open Form > Form Field and drag text fields, checkboxes, or signature boxes onto the page. Save the document and test each field in Preview mode before distributing it.

**Sign a contract digitally.** Open the Sign tab, choose Place Signature, and draw or upload your signature. Apply a digital certificate from the same panel if the recipient requires a verified signature.

**Redact a confidential section.** Select the Redact tool, mark the text or area to remove, then click Apply Redactions. Confirm the warning dialog to permanently strip the content and its metadata.

## FAQ

### Can Phantompdf Business 13 edit text in a PDF that was created from a scan?

Only after OCR. Run Recognize Text first to build a text layer, then the Edit tool can modify the recognized characters. The original image remains underneath, so results depend on scan quality.

### Does the Business edition support centralized license management?

Yes. Administrators can deploy the MSI with a license key preconfigured and monitor seats through the Foxit portal. This avoids manual activation on each workstation.

### Can multiple people review the same PDF at once?

Shared review lets reviewers add comments to a document hosted on a shared drive or Foxit cloud, with comments synchronized back to the author. Each reviewer needs a license.

### What happens to my redactions if I save as a copy?

Redactions are applied only when you confirm Apply Redactions, and they affect the open document. Saving a copy afterward carries the redacted content, so keep the unredacted original elsewhere if you need it.

## Notes

Foxit and Phantompdf are trademarks of Foxit Software Incorporated. Windows is a trademark of Microsoft Corporation. This page describes the Business 13 edition and is not affiliated with or endorsed by Foxit.