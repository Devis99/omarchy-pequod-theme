# Wallpaper sources

All eight walls are original works made for this theme.

- **Subject:** Herman Melville, *Moby-Dick; or, The Whale* (1851). The book is in the public domain.
- **Pictures:** generated with OpenAI image generation (via Codex). Five are storm-sea landscapes whose shapes form a symbol from the book: the fluke, the breach, the ribs, the maelstrom, the harpoon. Three night scenes were made for motion: the try-works, its smoke forming the whale; St. Elmo's fire on the masts (chapter 119, "The Candles") under a storm cloud shaped as the whale's head; and the spirit-spout (chapter 51) in the moon path, with the cloud bank forming the whale.
- **Style inspiration:** the "scenery forms the symbol" poster idea, as seen in work by Rezeren (@rezeren_arts). No poster of theirs was copied or used as a reference image.
- **Finish:** upscaled to 4K with Upscayl's Remacri model. We then turned them into hand-tinted engravings ourselves: the line work comes from the woodcut filter of [Chromoth](https://github.com/OldJobobo/chromoth), a free image tool made by OldJobobo, run at native 4K, and the colour is a hand-tint grade.

| File | Symbol |
|---|---|
| 01-fluke.webp | an ice cliff shaped as the whale's tail, with a whaleboat below |
| 02-breach.webp | a storm wave rearing up as the white whale, with a ship in the trough |
| 03-ribs.webp | rock arches on a low-tide beach forming the whale's rib cage |
| 04-maelstrom.webp | the whirlpool that takes the Pequod |
| 05-harpoon.webp | a sea stack shaped as a harpoon driven into the ocean |
| 06-tryworks.webp | the Pequod's try-works burning at night, the smoke forming the whale |
| 07-candles.webp | St. Elmo's fire on the three masts, a storm cloud forming the whale's head and open jaw |
| 08-spout.webp | a lone silver spout in the moon path, the horizon clouds forming the whale's back |

## Motion

- `intros/*.mp4`: each wall engraves itself. The Chromoth line mask is revealed along the 30-degree line direction, then the colour grade washes in; the last frame is the still.
- `loops/06-tryworks.mp4`, `loops/07-candles.mp4`, `loops/08-spout.mp4`: 12-second seamless loops. The smoke, flames, spray and water are moved in the source picture and every frame is engraved again with Chromoth, then graded, so the lines stay still while the picture under them moves. Each still is its loop's first frame.

## Palette card

`palette.png`: a typeset contents page, each palette ink a chapter set in its own colour. Typeset, not generated.
