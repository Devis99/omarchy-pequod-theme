# Pequod design notes

## Identity

Pequod is a reading of Melville's *Moby-Dick*: an immense cold sea, engraved darkness, bone paper and the small warm light of a whale-oil lamp. It should feel spare, weathered, literary and tense, with enough warmth to make text inviting. It should not feel like a nautical souvenir, a bright aquarium, a neon dashboard or an ornamental antique page.

The motif vocabulary is ink, paper, lamp, fluke, breach, ribs, whirlpool and harpoon. The sea supplies the structural tones; the lamp supplies the one lead light; dusk rose carries alarm. Detail belongs in the engraving, leaving the interface minimal and without added icons.

## Palette source and roles

The interface palette is sampled from the finished walls and tuned by hand, so every family is one the walls actually contain.

| Role | Color | Material |
| --- | --- | --- |
| Ground | #17121a | Plum-black engraving ink, sampled from the walls |
| Shadow | #120e14, #0d0a0f | Deep ink recesses |
| Raised surface | #261e27 | A second layer of ink |
| Text | #e2d2c4, #cdbcae, #f1e4d6 | Bone paper and its highlights |
| Muted text | #8a7470, #6d5c60 | Faded ink; secondary and dim roles |
| Focus and active | #ebc38a | The walls' own whale-oil amber |
| Selection | #4a3528 | Amber light caught in dark ink |
| Alarm | #d0607a, #e47f95 | Dusk rose |
| Orange | #d98c58 | Reflected lamp glow |
| Yellow | #ebc38a, #f6dcae | Lamp light and its pale reflection |
| Green | #c4b688, #ddd1a6 | Dry parchment gold; calm and success |
| Cyan | #b49aa8, #cdb6c2 | Storm mauve; rules and information |
| Blue | #a88caf, #c6aecb | Dusk lavender; structure |
| Magenta | #c27b9c, #dc9cb8 | Rose ink tint |
| Brown | #7a5a48 | Lamp-oil shadow |

The ANSI slots retain the final palette's distinct hues. The Base24 lightest neutral slots deliberately share bone paper. Compatibility slots do not introduce extra colors. Syntax can use the full palette, including rose; rose is reserved for alarms in interface state mappings rather than promised as an alarm-only ANSI color.

## Surface intent

Use flat ink backgrounds and raised ink menus, with bone paper as the reading surface's text. Amber identifies focus and active controls; it should remain a small lead light rather than a panel fill. Storm mauve marks calm states, browser rules and shell borders. btop box lines use the quiet raised-ink violet; its normal graphs rise from storm mauve toward amber, while temperature and used-memory extremes reach rose.

Translucent borders and overlays in GTK, Discord, Zed and the shell are blends of palette colours, not new colours. The shell's focused border is solid lamp amber.

cliamp keeps storm mauve playback and rose error/peak compatibility slots. cava rises through storm mauve into lamp reflections. Small muted or disabled text is intentionally dimmer than primary text.

## Wallpaper direction

Five original 3840×2160 storm-sea pictures form the fluke, breach, ribs, maelstrom and harpoon through landscape shapes. Three more were designed for motion from the start: the try-works, where smoke from the ship's furnace forms the whale; the candles, St. Elmo's fire on the masts under a storm cloud shaped as the whale's head; and the spirit-spout, a lone jet in the moon path with the cloud bank forming the whale. Each is finished as a hand-tinted engraving, with violet ink, bone highlights and restrained amber light. Preserve the thin line work and the scale of the sea around the symbolic shape.

The source record in [backgrounds/SOURCES.md](backgrounds/SOURCES.md) credits Melville's public-domain book, OpenAI image generation via Codex, Rezeren's scenery-symbol concept, Upscayl Remacri, Chromoth, OldJobobo's free image tool, which we used for the engraving, and the hand-tint colour grade. No third-party poster was copied or used as a reference image.

## Guardrails

- Keep lamp amber as the lead light; avoid broad amber surfaces.
- Keep rose alarms small and distinct from calm storm mauve states.
- Preserve the violet-black ground and warm bone text; avoid pure white chrome.
- No extra icons, lettering on the walls, glowing borders or decorative interface frames.
- `palette.png` is a typeset contents page, each ink a chapter in its own colour.
- Motion stays quiet: one engrave-in intro per wall (`backgrounds/intros/`, 4.8 s, ends on the still) and nothing after it on the five stills. The three live walls loop (`backgrounds/loops/`, 12 s each): the motion is painted into the picture and every frame is re-engraved, so the burin lines stay put while smoke drifts, flames flicker and spray rises. The candles wall has one short, distant lightning flash per loop. The moon's halo is kept tight, because a wide soft glow engraves into a stepped, blotchy ring. Keep it slow; a fast or pulsing light breaks the calm.
