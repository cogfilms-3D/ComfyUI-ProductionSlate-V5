![Production Slate V5 for ComfyUI. Spend less time finding your film. Spend more time making it.](assets/production-slate-v5.png)

# Production Slate V5 for ComfyUI

**[Watch the Production Slate V5 introduction on YouTube](https://youtu.be/dRWFsJi_TuY)**

Derek’s opening shot on the beach looks like one continuous take. It combines two MiniMax H3 generations using a latent saved by Production Slate V5. The short introduction also shows automatic latent format detection, detailed render progress and the redesigned interface.

**Production → Scene → Shot → Take** · Version 5.0.1

Give a shot a production name, scene and shot number. Production Slate saves each take in its scene folder and keeps related files together by name. Connect a video and its reference image to the same node and you can find the original still again, even after dozens of renders.

## See it in action

- [Organising your AI film](https://youtu.be/8nfZ-741PJ4) shows how to replace a basic save node, number takes and find the results. The earlier interface looks different, but the naming system still works the same way.
- [Three shots, one continuous scene](https://youtube.com/shorts/ke6t-xqV7oY) demonstrates why it helps to keep a latent with each take. The filmmaker extended the opening MiniMax H3 shot twice using saved motion contexts and assembled the three shots in DaVinci Resolve. This V4.5 example uses a [separate H3 extender](https://github.com/pmhaidn/ComfyUI-Minimax-H3-Extender).

## Install with ComfyUI Manager

Search **Node Pack** for **Slate**. Select **Production Slate** by **cogfilms-3d** (package ID `production-slate`). If you have the table-style Manager, searching for `cogfilms-3d` also works. Choose the numbered stable release, install, restart ComfyUI and refresh the browser tab. On the canvas, search for **Production Slate**.

**If the node appears grey and Browse is missing**, reload the page after restarting. On Windows, try Ctrl+F5. In Nodes 2.0, look for the violet panel with Destination, Shot and Formats headings.

Already installed through Manager? Use **Update** when the new version appears. For a manual V5 installation, close ComfyUI and move the old V5 folder outside `custom_nodes` before installing through Manager. Keep a backup. Never run two V5 copies together.

## Manual installation

1. Close ComfyUI. Back up your workflows and keep the old extension folder outside `custom_nodes` if replacing an earlier V5 build.
2. Extract the release ZIP. Put the single `ComfyUI-ProductionSlate-V5` folder inside your ComfyUI `custom_nodes` folder. Check that `__init__.py` sits directly inside that folder.
3. Restart ComfyUI and refresh the frontend. Search for **Production Slate V5.0** in the **Production Slate** category.

On Windows Desktop the usual location is `Documents\ComfyUI\custom_nodes`. Use your configured base folder if it differs. The examples use core ComfyUI nodes. No model downloads are needed.

### Existing workflows

- **V5 development builds and RC1** share the same internal node ID with this release. Keep only one V5 installation active. Test a copy of an existing workflow before saving over it. A manually renamed node can retain its old title.
- **V4 users** should keep the extension required by their old workflows. V5 registers separately and leaves V4 nodes in place. To migrate, duplicate a workflow, add a fresh V5 node, transfer the settings and connections, and remove the old save node from the copy before running. Check the destination and take number. V4.5 and V5.0.1 were tested together on Windows Desktop. Both rendered successfully. Installing V5 alone will leave V4 nodes unavailable. [V4.5 release and documentation](https://github.com/cogfilms-3D/ComfyUI-ProductionSlate/releases/tag/v4.5.0)
- To roll back, close ComfyUI, move V5 outside `custom_nodes`, restore the previous folder and restart. Open your backed-up workflow. Removing a node folder leaves saved media in place.

## First take

<img align="right" width="245" src="assets/production-slate-node.webp" alt="Production Slate V5 in Nodes 2.0 showing the Browse button and READY timer">

Download [01_image.json](examples/01_image.json) using GitHub’s Download raw file button. Drag the saved JSON onto the canvas. Select a writable absolute Output folder on the ComfyUI machine. Set Production to **Harbour Lights**, Code to **HL**, Scene to **2** and Shot to **7**. Run twice. The plain colour frame is intentional. In a new test folder the take number should advance from 001 to 002.

Browse selects a destination. Use your file manager to review or move finished work. Production Slate suggests a code from the production name. You can type your own. Keep Scene and Shot numeric and use Shot Variation for a letter such as A. Use Slate Notes for a description.

### Set up a shot

For a closer view of the same action, enter **A** in Shot Variation. Shot 7 becomes `SH007A`. For another attempt at the original framing, leave the variation blank and render again. Production Slate checks the files already on disk to find the next take for that shot and date.

To use an existing workflow, connect at least one of IMAGE, VIDEO, AUDIO or LATENT. Matching output sockets let you continue processing. Use `save_path` to pass the primary filename to another node.

<br clear="right">

## Find a take

For scene 2, shot 7, take 3 on 16 December 2026, files from a combined save can include the following under `Harbour Lights/SC002/`.

| File | Contents |
| --- | --- |
| `Video/HL_SC002_SH007_261216_003.mp4` | Main video |
| `Images/HL_SC002_SH007_261216_REF_003.png` | Connected reference image |
| `Images/HL_SC002_SH007_261216_FIRST_003.png` | First frame if enabled |
| `Images/HL_SC002_SH007_261216_LAST_003.png` | Last frame if enabled |
| `Audio/HL_SC002_SH007_261216_003.flac` | Separately connected audio |
| `Video/HL_SC002_SH007_261216_003.avlatent` | Paired nested AV latent |

The six-digit date uses year, month and day. The last number identifies the take. A standalone image omits REF. An AUDIO input saves a separate file. It does not replace the soundtrack in the supplied VIDEO. Choose FLAC, WAV or MP3 for mono or stereo audio.

## Examples

Open one JSON at a time. The examples use your node defaults so you can choose a local output folder. Use a separate test production for each example.

| Workflow | What to do |
| --- | --- |
| [01_image](examples/01_image.json) | Run twice to check automatic numbering. |
| [02_video](examples/02_video.json) | Select a short clip. Set Frame Stills to First & Last and compare the two PNGs with the clip. |
| [03_audio](examples/03_audio.json) | Select a sound file. Check the waveform, playback and saved audio. |
| [04_latent](examples/04_latent.json) | Save an empty standard latent to check routing without sampling. This example contains no generated picture. |
| [05_video_image](examples/05_video_image.json) | Select a video and a reference image. Check the matching take number and REF suffix. |

## Latent storage

Connect the sampler output before separating audio and video to preserve a combined AV sample. Use the output LATENT socket to continue processing. The save_path socket reports the primary file.

| Setting | Use |
| --- | --- |
| Auto Detect | Uses graph clues and the incoming data. Check the reported format after execution. |
| ComfyUI Standard | Single tensor in a .latent file |
| AV Nested | Nested streams such as LTX video and audio in an .avlatent file |
| H3 Motion Context | Compatible MiniMax H3 motion context in a .safetensors file |

An unknown source warning can appear before a third-party loader runs. If the workflow needs a particular continuation format, select it explicitly and verify it with the intended loader. Third-party readers can omit auxiliary fields. Identical sample data alone does not establish continuation compatibility. V5 includes a LATENT output on the save node. It passes the current latent downstream. To reopen a saved take from disk, use a compatible loader. Specialist formats may require a separate loader.

## Progress and troubleshooting

In 5.0.1 the monitor shows INITIALISING while preparing a workflow with a recognised sampler. After a sampling pass, POST-PROCESSING can include work between passes. SAMPLING returns as the next pass begins reporting progress. Workflows without a recognised sampler keep the general PROCESSING label.

The finish estimate covers the current recognised sampling pass. Allow additional time for later passes, decoding and saving. Progress belongs to the workflow tab while the session remains open. The monitor assumes one executing local prompt at a time. Refreshing or reconnecting can clear progress history.

If a preview disappears, check the saved file and try the same clip with the core Save Video node. If the node is missing, check the folder depth, duplicate V5 installations and the startup log. Include your ComfyUI version, frontend version, display mode and a minimal workflow when reporting an issue. Check workflow and media metadata for private paths or prompts before sharing.

## Compatibility and licence

Production Slate 5.0.1 was installed through Manager and tested on Windows Desktop and Portable. An existing V5 development workflow recovered its node after installation on Desktop.

RC1 was tested on Windows with ComfyUI 0.49.1 and frontend 1.61.21 using Nodes 2.0 and Legacy. The release package retains the tested save engine and frontend. The public name and category have changed.

[MIT licence](LICENSE). Copyright 2026 Colin Litster.

