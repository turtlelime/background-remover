# Turtlelime Background Remover (prototype)

Free background remover that runs 100% in the browser. The photo never
leaves the user's device. Not published yet.

## How it works
- `index.html` — single-page tool in the Turtlelime cream/lime template.
  Upload (click / drag-drop / paste) → remove background → optional
  background colour → download transparent PNG at full resolution.
- `models/u2netp.onnx` (4.4 MB) — U²-Net small model, self-hosted.
- ONNX Runtime Web 1.20.1 loads from the jsDelivr CDN (pinned version).
  First run downloads runtime + model (~15 MB total), then the browser
  caches them.
- Preprocessing matches rembg/U²-Net: resize 320×320, divide by max
  pixel, ImageNet mean/std normalisation; output mask min-max
  normalised, upscaled to the original size as the alpha channel.

## Licences (all commercial-use OK)
| Part | Licence |
|---|---|
| U²-Net u2netp weights | Apache-2.0 (Xuebin Qin et al.) |
| rembg ONNX export | MIT (Daniel Gatis) |
| ONNX Runtime Web | MIT (Microsoft) |
| Page/design/glue code | Turtlelime |

Deliberately avoided: BRIA RMBG models (paid commercial licence) and
@imgly/background-removal (AGPL-3.0). See `NOTICE.txt` and `licenses/`.

## Run locally
```sh
cd background-remover
python3 -m http.server 8000
# open http://localhost:8000
```
(A local server is needed because browsers block model fetch from
`file://` pages.)

## To put it live on GitHub Pages
1. Create repo `turtlelime/background-remover` (public).
2. Push this folder's contents (index.html, models/, assets/,
   licenses/, NOTICE.txt, README.md).
3. Repo Settings → Pages → deploy from `main` branch, root folder.
4. Tool goes live at https://turtlelime.github.io/background-remover/
5. Add it to the 20-tools blog index + a post with the working link.
6. Optional later: self-host the ONNX Runtime wasm files too (removes
   the CDN dependency, adds ~12 MB to the repo), and add a service
   worker so it works offline after first visit.

## Known limits (u2netp small model)
- Best on one clear subject: people, products, pets.
- Fine hair/fur, glass, smoke and multi-subject photos are weaker.
- A bigger Apache/MIT model (full U²-Net 176 MB, or BiRefNet-lite MIT
  ~114 MB) would improve quality but makes first download heavy.
