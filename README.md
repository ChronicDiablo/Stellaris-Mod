# Diablo's Diplomacy Influence + Civic Changes

More freedom in diplomacy. More flexibility in empire creation. Less influence spent maintaining diplomatic relationships.

![Mod cover](mod/thumbnail.png)

[Subscribe on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2266123694) · [Changelog](CHANGELOG.md) · [v3.0 source revision](https://github.com/ChronicDiablo/Stellaris-Mod/tree/v3.0)

## Compatibility

- Current gameplay version: **3.0**
- Declared Stellaris support: **Corona Borealis v4.6.***
- Latest compatibility review: **December 14, 2026 (v4.6.2)**

All nine tracked vanilla fingerprints remained unchanged from v4.6.1 to v4.6.2. Static validation returned 29 passes, two expected override warnings, zero failures and 13 informational findings. Initial gameplay testing was completed on v4.6.1, with a further vanilla-versus-mod runtime log comparison on v4.6.2. Two runtime diagnostics remain unexplained; this is not a guarantee of complete compatibility.

## Gameplay changes

| Setting | Vanilla | Mod |
|---|---:|---:|
| Starting civic points | 2 | 4 |
| Ethic points | 3 | 4 |
| Maximum trade deal duration (years) | 30 | 100 |
| Favor cap | 10 | 20 |
| Base edict capacity | 1 | 2 |
| AI slave purchase energy threshold | 1,000 | 10,000 |
| Non-aggression pact direct influence upkeep | 0.25 | 0 |
| Migration pact direct influence upkeep | 0.25 | 0 |
| Research agreement direct influence upkeep | 0.25 | 0 |
| Commercial pact direct influence upkeep | 0.25 | 0 |

Other diplomatic mechanics and conditional costs are retained. These are configured values; not every define has been individually exercised in-game.

### Teachers of the Shroud

Spiritualism is no longer required. Materialist, Fanatic Materialist and Absolute Materialist remain excluded; other vanilla origin restrictions and the Latent Psionic trait are preserved. The old Scion override was removed because vanilla already permits regular Xenophobes, subject to its other restrictions.

## Installation

Subscribe to the existing [Steam Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=2266123694), then enable the mod in your Stellaris launcher playset. Steam Workshop is the recommended installation and update channel. Do not enable a second local copy simultaneously.

Mods that change the same defines, diplomacy economy file or Teachers of the Shroud definition may conflict. Achievement compatibility should not be assumed.

## Feedback

Report issues through the Workshop comments or GitHub Issues if enabled. Include the Stellaris version, enabled mods, relevant behavior and reproduction steps. Remove personal information from shared logs. Please distinguish a vanilla-only reproduction from a mod-enabled one where practical.

## Repository layout

| Path | Purpose |
|---|---|
| `mod/` | Workshop payload |
| `intent.json` | Intended gameplay changes |
| `baseline.json` | Nine tracked vanilla fingerprints |
| `CHANGELOG.md` | Release and compatibility history |

Maintenance uses static comparison, reviewed candidate generation, isolated gameplay testing, runtime log comparisons and explicit Workshop publication. A game patch does not automatically require a new mod release.

## Attribution and distribution

This is an unofficial, non-commercial fan mod for Stellaris, not affiliated with or endorsed by Paradox Interactive. Stellaris and underlying game content remain subject to their respective owners' rights and applicable game and modding terms. The repository includes modified game definitions; no blanket open-source license or additional redistribution permission is granted over third-party material. Steam Workshop remains the primary distribution channel. Do not include credentials, local logs or full game archives in contributions.
