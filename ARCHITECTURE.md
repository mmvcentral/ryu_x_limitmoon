# System Architecture

Technical analysis of fight modes, skills, and animation/counterparty relationships.

## Fight Mode Architecture

The character uses **three distinct fight modes** controlled by `Var(9)` and `Palno`:

| Mode | Condition | Var(9) | Palno | Description |
|------|-----------|--------|-------|-------------|
| **Normal** | Default | 0 | 1–6 | Standard Ryu with MvC-style moves |
| **Burst Mode** | D,DF,F + C+Z | 1 | 1–6 | Classic SF2 fireballs, Dan-style Tatsumaki, Ryu's Rave super |
| **Evil Ryu** | Palette 7–12 (hold Start) | — | >6 | Dark Hadou moves, teleports, Shun Goku Satsu |

Mode selection:
- **Burst Mode**: Toggled via `burstmode` command; resets between fights, not rounds
- **Evil Ryu**: Selected by choosing palettes 7–12 (evildefault, evilakuma, etc.)

---

## Variable Reference (CNS)

| Var | Purpose |
|-----|---------|
| Var(1) | Win pose decider |
| Var(2) | Recovery Roll |
| Var(3) | Guard Push |
| Var(4), Var(8) | Hyper Combo Finish |
| Var(5) | State 5080 fix |
| Var(6) | Danger Sound |
| Var(7) | Taunt |
| Var(9) | 0 = Normal, 1 = Burst Mode |
| Var(10) | Turns mode intro position |
| Var(11) | Shinkuu Hadoken velocity X tracker |
| Var(12) | Aerial Rave bound screen effect |
| Var(13) | Dust trail |
| Var(14) | Denjin Hadoken charge |
| Var(15) | Intro |
| Var(16) | Ryu's Rave timer |
| Var(17) | Ryu's Rave combo counter |
| Var(18) | Raging Demon EnvColor |
| Var(19) | Raging Demon pose randomizer |
| Var(20) | Aerial Rave mode |
| Var(21) | Super Jump mode |

---

## State Number Mapping

### Core / Meta (170–199)
| State | Description |
|-------|-------------|
| 170 | Lose by time over |
| 180–184 | Win pose decider and poses |
| 190–199 | Taunt, round start |

### Movement (100–106)
| State | Description |
|-------|-------------|
| 100 | Forward dash |
| 105 | Back dash (Normal) |
| 106 | Back dash (Evil Ryu) |

### Standing Normals (200–250)
| State | Move |
|-------|------|
| 200 | Stand X (Light Punch) |
| 210 | Stand Y (Strong Punch) |
| 211 | Collarbone Breaker / Zugai Hassatsu (Evil) |
| 220 | Stand Z (Fierce Punch) |
| 221 | Right Hook (Burst only) |
| 222 | Right Hook Alpha Counter |
| 230 | Stand A (Short Kick) |
| 240 | Stand B (Forward Kick) |
| 241 | Hop Kick |
| 250 | Stand C (Roundhouse) |

### Crouching Normals (400–450)
| State | Move |
|-------|------|
| 400–450 | Crouch X/Y/Z/A/B/C (420 = Launcher, 450 = Trip) |

### Jump Normals (600–651)
| State | Move |
|-------|------|
| 600–651 | Jump X/Y/Z/A/B/C, Up+B, Up+C |

### Throws (660–693)
| State | Move |
|-------|------|
| 660–663 | Stand throw Z |
| 670–675 | Air throw Z |
| 680–681 | — |
| 690–693 | Stand throw C (Kick throw) |

### Fireballs (700–728)
| State | Move | Mode |
|-------|------|------|
| 700–702 | Hadoken X/Y/Z (ground) | Normal |
| 703–705 | Red Hadoken X/Y/Z (ground) | Normal |
| 706–708 | — |
| 708 | Fake Hadoken | All |
| 709 | Fake Air Hadoken | All |
| 710–712 | Air Hadoken X/Y/Z | Normal |
| 713–715 | Air Red Hadoken X/Y/Z | Normal |
| 720–728 | Dragon Punch X/Y/Z + projectiles | Normal/Evil |

