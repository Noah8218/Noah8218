<div align="center">

# Noah Choi

### Industrial Machine Vision Software Engineer

**Building open-source tools for machine-vision development before the physical machine is ready.**

[![Portfolio](https://img.shields.io/badge/Portfolio-noah8218.github.io-0B7285?style=flat-square)](https://noah8218.github.io)
[![Email](https://img.shields.io/badge/Email-dhqtlzm12%40naver.com-03C75A?style=flat-square)](mailto:dhqtlzm12@naver.com)
[![Raw Buffer Visualizer](https://img.shields.io/badge/VS%20Marketplace-Raw%20Buffer%20Visualizer-5C2D91?style=flat-square)](https://marketplace.visualstudio.com/items?itemName=openvisionlab.RawBufferVisualizer)

</div>

## OpenVisionLab in action

**One connector is missing a pin. Why does the robot reject the one with all 11?**

[![Two robots sort connectors as 2D inspection finds a missing pin, Labeling marks the gap, and 3D inspection flags a raised pin on another connector.](assets/connector-four-apps.gif)](assets/connector-four-apps.gif)

[2D Workbench](https://github.com/Noah8218/OpenVisionLab) counts only 10 pins on the second connector.
Watch the green box in [Labeling Studio](https://github.com/Noah8218/OpenVisionLab-Labeling-Studio) close in on the empty slot for pin 6.
The third connector passes the 2D check, but [3D Studio](https://github.com/Noah8218/OpenVisionLab-3D-Studio) finds that pin 8 sticks out too far.
[Machine Studio](https://github.com/Noah8218/OpenVisionLab-Machine-Studio) sends both to the reject tray.

*This preview uses a custom demo runner and synthetic images and height maps. Playback is condensed. Select the GIF for full size.*

## Start here

| I want to… | Project | Status |
| --- | --- | --- |
| Inspect images and raw buffers while debugging C# | [Raw Buffer Visualizer](https://github.com/Noah8218/RawBufferVisualizer) | VS Marketplace |
| Build a rule-based 2D inspection | [2D Workbench](https://github.com/Noah8218/OpenVisionLab) | Usable |
| Label data, train and compare models | [Labeling Studio](https://github.com/Noah8218/OpenVisionLab-Labeling-Studio) | Usable |
| Teach and run 3D Thickness / Warpage | [3D Studio](https://github.com/Noah8218/OpenVisionLab-3D-Studio) | Usable |
| Simulate a machine before hardware | [Machine Studio](https://github.com/Noah8218/OpenVisionLab-Machine-Studio) | Active development |
| Reuse inspection algorithms in code | [Vision SDK](https://github.com/Noah8218/OpenVisionLab-Vision-SDK) | Source available |

## Projects

<table>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/OpenVisionLab"><img src="https://raw.githubusercontent.com/Noah8218/OpenVisionLab/main/docs/assets/demo/readme-workflows/matching.gif" alt="2D Workbench follows the second of four inductors as the board rotates, then skips the measurement when the inductor is covered" width="360"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/OpenVisionLab">2D Workbench</a></h3>
      <p>Build and test 2D inspections on Windows.</p>
      <ul>
        <li>Find the same inductor on a rotated board, align the image and measure brightness in a fixed region.</li>
        <li>Compare each step’s input and output to see why a measurement was skipped.</li>
      </ul>
      <a href="https://github.com/Noah8218/OpenVisionLab">Repository</a> · <a href="https://github.com/Noah8218/OpenVisionLab#license">Image credits</a>
    </td>
  </tr>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/OpenVisionLab-Labeling-Studio"><img src="https://raw.githubusercontent.com/Noah8218/OpenVisionLab-Labeling-Studio/main/docs/tutorial/images/readme/en/hero-smart-mask.gif" alt="Use one capsule mask to find 19 more, refine an outline and reopen all 20 saved labels" width="360"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/OpenVisionLab-Labeling-Studio">Labeling Studio</a></h3>
      <p>Label images and 3D point clouds, train models and compare missed defects on one PC.</p>
      <ul>
        <li>Create boxes, polygons, masks and image-level OK/NG decisions.</li>
        <li>In the demo, Smart Mask finds 19 more capsules from one reference mask. After one outline correction, all 20 labels are saved and reopened. The clip skips waits and shortens some drags.</li>
      </ul>
      <a href="https://github.com/Noah8218/OpenVisionLab-Labeling-Studio">Repository</a> · <a href="https://github.com/Noah8218/OpenVisionLab-Labeling-Studio/blob/main/docs/tutorial/images/readme/en/hero-smart-mask.mp4">Watch the demo</a><br>
      <small>VisA photo by Yang Zou et al. · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · Masks added in the app.</small>
    </td>
  </tr>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/OpenVisionLab-3D-Studio"><img src="https://raw.githubusercontent.com/Noah8218/Noah8218/main/assets/openvisionlab-3d-pcb-lot-inspection-en.gif" alt="Inspecting eight synthetic PCB scans with one recipe: five pass, three fail with the failing value and limit" width="360"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/OpenVisionLab-3D-Studio">3D Studio</a></h3>
      <p>Teach a 3D inspection, save the recipe and inspect a batch of files.</p>
      <ul>
        <li>Set ROIs and limits for Thickness and Warpage.</li>
        <li>Review per-file measurements and saved Run Records.</li>
      </ul>
      <a href="https://github.com/Noah8218/OpenVisionLab-3D-Studio">Repository</a>
    </td>
  </tr>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/OpenVisionLab-Machine-Studio"><img src="assets/openvisionlab-machine-studio.gif" alt="A conveyor stops a part under two virtual cameras, then sends it to the green OK exit" width="360"></a><br><sub>Virtual conveyor inspection · 1.45× playback</sub>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/OpenVisionLab-Machine-Studio">Machine Studio</a></h3>
      <p>Test a machine sequence before the hardware is ready.</p>
      <ul>
        <li>Watch the conveyor stop for a top image and a height scan.</li>
        <li>Trace the sensor signals and see why the part takes the green exit.</li>
      </ul>
      <a href="https://github.com/Noah8218/OpenVisionLab-Machine-Studio">Repository</a>
    </td>
  </tr>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/OpenVisionLab-Vision-SDK"><img src="https://raw.githubusercontent.com/Noah8218/Noah8218/main/assets/vision-sdk-challenge-mobile-en.gif" alt="Seven Vision SDK inspections, from solder-pad selection and edge matching to AFM step-height measurements" width="360"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/OpenVisionLab-Vision-SDK">Vision SDK</a></h3>
      <p>Reuse C# inspection algorithms in your own applications.</p>
      <ul>
        <li>Use UI-independent 2D and height-map/full-XYZ 3D computation.</li>
        <li>Read shared result states, metrics and overlays.</li>
      </ul>
      <a href="https://github.com/Noah8218/OpenVisionLab-Vision-SDK">Repository</a> · <a href="https://raw.githubusercontent.com/Noah8218/Noah8218/main/assets/vision-sdk-challenge-mobile-en.gif">English GIF</a> · <a href="https://raw.githubusercontent.com/Noah8218/Noah8218/main/assets/vision-sdk-challenge-mobile-ko.gif" lang="ko">한국어 GIF</a> · <a href="https://github.com/Noah8218/Noah8218/blob/main/assets/vision-sdk-inspection-credits.md">Image credits</a>
    </td>
  </tr>
  <tr>
    <td width="360" valign="top">
      <a href="https://github.com/Noah8218/RawBufferVisualizer"><img src="https://raw.githubusercontent.com/Noah8218/RawBufferVisualizer/main/docs/images/raw-buffer-visualizer-demo.gif" alt="Existing Raw Buffer Visualizer debugger workflow recording" width="360"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Noah8218/RawBufferVisualizer">Raw Buffer Visualizer</a></h3>
      <p>Inspect image variables and raw buffers at a Visual Studio breakpoint.</p>
      <ul>
        <li>Open supported Bitmap, Mat, pointer and raw-buffer data.</li>
        <li>Inspect pixels and buffer layouts, and compare retained images.</li>
      </ul>
      <a href="https://github.com/Noah8218/RawBufferVisualizer">Repository</a>
    </td>
  </tr>
</table>

## What's new

<!-- One row per project with its latest published version, no dates. Verify each version in the linked project history; dates and detailed changes stay there. -->

| Project | Latest version | What changed |
| --- | --- | --- |
| **Labeling Studio** | 0.6.0 | Find similar masks in one photo, locate saved labels in the next and filter differences between two models. [Release notes](https://github.com/Noah8218/OpenVisionLab-Labeling-Studio/blob/main/RELEASE_NOTES.md) |
| **2D Workbench** | 2.5.1 | Reduce handle fluctuations during repeated inspections and discard results that arrive after a timeout or cancellation. [Changelog](https://github.com/Noah8218/OpenVisionLab/blob/main/CHANGELOG.md) |
| **3D Studio** | 0.10.0 | Adds recipe step transfer, Step Height editing and NG location review. [Changelog](https://github.com/Noah8218/OpenVisionLab-3D-Studio/blob/main/CHANGELOG.md) |
| **Machine Studio** | 0.4.0 | Teach multiple axes, reuse process blocks and trace a product through a simulated run. [Changelog](https://github.com/Noah8218/OpenVisionLab-Machine-Studio/blob/main/CHANGELOG.md) |
| **Vision SDK** | 3.6.0 | Expands the reusable 2D and 3D inspection tools. New C# samples show how to correct X/Y position and rotation with [intersecting lines](https://github.com/Noah8218/OpenVisionLab-Vision-SDK#align-to-a-line-intersection) or [pattern matching](https://github.com/Noah8218/OpenVisionLab-Vision-SDK#align-by-pattern-position-and-angle). [Changelog](https://github.com/Noah8218/OpenVisionLab-Vision-SDK/blob/main/CHANGELOG.md) |
| **Raw Buffer Visualizer** | 2.2.6 | Keeps the last valid view when extreme zoom exceeds rendering precision, lets Fit retry after a rendering failure, and blocks visible PNG export while the view has a rendering error. [Changelog](https://github.com/Noah8218/RawBufferVisualizer/blob/main/CHANGELOG.md) |

## Roadmap

- **Next:** Connect Machine Studio acquisition to 2D, 3D and Labeling inspection workflows.
- **Planned:** Generative AI-based validation image data.

## About

I am an industrial machine-vision software engineer with **8 years of experience across 20+ equipment projects** in semiconductor, display, battery, and automotive manufacturing.

OpenVisionLab is my personal open-source R&D ecosystem for C# machine-vision developers.

I am building it to connect virtual equipment, image data, inspection software, reusable algorithms and validation workflows.

> **When software development starts only after the machine and samples are ready, validation risk is concentrated near the end of the schedule.**

<img width="2782" height="1330" alt="openvisionlab-ecosystem-en-optimized" src="https://github.com/user-attachments/assets/8bf000da-82ea-4589-8702-3d15e38b55bc" />

<details>
<summary>OpenVisionLab Direction</summary>

Solid arrows show available workflows or SDK reuse. Dashed arrows mark direct cross-project integration still in development.

```mermaid
flowchart TD
    concept["Equipment concept<br/>and process design"]
    machine["Machine Studio<br/>Sequence, axis, I/O, fault"]
    inputs["Virtual camera<br/>and image inputs"]
    sdk["Vision SDK<br/>Shared inspection algorithms"]
    twoD["2D Workbench"]
    threeD["3D Studio"]
    labeling["Labeling Studio<br/>Data, training, inference"]
    results["Inspection results<br/>and metrics"]
    decision["Machine sequence<br/>decision and replay"]

    concept --> machine
    machine --> inputs
    inputs -.-> twoD
    inputs -.-> threeD
    inputs -.-> labeling
    sdk --> twoD
    sdk --> threeD
    sdk --> labeling
    twoD --> results
    threeD --> results
    labeling --> results
    results -.-> decision
```

The purpose is not to replace real equipment validation. It is to **move architecture, sequence, inspection, failure-mode and integration verification earlier**, so physical-machine time can be used for the things that truly require hardware, optics and production samples.

</details>

<details>
<summary>Experience Behind the Projects</summary>

These personal projects are based on problems I have handled in production machine-vision systems rather than isolated demo applications.

### Machine Vision

- 2D: Edge, Blob, Contour, Pattern Matching, Line Gauge and measurement
- 3D: Height Map, Full XYZ, Thickness and Warpage
- Image coordinate conversion, defect merging and inspection-result processing
- Area Scan and Line Scan camera workflows

### Equipment Software

- Camera, lighting, I/O, sensor, PLC and motion integration
- Inspection Sequence and Recipe architecture
- TOP / BTM independent processing and multi-worker execution
- Timeout, recovery and delayed-callback isolation
- Long-running equipment-state and error-handling design

### Performance & Interop

- C++ DLL / C++/CLI / C# interoperability
- Large unmanaged image buffers
- Multi-threaded inspection queues
- Rule / AI inspection-module integration
- Native / managed boundary design

### Desktop & Tooling

- C# / .NET
- WPF / WinForms
- OpenCvSharp
- Visual Studio extensions
- Git / SVN / Jenkins / GitHub Actions

</details>

<details>
<summary>Engineering Principles</summary>

```text
Build earlier.
Validate explicitly.
Keep state deterministic.
Fail safely.
Preserve records.
Make problems reproducible.
```

I prefer engineering that improves **stability, traceability, recovery and reproducibility** over adding complexity only for novelty.

For machine-vision software, an algorithm producing the right result once is not enough. The complete system must acquire the correct image, execute the correct inspection at the correct time, preserve the result, recover from failure, and provide enough records to explain what happened later.

</details>

If a project saves you time, a star or follow helps other vision developers find it.
