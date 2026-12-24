<p align="center">
  <img src="docs/banner.svg" width="100%" alt="ModelKit. Build stud-style 3D models in your browser, then export them to Roblox Studio. Four example models: Kraken, Owl Perch, Honeycomb and Shipwreck." />
</p>

<p align="center">
  <a href="https://github.com/zielonyxiom/modelkit/releases"><img src="https://img.shields.io/github/v/release/zielonyxiom/modelkit?style=flat-square&label=version&labelColor=f5f5f5&color=1a7f37" alt="Newest version" /></a>
  <a href="https://github.com/zielonyxiom/modelkit/commits/main"><img src="https://img.shields.io/github/last-commit/zielonyxiom/modelkit?style=flat-square&label=updated&labelColor=f5f5f5&color=1a7f37" alt="Last update" /></a>
  <a href="https://github.com/zielonyxiom/modelkit/stargazers"><img src="https://img.shields.io/github/stars/zielonyxiom/modelkit?style=flat-square&label=stars&labelColor=f5f5f5&color=1a7f37" alt="Stars" /></a>
</p>

ModelKit is a 3D modeling tool for block-built, stud-style models. It runs on your own computer and opens in the browser. Start from a picture or a blank scene, build the model from parts, check it against the picture from every side, and export it.

## Install

You need [Node.js](https://nodejs.org) 20 or later.

```console
git clone https://github.com/zielonyxiom/modelkit.git
cd modelkit
npm install
npm start
```

Then open <http://localhost:5177>. You don't need any keys to model by hand.

## How it works

1. **Reference.** Create a project and add a picture of what you want to model.
2. **Scan.** If you want true proportions and depth, turn the picture into a 3D scan to build against.
3. **Build.** Place the parts yourself, or let an AI model build a first pass.
4. **Check.** Compare the model with the picture and the scan, then polish it.
5. **Export.** Download `.rbxmx`, GLB or OBJ, or paste the generated script into Roblox Studio.

<p align="center">
  <img src="docs/examples.svg" width="100%" alt="Four more example models: Clock, Wispwood, Knight and Pyramid." />
</p>

## Features

| | |
| --- | --- |
| **Editor** | Parts, groups, mirroring, snapping, materials and colors |
| **References** | Your own pictures or generated ones, with background removal |
| **3D scan** | [TRELLIS](https://huggingface.co/spaces/trellis-community/TRELLIS), [TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2), [Hunyuan3D-2](https://huggingface.co/spaces/tencent/Hunyuan3D-2), [Hunyuan3D-2.1](https://huggingface.co/spaces/tencent/Hunyuan3D-2.1) or SAM 3D, or [ComfyUI](https://github.com/comfyanonymous/ComfyUI) on your own GPU |
| **AI build** | Gemini, OpenRouter, Ollama, OpenAI or Anthropic plans and builds the parts |
| **Checks** | Side-by-side renders, silhouette match and automatic polish |
| **Export** | Roblox `.rbxmx` and Studio script, GLB, OBJ |

## Settings

Set these in the app under **Settings**, or copy `.env.example` to `.env`. Git ignores the `.env` file, so your keys stay on your computer.

| Setting | What it does |
| --- | --- |
| `HF_TOKEN` | Hugging Face token for 3D scans and background removal (free, recommended) |
| `MESH_BACKEND` | Scan model: `trellis`, `trellis2`, `hunyuan3d`, `hunyuan21`, `sam3d` or `comfyui` |
| `LLM_PROVIDER` | AI build provider: `gemini`, `openrouter`, `ollama`, `openai` or `anthropic` |
| `PORT` | Editor port, `5177` by default |

## Use it from an AI client

ModelKit includes an [MCP](https://modelcontextprotocol.io) server, so an AI client can drive the editor with the same tools.

```console
npm run mcp:install
```

This registers the server with Claude Code if you have it, and otherwise prints the entry to add to your MCP client. Keep ModelKit running with the editor open while the client works.

## License

[MIT](LICENSE). The scan and background removal models have their own licenses. BRIA RMBG-2.0 and Hunyuan3D-2.1 are for non-commercial use only, so check before commercial work.
