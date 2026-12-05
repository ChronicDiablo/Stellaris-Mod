# Diablo's Diplomacy Influence + Civic Changes

A Stellaris gameplay mod focused on reducing diplomatic influence costs and expanding empire customization.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2266123694) · Workshop ID: `2266123694`

## Compatibility

- Repository mod version: **3.0**
- Tested game version: **Corona Borealis 4.6.1** (December 5, 2026)
- Declared supported version: `4.6.*`
- Status: initial gameplay and static validation complete; Workshop deployment pending.

The wildcard is a compatibility declaration, not a guarantee of compatibility with future patches. The original July 2024 version 2.0 is preserved in Git history.

## Gameplay changes

| Setting | Vanilla 4.6.1 | Mod |
|---|---:|---:|
| Civic points | 2 | 4 |
| Ethic points | 3 | 4 |
| Maximum trade deal duration (years) | 30 | 100 |
| Favor cap | 10 | 20 |
| Base edict capacity | 1 | 2 |
| AI slave purchase energy threshold | 1000 | 10000 |
| Non-aggression pact influence upkeep | 0.25 | 0 |
| Migration pact influence upkeep | 0.25 | 0 |
| Research agreement influence upkeep | 0.25 | 0 |
| Commercial pact influence upkeep | 0.25 | 0 |

These are configured values; not every define has been individually exercised in-game.

Teachers of the Shroud no longer requires Spiritualism. Materialist, Fanatic Materialist and Absolute Materialist remain excluded, while the modern vanilla civic and species restrictions and Latent Psionic trait are preserved. The Scion override has been removed because vanilla already permits regular Xenophobes.

Other diplomacy mechanics are retained from vanilla 4.6.1, including the three Scientific Diplomacy migration pact production variants.

## Repository layout

| Path | Purpose |
|---|---|
| `mod/` | Workshop payload only |
| `intent.json` | Desired gameplay settings |
| `baseline.json` | Nine fingerprints of relevant vanilla content from 4.6.1 |
| `staging/` | Local, Git-ignored development candidate |
| `CHANGELOG.md` | Release history |

## Maintenance

Use the companion [Stellaris-ModTools](https://github.com/ChronicDiablo/Stellaris-ModTools) repository for read-only compatibility checks and guarded candidate generation.

1. Compare the current mod with locally installed vanilla files and the saved baseline.
2. Generate a new candidate in a separate, unused staging directory.
3. Validate against intent, review the diff, and test in an isolated development playset.
4. Promote the approved gameplay files, update production metadata, and save a new baseline only after testing.
5. Review and commit changes, then explicitly publish to the existing Workshop item.

The initial 3.0 static check returned 29 passes, two expected override warnings, zero detected failures and 13 informational findings. Initial runtime testing succeeded, including Teachers of the Shroud eligibility and trait behavior. The engine reports the intentional duplicate origin and selects the mod definition. Long-term stability and exhaustive gameplay testing are not established.

The production descriptor retains the Workshop ID; the isolated local development descriptors must omit it. SteamCMD publishing is not yet configured.

## Security and distribution

Do not commit vanilla game archives, credentials, Steam authentication/session files or local logs. No additional redistribution license has been selected. Review applicable Paradox terms before public source distribution.
