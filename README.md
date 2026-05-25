# Benny Backline

An unofficial Codex pet inspired by Ben White's calm Arsenal full-back energy.

The pet is a stylized mini toy footballer with a red-and-white kit, short light-brown hair, and compact desktop-pet proportions. It avoids readable logos, crests, jersey numbers, and official marks.

![Benny Backline contact sheet](assets/contact-sheet.png)

## Preview

| Idle | Running Right | Waving |
| --- | --- | --- |
| ![Idle](assets/idle.gif) | ![Running right](assets/running-right.gif) | ![Waving](assets/waving.gif) |

## Install

Copy the pet package into your Codex pets directory:

```bash
mkdir -p ~/.codex/pets/ben-white-mini
cp ben-white-mini-package/pet.json ~/.codex/pets/ben-white-mini/pet.json
cp ben-white-mini-package/spritesheet.webp ~/.codex/pets/ben-white-mini/spritesheet.webp
```

Then restart Codex or reopen the pet selector.

## Files

- `ben-white-mini-package/pet.json` - Codex pet metadata.
- `ben-white-mini-package/spritesheet.webp` - 9-state animated spritesheet.
- `assets/contact-sheet.png` - QA contact sheet.
- `assets/*.gif` - lightweight motion previews.

## Validation

The spritesheet was generated and validated with the hatch-pet workflow:

- Atlas size: `1536x1872`
- Cell size: `192x208`
- Format: `WEBP`, `RGBA`
- Validation: no errors or warnings
- Transparent pixel RGB residue: `0`

## Disclaimer

This is an unofficial fan-made pet. It is not affiliated with, endorsed by, or sponsored by Ben White, Arsenal Football Club, the Premier League, or any related organization.
