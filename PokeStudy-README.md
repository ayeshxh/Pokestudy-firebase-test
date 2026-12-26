# PokéStudy — updated test build

A Pokémon-inspired study companion. This is a **test build**; keep the original live site untouched until the test version has been checked.

## What's updated in this build

- Timer progress bar with elapsed/remaining time and completion percentage.
- First-run onboarding now requires choosing a trainer and a starter Pokémon; choices are saved in the local profile.
- Animated Pokédex opening: the device lid flips open, a scan-light sweeps across the screen, and the species profile reveals itself each time a profile is opened.
- A short, original electronic Pokédex-style opening sound (not the copyrighted Pokémon theme).
- Clickable Pokémon entries with expanded species profiles:
  - Official artwork, Pokédex number and name
  - Types, abilities, height and weight
  - English Pokédex description and habitat where available
  - Base stats
  - Evolution-family chain
  - Seen/caught status

Pokédex profile information is fetched from PokéAPI, so an internet connection is required. Some species may have incomplete habitat or evolution information in the source data.

## Existing app features retained

The build retains the existing study timer, subjects, trainer XP, encounter/catching flow, Poké Balls, companion selection, Pokédex collection, study history, streaks, badges, sound area, and local backup/restore.

## Important: what is not implemented yet

This build does **not** yet implement full turn-based Pokémon battles, individual Pokémon XP/evolution progression, trainer-character battle representation, a rewards/Bag interface, or automatic cloud synchronisation. Those require additional gameplay and data-model work and should be developed and tested as separate milestones. The scenery has not been replaced with an explorable RPG world.

## Publish to the test GitHub Pages site

1. Open the separate test repository (not the live PokéStudy repository).
2. Upload `index.html` and `README.md` to the repository root, replacing the existing test files.
3. Commit the changes.
4. Open **Settings → Pages** and confirm the test branch and `/(root)` are selected.
5. Wait for GitHub Pages to deploy, then hard-refresh the test URL.

## Save-data safety

The app's existing browser save key and legacy save structure are retained. This build does not intentionally clear or replace local progress. Before testing any version, use PokéStudy's Backup/Export function and keep the downloaded JSON somewhere safe.

Cloud saves are not automatically merged by this update. Do not manually edit Firestore documents or overwrite the live site as part of this test.

## Requirements

- A modern browser.
- Internet access for PokéAPI data and Pokémon artwork.
- Audio starts only after the user clicks a Pokédex entry, due to browser autoplay restrictions.

PokéStudy is an unofficial fan-made study project and is not affiliated with Nintendo, Game Freak, or The Pokémon Company.


## PokéStudy progression update

- Trainer XP remains separate from individual Pokémon XP.
- Study-session XP is awarded to the currently selected study partner.
- Existing profiles are migrated with an empty individual Pokémon XP ledger; previous trainer XP is preserved and is not silently reassigned to a Pokémon.
- The interface has a refreshed Pokémon Center-inspired visual theme. This build does not yet include the planned turn-based battle engine or branching evolution choices.


## Battle Stadium and Pokédex device update

- Wild encounters now include a **View in Pokédex first** option. The encounter remains open behind the profile; previewing it does not spend a ball or dismiss the encounter.
- Pokédex species profiles now open in a two-panel, red clamshell device interface with a hinge, status LEDs, left artwork screen and right information screen.
- Added a Battle tab with a playable turn-based practice battle, selectable caught-Pokémon squad (up to three), move buttons, HP bars, switching, type effectiveness, AI rival turns and victory rewards.
- Battle rewards add Trainer XP, individual Pokémon XP and Poké Balls. Battle state itself is temporary; owned Pokémon and progression are saved in the existing profile.
- This is a first playable battle implementation; it is not yet a full competitive Pokémon simulator.


## Trainer Records and Battle Stadium update

- The repeated “Adventure Mode” label has been removed from section headings.
- The former Adventure tab is now **Trainer Records**, which contains the study log, statistics and existing trainer badges. Badge styling is intentionally unchanged.
- A persistent trainer identity chip shows the selected trainer and provides a Change control.
- Battle Stadium now presents both trainers, their portraits, HP bars, move choices, switch controls and party indicators.
- Each rival brings a three-Pokémon team. Victory rewards are granted after all three opponents are defeated.
- Battle opponents and Pokémon artwork are loaded from online sprite/API sources, so an internet connection is required. This is a lightweight fan-made battle system, not a full official Pokémon battle simulator.


## Latest usability and achievement refinements

- The Pokédex now has a prominent close control at the top of the panel as well as a full-width close control at the bottom.
- Species-list artwork falls back to the standard Pokémon sprite if official artwork fails to load.
- Trainer badges are presented as a readable badge case with earned/locked states and clear descriptions.
- Added study-focused achievements for session counts, long focus sessions, subject consistency, total study hours and streaks, alongside Pokédex, Poké Ball and battle achievements.
- After a battle ends, the move/switch panel is hidden and a clear result panel appears instead of leaving an empty command area.
- Existing saved progress and the existing badge milestone calculations remain based on the saved study history, caught Pokémon, inventory and battle-win count.


## Pokédex scanner, battle feedback and regional badge catalogue

- The Pokédex device now displays the selected Pokémon's name and Pokédex number on its left screen.
- Species lookup has an animated scanning state with a moving scan beam, scan lines, rotating loading indicator and pulsing blue lens.
- The device's hardware controls now work: scan again, move to the previous/next species, and jump to species information, stats, evolution family, field data and battle profile.
- Battle moves now trigger a visible lunge, opponent flinch and impact label.
- The trainer identity is displayed once in the trainer HUD; the duplicate header identity is hidden.
- Improved contrast for the Pokédex launch-card supporting text.
- Added a regional badge catalogue covering Kanto, Johto, Hoenn, Sinnoh, Unova, Kalos, Alola grand trials, Galar and Paldea, alongside the study achievement badge case. Regional insignias are shown as an unearned catalogue; actual Gym Leader challenge/reward progression still needs a dedicated Gym battle mode.
