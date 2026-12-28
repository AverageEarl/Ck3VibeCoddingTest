# Ck3VibeCoddingTest

A Crusader Kings 3 mod that adds:

- An **empire-tier custom title** (`e_custom_empire`, placeholder name) that is created in-game by a **decision** (`custom_empire_decision`).
- A **lifespan trait** (`custom_lifespan_trait`, `life_expectancy = 50` = +50 years) that is granted to whoever holds the new title.
- **Trait continuity**: the trait follows the title. It is granted immediately when a character gains the title (`on_title_gain`), and a yearly global sync (`yearly_global_pulse`) ensures the current holder has it and removes it from previous holders (removal can take up to a year).

## Install

1. Copy `CustomEmpire.mod` and the `mod` folder into your CK3 user mod directory:
   - Windows: `%USERPROFILE%\Documents\Paradox Interactive\Crusader Kings III\mod\`
   - Linux: `~/.local/share/Paradox Interactive/Crusader Kings III/mod/`
2. Enable **Custom Empire (placeholder)** in the CK3 launcher.

## Placeholders to fill in

- `supported_version` in `CustomEmpire.mod` and `mod/CustomEmpire/descriptor.mod` — set it to your game version.
- Title name/adjective: `e_custom_empire` / `e_custom_empire_adj` in `mod/CustomEmpire/localization/english/custom_empire_l_english.yml`.
- Trait name/description in the localization file, and the `life_expectancy` value in `mod/CustomEmpire/common/traits/00_traits.txt`.
- Decision name/description in the localization file; requirements (`is_shown` / `is_valid`), cost and AI willingness in `mod/CustomEmpire/common/decisions/00_decisions.txt`.
- Title ID, trait ID and decision ID are placeholders too — if you rename them, rename them consistently everywhere.

## Notes

- Not play-tested — test in a separate save first.
- Reference: [CK3 wiki modding pages](https://ck3.paradoxwikis.com/Modding).
