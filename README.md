# ViewCore (public edition)

[한국어](README.ko.md)

ViewCore is a DICOM image viewer for Windows: 2D X-ray, CT/MR scrolling and cine, three-plane MPR, PACS query/retrieve, and display of results made by other software (DICOM SEG and SR).

> **NOT FOR DIAGNOSTIC USE.** ViewCore is not a medical device and has no regulatory clearance in any country. Do not use it to diagnose or treat patients. The public edition always shows this notice on images, exports and prints.

This repository introduces ViewCore; the installer of the public edition will be placed in its Releases once it is published. The source code is not here (see [Source code](#source-code)).

![ViewCore demo: X-ray, measurements, CT scrolling, three-plane MPR, segmentation overlay](img/demo.gif)

About 94 seconds, no sound. Recorded on a development PC with the Korean UI (captions in English); the scenes are separate clips joined together.

![Chest X-ray in ViewCore](img/xray.png)

![Three-plane MPR](img/mpr.png)

![A segmentation made by other software, overlaid on CT](img/results-overlay.png)

The coloured shapes in the third picture are a synthetic segmentation (a sphere and a box) made for testing. They have no medical meaning.

## Download

<!-- Line kept until the public edition is uploaded. Remove it then. -->
**Nothing has been uploaded yet.** The notes below apply once it is.

Get the installer or the ZIP from [Releases](../../releases).

- Windows 10 version 22H2 or later, 64-bit.
- The files are **not code-signed.** Your browser and Windows SmartScreen will warn you on download and first run. Compare the SHA-256 of the file with `SHA256SUMS.txt` in the release before running it:

  ```powershell
  Get-FileHash .\ViewCore-public-0.1.0-setup.exe -Algorithm SHA256
  ```

- The installer can install for all users (administrator) or only for you (no administrator rights). The ZIP runs without installing.
- Uninstalling removes the program files. Your image store, annotations and settings stay in `%LOCALAPPDATA%\ViewCore`.

## What the public edition is

- Free of charge, with no time limit. No licence file and no registration.
- The same features as the standard edition.
- It sends nothing to the publisher: no images, no patient information, no usage data. The only network traffic is DICOM communication with the PACS nodes you register yourself.
- Terms of use are in `TERMS.txt` in the installation folder and are shown by the installer.

## What it does

- **Display**: window/level with presets, zoom, pan, rotate, flip, magnifier, sharpening, 1×1 / 1×2 / 2×2 layouts, side-by-side comparison with synchronisation.
- **Measurements and annotations**: distance, angle, Cobb angle, cardiothoracic ratio, ROI, pixel value, calibration, arrow with text. Stored as DICOM GSPS.
- **CT/MR**: scrolling, cine, three-plane MPR with reference lines, crosshair, slab average / MIP / MinIP.
- **Files**: folders, CDs (DICOMDIR), ZIP archives, local study store, tag viewer, PNG/JPEG export, printing.
- **PACS**: C-ECHO, C-FIND, C-MOVE, C-GET, C-STORE (receive and send).
- **Results from other software**: DICOM SEG overlay and DICOM SR (TID 1500) measurement list. ViewCore shows them; it does not verify or analyse them.
- **Formats**: uncompressed, JPEG lossless, JPEG-LS, JPEG 2000, JPEG baseline/extended, RLE. English, Korean and Simplified Chinese user interface.
- **Calling it from another program**: `ViewCore.exe <path>`, `ViewCore.exe --study-uid <UID>`, `viewcore://open?requestType=STUDY&studyUID=<UID>`.

## Measured

Measured on a development PC (Ryzen AI 5 330, 32 GB, Windows 11) and on a Hyper-V virtual machine on that PC (Windows 10 22H2, memory fixed at 8 GB, 4 virtual CPUs, software rendering). **Nothing was measured on real low-end hardware.**

| Item | Value | Where and how often |
| --- | --- | --- |
| X-ray window/level drag, frame interval p95 | 17.1–26.2 ms | Development PC, 24 runs |
| Scrolling a 500-slice CT, frame interval p95 | 30.3–30.5 ms | 8 GB VM, synthetic CT (512×512, 16-bit), 9 runs |
| Peak process memory while viewing that CT | 348–355 MB | 8 GB VM, 9 runs |
| Three-plane MPR scrolling, frame interval p95 | 30.2–30.5 ms | 8 GB VM, same CT, 3 runs |
| Peak process memory while opening 50 X-ray studies (150 images, 751 MB) in turn | 574–582 MB | 8 GB VM, 9 runs |

Decoded pixels are compared with DCMTK output in automated tests (23 grayscale cases with equal hashes; 10 colour JPEG files equal in every pixel).

## Structure

```mermaid
flowchart TD
    App["ViewCore.App<br/>UI (Avalonia 12, .NET 10), render worker thread,<br/>measurements and annotations, local store, PACS"]
    Dicom["ViewCore.Dicom<br/>file reading, volume geometry, GSPS, SEG and SR<br/>(fo-dicom)"]
    Imaging["ViewCore.Imaging<br/>pixel memory and budget, display transform, MPR slicing"]
    Codecs["ViewCore.Codecs<br/>frame decoding (RLE in C#)"]
    Native["Native codecs (C/C++)<br/>CharLS, OpenJPEG, libjpeg-turbo"]
    App --> Dicom
    App --> Imaging
    App --> Codecs
    Imaging --> Codecs
    Codecs --> Native
```

- The UI and the imaging core are both C#. The only native code is the image codecs, with the C runtime linked statically.
- Pixels are kept in native memory, not on the .NET managed heap. When the image memory budget (1024–4096 MB, depending on installed memory) is exceeded, images that are not on screen are released first.
- Rendering runs on a worker thread owned by the app, which handles only the latest request per viewport. Zero bytes allocated on the render path is one of the measured criteria.
- Without a hardware graphics adapter it falls back to software rendering.
- Automated tests: 841 unit tests (838 pass; 3 are manual tests that need a real PACS and are skipped) and 2 headless UI tests, run in CI on every push (as of 2026-12-13).

## What it does not do

No volume rendering, oblique or curved MPR, DICOMweb, DICOM TLS, modality worklist, display calibration, or image analysis of its own. It makes no claim of conformance to any IHE profile. It has not been tested on a hospital network or against a commercial PACS.

## About

ViewCore is made by one independent developer.

Contact: open an issue in this repository's [Issues](../../issues).

## Source code

ViewCore is being built as a product for sale, so its source code is not published. If you would like to see the code, get in touch; I can walk you through it over a screen share.

## Images in this page

The X-ray and CT images are from the COVID-19-AR collection of The Cancer Imaging Archive (TCIA), <https://doi.org/10.7937/tcia.2020.py71-5978>, used under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). The identifiers shown on the images are the de-identified identifiers of that collection. The screenshots and the demo add the viewer's window and overlays to the images. The segmentation in the demo is synthetic test data as well.

Third-party software notices are in `THIRD-PARTY-NOTICES.txt` in the installation folder.
