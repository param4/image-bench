# Open-weight image model benchmark (Modal, 2026-12-01)

Seed 42, same prompt per test. Identity = Gemini LOCK+SCENE+STYLE prompt, refs Xiao Yan / Cai Lin (novel-recap/char/jpg). Gallery: https://param4.github.io/image-bench/
Total spend ≈ **$1.32** of $8 (all L40S; est. $2.40/hr all-in incl. load + 60 s idle). Cost per image = gen time only.

| model | test | GPU | gen time | est. cost | VRAM (peak) | license | quality notes |
|---|---|---|---|---|---|---|---|
| zimage | scenery | L40S | 3.9s | $0.003 | 23 GB | Apache-2.0 | Flat sky, Hawa Mahal good, towers small |
| zimage | object_lotus_rack | L40S | 3.8s | $0.003 | 23 GB | Apache-2.0 |  |
| zimage | object_robot_mug | L40S | 3.8s | $0.003 | 23 GB | Apache-2.0 |  |
| zimage | object_floating_keyboard | L40S | 3.8s | $0.003 | 23 GB | Apache-2.0 |  |
| zimage | object_text | L40S | 3.8s | $0.003 | 23 GB | Apache-2.0 | Text 100% correct |
| zimage | char_male | L40S | 3.6s | $0.002 | 23 GB | Apache-2.0 | Cartoonish face |
| zimage | char_female | L40S | 3.6s | $0.002 | 23 GB | Apache-2.0 |  |
| flux2klein | scenery | L40S | 2.1s | $0.001 | 18 GB | Apache-2.0 | Clean, fort + towers, a bit generic |
| flux2klein | object_lotus_rack | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 |  |
| flux2klein | object_robot_mug | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 |  |
| flux2klein | object_floating_keyboard | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 |  |
| flux2klein | object_text | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 | Title correct; 100g mirrored onto counter |
| flux2klein | char_male | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 |  |
| flux2klein | char_female | L40S | 1.1s | $0.001 | 19 GB | Apache-2.0 |  |
| qwen21turbo | scenery | L40S | 3.2s | $0.002 | 39 GB | Qwen Research (non-commercial) | Strong, real Hawa Mahal facade, good depth |
| qwen21turbo | object_lotus_rack | L40S | 3.6s | $0.002 | 40 GB | Qwen Research (non-commercial) |  |
| qwen21turbo | object_robot_mug | L40S | 3.6s | $0.002 | 40 GB | Qwen Research (non-commercial) |  |
| qwen21turbo | object_floating_keyboard | L40S | 3.6s | $0.002 | 40 GB | Qwen Research (non-commercial) |  |
| qwen21turbo | object_text | L40S | 3.7s | $0.002 | 40 GB | Qwen Research (non-commercial) | Text 100% correct, cleanest |
| qwen21turbo | char_male | L40S | 3.5s | $0.002 | 39 GB | Qwen Research (non-commercial) | Most realistic, natural pose |
| qwen21turbo | char_female | L40S | 3.5s | $0.002 | 39 GB | Qwen Research (non-commercial) | Most realistic |
| moss | scenery | L40S | 33.3s | $0.022 | 30 GB | Apache-2.0 | Best composition, fort on hills, rich light |
| moss | object_lotus_rack | L40S | 38.1s | $0.025 | 30 GB | Apache-2.0 |  |
| moss | object_robot_mug | L40S | 38.3s | $0.026 | 30 GB | Apache-2.0 |  |
| moss | object_floating_keyboard | L40S | 38.5s | $0.026 | 30 GB | Apache-2.0 |  |
| moss | object_text | L40S | 38.7s | $0.026 | 30 GB | Apache-2.0 | Text 100% correct, most premium design |
| moss | char_male | L40S | 37.3s | $0.025 | 30 GB | Apache-2.0 |  |
| moss | char_female | L40S | 37.4s | $0.025 | 30 GB | Apache-2.0 | Gave 3-view turnaround, not single figure |
| flux2klein | id_xiao_yan | L40S | 3.3s | $0.002 | 19 GB | Apache-2.0 | Outfit kept, face roughly close; pillar rendered as stone, not light |
| flux2klein | id_cai_lin | L40S | 1.7s | $0.001 | 19 GB | Apache-2.0 | Crown kept; face drifted (heavier, grumpy), outfit mixed |
| flux2klein | id_two_shot | L40S | 2.7s | $0.002 | 19 GB | Apache-2.0 | FAIL: Xiao Yan turned into a woman (faces merged) |
| qwen21turbo | id_xiao_yan | L40S | 29.7s | $0.020 | 42 GB | Qwen Research (non-commercial) | Face + outfit close to ref; scene correct. Best |
| qwen21turbo | id_cai_lin | L40S | 55.5s | $0.037 | 44 GB | Qwen Research (non-commercial) | Face, crown, white outfit match ref 1 closely. Best |
| qwen21turbo | id_two_shot | L40S | 54.9s | $0.037 | 44 GB | Qwen Research (non-commercial) | Both identities held, no merge. Best (but non-commercial license) |
| qwenedit2511 | id_xiao_yan | L40S | 130.9s | $0.087 | 42 GB | Apache-2.0 | Outfit + hair held; face small (wide shot), scene correct |
| qwenedit2511 | id_cai_lin | L40S | 185.0s | $0.123 | 42 GB | Apache-2.0 | FAIL: drew Cai Lin twice (read 2 refs as 2 people); faces close to ref |
| qwenedit2511 | id_two_shot | L40S | 188.6s | $0.126 | 42 GB | Apache-2.0 | Both identities held, no merge; close to Qwen 2.1. Apache-2.0 but ~3 min/img |