### Specials – Dragon Punch (720–742)
| State | Move |
|-------|------|
| 720–722 | Dragon Punch X (Normal) / Gou Shoryuken (Evil) |
| 730–732 | Dragon Punch Y |
| 740–742 | Dragon Punch Z |

### Specials – Hurricane Kick (750–771)
| State | Move | Mode |
|-------|------|------|
| 750–751 | Hurricane Kick A | Normal |
| 760 | Hurricane Kick B | Normal |
| 770–771 | Hurricane Kick C / Air Hurricane Kick | Normal |
| 840–862 | Burst Mode Hurricane Kicks (Dan-style) | Burst |
| 1000–1003 | Evil Hurricane Kicks | Evil |

### Supers – Shinkuu Hadoken (780–784)
| State | Move |
|-------|------|
| 780–784 | Shinkuu Hadoken (ground/air, Normal) |
| 870–872 | Burst Shinkuu Hadoken |
| 880–885 | — |
| 1120 | Messatsu Gou Hadou (Evil) |
| 1140 | Tenma Gou Shinkuu Ha (Evil, air) |

### Supers – Shin Shoryuken (800–810)
| State | Move |
|-------|------|
| 800–805 | Shin Shoryuken |
| 810 | — |

### Supers – Denjin Hadoken (820–821)
| State | Move |
|-------|------|
| 820–821 | Denjin Hadoken (charge super) |

### Burst Mode (830, 840–862, 870–872, 900–907)
| State | Move |
|-------|------|
| 830 | Burst Mode change |
| 840–862 | Burst Hurricane Kicks |
| 870–872 | Burst Shinkuu Hadoken |
| 900–907 | Burst Denjin / Ryu's Rave setup |

### Shinkuu Hurricane Kick (790, 910–911)
| State | Move |
|-------|------|
| 790 | Shinkuu Hurricane Kick (Normal) |
| 910 | Burst Air Shinkuu Hurricane Kick |
| 911 | Evil Shinkuu Hurricane Kick |

### Ryu's Rave (920–956)
| State | Move |
|-------|------|
| 920–925 | Ryu's Rave charge / stun |
| 930–945 | Rave normals (X/Y/Z/A/B/C, Fwd variants) |
| 946–956 | Rave specials (Hadoken, Hurricane Kick, Shoryuken, Shinkuu H.) |

### Evil Ryu (1000–1160)
| State | Move |
|-------|------|
| 1040–1070 | Asura Senkuu (teleports) |
| 1000–1003 | Evil Hurricane Kicks |
| 1010–1030 | Gou Shoryuken (Evil DP) |
| 1120 | Messatsu Gou Hadou |
| 1130–1136 | Messatsu Gou Shoryu |
| 1140 | Tenma Gou Shinkuu Ha |
| 1150 | Shun Goku Satsu (Raging Demon) |
| 1160 | Evil dive kick |

---

## Animation Counterparties (AIR)

- **Action 0**: Standing (Normal)
- **Action 1**: Standing (Evil Ryu)
- **Action 5–7**: Turning
- **Action 10–12**: Crouch transitions
- **Action 20–21**: Walk
- **Action 40–42**: Jump start
- **Action 170+**: Win/lose, taunt, etc.

Animations are selected via `anim =` and `ifelse(Palno > 6, evil_anim, normal_anim)` for mode-specific poses.

---

## Command → State Flow (ryu.cmd)

All commands are evaluated in `[Statedef -1]`. Priority order (conceptual):

1. Super motions (Raging Demon, Burst Mode, Ryu's Rave, Denjin, Shinkuu, Shin Shoryuken)
2. Evil Ryu exclusives (teleports, Messatsu Gou Shoryu, Tenma Gou Shinkuu Ha)
3. Special motions (Hurricane Kick, Dragon Punch, Fireballs, Fake Hadoken)
4. Alpha Counters, Recovery Roll, Super Jump
5. Throws
6. Normals (Stand, Crouch, Jump)

Counterparty logic: many states allow `movecontact` from normals (e.g., Stand X → Dragon Punch on hit) for hit-confirm cancels.
