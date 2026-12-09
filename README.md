# Content Studio

[English](README.md) Â· [EspaÃ±ol](README.es.md)

Venues and small agencies produce Instagram content ad hoc, repeating formats and losing ideas between chats and notes. Content Studio turns a venue's profile, photos and logo into watermarked images and ready-to-publish copy in one place. It is designed for venues, social media managers and agencies that handle several accounts and need consistent output. You create a venue, upload assets, analyze IG reference screenshots, choose content type and language, then export captions, stories, bios and processed photos. Everything runs locally in a single `index.html` with IndexedDB and localStorage, with optional Gemini or LM Studio integration for copywriting.

## Workflow

| Step | What it does |
| --- | --- |
| Profile | Venue name, Instagram handle and reference data |
| Photos | Upload, upscale and convert to JPEG |
| Watermark | Overlay the logo with configurable position, margin and opacity |
| IG references | Analyze Instagram screenshots and infer the visual style |
| Generate | Write copy from everything collected above |
| Export | Processed photos, post template and final text |

## Usage

Open `index.html` with a double click (it works from `file://`) or serve it locally:

```bash
python3 -m http.server
# http://localhost:8000
```

1. Create a venue in the sidebar.
2. Fill the profile and upload photos and logo.
3. Apply the watermark and add reference IG screenshots.
4. Pick content type and language, generate, then copy or export the result.

Content types: IG caption Â· story ideas Â· profile bio Â· about us Â· mission and values Â· volunteer call. Available in Portuguese, Spanish and English.

## AI (optional)

Settings allows connecting Gemini or a local LM Studio instance to write the copy. Without it, the app still organizes assets and exports a manual-ready template.

## Storage

Venues, photos and settings stay on the device via IndexedDB and localStorage. There is no backend and no account.

[Leer en espaÃ±ol](README.es.md)


## Propiedad y uso

Copyright (c) 2027 Iara Carrero. Todos los derechos reservados.

Este proyecto y su contenido son propiedad de Iara Carrero. No se permite su copia, modificación, redistribución ni uso sin autorización escrita previa.

