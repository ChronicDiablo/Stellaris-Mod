# Diablo's Diplomacy Influence + Civic Changes

A Stellaris gameplay mod focused on reducing diplomatic influence costs and expanding empire customization.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2266123694) · Workshop ID: `2266123694`

## Compatibility status

The original July 2024 release (mod version 2.0, Stellaris 3.12*) is preserved in the initial commit. Compatibility with newer releases is not yet verified. Do not treat the archived files as a tested current release.

## Archived gameplay settings

- Civic points: 4; ethic points: 4.
- Maximum trade deal duration: 100 years; favor cap: 20; base edict capacity: 2.
- AI slave purchase energy threshold: 10,000.
- Non-aggression, migration, research and commercial pacts: zero influence upkeep.
- Defensive pacts and federation membership: 1 influence upkeep; guarantees: 0.5.
- Improving/harming relations and mercantile closed borders: 0.25 influence upkeep under the scripted conditions; rivalry production: 0.5.
- Scion: regular xenophobes are permitted by the archived definition; fanatic xenophobes remain restricted.
- Shroudwalker Apprentice: custom origin definition; intended differences require comparison against vanilla.

These describe archived configuration values, not verified current game behavior.

## Repository layout

`mod/` contains the Workshop payload, including `common/`, `descriptor.mod` and `thumbnail.png`. Repository documentation and future deployment tooling live outside that directory.

## Maintenance

1. Compare the mod against locally installed vanilla game files using the planned [Stellaris-ModTools](https://github.com/ChronicDiablo/Stellaris-ModTools) utility.
2. Review upstream changes and test locally before updating supported-version metadata.
3. Commit reviewed changes and publish manually to the existing Workshop listing. Automated publishing is not yet configured.

Do not commit vanilla game archives, credentials, authentication/session files or local logs. No additional redistribution license has been selected.
