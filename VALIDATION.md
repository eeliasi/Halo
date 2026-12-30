# Halo validation

## 1.12.0 CAD PDF checks

The Windows checks verify a 100 × 200 mm calibration, A3 portrait size, duplicate names, mixed drawing batches, stored dimension graphics and refusal of unitless 1:1 plots. Run the optional local check with `Halo.Checks.exe --cad-pdf sample.dwg sample.dxf empty-output-directory`.

On a local millimeter drawing and its DXF, all four output sheets contained 263 vector paths and no raster images. A separate ezdxf-based comparison sampled 10,907 model points per output, including hatch boundaries and mirrored blocks. Maximum sampled deviation was below 0.001 mm at actual size and 0.003 mm in model coordinates on A3. This covers the test drawing, not arbitrary CAD files, printer settings or paper layouts.

## 1.11.2 CAD checks

Run `dotnet run --project Halo.Checks -c Release -- --cad-audit drawing.dwg` to check the recovery ZIP and compare the extracted DXF with the DWG. A local AC1021 drawing included 270 entities, 25 visual styles, two detail view styles, two section view styles and one cell style map. All 36 pre-existing unresolved references retained their IDs. The original inside the ZIP matched byte for byte. An independent ezdxf 1.4.5 audit found no errors or repairs. Fourteen hatch arc endpoints wrapped by one turn. All 149 hatch arcs retained direction and sweep within numerical tolerance.

These checks cover decoded fields and supported geometry. The ZIP preserves the original for exact recovery. DXF alone cannot guarantee that, and other applications can discard custom metadata. Reverse conversions can change DWG header defaults. Rendering and manufacturing workflows were not tested.

## 1.11.1 CAD checks

A local DWG with visual styles and named colors converted to DXF. The converter compared entity handles, layers, block origins, placements, curve parameters, vertices, hatch edges, viewport geometry and wipeout outlines with the original using ACadSharp. An automated negative test moved one line endpoint without changing the entity count and verified rejection. This is not independent CAD or machining validation.

## 1.11.0 Release checks

The Windows x64 Release build uses SkiaSharp 4.159.0 and Windows imaging codecs. The default suite passed, including generated DWG and DXF drawings, same-format batches, malformed files, cancellation, TGA pixels, EXIF orientation, BMP and GIF transparency, multipage TIFF and GIF input, ICO and CUR, and PDF page rendering. Extended checks passed with local HEIC and HEIF samples, FFmpeg and ffprobe, LibreOffice document export, SVG rendering and archive samples. No live CNC workflow was tested. Verify manufacturing drawings independently.

## Earlier validation

## Conversion checks

`Halo.Checks` passed directional routing, JPEG alias exclusion, state transitions, unique output paths, source preservation, corrupt inputs, cancellation, first-frame GIF input, every raster output, TGA decoding, and the 30-minute temp retention rule. Windows loaded all four generated ICO sizes and reported the top-left hotspot for CUR.

The same checks passed with the checksum-verified FFmpeg 9.1 Essentials Windows build and `ffprobe`. The tests inspected video codecs and all six audio extraction formats, verified that the video GIF contained multiple frames, and exercised the missing-FFmpeg error.

With the Windows HEIF and HEVC extensions installed, Halo converted the public libheif sample to JPG, PNG, and WebP and decoded the same sample through its `.heif` alias. [libheif sample](https://github.com/strukturag/libheif/blob/master/examples/example.heic)

## Extended format checks

The matrix tests verified the image, vector, icon, audio, video, document, and archive target lists. The extended tests checked SVG geometry and transparency, single-page image and SVG PDFs, styled DOCX text exports, PPTX slide order, and PDF text extraction. LibreOffice 26.8.3 exported a one-page DOCX and a two-slide PPTX. The image, SVG, DOCX, and both PPTX PDF pages were rendered with Poppler and visually inspected.

ZIP, 7Z, TAR, and TAR.GZ round trips preserved a nested Unicode filename, file contents, and an empty directory. The same checks covered the TGZ alias, raw GZIP, and a solid RAR input. [SharpCompress RAR fixture](https://github.com/adamhathcock/sharpcompress/blob/master/tests/TestArchives/Archives/Rar5.solid.rar)

```powershell
dotnet run --project Halo.Checks/Halo.Checks.csproj
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --media 'C:\path\to\ffmpeg.exe'
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --heic 'C:\path\to\photo.heic'
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --formats 'C:\path\to\format-fixtures'
```

## Windows interaction checks

The Caps Lock routing checks cover an entire press claimed by a dictation hook, normal Windows Caps Lock, a drag taking priority over dictation, and release reaching a running dictation hook. A native test installed a competing keyboard hook after Halo and checked that a mouse drag restored Halo's position ahead of it.

A Windows desktop smoke test confirmed that Caps Lock alone, an ordinary mouse drag, and an OLE text drag left the ring hidden. It also checked foreground focus, edge clamping, circular outside-hit detection, and the PNG format nodes. In a cross-process OLE test, releasing Caps Lock over JPEG cancelled the original drag, converted its PNG, and offered the JPEG to a separate app without releasing the mouse. One final mouse release delivered the JPEG. A second test verified that releasing the mouse early leaves the converted file on the result card. The README checklist covers physical Caps Lock and Explorer.
