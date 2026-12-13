<h1 align="center">Touchdesigner - Node-Based Realtime Visual Development on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Touchdesigner - generative graphics, VJ software, realtime compositing, node-based workflow</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Touchdesigner on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>

<p align="center">
  <a href="https://foxcraftproxy08.github.io/touchdesigner/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Touchdesigner

TouchDesigner is a node-based visual development platform from Derivative for building realtime generative graphics, interactive installations, and live media systems. It connects media inputs, 3D scenes, and control protocols through a procedural network, and is widely used by interactive artists and VJs.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core x64 | 8-core x64 with AVX2 |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 4.1 capable, 2 GB VRAM | Discrete GPU, 8 GB VRAM |
| Storage | 2 GB free for app and samples | SSD with space for media and cache |
| Product-specific | Non-commercial license key | Commercial or Pro license for output beyond limits |

## Recipes

### Recipe 1: Build a live camera feedback loop

Route a webcam into a chain that smears and re-feeds its own output.

1. Add a Video In TOP and set its Source to your webcam in the parameters.
2. Add a Feedback TOP, then an Over TOP below it.
3. Connect Video In to the Over's second input and Feedback to the first.
4. Add a Transform TOP and a Blur TOP after the Over, then route the result back into the Feedback TOP input.

**Gotcha:** Feedback TOPs can build to white or black within seconds, so cap the loop with a Level TOP gain under 1.0.
​
### Recipe 2: Map audio levels to a visual parameter

Drive a parameter from a live audio stream.

1. Add an Audio In CHOP and pick your input device.
2. Append an Audio Spectrum CHOP to extract bands.
3. Add a Math CHOP and set the range to match the target parameter.
4. Drag the CHOP's channel onto a parameter and choose CHOP Reference in the popup.

**Gotcha:** Raw RMS values are tiny, so scale up in the Math CHOP before mapping or the motion looks flat.

### Recipe 3: Send OSC from a phone or controller

Receive OSC messages over the network and bind them to visuals.

1. Add an OSC In CHOP and set the Network Port to match your sender.
2. Enter the exact OSC address patterns you expect in the Address Scope field.
3. Confirm channels appear by watching the CHOP viewer while moving a control.
4. Drag a channel onto a target parameter to create a reference.

**Gotcha:** Windows Firewall blocks unknown inbound ports silently, so allow the connection on first prompt.

### Recipe 4: Export a video clip with Movie File Out

Render a fixed-length clip to disk instead of realtime playback.

1. Build your network ending in a Null TOP and rename it clearly.
2. Add a Movie File Out TOP and set its TOP parameter to that Null.
3. Set the file path, choose an encoding, and enable the Codec settings you need.
4. Click the Record button in the node's parameters and stop it when done.

**Gotcha:** If a frame drops below realtime, the recorded file still plays at the target frame rate and will look sped up.

### Recipe 5: Sync two machines over the network

Lock two TouchDesigner instances together with Touch In and Touch Out.

1. On the master, add a Touch Out DAT and note the port.
2. On the client, add a Touch In DAT pointing at the master's IP and port.
3. Reference the synced values through the received table.
4. Add a Timecode CHOP on both and offset the client if needed.

**Gotcha:** Network jitter skews audio-reactive sync, so drive shared timing from a single master clock.
​
### Recipe 6: Package a project for another machine

Collect all external files so the project runs elsewhere.

1. Open File > Save Project As and choose a new folder.
2. Use the Save Project dialog's option to consolidate external media.
3. Re-point any absolute file paths to relative ones in the affected TOPs and CHOPs.
4. Copy the whole folder, not just the .toe file.

**Gotcha:** Absolute paths break silently on another machine, so verify every Movie File In and Audio File In node resolves.

## FAQ

### Why does TouchDesigner cap my resolution or show a license warning?
The non-commercial license limits output resolution and commercial use. Upgrade the key in the license dialog to lift the limit.

### Can I run TouchDesigner on a laptop with integrated graphics?
It launches, but realtime performance on integrated GPUs is poor for 3D and video chains. Test your network on the target machine first.

### How do I recover a .toe file that crashes on open?
Start TouchDesigner with a new empty project, then use File > Open to load the file with recovery options, or check the autosave folder.

### Does TouchDesigner support Spout and NDI on Windows?
Yes. Spout and NDI operators ship built in, so you can send and receive video with other apps on the same network or machine.

## Notes

TouchDesigner is a product of Derivative. Windows, DirectX, and related marks belong to Microsoft. License terms, limits, and hardware behavior are defined by Derivative and may change between releases.

<!-- m:48a6973865 -->
