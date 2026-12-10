# Seedance 3.0 Multi-Shot Storyboard Prompt Specification (2026.12 Edition)

## 1. Purpose of the Open Schema

The [Seedance 3.0](https://seedance30.com/) Multi-Shot Storyboard Prompt Specification defines a standardized, open-format schema for composing structured multi-shot video generation prompts. This schema is designed to unify text-to-video, image-to-video, and multimodal reference workflows with synchronized native audio output. By adopting this specification, creators can move beyond single-shot generation into coherent, scene-level storyboard control—where each shot is explicitly defined by its visual composition, camera motion, lighting, subject placement, audio cue, and aspect ratio.

This open schema is hosted on GitHub (as a README), ReadTheDocs (as a technical reference), and Kaggle (as a dataset card) to encourage community adoption, tooling development, and dataset annotation. It is platform-agnostic by design but fully compatible with the [Seedance 3.0 AI video platform](https://seedance30.com/), which natively parses this schema for end-to-end storyboard rendering.

## 2. Core Fields Definition

The following table defines all 10 mandatory fields for each shot in a storyboard prompt sequence.

| # | Field | Type | Description | Example |
|---|-------|------|-------------|---------|
| 1 | `shot_id` | Integer | Unique sequential identifier for the shot within the storyboard. | `1` |
| 2 | `sequence_group` | String | Logical grouping label for scene transitions (e.g., "opening", "climax", "ending"). | `"opening"` |
| 3 | `mode` | Enum | Generation mode: `"text_to_video"`, `"image_to_video"`, or `"multimodal_ref"`. | `"text_to_video"` |
| 4 | `aspect_ratio` | Enum | Output aspect ratio: `"16:9"`, `"9:16"`, or `"1:1"`. | `"16:9"` |
| 5 | `camera_movement` | String | Camera motion description (e.g., "pan left", "dolly in", "track right"). | `"dolly in slowly"` |
| 6 | `lighting_anchor` | String | Dominant lighting style or reference (e.g., "golden hour", "neon rim light", "soft diffused"). | `"golden hour backlight"` |
| 7 | `subject_anchor` | String | Primary subject and its position in frame (e.g., "a woman in red dress, center", "a robot, left third"). | `"a lone astronaut, center frame"` |
| 8 | `audio_cue` | String | Desired ambient, diegetic, or synchronized audio description. | `"wind howling, distant footsteps"` |
| 9 | `negative_constraints` | String | Explicit exclusions for visual or audio elements. | `"no text overlays, no lens flare, no music"` |
| 10 | `prompt_text` | String | The full natural-language prompt for this shot, combining all above elements. | `"A lone astronaut stands on a Martian ridge at golden hour, camera slowly dollying in. Wind howls in the distance. No text overlays."` |

## 3. Aspect-Ratio Continuity Guidelines

Maintaining aspect-ratio consistency across a storyboard is critical for visual coherence. Use these guidelines for common output formats:

- **16:9 Widescreen** – Ideal for cinematic narratives, trailers, and long-form content. All shots in a sequence should remain at 16:9 unless a deliberate aspect-ratio change is used as a narrative device (e.g., a flashback in 1:1). For smooth transitions, keep `camera_movement` and `lighting_anchor` consistent across cuts.
- **9:16 Vertical Short-Form** – Optimized for mobile-first platforms. When using vertical aspect ratios, prioritize vertical subject framing (e.g., full-body or waist-up shots) and avoid wide landscapes. Camera movements should be vertical (tilt up/down) or forward (dolly in) rather than lateral pans.
- **1:1 Square Outputs** – Suitable for social media feeds and thumbnails. In square format, center the subject anchor and use symmetrical lighting. Avoid extreme wide or tall compositions. Camera movements should be subtle (e.g., gentle push-in) to maintain balance.

**Continuity Rule:** When switching aspect ratios mid-storyboard, insert a transition shot (e.g., a dissolve or matched cut) to avoid jarring visual breaks. The `sequence_group` field should indicate such transitions explicitly.

## 4. Quick-Start Usage Steps

1. **Define your storyboard sequence** – Write a list of shots using the 10-field schema above. Start with 3–5 shots for a short scene.
2. **Choose your generation mode** – Use `text_to_video` for pure text prompts, `image_to_video` when starting from a reference image, or `multimodal_ref` to combine text, image, and audio cues.
3. **Set aspect ratios** – Decide on a primary aspect ratio for the entire sequence (e.g., 16:9) and ensure all shots match.
4. **Write each prompt** – Combine your `subject_anchor`, `lighting_anchor`, `camera_movement`, and `audio_cue` into a single `prompt_text` string. Use `negative_constraints` to avoid unwanted artifacts.
5. **Validate your schema** – Check that all 10 fields are present and correctly typed. Use a JSON or YAML linter if serializing.
6. **Generate on Seedance 3.0** – Upload your storyboard JSON to the [Seedance 3.0 AI video platform](https://seedance30.com/) for batch rendering. Review [Seedance 3.0 credit pricing](https://seedance30.com/pricing) for usage costs.
7. **Iterate** – Adjust `lighting_anchor` and `camera_movement` for better continuity. For alternative workflows, see the [Seedance 3.0 alternatives guide](https://seedance30.com/blog/seedance-3-0-alternatives-2026).

## 5. License

This specification is released under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** license. You are free to share, adapt, and use this schema in any project, provided you give appropriate credit to the Seedance 3.0 project.

**Attribution example:** "Uses the Seedance 3.0 Multi-Shot Storyboard Prompt Specification (2026.12 Edition) under CC-BY-4.0."

## 6. Workspace Resources

- **GitHub Repository** – Contains the full schema definition, validation scripts, and example storyboards.
- **ReadTheDocs** – Hosts the complete technical documentation, including API references and best practices.
- **Kaggle Dataset Card** – Provides curated example datasets of multi-shot storyboard prompts for research and benchmarking.

For direct access to the generation platform, visit [Seedance 3.0](https://seedance30.com/). For pricing details, see [Seedance 3.0 credit pricing](https://seedance30.com/pricing). For alternative approaches and community tools, consult the [Seedance 3.0 alternatives guide](https://seedance30.com/blog/seedance-3-0-alternatives-2026).

## Interactive Guide & Files

- Interactive prompt browser (GitHub Pages): https://mryangsd-netizen.github.io/seedance-3-workflow-guide/
- Structured dataset (JSON): [`data/seedance30-multishot-storyboard-prompts.json`](data/seedance30-multishot-storyboard-prompts.json)
- Structured dataset (CSV): [`data/seedance30-multishot-storyboard-prompts.csv`](data/seedance30-multishot-storyboard-prompts.csv)
- Checklist guide: [`docs/checklist.md`](docs/checklist.md)
- Live workspace: [Seedance 3.0 AI video generator](https://seedance30.com/) | [Seedance 3.0 pricing](https://seedance30.com/pricing)
