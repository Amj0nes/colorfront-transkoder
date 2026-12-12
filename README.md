<h1 align="center">Colorfront Transkoder - Professional Camera Transcoding for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Colorfront Transkoder - camera file transcoding, delivery format conversion, master file creation, DCP output, HDR conversion</i></p>

<p align="center"><img src="./assets/cover.png" alt="Colorfront Transkoder on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Setup Assistant</h2>

<p align="center">
  <a href="https://amj0nes.github.io/colorfront-transkoder/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Colorfront Transkoder

Colorfront Transkoder is a professional transcoding application from Colorfront for converting camera formats into delivery-ready masters. It handles high-resolution footage, HDR, and broadcast formats on Windows workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit |
| CPU | 8-core Intel Xeon or Ryzen 7 | 16-core or higher for 4K/UHD |
| RAM | 32 GB | 64 GB or more |
| GPU | 4 GB VRAM, OpenCL capable | 8 GB VRAM or higher |
| Storage | 256 GB SSD, separate media drive | NVMe scratch plus fast RAID |
| Output formats | H.264, ProRes, DCP | Full IMF, DCP, and HDR pipeline |

## Recipes

### Recipe 1: Transcode ARRIRAW camera files to ProRes 4444

Convert raw ARRIRAW clips into a ProRes 4444 master for editing.

1. Open the Transkoder project and click Add Source to import the ARRIRAW clip folder.
2. In the Output section, choose ProRes as the format and 4444 as the codec profile.
3. Set the target resolution and confirm the color pipeline matches the camera metadata.
4. Click Start Transcode and monitor progress in the Job Queue panel.

**Gotcha:** ProRes 4444 requires enough disk throughput, so write to a fast local drive rather than a network share.

### Recipe 2: Create a DCP from a graded master file

Package a finished master into a Digital Cinema Package for theatrical delivery.

1. Import the graded master into a new DCP project and select the SMPTE DCP template.
2. Assign the correct frame rate and resolution matching the source.
3. Load the audio track and set the channel mapping in the DCP settings dialog.
4. Click Build DCP and verify the package structure in the output folder.

**Gotcha:** A DCP rejects sources with a mismatched frame rate, so confirm the master runs at 24, 25, or the exact target rate.

### Recipe 3: Convert HDR footage to SDR for broadcast delivery
​
Deliver an SDR version from an HDR source with correct tone mapping.
​
1. Import the HDR master and open the Color Management panel.
2. Select the HDR-to-SDR conversion preset and choose the target standard.
3. Adjust the tone mapping curve in the preview and confirm highlights are preserved.
4. Set output to the broadcast codec and render the job.

**Gotcha:** Verify the Preview is set to the SDR output transform, not the HDR display, before judging the result.

### Recipe 4: Batch convert multiple clips to H.264 proxies

Generate lightweight H.264 proxies for offline editing across many files.

1. Add all source clips to the project using Add Source with folder import.
2. Create a proxy preset in Preset Manager with H.264 and the desired bitrate.
3. Apply the preset to the selected clips and set a separate proxy output folder.
4. Click Start Batch and confirm all jobs complete without errors.

**Gotcha:** Proxies keep the source file name by default, so use the naming pattern field to avoid overwriting originals.

### Recipe 5: Wrap an IMF package for streaming delivery

Create an IMF-compliant package for a streaming platform.

1. Import the final master and select the IMF output template in the Output panel.
2. Set the required app profile and confirm resolution and frame rate.
3. Map audio and subtitle tracks to the package structure.
4. Build the IMF package and run the validation check before delivery.

**Gotcha:** IMF validation flags missing or misnamed tracks, so run the built-in check before handing off.

### Recipe 6: Apply a LUT and render a viewing copy

Burn a look LUT into a review copy without altering the master.

1. Import the source and open the LUT section in Color Management.
2. Load the .cube LUT file and apply it to the timeline.
3. Set the output to a review codec such as H.264 or ProRes.
4. Render the job to a separate review folder.
​
**Gotcha:** Applying a LUT to a log source for viewing differs from baking it into the master, so keep the master render LUT-free.

## FAQ

### Can Transkoder handle multiple jobs at once?

Yes, the Job Queue supports concurrent jobs, though GPU-bound renders serialize on a single GPU.

### Does Transkoder support raw camera formats directly?
​
It reads common raw formats such as ARRIRAW and REDCODE and applies the camera metadata automatically.

### What audio formats can I include in a DCP?

Transkoder maps PCM audio into the DCP structure and validates channel mapping during the build step.

### Can I save and reuse transcoding presets?

Preset Manager stores format, codec, and color settings so you can reapply them to future jobs.

## Notes

Colorfront Transkoder is a product of Colorfront. Windows, ProRes, ARRIRAW, REDCODE, and DCP are trademarks of their respective owners. Feature availability may depend on the licensed edition and installed codecs.

<!-- m:ac32bb3444 -->
