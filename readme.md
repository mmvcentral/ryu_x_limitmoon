# Neo Ryu-X

A MUGEN character edit of Ryu from the Street Fighter series, styled after Marvel vs. Capcom (X-Men vs. Street Fighter, MvC1, MvC2).

## Character Information

| Field | Value |
|-------|-------|
| **Character Name** | Ryu-X |
| **Display Name** | Ryu |
| **Original Creator** | LimitedMoon |
| **Base Character** | Mugenite's SFA2 Ryu (used with permission) |
| **Source Games** | X-Men vs. Street Fighter, Marvel vs. Capcom 1 & 2 |

## Character Storyline

Ryu is the iconic wandering warrior from Capcom's Street Fighter series. A practitioner of Ansatsuken (assassination fist), he travels the world seeking worthy opponents to test his skills. Unlike his rival Ken, Ryu focuses on the Hadou (surge fist) style with precise, powerful techniques. This edit portrays Ryu in his Marvel vs. Capcom incarnation, with full CPS2-style animation, MvC palette styling, and voice/sound assets. The character includes an optional **Evil Ryu** mode (palette-based) and **Burst Mode**, offering alternate playstyles.

## Documentation Index

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — System architecture, fight modes, skills, and animation analysis
- [docs/log.md](docs/log.md) — Creator changelog and release history
- [docs/TRANSLATION.md](docs/TRANSLATION.md) — Japanese/romaji move names and terminology

## File Structure

| File | Purpose |
|------|---------|
| `ryu_x_limitmoon.def` | Character definition (info, files, palettes) |
| `ryu.cns` | Constants and state logic |
| `ryu.cmd` | Command inputs and state triggers |
| `ryu.air` | Animation data |
| `Movelist.txt` | Move list and usage notes |

## License

**Creative Circle License** — This is an edit/derivative of the original author's work.

- **Credit**: Mention LimitedMoon when using this character.
- **Code & sounds**: Usable; host anywhere. Use of code for learning is encouraged.
- **Sprites**: Ripped MvC sprites and creator-edited sprites may be used; others may require permission from original sources.
- **Base**: Built from Mugenite's SFA2 Ryu (with permission) and LimitedMoon's Ken-X.

See [Movelist.txt](Movelist.txt) for full usage terms and credits.
