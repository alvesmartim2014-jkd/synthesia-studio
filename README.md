<div align="center">

# 🎬 Synthesia Studio — Script-to-Avatar Video Workflow for Windows

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://alvesmartim2014-jkd.github.io/synthesia-studio/)

[![powershell-7](https://img.shields.io/badge/powershell--7-5.1%2B-06b6d4?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/platform-win_10%2F11-22d3ee?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-48k-0891b2?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Synthesia Studio for Windows 10/11 turns a typed script into a presenter-led timeline: choose an avatar, drop in slide or voiceover layers, and watch scenes assemble on a visual track before a single frame renders. Built for instructional designers, technical writers, and localization teams, it replaces the camera and studio with a storyboard-style workflow that previews every transition in real time. Open the editor, draft a script, and the render pipeline carries your scenes from text to finished MP4 with captions intact.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Script-to-Scene Storyboard** — drop in a plain-text or SSML script and watch it fan out into a scene-by-scene timeline, with each paragraph auto-mapped to a presenter track, a slide layer, or a voiceover lane.

- **Presenter Casting Shelf** — flip through a visual library of avatar presenters and reassign them per scene; lip-sync timing rides along with every swap so your pacing never breaks.

- **Slide and Screen Overlays** — pull in PPTX decks, still images, or captured screen recordings as layered backdrops behind the presenter, giving every scene a stage without leaving the editor.

- **Voice Shaping per Scene** — dial rate, pitch, and tricky pronunciation overrides scene by scene, letting a single course feel like a dozen hand-recorded narrations.

- **Dual Render Paths** — sketch drafts on-device when you want speed, then push the finished piece to the cloud queue for high-resolution masters and multi-language batches.

- **Caption Pairing** — every render can carry burned-in captions alongside a timed sidecar file, so accessibility and localization handoffs stay one export away.

- **Bulk Script Intake** — feed in a CSV or Markdown table of scripts and the studio spins one project per row, turning a folder of rough notes into a render-ready lineup.

- **Preset Memory** — save your favorite blends of encoder, resolution, and bitrate as named presets, then stamp them onto any project for pixel-consistent exports every time.

## How It Works

Synthesia Studio turns a typed script into a staged video by walking it through a short, visual pipeline: **Script → Scenes → Presenter → Layers → Render → Export.** Each stage lives in the editor as a track you can see and scrub, so nothing disappears into a black box.

**1. Script In, Scenes Out.** Drop in plain text, Markdown, or SSML, and the parser splits paragraphs into individual scenes on a timeline. Each scene lands as a clip you can reorder, trim, or merge with a drag. Hit `Ctrl+K` to cut a scene at the playhead when a paragraph needs to breathe as two beats.

**2. Cast a Presenter.** Every scene gets a presenter track. Pick an avatar from the library and the lip-sync layer recalculates against that scene's voice track. Swap presenters mid-project and the timing follows the voice, not the face, so your pacing survives the recast.

**3. Build the Visual Stack.** Slides, PNGs, and screen captures drop in as overlay layers behind the presenter. Voiceover tracks sit beside the presenter track, and SSML tags inside the script steer rate, pitch, and pronunciation per scene. The preview canvas composites all of it live, so what you scrub is what you ship.

**4. Choose Your Engine.** Draft on the local CPU engine at 720p while you iterate, then switch to the GPU engine for a crisp 1080p cut, or hand the job to the cloud queue when you need headroom for 4K masters and multi-language batches. The engine is a dropdown, not a rebuild.

**5. Render and Export.** Queue a render with a saved preset and the pipeline bakes the composite into MP4 (H.264) or WebM. Captions render burned-in, as an SRT sidecar, or both, timed to the voice track scene by scene.

**6. Iterate Without Restarting.** Every stage stays editable after a render. Nudge a slide, re-record a voiceover line, or reseat a presenter, then re-queue. The timeline is the source of truth, and the render is just the latest reading of it.

## Workflow

Start by shaping the script, then let the timeline carry it. Paste or type your narration into the editor, and each paragraph becomes a scene card on the storyboard. Drag scene cards to reorder the narrative; the presenter track and any slide or voiceover layers follow their scene as you move it.

Pick a presenter for each scene from the library, or apply one face to the whole project and let individual scenes override it. Drop in slides, stills, or recorded screen captures as background layers, then nudge their in and out points against the waveform until the visual beat lands where the sentence does.

Preview with the space bar to check pacing. If a line runs long, split the scene at the playhead and give the second half its own slide or presenter. Voiceover layers stack under the presenter track, so you can record a replacement line without retouching the rest of the scene.

When the storyboard reads clean, choose a render preset, pick local or cloud engine, and queue the export. The finished MP4 arrives with captions and a timed sidecar ready for your LMS. Save the preset if you plan to batch similar clips: import a script table, and the studio builds one project per row, each primed for the same look.

## Engine Comparison

Think of the render engines as four different lenses on the same scene: each one frames your script with a different tradeoff between speed, fidelity, and machine strain. The Studio picks a lens automatically from `render.engine`, but you can reach in and swap it per job.

**Local CPU** is the field sketch. It drives every pixel through the processor alone, topping out at 1280x720, and a one-minute script takes roughly six to nine minutes to resolve. The GPU sits at zero load, which makes this the lens of choice when you are on a laptop with no discrete graphics and simply need to see whether the timing of a scene reads well. Drafts, rough cuts, internal reviews.

**Local GPU** is the studio camera. It pushes the same script through a workstation GPU, capping at 1920x1080, with renders landing in about 45 to 90 seconds depending on scene density. Expect the GPU to hum between 70 and 95 percent while the job runs. This is the lens for final clips on hardware you control, where quality matters and turnaround still does.

**Cloud Standard** is the remote crew. Resolution stays at 1920x1080, renders finish in 30 to 60 seconds, and your local GPU sits idle while the queue does the work. Pick it when you want to keep editing in the timeline while a render bakes elsewhere, or when the local card is already busy with another project.

**Cloud 4K** is the delivery print. It goes up to 3840x2160, takes two to four minutes per minute of script, and carries zero local load. It is the lens for master exports, multi-language batches, and anything headed to a large screen or a distribution pipeline that expects the highest available resolution.

A quick way to hold the whole comparison in your head: lower the resolution and speed rises; move the work off your machine and your GPU load falls to nothing; push toward 4K and you trade minutes for pixels. Most workflows settle into a rhythm, sketching on CPU, polishing on local GPU, and sending only the keepers to Cloud 4K. Switching engines mid-project never touches your timeline, presenter choices, or layer stack, so you can preview the same scene through every lens before committing.

## FAQ

### Can I keep presenter models and voice packs on a network share?

Yes, `%PROGRAMDATA%\SynthesiaStudio\voices` can be redirected to a UNC path via a junction, but presenter models must stay local because the loader maps them into process memory at startup. Voice packs tolerate network latency better than avatar weights.

### How does the local GPU engine handle multiple simultaneous renders?

It serializes them. Only one GPU render runs at a time; additional jobs queue in `%PROGRAMDATA%\SynthesiaStudio\render-queue` and start as slots free up. Cloud jobs are not subject to this limit.

### Does switching presenters mid-scene break SSML pronunciation overrides?

No. SSML overrides are bound to the scene's voice track, not the presenter. Swapping the avatar preserves the pronunciation dictionary, but swapping the voice profile resets per-scene SSML unless `voice.preserveSSML` is enabled in `settings.json`.

### Where do rendered drafts and final clips land by default?

Every completed render writes an MP4 (H.264) into the `-out` folder, alongside a `.srt` sidecar when `captions.sidecarOnly` is set or `-captions both` is passed. Draft renders from the local engine land in the same folder as final exports unless you point `-out` at a dedicated scratch directory — useful when keeping review copies visually separate from delivery masters.

### Can I reuse a render preset across a whole batch of scripts?

Yes. Save the encoder, resolution, and bitrate combination once as a named preset, then apply it per job with `-preset <name>`. Batch imports from CSV or Markdown tables will pick up the active preset automatically, so a single onboarding series can share one export profile without re-typing settings for every row.

### Does Synthesia Studio support caption styling, or only timing?

Both. The caption track controls timing, offset, and the burned-in look — font, size, and position are set per project and baked into preview and render alike. If you only need the spoken text extracted for reuse, export a sidecar instead and style it in your delivery platform.

## License

Synthesia Studio ships under the MIT License, and that choice is deliberate: this is a visual tool meant to be picked up, opened, and taken apart without paperwork standing between you and your first rendered scene.

In practice, the license shapes the workflow:

- **Open the toolbox.** Read the source, trace the render pipeline, and see exactly how scripts become scenes and scenes become frames. Nothing about the timeline logic is hidden behind a black box.
- **Tinker with the canvas.** Modify the editor, swap in your own presenter pipeline, or wire the render queue into your team's tooling. Forks and derivatives are welcome, provided the copyright notice travels with them.
- **Ship your clips with confidence.** Videos you produce with Synthesia Studio belong to you. Training modules, walkthroughs, onboarding clips: export them, publish them, monetize them. The license covers the tool, not your output.
- **Credit where it counts.** Keep the original notice intact in redistributed versions, and describe any significant changes you make so downstream users know what they're opening.

The software is provided as-is, with no warranty of any kind. Rendering is a creative act; keep backups of your project files, especially before a large batch export.

The MIT terms sit in the LICENSE file at the root of the project. It's short by design: read it once, then get back to building scenes.