Not run: Boogu-Image-0.1 Edit (needs its own repo + flash-attn build; optional). Z-Image Turbo and MOSS have no reference/edit mode, so they skip identity.

## Best per use case
- **Identity lock (BTTH characters):** Qwen-Image 2.1 Turbo (best faces, ~30-55 s, but non-commercial license → risky for a monetised channel). Commercial-safe pick: **Qwen-Image-Edit 2511** (Apache, held both faces in the two-shot; ~3 min/img on L40S with offload; give one ref per person). FLUX.2 klein merges faces in multi-character shots.
- **Thumbnails (text):** Qwen 2.1 Turbo / Z-Image (text exact, fast); MOSS most premium design but 38 s/img.
- **Scenery:** MOSS or Qwen 2.1 Turbo.
- **New characters:** Qwen 2.1 Turbo (most realistic); Z-Image if speed matters.
- **Objects:** all good; FLUX.2 klein fastest (~1 s).

## Where to run
Local machine is an Apple M2 with 8 GB RAM, so none of these models run locally in practice. Run everything on Modal (L40S, ~$2.40/hr all-in, $30/mo free).
Approx. cost per image (excluding ~25 s model load per session): FLUX.2 klein $0.001 · Z-Image $0.003 · Qwen 2.1 Turbo $0.003 (T2I) / $0.02-0.04 (identity) · MOSS $0.025 · Qwen-Edit 2511 $0.09-0.12.
Per ~84-still episode: Qwen 2.1 Turbo identity ≈ $2.5; Qwen-Edit 2511 ≈ $9 (too slow; needs the Lightning 8-step LoRA, est. ~$1.5).

## BTTH objects & scenes (novel parts 1-500, Cultivation Tales STYLE block)
Fire Lotus, Eternal Ruler, Qi Refining Pagoda, Medicine Cauldron; Emperor Yan's flame giant, Pill Hall (丹殿), Tianmo Mountains, Illusionary Realm.
- **MOSS** best overall for BTTH epic look (true flame giant, fire lotus, pagoda, cauldron, Tianmo) but ~38 s/img.
- **Qwen 2.1 Turbo** best Pill Hall (cauldron-shaped + correct 丹殿); darker/muted elsewhere.
- **Z-Image** strong Illusionary Realm, 丹殿 correct; misses "giant"/"ruler" concepts.
- **FLUX.2 klein** good objects, garbles Chinese text, no real giant.
- BTTH run cost ≈ $0.50; total spend ≈ $1.82.
