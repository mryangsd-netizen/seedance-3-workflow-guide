# Reference-Guided Storyboarding Checklist for Seedance 3.0

For developers and story artists building structured AI video sequences, Seedance 3.0 introduces a reference-driven workflow that demands precision. Use this checklist to ensure consistent output across shots.

## 5 Actionable Checks

1. **Reference Image Hygiene**  
   Strip all EXIF data and metadata from input images. Seedance 3.0 ingests visual cues only—any embedded timestamps or camera specs can produce unwanted temporal artifacts. Use a tool like `exiftool` to clean before upload.

2. **Lens Focal Lock**  
   Set a fixed focal length in the reference image (e.g., 35mm or 50mm) and never vary it across shots. Seedance 3.0 interprets focal cues as scene geometry anchors; switching between wide and telephoto mid-sequence breaks spatial coherence.

3. **Ambient Room Tone Bed**  
   For audio-synced storyboards, supply a silent 48kHz ambient tone file (e.g., 60-second room noise) as the base layer. This prevents Seedance 3.0 from hallucinating transient sounds in empty scenes. Keep the file under 5 MB.

4. **Negative Drift Exclusions**  
   In the prompt field, explicitly exclude "camera shake, motion blur, slow zoom, handheld." Seedance 3.0 defaults to subtle drift; these exclusions force static framing for precise storyboard cuts.

5. **Aspect-Ratio Safe Zones**  
   Overlay your reference image with a 16:9 or 2.35:1 safe-zone guide before upload. Seedance 3.0 crops to the closest standard ratio; any content outside the safe zone risks being clipped or distorted.

## Workflow Comparison: Single-Clip vs Structured Multi-Shot

| Criteria | Single-Clip Prompting (One Shot) | Structured Multi-Shot Prompting (Our Method) |
|----------|----------------------------------|----------------------------------------------|
| Scene Consistency | High but static—no temporal flow | Frame-accurate with locked references across cuts |
| Prompt Complexity | Low (one prompt, one output) | Moderate (per-shot prompts, shared reference base) |
| Edit Flexibility | Minimal (reseed entire clip) | High (swap individual shots without re-rendering) |
| Output Predictability | Low (random variations per seed) | High (controlled via reference image hygiene) |

For production-grade storyboarding, structured multi-shot prompting is the only path to reproducible results. Seedance 3.0’s reference system rewards discipline—skip these checks, and you’ll waste credits on drifting, incoherent sequences.

Start building at [Seedance 3.0](https://seedance30.com/), explore the workspace at [Seedance 3](https://seedance30.com/), or check [Seedance 3.0 pricing](https://seedance30.com/pricing) for batch rendering limits.
