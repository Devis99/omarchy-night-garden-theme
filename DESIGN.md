# Night Garden design notes

## Identity

Night Garden is a secular Persian night garden: lamplit water, tiled iwans and gates, pomegranate branches, and cypress silhouettes. It should feel quiet, cultivated, and welcoming after sunset. Warm light appears in small pools against cool teal night; the tiles carry the color and detail.

The emotional target is a calm courtyard with enough warmth to invite attention, without turning the whole desktop into a bright ornament. Architecture is garden architecture, not religious imagery.

## Palette source and roles

The ANSI colors are tuned to garden materials:

| Role | Color | Material |
| --- | --- | --- |
| Ground | #012324 | Deep teal night |
| Shadow | #001c1d, #001516 | Water-dark panels and deepest recesses |
| Raised surface | #0f3334 | Turquoise glazed tile |
| Text | #cde3ea, #effaff | Cool cream highlights |
| Muted text | #798c94, #647780 | Blue-grey stone and dim detail |
| Focus and active | #f6dd5c | Saffron lamp-light, used sparingly |
| Selection | #504719 | Olive-brown shade beneath warm light |
| Red | #e5604a, #f07a64 | Pomegranate fruit; a small wall detail |
| Orange | #f0a35c | Lamp glow |
| Yellow | #f2cf5b, #f8de85 | Saffron and reflected lamp-light |
| Green | #86cf6e, #a0dd8b | Cypress and garden leaves |
| Cyan | #5fd0c6, #82e0d7 | Turquoise tile and water |
| Blue | #3f9bd0, #66b4e2 | Lapis tile; a small wall detail |
| Magenta | #d7c49a, #eadcb8 | Iris cream, not pink or purple |
| Brown | #9a7048 | Walnut wood |

ANSI red and blue are real colors in the walls, but appear only in small fruit and tile areas. Magenta is mapped to iris cream so the terminal palette does not introduce a pink or purple cast.

## Surface intent

Keep the desktop on a deep teal ground. Use turquoise tile tones for raised menus, cards, and controls. Saffron marks active and focused controls, with solid single-color indicators; it should not become a broad panel fill or decorative border. Use pomegranate red for errors and small graph peaks, and lapis blue for occasional information and chart detail.

## Wallpaper direction

Six original 3840×2160 walls share a Persian-miniature treatment: an iwan garden, a waterside pavilion, a garden gate, a nightingale with pomegranates, a close study of glazed tiles, and paired cypresses by water. Keep compositions calm around the darker areas where windows may sit. Lamps, fruit, lapis accents, and cream highlights stay details within the larger teal night.

## Guardrails

- No pink or purple cast; keep the magenta role in iris cream.
- No religious imagery, calligraphy, or lettering.
- Keep saffron limited to focus, active states, and small lamps.
- Keep pomegranate red and lapis blue as small wall details, not broad UI surfaces.
- Use flat, distinct surfaces; avoid gradients and ornamental frame treatments in the shell.
