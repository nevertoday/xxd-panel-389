---
name: xxd-panel-389
description: "XXD Panel 389｜Thought-Box Doodle Comic: keeps the photo as a true photograph in the upper half, then turns its subject and a specific action into a minimalist single-panel comic below. A large hand-drawn frame with wobbly, even-weight, round-ended lines holds a centred, multi-line inner thought in lettering drawn with the same pen. At the frame's lower edge, a tiny dot-eyed figure and one simple prop are undercut by a short reply in a speech bubble on the right. A single pale, low-chroma accent drawn from the photo colours the design; the clean white ground, balanced margins and empty areas stay free of decoration. Outputs PNG top-bottom comparisons or design-only images from one photo or a folder. Use when the user invokes xxd-panel-389 or asks for a hand-drawn thought-box comic with a small figure, one prop and a dry reply from a photo."
---

# XXD Panel 389

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true photographic appearance and receives no added text. In the lower half, reduce the subject and its specific action to a symbolic little figure with dot eyes and a short dash mouth, plus one simplified prop; do not attempt to reproduce the whole scene. Set this on a pure-white ground with balanced margins, leaving empty areas undecorated. Draw one large, hand-drawn frame with even-weight, round-ended, gently wobbly lines; let its corners overshoot and cross. Place several centred lines of inner-thought lettering inside the frame, using the same drawn-pen quality as the lines. Keep the lettering large and the figure small, tucked along the lower edge so the thought is undercut by the reply. Add one short spoken line in a speech bubble on the right as an asymmetric counterweight. The thought should come from a concrete object or action visible in the photograph, and the reply should be brief and dry, not a reflection or life lesson. Use hues from the photograph, with only one high-key, low-chroma pastel accent. Keep the whole comic group in the lower half, filling most of it while retaining even margins. Text may be in any language; render Chinese in simplified characters. Reject extra decorative marks in empty space, detailed scene illustration, multiple props, extra dialogue, a second accent colour, uneven margins, text in the photograph, or a moralising caption.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-389/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-389-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
