# figma-logo-craft And SVG!
<img width="1280" height="640" alt="social-preview_1280x640" src="https://github.com/user-attachments/assets/db7fdf51-09fb-4288-95c2-6b309fa4b37e" />
A Claude skill for crafting, critiquing and presenting logos: brand marks, wordmarks, monograms and app icons. It gives Claude a design workflow, rules for colour and typography, data-informed tech/SaaS conventions, a small-size and monochrome audit, and honest handoff notes for manual vector refinement.

It was written for Figma, and works just as well for logos built as hand-written SVG code.

## What's inside

```
figma-logo-craft/
├── SKILL.md                  workflow, rules, audit and handoff notes
└── references/
    ├── index.md              25 annotated reference logos: type, tone, technique to borrow, caution
    ├── techniques.md         technique catalogue (one-letter surgery, ligatures, ink traps, shaped lockups…)
    ├── previews/             your local PNG copies (not committed)
    └── svg/                  your local SVG copies (not committed)
```

## Build your own reference gallery

The reference logos are other companies' trademarks, so their images are **not** distributed here. `index.md` holds only notes on what each logo teaches.

To give Claude the visuals as well:

1. Find each logo listed in `references/index.md` on [logggos.club](https://www.logggos.club/) by its name.
2. Save the PNG as `references/previews/<id>.png` and, where one is offered, the SVG as `references/svg/<id>.svg`, using the bold `id` from the index.
3. Keep them local. The included `.gitignore` stops them from being committed.

The skill still works without the images: Claude falls back to the written notes and tells you it did.

## Install

Copy the `figma-logo-craft` folder into your Claude skills directory, or upload it as a skill in Claude.

## Credits

- Reference selection drawn from [logggos.club](https://www.logggos.club/), a curated logo catalogue for design inspiration and research. All logos belong to their respective owners.
- Notes in `index.md` are first-pass observations and may be wrong; corrections are welcome.

Made by [Axiom Agency](https://www.axiomagecny.com).
