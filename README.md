<p align="center"><img src="Halo.png" width="128" alt="Halo logo"></p>
<h1 align="center">Halo</h1>
<p align="center"><strong>Drag. Convert. Drop.</strong><br>Native file conversion for Windows.</p>
<p align="center"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4" alt="Windows"> <img src="https://img.shields.io/badge/.NET-8-512BD4" alt=".NET 8"> <a href="https://github.com/eeliasi/Halo/releases/tag/v1.12.0"><img src="https://img.shields.io/badge/Release-1.12.0-FFCD59" alt="Release 1.12.0"></a></p>
<p align="center"><a href="#demo">Demo</a> · <a href="#downloads">Download</a> · <a href="#features">Features</a> · <a href="#how-it-works">How it works</a> · <a href="#release-history">Release history</a></p>

Halo makes file conversion part of a normal Windows drag-and-drop operation. Hold Caps Lock to open a golden radial menu, select a format, and drop the converted file at its destination.

## Demo

See Halo convert files and export PDF pages in the 26-second promotional demo.

https://github.com/user-attachments/assets/e83a86f7-2a46-4899-8956-3a67363ed3b5

[Download the promotional video (MP4)](https://github.com/eeliasi/Halo/raw/refs/heads/main/Halo-LinkedIn-PDF.mp4)

## Downloads

| Version | Windows x64 | Source |
| --- | --- | --- |
| **1.12.0** (latest) | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.12.0/Halo.exe) | [Source](https://github.com/eeliasi/Halo/releases/download/v1.12.0/Halo-radial-source.zip) |
| 1.11.2 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.11.2/Halo.exe) | [Source](https://github.com/eeliasi/Halo/releases/download/v1.11.2/Halo-radial-source.zip) |
| 1.11.1 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.11.1/Halo.exe) | [Source](https://github.com/eeliasi/Halo/releases/download/v1.11.1/Halo-radial-source.zip) |
| 1.11.0 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.11.0/Halo.exe) | [Source](https://github.com/eeliasi/Halo/releases/download/v1.11.0/Halo-radial-source.zip) |
| 1.10.0 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.10.0/Halo.exe) | [1.10.0 source](https://github.com/eeliasi/Halo/releases/download/v1.10.0/Halo-radial-source.zip) |
| 1.0.0 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.0.0/Halo.exe) | [Original source](https://github.com/eeliasi/Halo/releases/download/v1.0.0/Halo-source.zip) |

[View all releases](https://github.com/eeliasi/Halo/releases).

## CAD conversion

### Vector PDF export

Drop one or more DWG or DXF files, including mixed batches. Each drawing becomes a separate single-page PDF. Duplicate names are numbered.

- **PDF 1:1** uses drawing units and a custom sheet with a 10 mm margin. Print at Actual Size (100%). Unknown units or sheets over 14,400 points per side stop export.
- **PDF A3** scales the drawing uniformly into a 10 mm margin and selects portrait or landscape. This option changes print scale.

Halo plots visible, printable 2D model space. It supports lines, circles, arcs, ellipses, lightweight polylines with bulges, nested blocks, solid hatches, polygonal wipeouts and supported dimension graphics stored in blocks. Simple text uses Arial outlines. Paper layouts, custom plot styles, exact font matching and dashed line patterns are outside this version. Unsupported entities, patterned hatches or missing dimension graphics may stop export. Check dimensions before fabrication.

### Drawing conversion

Drag one DWG or DXF drawing into Halo and choose the opposite format. Select several drawings of the same format to get a folder of converted files. Processing stays local.

For a single DWG, choose **DWG+DXF** for a ZIP containing the original and the conversion. Halo reopens it and verifies both files byte for byte. The ZIP contains the full original, including private details. Choose **DXF** to export only the conversion. Both outputs can contain author, application and revision metadata. Review them before sharing.

Halo checks supported geometry, styles, references and metadata. A detected mismatch stops export. The AC1021 (2007) reader supports detail views, section views and cell style maps. DWG-specific metadata uses a Halo XRECORD which other programs may ignore or remove. A standalone DXF cannot guarantee complete recovery.

CAD support targets simple drawings. Unsupported entities or versions can cause conversion to fail. Keep the original and verify units, scale, dimensions and closed contours in a CAD viewer before cutting or machining. Halo is independent of Autodesk.

## Features

- **Native radial menu** integrated with Windows Explorer through Win32 hooks and OLE drag-and-drop.
- **Local conversion** for images, documents, media, PDFs and archives.
- **Batch processing** to convert groups of files or package them into archives.
- **PDF tools** to create image PDFs and export numbered pages or a tall PNG.
- **Lightweight tray workflow** with no main application window.

## How it works

1. Start Halo and drag a file in Explorer.
2. Hold Caps Lock to open the format ring.
3. Hover the desired output and release Caps Lock while continuing to hold the mouse button.
4. Drop the converted file at its destination.

If Windows cannot complete the drop, Halo saves the output beside the source with a unique name.

## Supported formats

| Category | Examples |
| --- | --- |
| Images | PNG, JPEG, WebP, GIF, TIFF, HEIC, SVG, ICO, CUR |
| CAD | DWG ↔ DXF, DWG/DXF → PDF |
| Media | MP4, MOV, MKV, WebM, MP3, WAV, FLAC, AAC |
| Documents | DOCX, PPTX, PDF, TXT, Markdown, HTML |
| Archives | ZIP, 7Z, TAR, TAR.GZ, RAR input |

Available output formats depend on the input. Media conversion uses FFmpeg, HEIC uses Windows codecs, and Office PDF conversion uses LibreOffice.

## Build

Extract the current source archive, install the .NET 8 x64 SDK, and run:

```powershell
dotnet build Halo.sln
dotnet run --project Halo/Halo.csproj
dotnet run --project Halo.Checks/Halo.Checks.csproj
```

The source archive contains detailed build instructions and dependency requirements. Release builds use SkiaSharp and Windows codecs and require no license key.

## Engineering

Written in C# using .NET 8, WPF, Win32 and OLE. See [validation results](VALIDATION.md) for recorded conversion and Windows interaction checks.

## Release history

Semantic version numbers were assigned retrospectively to recovered Windows x64 development builds. Each release includes its archived executable. Original and current source archives are available with the corresponding releases; intermediate historical source revisions were not preserved.

| Version | Changes |
| --- | --- |
| [1.12.0](https://github.com/eeliasi/Halo/releases/tag/v1.12.0) | DWG and DXF to vector PDF, mixed batches, actual size and A3 fit |
| [1.11.2](https://github.com/eeliasi/Halo/releases/tag/v1.11.2) | Verified DWG recovery ZIP and AC1021 style support |
| [1.11.1](https://github.com/eeliasi/Halo/releases/tag/v1.11.1) | DXF visual-style compatibility and geometry verification |
| [1.11.0](https://github.com/eeliasi/Halo/releases/tag/v1.11.0) | DWG ↔ DXF, batch drawings, key-free Release builds |
| [1.10.0](https://github.com/eeliasi/Halo/releases/tag/v1.10.0) | Numbered PDF page export |
| [1.9.0](https://github.com/eeliasi/Halo/releases/tag/v1.9.0) | Tall PDF PNG export |
| [1.8.0](https://github.com/eeliasi/Halo/releases/tag/v1.8.0) | Batch image conversion |
| [1.7.0](https://github.com/eeliasi/Halo/releases/tag/v1.7.0) | Code and data exports |
| [1.6.0](https://github.com/eeliasi/Halo/releases/tag/v1.6.0) | Text and source conversion |
| [1.5.4](https://github.com/eeliasi/Halo/releases/tag/v1.5.4) | Golden radial petals |
| [1.5.3](https://github.com/eeliasi/Halo/releases/tag/v1.5.3) | Animated drag pointer |
| [1.5.2](https://github.com/eeliasi/Halo/releases/tag/v1.5.2) | New Halo Folder |
| [1.5.1](https://github.com/eeliasi/Halo/releases/tag/v1.5.1) | Posy drag pointer |
| [1.5.0](https://github.com/eeliasi/Halo/releases/tag/v1.5.0) | Batch file operations |
| [1.4.2](https://github.com/eeliasi/Halo/releases/tag/v1.4.2) | PDF text detection |
| [1.4.1](https://github.com/eeliasi/Halo/releases/tag/v1.4.1) | Gold glow design |
| [1.4.0](https://github.com/eeliasi/Halo/releases/tag/v1.4.0) | Annular petals |
| [1.3.8](https://github.com/eeliasi/Halo/releases/tag/v1.3.8) | Deferred file delivery |
| [1.3.7](https://github.com/eeliasi/Halo/releases/tag/v1.3.7) | Single-drag repair |
| [1.3.6](https://github.com/eeliasi/Halo/releases/tag/v1.3.6) | Fast conversion on release |
| [1.3.5](https://github.com/eeliasi/Halo/releases/tag/v1.3.5) | Conversion speed |
| [1.3.4](https://github.com/eeliasi/Halo/releases/tag/v1.3.4) | Continuous drag |
| [1.3.3](https://github.com/eeliasi/Halo/releases/tag/v1.3.3) | Drag priority fix |
| [1.3.2](https://github.com/eeliasi/Halo/releases/tag/v1.3.2) | Dictation coexistence |
| [1.3.1](https://github.com/eeliasi/Halo/releases/tag/v1.3.1) | File-only Caps Lock activation |
| [1.3.0](https://github.com/eeliasi/Halo/releases/tag/v1.3.0) | Universal format conversion |
| [1.2.0](https://github.com/eeliasi/Halo/releases/tag/v1.2.0) | HEIC and HEIF support |
| [1.1.0](https://github.com/eeliasi/Halo/releases/tag/v1.1.0) | Radial format selection |
| [1.0.0](https://github.com/eeliasi/Halo/releases/tag/v1.0.0) | Original image converter |


## Radial menu preview

<p align="center"><img src="Halo-preview.png" width="340" alt="Halo golden radial conversion menu"></p>

## License and credits

Halo is a personal, noncommercial portfolio project. Copyright © 2026 Ethan Eliasi. Third-party components have their own licenses. Cursor artwork credits, package information and available original license texts are provided in [Third-party notices](THIRD-PARTY-NOTICES.md) and [dependency license files](dependency-licenses.zip). Historical releases are development builds.
