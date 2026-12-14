# Changelog

## 3.0 artwork refresh — 2026-12-14

- Replaced the cover with custom AI-assisted artwork and added the descriptor picture property.
- Published to the existing Workshop item from verified production commit b253647e136aadae45e90f4c0d1212f98d82e335.
- All five downloaded subscriber payload files matched committed bytes exactly after Steam refreshed its local download.
- New Workshop and launcher artwork confirmed; no launcher compatibility warning; game launched successfully.
- No gameplay changes. Version remains 3.0 and declared support remains v4.6.*. The original v3.0 tag is unchanged.

## Compatibility review — 2026-12-14

- Stellaris v4.6.2: all nine tracked vanilla fingerprints unchanged from v4.6.1; 29 pass, 2 expected warnings, 0 failure, 13 info.
- Vanilla/production runtime comparison completed; two newly observed diagnostics require review and are not established as mod-caused.
- No gameplay changes or baseline refresh required by static findings.
- Annotated Git release tag v3.0 identifies the published source revision.

## 3.0 — December 5–6, 2026

Target: Stellaris Corona Borealis 4.6.1. Published to existing Workshop item 2266123694. The December 6 metadata correction added the leading v to the supported version (v4.6.*), resolving the launcher warning. No gameplay changes in that correction.

### Gameplay
- Rebuilt diplomacy economy from current vanilla, changing only four direct influence upkeep values to zero.
- Restored newer diplomacy mechanics and all four migration pact variants.
- Preserved all six original custom gameplay define values.
- Rebuilt Teachers of the Shroud with modern vanilla properties and explicit exclusion of all three Materialist ethic tiers instead of mandatory Spiritualism.
- Removed redundant Scion override; regular Xenophobes are already eligible under vanilla rules, subject to other restrictions.

### Maintenance
- Added declarative intent manifest and nine-item vanilla fingerprint baseline.
- Added isolated local development workflow and companion PowerShell validation and candidate generation tools.
- Completed initial in-game testing, independent diplomacy diff review and production static validation (29 pass, 2 expected warnings, 0 failure, 13 info).
- Preserved original Workshop ID, public mod name and thumbnail.

## 2.0 — July 2024

Historical Stellaris 3.12-era mod imported unchanged in commit de46533. See Git history for the original payload.
