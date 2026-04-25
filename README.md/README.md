#  Artistic Image Generation with Hugging Face

A Jupyter notebook project exploring **text-to-image generation** using pretrained diffusion models from Hugging Face. The project focuses on artistic and painterly image styles, parameter experimentation, and a comparative analysis of two popular models.

---

##  Project Overview

This notebook demonstrates how to use `diffusers`-based pipelines to generate artistic images from text prompts. Two models are compared side-by-side, and key generation parameters are explored systematically to understand their visual impact.

**Models used:**
- [`runwayml/stable-diffusion-v1-5`](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) — general-purpose, fast, large community support (~4 GB)
- [`Lykon/DreamShaper`](https://huggingface.co/Lykon/DreamShaper) — fine-tuned for artistic and fantasy styles, better anatomy (~2 GB)

---

##  What's Explored

### Parameter Experiments
| Parameter | What it controls | Tested values |
|---|---|---|
| `guidance_scale` | How closely the model follows the prompt | 3.0, 7.5, 13.0 |
| `num_inference_steps` | Number of denoising steps (quality vs. speed) | 10, 25, 50 |
| `seed` | Starting noise — controls reproducibility | 11, 42, 777, 9999 |
| `negative_prompt` | What to avoid in the output | Empty vs. detailed |

### Artistic Styles Tested
- Impressionist landscape (Monet-inspired)
- Dark Romantic coastal scene (Caspar David Friedrich)
- Fantasy concept art (floating castle, aurora)
- Art Nouveau portrait (Klimt-inspired)
- Post-Impressionist figure (Van Gogh-inspired)
- Loose watercolour plein air sketch
- Turner & Rembrandt fusion (final piece)

---

##  Tech Stack

- **Python** 3.x
- [`diffusers`](https://github.com/huggingface/diffusers) — Stable Diffusion pipelines
- [`transformers`](https://github.com/huggingface/transformers)
- `torch` (CUDA-compatible; falls back to CPU)
- `Pillow` — image saving & display
- `matplotlib` — side-by-side visual comparison grids
- `accelerate`, `safetensors`, `ftfy`, `einops`

---

##  Getting Started

### 1. Install dependencies

```bash
pip install diffusers transformers accelerate safetensors ftfy einops huggingface_hub
```

### 2. Run in Google Colab (recommended)

The notebook is designed to run in **Google Colab** with GPU acceleration. Open the `.ipynb` file in Colab and set the runtime to **GPU** (Runtime → Change runtime type → T4 GPU) for fast inference.

>  Running on CPU is possible but slow — each image may take several minutes.

### 3. Run locally

```bash
jupyter notebook text-to-image-generation-with-huggingface.ipynb
```

Make sure you have a CUDA-compatible GPU and the appropriate PyTorch version installed for best performance.

---

##  Output

All generated images are saved to `/content/pildid/` (Colab) or a local `pildid/` directory. A final overview grid (`ylevaade.png`) is also saved, showing all generated images in one figure.

---

##  Key Findings

- **`guidance_scale` of 7–10** gives the best balance between prompt adherence and creativity. Values below ~5 drift from the prompt; values above ~12 can introduce artefacts.
- **The biggest quality jump** in `num_inference_steps` is from 10 → 25 steps. Beyond 30–35, returns diminish noticeably.
- **Negative prompts** significantly improve output quality — removing anatomical errors, unwanted textures, and artefacts (especially for hands and faces).
- **DreamShaper** consistently outperforms SD v1-5 for artistic and fantasy-themed prompts, producing richer detail and better composition.
- **Seed values** affect not only composition but also overall mood and colour palette, even with identical prompts.
- **Style keywords** such as `"Van Gogh style"`, `"Klimt"`, `"Romantic era"` and `"en plein air"` are well-recognised by both models and strongly shape the visual output.

---

##  Notes

- English prompts were used throughout, as both models perform significantly better with English-language input.
- This project was created as a practical exploration of generative AI for artistic purposes.

---

##  License

This project is for educational and personal use. Model weights are subject to their respective Hugging Face licenses.
