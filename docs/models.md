# Model reference

| Model | Channels | Downscale | Best multiple |
| --- | ---: | ---: | ---: |
| SD 1.5 | 4 | 8 | 8 |
| SDXL | 4 | 8 | 8 |
| SD3 | 16 | 8 | 16 |
| Flux.1 | 16 | 8 | 16 |
| Flux.2 | 128 | 16 | 16 |
| Chroma | 16 | 8 | 16 |
| Z-Image | 16 | 8 | 16 |
| Qwen-Image | 16 | 8 | 16 |
| Qwen-Image 2.1 | 64 | 16 | 16† |
| HiDream | 16 | 8 | 16 |
| HunyuanImage 2.1 | 64 | 32 | 32† |
| Flux.3 | 128 | 16 | 16† |
| MOSS-Image | 128 | 16 | 16† |
| Ideogram 4 | 128 | 16 | 16† |
| Krea 2 | 16 | 8 | 16 |
| Anima | 16 | 8 | 16 |
| JoyImage | 16 | 8 | 16 |
| AuraFlow | 4 | 8 | 16 |
| Boogu | 16 | 8 | 16† |
| Chroma Radiance | 3 | 1 | 16† |
| Cosmos Predict2 | 16 | 8 | 16 |
| ERNIE-Image | 128 | 16 | 16† |
| FIBO 2 | 128 | 16 | 16† |
| Flux.1 Schnell | 16 | 8 | 16 |
| HiDream-O1 | 3 | 1 | 32 |
| Hunyuan-DiT | 4 | 8 | 16 |
| Kandinsky 5 Image | 16 | 8 | 16† |
| Lens | 128 | 16 | 16† |
| LongCat-Image | 16 | 8 | 16 |
| Lumina Image 2.0 | 16 | 8 | 16 |
| Mage Flow | 128 | 16 | 16 |
| Ming-Image | 16 | 8 | 16† |
| OmniGen2 | 16 | 8 | 16 |
| PixArt-Alpha | 4 | 8 | 16 |
| PixArt-Sigma | 4 | 8 | 16 |
| PixelDiT | 3 | 1 | 16 |
| SenseNova U1.5 | 3 | 1 | 32 |
| KOALA | 4 | 8 | 8 |
| SD 2.x | 4 | 8 | 8 |
| SSD-1B | 4 | 8 | 8 |
| Segmind Vega | 4 | 8 | 8 |
| Other (4ch /8) | 4 | 8 | 8 |

† Medium confidence from ComfyUI source; checkpoint patch sizes may vary. Models not in this table use the smallest of 8, 16, 32 or 64 that is at least their latent downscale.

Maintenance: a model is listed when its ComfyUI class has a 2D latent, or is in the 3D image allowlist (`INCLUDE_3D` in `model_discovery.py`), and is not in `EXCLUDE`. After a ComfyUI update, review new classes in `comfy.supported_models` and add non-image ones to `EXCLUDE`, 3D image models to `INCLUDE_3D`. Every label in this table stays selectable even if the installed ComfyUI no longer has its class (filled from `model_snapshot.json`), so saved values do not vanish. Unknown classes use their raw class name as the label.
