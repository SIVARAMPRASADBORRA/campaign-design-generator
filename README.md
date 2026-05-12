# Campaign Design Generator

> Generate stunning, campaign-ready marketing banners and posters from plain text prompts — powered by **OpenAI DALL-E 3** and an interactive **Gradio UI**.

---

## Overview

**Campaign Design Generator** is an AI-powered web application that transforms text descriptions into high-quality, cinematic marketing visuals in seconds. Designed for marketers, content creators, and designers who need campaign-ready assets without manual design work.

Type a prompt → Get a professional banner or poster — instantly.

---

## Demo

| Prompt | Output |
|---|---|
| *"Dark thriller series — lone detective in a foggy city at night, red neon signs"* | High-res cinematic banner |
| *"Epic fantasy poster — warrior at golden ancient gates, dramatic sunset"* | Widescreen campaign poster |

**Sample outputs from the application:**

![Sample Output 1](Image%20Generation%201.jpg)
![Sample Output 2](Image%20Generation%202.jpg)

---

## Features

- **AI Image Generation** — OpenAI DALL-E 3 (HD quality, vivid style, 1792×1024)
- **Interactive Web UI** — Gradio interface, no frontend skills needed
- **Prompt Enrichment** — Automatically adds brand context for campaign-ready results
- **Example Prompts** — Pre-built prompts to get started immediately
- **Shareable Link** — Generates a public Gradio link (72 hours) for demos
- **Robust Error Handling** — Auth, rate-limit, content-policy, and network errors all handled gracefully
- **Secure API Key Management** — Key loaded from environment variable or hidden prompt; never hard-coded

---

## Tech Stack

| Component | Technology |
|---|---|
| AI Model | OpenAI DALL-E 3 |
| UI Framework | Gradio |
| HTTP Client | Requests |
| Image Processing | Pillow (PIL) |
| Language | Python 3.10+ |
| Notebook | Jupyter / Google Colab |

---

## Project Structure

```
campaign-design-generator/
├── Text to Image_generator.ipynb   # Main application notebook
├── .env.example                    # Environment variable template
├── .gitignore                      # Excludes secrets & generated files
├── Image Generation 1.jpg          # Sample output
├── Image Generation 2.jpg          # Sample output
└── README.md                       # This file
```

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/SIVARAMPRASADBORRA/campaign-design-generator.git
cd campaign-design-generator
```

### 2. Install Dependencies

```bash
pip install openai gradio requests Pillow
```

Or run the first notebook cell — it installs everything automatically.

### 3. Set Your OpenAI API Key

**Option A — Environment Variable (Recommended)**

```bash
# Linux / macOS
export OPENAI_API_KEY="your_api_key_here"

# Windows (PowerShell)
$env:OPENAI_API_KEY = "your_api_key_here"

# Windows (Command Prompt)
set OPENAI_API_KEY=your_api_key_here
```

**Option B — `.env` File**

```bash
cp .env.example .env
# Open .env and replace the placeholder with your real key
```

**Option C — Secure Prompt (Fallback)**

If no environment variable is set, the app will prompt you to enter your API key securely at runtime (input is hidden).

> Get your API key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys)

### 4. Open and Run the Notebook

```bash
jupyter notebook "Text to Image_generator.ipynb"
```

Or open directly in **Google Colab** or **VS Code**.

Run all cells in order. The Gradio app will launch and print a local URL:

```
Running on local URL:  http://0.0.0.0:7860
Running on public URL: https://xxxxxxxx.gradio.live
```

### 5. Generate Your Design

1. Open the printed URL in your browser
2. Type a creative description of your campaign design
3. Click **Submit**
4. Your AI-generated banner or poster appears in seconds

---

## Example Prompts

```
A mysterious thriller series banner — dark stormy city skyline at night,
red neon glow, lone figure in a trench coat

Epic fantasy movie poster — a warrior standing at the gates of a golden
ancient kingdom, dramatic sunset, sweeping fog

True crime documentary banner — red string pinned to a bulletin board,
shadowy detective silhouette, gritty texture

Romantic drama poster — two people sharing an umbrella in a rain-soaked
Paris street at twilight, warm golden light

Sci-fi series banner — a lone astronaut floating above a glowing alien
planet, deep space, neon blue and purple hues
```

---

## Configuration

All model parameters are centralised at the top of the notebook for easy tuning:

| Parameter | Default | Options |
|---|---|---|
| `DALL_E_MODEL` | `dall-e-3` | `dall-e-3`, `dall-e-2` |
| `IMAGE_SIZE` | `1792x1024` | `1024x1024`, `1024x1792`, `1792x1024` |
| `IMAGE_QUALITY` | `hd` | `hd`, `standard` |
| `IMAGE_STYLE` | `vivid` | `vivid`, `natural` |

---

## Security

- **No API keys in code** — All credentials are loaded from environment variables or entered at runtime via `getpass` (hidden input)
- **`.gitignore` configured** — `.env` and all credential files are excluded from version control
- **`.env.example` provided** — A safe template shows what variables are needed without exposing real values

---

## Requirements

- Python 3.10 or higher
- OpenAI API key with DALL-E 3 access
- Active internet connection

```
openai>=1.0.0
gradio>=4.0.0
requests>=2.28.0
Pillow>=9.0.0
```

---

## How It Works

```
User types prompt
       ↓
Prompt Validation (length, content check)
       ↓
Prompt Enrichment (brand context prefix added)
       ↓
OpenAI DALL-E 3 API call
       ↓
Image URL returned → HTTP download
       ↓
PIL Image created → Displayed in Gradio UI
       ↓
Status message shown (original + DALL-E revised prompt)
```

---

## Author

**Sivaramprasad Borra**
GitHub: [@SIVARAMPRASADBORRA](https://github.com/SIVARAMPRASADBORRA)

---

## License

This project is licensed under the **MIT License** — see below for details.

```
MIT License

Copyright (c) 2025 Sivaramprasad Borra

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

> Built with OpenAI DALL-E 3 + Gradio | AI & Generative Design Studio
