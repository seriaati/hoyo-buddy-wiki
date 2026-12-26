---
title: "Release Notes"
---

Join our [Discord server](https://link.seria.moe/hb-dc) to get notified when new versions are released.

## v2026.12.26

### New Features

- Petit Planet is now open to everyone. Adding Petit Planet accounts no longer requires being a sponsor.
- (`/starmigo-market`) Add new command to view your Petit Planet crop prices and shop stock, browse other players' Greenmarket and shop posts, and compare crop prices between Hoyo Buddy users on your server. Share your Star Code to see which planets to sell your crops at.
- (`/settings`) Add Petit Planet settings for contributing market data (on by default, your name and UID are never shown) and sharing your Star Code (off by default).
- (`/reminders`) Add Petit Planet reminders for shop wishlist items in stock, crops reaching your target price, crops about to rotate, and days you haven't logged in to the game.
- (`/search`) Add a character enhancement toggle to the skills, traces, and eidolons of enhanced HSR characters. The enhanced version is shown by default.
- (`/profile hsr`) Add Ellen and Astra Yao card data.

### Improvements

- (`/mimo`) Automatically choose your Genshin account for each Traveling Mimo season, so auto tasks keep working without setting it up on HoYoLAB. If you have accounts in more than one region, choose one in the Traveling Mimo settings of `/settings`.
- The settings buttons in `/accounts`, `/check-in`, and `/mimo` now open the settings menu directly, and `/check-in` and `/mimo` have a new button for notification settings.
- (`/redeem`, `/gacha-log import`) Add a settings button for accounts that support auto code redemption or auto gacha log import.
- (`/notes`) The reminders button now opens the full reminders menu, where you can switch accounts and reminder types.
- (`/notes`) Remove the `user` option.

### Bug Fixes

- (`/gacha-log view`) Fix featured Genshin weapons with an apostrophe in their name, such as Wolf's Gravestone, counting as a lost 75/25.
- (`/gacha-log view`) Hide the 50/50 result for Chronicled Wish, as it can't be determined from the gacha log.
- (`/mimo`) Fix sponsors' auto buy sometimes missing the moment items restock.
- (`/mimo`) Fix an auto buy error when the event ends.
- (`/challenge`) Fix more errors when viewing older challenge history.
- (`/settings`) Fix an error in the auto accompany character selector when a page has only a few characters.
- Fix an error when using buttons on an older message of a menu that has since changed. It now tells you to run the command again.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.20.0...v2026.12.26) on GitHub.

## v1.20.0

### New Features

- Add Petit Planet support with `/check-in`, `/stats`, `/web-events`, `/redeem`, and auto code redemption. Adding Petit Planet accounts is sponsor-only for now.
- (`/sponsor`) Add early access to newly supported games as a sponsor perk.
- (`/challenge zzz`) Add Annihilation Simulacrum and Enigma of the Labyrinth cards.
- (`/profile zzz`) Add Sunbringer, Kafka, and Robin card data, plus their skin and M6 card data.
- (`/profile zzz`) Add animated character art for Sunbringer, Kafka, Robin, Claret, Roxy, Severian, and Phoenix.

### Improvements

- Menus now keep working after the bot restarts. Menus that are no longer active tell you to run the command again.
- (`/settings`) Rework the Traveling Mimo settings: auto buy can now target all currency items or only the most expensive one, auto prize draw can be set to only use points auto buy won't need (sponsors), and the minimum points to keep now applies to auto buy too.
- (`/settings`) Show the auto buy sniping sponsor perk in the Traveling Mimo settings.
- (`/accounts`) Show the account limit and sponsor perks when a non-sponsor at the limit tries to add an account, with a button to log in again to refresh existing accounts.
- (`/characters`) Show the current number on the characters per page button.
- (`/build zzz`) Switching build sections now updates the same message instead of sending a new one.
- (`/challenge genshin`) Soften the Stygian Onslaught light theme.
- Auto code redemption no longer DMs you about codes that are locked to another region.
- Auto tasks are no longer disabled when HoYoLAB returns a temporary network error; they're retried instead.

### Bug Fixes

- (`/profile zzz`) Fix errors when showing Sunbringer, and fix Sunbringer's crit rate.
- (`/profile zzz`) Fix an error for players without a profile picture set.
- (`/profile zzz`) Fix agent names sometimes showing as internal IDs (like `Avatar_...`).
- (`/stats`) Fix the command not opening on the selected account.
- (`/challenge`) Fix the Show UID toggle always starting off.
- (`/search`) Fix weapon, TCG card, book, and light cone results losing their buttons and menus after interacting with them.
- (`/search`) Fix the HSR character skill level cap being lowered after entering a lower level.
- (`/accounts`) Fix the account menu showing old nicknames after editing one.
- (`/mimo`) Disable the lottery draw button after your last draw.
- Fix the next page button going past the last page.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.19.0...v1.20.0) on GitHub.

## v1.19.0

### New Features

- (`/diary`) Add Honkai: Star Rail support.
- (`/diary`) Keep the months you've viewed so they stay selectable after HoYoLAB stops providing them (it only keeps the last 3 months).
- (`/accompany`) Add an overview of all characters where you can add or remove auto accompany characters. It opens by default when no character is chosen.
- (`/accompany`) Add a Read articles button to earn accompany points from the daily reading task. Sponsors' auto accompany now reads articles automatically.
- (`/profile hsr`) Show Affinitive Eidolons on build and team cards.
- (`/profile hsr`) Add Aeon ★ Aha card data.
- (`/accounts`) Add an option to resend the verification email when logging in with email and password.

### Improvements

- (`/diary`) Show your average income per day, and compare months by daily income so the current month is compared fairly.
- (`/notes`) Show reserved Trailblaze Power in the stamina overview.
- (`/accompany`) Add a hint that auto accompany characters can also be chosen from a list in `/settings`.

### Bug Fixes

- (`/accounts`) Fix the verification email not arriving after completing the captcha when logging in with email and password.
- (`/profile`) Fix errors when showing newly released characters and light cones whose data isn't available yet, and tidy HSR cards drawn with missing data.
- Fix symbols like the ★ in Aeon ★ Aha's name showing as boxes on cards in some languages.
- (`/gacha-log view`) Fix a standard character pulled on the Genshin character banner counting as a 50/50 win when a Chronicled Wish featured them.
- (`/gacha-log view`) Fix the HSR summary card art being stretched.
- (`/build genshin`) Fix an error for characters without builds yet instead of showing the not found message.
- (`/challenge`) Fix an error when viewing older challenge history.
- (`/challenge`) Fix an error when pressing the buff button after switching to a challenge without data.
- (`/lb akasha`) Fix an error when changing pages from an empty page.
- (`/settings`) Fix an error when opening Traveling Mimo settings with an account from an unsupported game selected.
- (`/sponsor`) Add Primogems to the Traveling Mimo perk description.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.18.0...v1.19.0) on GitHub.

## v1.18.0

### New Features

- (`/diary`) Add new command to view your monthly currency income for Genshin and ZZZ.
- (`/gacha-log view`) Add a summary card showing your latest 5-star with its art, pull count, and 50/50 result, plus previous 5-stars, pity, stats, and global ranks.
- (`/notes`) Show a stamina overview of all your accounts when you have more than one and don't pick an account.
- (`/characters zzz`) Add a Bangboo button to view your Bangboo card.
- (`/profile`) Add substat roll tracks to Genshin and HSR build and team cards, and replace ZZZ's roll lines with the same roll tracks.
- (`/profile`) Add an optional substat breakdown under build cards, showing each substat's total across all gear and how many times it was rolled.
- (`/profile`) Add animated build cards for Genshin Template 2 and ZZZ Templates 3 and 4.
- (`/profile`) Add animated team cards for sponsors, toggled in the new team card settings section of `/card-settings`.
- (`/card-settings`) Sponsors can now upload GIFs, animated WEBPs, and MP4s as animated character art for build and team cards, with zoom and position controls.
- (`/settings`) Add a Show UID setting that shows your full UID in command results, including when others view your accounts. When off, part of it is hidden. It can also be toggled from `/profile` and `/challenge`.
- (`/profile`) Show your UID on Hoyo Buddy build cards when Show UID is on.
- (`/challenge genshin`) Show your UID on Spiral Abyss and Imaginarium Theater cards.
- (`/accompany`) Sponsors can now auto accompany up to 10 characters per account.
- (`/reminders`) Add a ZZZ Suibian Temple reminder that notifies you when auto-manage has ended, or when Adventure, Craft, or Sales is idle in manual mode.
- (`/reminders`) Add a reminder before the daily reset for Traveling Mimo tasks that can't be auto-finished.
- (`/mimo`) Sponsors' auto Traveling Mimo tasks and purchases now run every hour (free: every 4-5 hours), and auto buy grabs Stellar Jades, Polychrome, and Primogems the moment they restock.
- (`/settings`) Add a sponsor-only setting that makes auto draw save points for currency items when auto buy is on.
- (`/redeem`) Add Tears of Themis support.

### Improvements

- (`/sponsor`) Rename `/supporter` to `/sponsor`, and list the new animated art and Traveling Mimo perks and how to become a sponsor.
- Show a button to view sponsor perks when a non-sponsor tries to use a sponsor perk.
- (`/card-settings`) Upload custom images directly in the add image modal. The `/upload` command has been removed.
- (`/profile`) Move the substat rolls toggle from per-character card settings to the profile view, next to Show UID, applying to all characters and games. Previous per-character choices are reset.
- (`/challenge genshin`) Redesign the Stygian Onslaught card and add a light theme.
- (`/profile zzz`) Center agents in team card images.
- (`/notes`) Paginate the account switcher.
- (`/gacha-log view`) Show Miliastra Wonderland item names in your language and with icons in the web app.
- (`/about`) List team members, contributors, sponsors, and guide writers, rename the Changelog button to Release Notes, and always respond privately.
- Remove the `/changelog` command.

### Bug Fixes

- (`/profile`) Fix the static image showing through behind animated cards.
- (`/profile`) Fix some animated cards, such as Yuzuha's, falling back to a static card because they were too large.
- (`/profile zzz`) Use the default outfit when the selected outfit has no card data, and select Default in the outfit selector when the current outfit isn't listed.
- (`/profile zzz`) Fix default disc substat highlights not matching the agent's stats.
- (`/profile genshin`) Fix artifact and weapon names sometimes showing as numbers.
- (`/challenge hsr`) Fix Starward Pure Fiction cards failing to draw and showing the mode label in stage names.
- (`/gacha-log view`) Fix the Genshin weapon banner win rate being labeled 50/50 instead of 75/25.
- (`/mimo`) Fix auto buy skipping Primogems and stopping at items that can't be bought.
- (`/notes`) Fix Honkai Impact 3rd notes failing to load.
- (`/notes`) Fix private accounts being shown when viewing another user's notes.
- (`/characters`) Fix an error when changing pages while the filter panel is open.
- (`/build genshin`) Fix an error when a character has builds with identical titles.
- (`/settings`) Fix an error when opening accompany settings with a Miyoushe account selected.
- Fix some documentation links leading to missing pages.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.17.0...v1.18.0) on GitHub.

## v1.17.0

### New Features

- (`/supporter`) Add new command to view sponsor perks and your sponsor status.
- (`/reminders`) Add new command to manage all reminders in one place: real-time notes, farm, and web event reminders.
- (`/profile`) Add animated build cards for sponsors: ZZZ Template 1, HSR Templates 1 and 2, and Genshin Template 1 (using the animated Genius Invokation TCG card art).
- (`/profile`) Add a character skin selector on templates that draw the character in their outfit.
- (`/card-settings`) Add an animated image toggle per character, on by default.
- (`/card-settings`) Add a bulk settings section to apply the current character's template, dark theme, and animated image options to all characters.
- (`/settings`) Add auto gacha log import for sponsors, importing new Genshin and ZZZ gacha logs every 6 hours. Success notifications are off by default.
- (`/exploration`) Add Nod-Krai, Snezhnaya, Windrest Peak, and Temple of Space, including settlement levels.
- (`/profile zzz`) Add Phoenix and Severian card data.

### Improvements

- Non-sponsors can now have up to 6 accounts, 5 custom images per character, and generate 5 AI images per day (resets at 00:00 UTC+8). Existing accounts and images are kept.
- (`/settings`) Move real-time notes reminders to `/reminders`.
- (`/notes`) Replace the Settings button with a Reminders button that opens the account's notes reminders.
- (`/profile zzz`) Highlight both flat and % HP/ATK/DEF substats on discs when either is selected.
- Display image commands like `/profile`, `/notes`, `/challenge`, `/characters`, and `/exploration` in Discord's new Components V2 layout.
- Export generated images as WEBP instead of PNG.

### Bug Fixes

- (`/profile`) Fix redrawn cards sometimes showing the previous image.
- (`/profile hsr`) Fix light cone and character icons failing to load.
- (`/accounts`) Fix resending the mobile verification code for Miyoushe accounts.
- (`/settings`) Fix the no-account error listing the wrong games.
- Fix real-time notes reminders sometimes stopping until the bot restarts.
- Fix auto task DM notifications sometimes being delivered hours late.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.24...v1.17.0) on GitHub.

## v1.16.24

### New Features

- (`/lunar-arcana`) Add new command to view your Imaginarium Theater Lunar Arcana card collection, with duplicate counts and a per-card browse view. Not available for Miyoushe accounts.
- (`/gacha-log import`) Add one-click import for Genshin HoYoLAB accounts, no URL needed.
- (`/farm`) Add Snezhnaya.
- (`/profile zzz`) Add ZZZ 3.2 character card data.
- (`/profile zzz`) Add support for the Armorer specialty, including Laceration DMG on Armorer build cards.
- (`/characters zzz`) Add Armorer to the specialty filter.
- (`/profile hsr`) Add Pearl card data.

### Improvements

- (`/farm`) Replace the city buttons with a select menu.

### Bug Fixes

- (`/gacha-log import`) Fix ZZZ records imported from UIGF files without rarity data being saved with an invalid rarity.
- (`/profile zzz`) Fix agent images sometimes missing for newly released agents.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.23...v1.16.24) on GitHub.

## v1.16.23

### New Features

- (`/search hsr`) Add Enemy category.
- (`/challenge hsr`) Add Starward mode to Memory of Chaos, Pure Fiction, and Apocalyptic Shadow cards.
- (`/challenge zzz`) Add Hard mode to the Deadly Assault card.
- (`/gacha-log import`) Add one-click import for ZZZ HoYoLAB accounts, no URL needed.
- (`/mimo`) Add point history view.
- (`/accounts`) Show the status and last run time of each auto task for the selected account.
- (`/profile zzz`) Add Sigrid card data.

### Improvements

- (`/search`) Split into `/search genshin` and `/search hsr` subcommands, mirroring `/profile`.
- (`/gacha-log import`) Only fetch new records instead of the full history on every import.
- (`/gacha-log view`) Automatically keep standard banner item lists up to date, so 50/50 win rate stats stay accurate when limited items join the standard pool.
- (`/challenge hsr`) Show the Starward team even when the Starward stage wasn't cleared.
- (`/challenge genshin stygian`) Restore enemy weakness and strength info.
- (`/accompany`) Show the auto accompany toggle in the character view.
- (`/notes`) Remove the HSR expedition column and reminder, as expeditions no longer exist in HSR.
- Stop delivering queued auto task DM notifications after their setting has been turned off, and show the time of the action on each notification.
- Combine up to 10 auto task notifications into a single DM and drop successful ones older than 12 hours.

### Bug Fixes

- (`/gacha-log view`) Fix ZZZ S-ranks pulled during their own rate-up banner being counted as 50/50 losses.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.22...v1.16.23) on GitHub.

## v1.16.22

### New Features

- (`/accompany`) Add new command to view HoYoLAB accompany characters, set yours, and enable auto check-in.
- (`/settings`) Add new settings related to auto accompany check-in feature.
- (`/profile genshin`) Add Enka style cards for Genshin Impact.
- (`/profile hsr`) Add new HSR character card data, including Himeko SP.
- (`/profile zzz`) Add ZZZ 3.1 character card data.
- (`/profile zzz`) Add support for the Lumiflux element.
- (`/card-settings`) Enable the substat roll display toggle for Enka style cards in Genshin and HSR.

### Improvements

- (`/card-settings`) Redesign image settings and merge them into card settings; the standalone image settings button in `/profile` is removed.
- (`/card-settings`) Allow custom image settings on all templates, with a warning when the selected template doesn't support them.
- (`/card-settings`) Show official art previews based on the actual card art.
- (`/card-settings`) Remove Pixiv support for custom images, as the service it relied on no longer works.
- (`/profile genshin`) Remove the hattvr template; existing settings are migrated to the Enka style template.
- Improve character autocomplete speed and reliability for Genshin and HSR commands.

### Bug Fixes

- (`/profile`) Fix Traveler pre-selection when passed as a parameter.
- (`/profile zzz`) Fix error for W-Engines without a sub-stat.
- (`/profile zzz`) Fix wrong Velina skin ID.
- (`/card-settings`) Fix crash caused by character ID collisions between games.
- (`/card-settings`) Fix image selector not opening on the current image's page.
- (`/characters zzz`) Fix crash when there are more than 25 faction filter options.
- (`/characters genshin`) Fix error when submitting an empty filter selection.
- (`/challenge`) Show history when the current phase has no data.
- (`/challenge genshin`) Fix the Spiral Abyss damage info section disappearing when some ranks have no data.
- (`/events`) Fix error when an event reward has an unknown rarity.
- (`/search`) Fix autocomplete error for beta items.
- Fix documentation links opening in the wrong language.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.21...v1.16.22) on GitHub.

## v1.16.21

### New Features

- (`/profile hsr`) Add HSR 4.3 character card data.
- (`/profile zzz`) Add ZZZ 3.0 character card data.
- (`/profile`) Add Enka style cards for HSR and ZZZ.
- (`/profile zzz`) Add support for the Wind element.
- (`/characters zzz`) Show W-engine and skill levels.

### Improvements

- (`/profile`) Speed up card rendering by caching resized images.
- (`/characters`) Cache rendered pages for faster navigation.
- (`/events`) Show a clear unsupported-feature message for games without an event calendar.
- (`/notes`) Show reminder text in mobile push notifications.

### Bug Fixes

- (`/challenge hsr`) Handle incomplete floor data in Apocalyptic Shadow, Memory of Chaos, and Pure Fiction without erroring.
- (`/profile`) Fix Genshin Impact damage bonus stat incorrectly defaulting to Anemo.
- (`/profile`) Fix Genshin Impact card errors caused by missing stats and costume art data.
- (`/profile zzz`) Fix image positions for ZZZ 3.0 template 2 characters.
- (`/card-settings`) Fix validation error when configuring the Genshin Traveler.
- (`/search`) Fix error when opening the Quotes or Stories pages for characters with no data.
- (`/redeem`) Improve handling of code redemption errors.
- Fix disabling notifications not taking effect, which could cause unwanted auto-redeem DMs.
- Fall back to your Discord client language when no language is set in settings.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.20...v1.16.21) on GitHub.

## v1.16.20

### New Features

- (`/profile zzz`) Add ZZZ 2.8 character card data.
- (`/profile zzz`) Add Miyabi skin card data.

### Improvements

- (`/profile hsr`) Improve stat display logic in build cards, including Elation damage boost stats.

### Bug Fixes

- (`/profile zzz`) Fix new ZZZ characters missing Mindscape images.
- (`/profile`) Preserve the order of characters passed as parameters.
- (`/gacha-log`) Show a placeholder image for missing gacha item icons.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.19...v1.16.20) on GitHub.

## v1.16.19

### New Features

- (`/challenge hsr anomaly`) Now fetches the 3 most recent runs.
- (`/mimo`) Add support for completing Genshin video tasks.
- (`/notes`) Add ZZZ Cloud Global option to open game buttons.
- (`/profile hsr`) Show Trailblazer's path instead of element.

### Improvements

- (`/profile`) Add support for new HSR characters and Elation Trailblazers.
- (`/challenge zzz shiyu`) Hide clear time text in newer card layouts.

### Bug Fixes

- (`/challenge hsr anomaly`) Fix icon position for empty character blocks.
- (`/profile zzz`) Fix bad image positions or missing skin images for Aria and Nangong Yu.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.18...v1.16.19) on GitHub.

## v1.16.18

### New Features

- (`/profile`) Add support for new ZZZ 2.7 and HSR 4.1 characters.

### Bug Fixes

- (`/characters zzz`) Fix performance issue when there are many characters.
- (`/events hsr`) Fix Anomaly Arbitration showing wrong name in dropdown.
- (`/card-settings`) Fix invalid query error for ZZZ.
- (`/notes`) Fix error when switching accounts in the UI.
- (`/search`) Fix error when searching books in HSR.
- (`/profile zzz`) Fix Aria's image appearing incorrectly in team cards.
- (`/profile zzz`) Fix Pan Yinhu skin missing card data.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.17...v1.16.18) on GitHub.

## v1.16.17a

### Improvements

- Update to "Did you know" tip message - April 1st, 2026

## v1.16.17

### New Features

- (`/profile hsr`) Add support for new characters in HSR 4.0, including the new Elation path.
- (`/challenge zzz shiyu`) Add support for Shiyu Defense v2.
- (`/profile zzz`) Add card data for ZZZ 2.6 characters.

### Bug Fixes

- (`/challenge zzz shiyu`) Fix card rendering issues and handle errors when fetching Shiyu Defense data.
- (`/characters hsr`) Fix filter breaking when path character counts are missing.
- (`/events zzz`) Fix weapon object parsing.
- (`/profile hsr`) Fix rank percentage formatting for top-ranked builds.
- (`/notes`) Fix missing stamina reminder interval for Honkai Impact 3rd.
- Fix localization newline issues in zh-CN and other languages.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.16...v1.16.17) on GitHub.

## v1.16.16

### New Features

- (`/profile zzz`) Add ZZZ 2.5 character card data, including Jane Doe's skin.
- (`/profile hsr`) Add initial support for the Elation path type.
- (`/gacha-log`) Add support for new ZZZ banner types (official import only).
- (`/build zzz`) Show guide author and last updated date in the overview.

### Improvements

- (`/build zzz`) Improved spacing and readability of guide sections.

### Bug Fixes

- (`/gacha-log upload`) Fix UIGF v4.1 import not working.
- (`/notes`) Allow setting reminder notify time to 0 hours before.
- (`/mimo`) Disable auto draw for Genshin Traveling Mimo.
- (`/mimo`) Handle -510001 error when fetching Genshin Mimo tasks.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.15...v1.16.16) on GitHub.

## v1.16.15

### New Features

- (`/build zzz`) Added a command for showing character builds for ZZZ.
- (`/profile hsr`) Added The Dahlia card data.
- (`/mimo`) Re-enabled Genshin Impact support for Traveling Mimo.
- (`/mimo`) Added support for new Genshin Impact Traveling Mimo task types.
- Improved font detection to better handle Arabic and other non-Latin scripts.

### Improvements

- (`/profile hsr`) Improved The Dahlia's card color.
- Implemented zero-downtime updates - the bot will no longer go offline during code updates.

### Bug Fixes

- (`/profile genshin`) Fixed KeyError when converting HoYoLAB Genshin Impact characters.
- (`/gacha-log view`) Fixed missing item icons for HSR and ZZZ gacha logs.
- (`/gacha-log view`) Fixed UI issues on small screen devices.
- Fixed toggle switches not properly returning `False` for disabled options.
- Fixed several internal deployment and scheduling issues.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.14...v1.16.15) on GitHub.

## v1.16.14

### New Features

- (`/profile`) Add support for new ZZZ characters.
- (`/exploration`) Add new regions.
- (`/events`) Add support for ZZZ.

### Improvements

- (`/characters`) Sort characters by level by default.
- (`/characters`) Add subtle glow of character rarities to card backgrounds.
- (`/about`) Use Discord protocol URLs for users links.
- Add fake settings buttons to guide users to use `/settings`.

### Bug Fixes

- (`/challenge genshin`) Fix text overflow for Stygian Onslaught and Imaginarium Theater cards.
- (`/challenge genshin theater`) Fix Arcana Challenges not showing up when language is Vietnamese.
- (`/challenge hsr anomaly`) Fix text overflow in season name.
- (`/settings`) Fix not being able to select accounts for Traveling Mimo settings.
- (`/settings`) Fix TOT accounts being able to access reminder settings.
- (`/profile hsr`) Fix trace positions in build cards.
- (`/profile hsr`) Fix missing stat icons for certain characters.
- (`/search`, `/profile zzz`) Fix missing characters like Ellen, Soldier 11 in autocomplete.
- (`/settings`) Fix wrong setting being changed when clicking on redeem notification toggles.
- (`/profile zzz`) Fix Rina's image not aligned to the center in team cards.
- Change UID masking character from '*' to 'x' to avoid markdown issues.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.13...v1.16.14) on GitHub.

## v1.16.13

### New Features

- (`/profile`) Add support for new HSR and ZZZ characters.
- (`/challenge genshin theater`) Add support for Arcana Challenges.
- (`/profile hsr`) Add light cone stats for HoYoLAB/Miyoushe characters.
- (`/challenge hsr anomaly`) Add support for Anomaly Arbitration.
- (`/profile genshin`) Add support for Manekin and Manekina.
- (`/gacha-log`) Add support for Miliastra Wonderland.
- (`/settings`) Revamped settings command UI.

### Improvements

- (`/gacha-log view`) Improve performance of gacha log viewer.
- Improve performance of auto check-in, auto redeem, and auto Traveling Mimo tasks.
- Improve overall performance of the bot.

### Bug Fixes

Too many to list, see the changelog below.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.12...v1.16.13) on GitHub.

## v1.16.12

Note: This version disables Traveling Mimo for Genshin Impact due to removal from HoYoLAB. The feature will be re-enabled once it is back.

### New Features

- (`/profile`) Add support for new HSR and ZZZ characters.
- (`/gacha-log import`) Use our [own script](https://github.com/studiobutter/gacha-stuff) for importing gacha logs.
- (`/challenge zzz shiyu`) Replace fastest clear time with total clear time.
- (`/challenge genshin stygian`) Add enemy weakness and strength info.
- Add support for Nod-Krai city.

### Improvements

- (`/profile`) Add more robust error handling for Enka Network API requests.
- (`/profile`) Add error handling for Enka Network build API requests.
- (`/profile`) Add error handling for third party card generation APIs.
- (`/accounts`) Handle Discord OAuth2 API errors.
- (`/notes`) Add descriptions for different inputs in the reminder settings modal.
- Due to a Discord bug, WEBP images can't be copied, so we now send infographics as PNGs instead.

### Bug Fixes

- (`/gacha-log view`) Fix Custom Celestial Invitation characters not being counted as 50/50 losses.
- (`/gacha-log view`) Fix wrong item rarity for some ZZZ items.
- (`/search`) Fix unreleased ZZZ characters sometimes shown in autocomplete.
- (`/challenge zzz shiyu`) Handle cases where there are no total clear time.
- (`/upload`) Fix image upload issues.
- (`/challenge genshin stygian`) Fix text overflow for some enemies.
- (`/challenge zzz assault`) Fix issues with accessing bangboo icons for past challenges.
- (`/gacha-log view`) Handle invalid banner type input.
- (`/challenge`) Fix issues with challenge phase dropdown when there are more than 25 phases.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.11...v1.16.12) on GitHub.

## v1.16.11

### New Features

- (`/search`) Add Ice Trailblazer.
- (`/accounts`) Add device identifier for email logins, so you can see Hoyo Buddy's device on Hoyoverse account center.

### Bug Fixes

- (`/profile zzz`) Update enka.py to match new API format.
- (`/profile`) Fix Enka results always returned in English.
- (`/exploration`) Fix tribe level text overflow.
- Fix translations issues with en-GB locale.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.10...v1.16.11) on GitHub.

## v1.16.10

### New Features

- (`/profile hsr`) Support new characters: Hysilens & Cerydra.
- (`/gacha-log upload`) Show error when account game and imported game are different.

### Improvements

- (`/gacha-log import`) Improve import performance.
- Cache frequently used data like settings and card settings to improve performance.
- Blur 5 digits of UID instead of 3.

### Bug Fixes

- (`/profile zzz`) Fix missing costume images for team cards.
- (`/profile zzz`) Fix missing data for Alice's summer costume.
- (`/profile zzz`) Fix error caused by costume data.
- (`/profile zzz`) Fix Enka Network builds not being shown sometimes.
- (`/search`) Fix unreleased content being shown in normal search autocomplete.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.9...v1.16.10) on GitHub.

## v1.16.9

### New Features

- (`/profile zzz`) Add support for Enka Network.
- (`/about`) Add more links to the command.
- Add `/changelog`, `/invite`, and `/help` commands.
- Add documentation support for Simplified Chinese and Spanish.
- Add [status page](https://status.seria.moe/?category=Hoyo%20Buddy) to check the bot's status.

### Improvements

- (`/settings`) This command now responds with ephemeral messages.

### Bug Fixes

- (`/accounts`) Fix account login issues.
- (`/gacha-log manage`) Fix wrong item rarity for ZZZ export.
- (`/gacha-log view`) Fix item name being "???" for HSR collaboration banner characters and light cones.
- (`/profile genshin`) Fix no player embed being shown when data source is HoYoLAB.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.8...v1.16.9) on GitHub.

## v1.16.8

### New Features

- (`/challenge zzz shiyu`) Add clear time.
- (`/challenge hsr`) Hide quick clears.
- (`/challenge hsr`) Add "Show UID" option.
- (`/gacha-log`) Support HSR collaboration banners.
- (`/profile zzz`) Add support for new characters: Alice and Yuzuha.
- (`/profile zzz`) Add support for agent outfits.
- The bot won't be offline during code updates now.

### Improvements

- (`/profile hsr`) Improve text position for template 2.
- (`/events`) Improve color contrast in light mode.
- (`/gacha-log view`) Change web app link when banner type is changed.
- (`/search`) HSR character story is now shown in a clearer way.
- Improve image generation performance with better caching.
- Save images as webp instead of png to reduce file size.

### Bug Fixes

- (`/redeem`) Fix lowercase codes not counting as redeemed.
- (`/characters genshin`) Fix text position issues.
- (`/characters genshin`) Fix images of some characters being in different styles.
- (`/profile hsr`) Fix font issues in light cone names in template 2.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.7...v1.16.8) on GitHub.

## v1.16.7

### New Features

- Add Arabic support.
- (`/challenge genshin`) Add Stygian Onslaught card generation.
- (`/profile zzz`) Add acronym for "Automatic Adrenaline Accumulation" for template 4.

### Improvements

- (`/accounts`) Show a page while fetching accounts.
- (`/accounts`) Update APK file URL for Miyoushe logins.
- (`/accounts`) Add input field for aaid when adding Miyoushe accounts.
- Faster image generation by utilizing multiple CPU cores.
- More precise text positions in images.

### Bug Fixes

- (`/profile zzz`) Fix Yixuan's image position in template 1.
- (`/profile zzz`) Fix PEN stat not being translated in template 4.
- (`/search`) Disable spiral abyss category.
- (`/search`) Fix no autocomplete choices for drive disc category.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.6...v1.16.7) on GitHub.

## v1.16.6

### New Features

- (`/profile zzz`) Add ZZZ 2.0 new characters card data.
- (`/profile zzz`) Add support for Rupture agents and Sheer Force stat.
- (`/gacha-log import`) Handle authkey exceptions.
- Add anniversary dismissible.

### Improvements

- (`/profile zzz`) Remove spaces in background agent names.

### Bug Fixes

- (`/characters genshin`) Handle no-element characters.
- (`/challenge genshin theater`) Handle invalid character IDs.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.5...v1.16.6) on GitHub.

## v1.16.5

### New Features

- (`/profile hsr`) Add v3.3 new characters card data.
- (`/profile hsr`) Add support for Remembrance path characters to use StarRailCard templates.
- (`/profile`) Handle Enka Network API request timeout error.
- (`/search`) Enable unreleased content category.

### Bug Fixes

- (`/redeem`) Remove 'user' parameter from the command.
- (`/mimo`) Remove UID blur in auto mimo task embeds.
- (`/upload`) Handle image files that are too large.
- (`/search`) Fix incorrect calculation formula for character & light cone stats.
- (`/accounts`) Fix 'next page' option not working when user has more than 25 accounts.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.4...v1.16.5) on GitHub.

## v1.16.4

### New Features

- (`/profile genshin`) Support no element traveler.
- Add Hindi fonts.

### Improvements

- (`/profile`) Removed character data cache
- Added constraints to gacha-log filters.

### Bug Fixes

- (`/events`) Fixed not finding banner announcements
- (`/challenge genshin theater`) Fixed Imaginarium Theater data not showing.
- (`/profile`) Fixed compatibility issues with Enka Network builds.
- (`/mimo`) Fixed Miyoushe users being able to access the command.
- (`/notes`) Ignore game maintenance errors when doing real-time notes check.
- (`/lb view`) Removed Honkai Impact 3rd achievement leaderboard.
- (`/farm reminder`) Fixed item names being "..."

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.3...v1.16.4) on GitHub.

## v1.16.3

### New Features

- (`/profile zzz`) Added Vivian & Hugo's card data.
- Added Portuguese (Brazil) translation.
- Added Japanese translation.

### Improvements

- (`/profile zzz`) Adjusted the image positions of some characters.
- (`/profile zzz`) Improved image layers for card templates.

### Bug Fixes

- (`/notes`) Fixed parametric transformer notifier not working.
- (`/gacha-log upload`) Fixed wrong item rarity for some ZZZ import methods.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.2...v1.16.3) on GitHub.

## v1.16.2

### New Features

- (`/profile hsr`) Added Castorice & Anaxa's card data.

### Bug Fixes

- (`/profile zzz`) Fixed Pulchra's image position in card template 2.
- (`/build genshin`) Fixed artifact position emojis not being shown properly for user apps.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.1...v1.16.2) on GitHub.

## v1.16.1

### New Features

- (`/gacha-log upload`) Added support for importing from [Starward](https://github.com/Scighost/Starward) for ZZZ.
- (`/redeem`) Added notification settings.
- (`/accounts`) Added instructions for gettings aaid for adding Miyoushe accounts.
- Added "Hide UI" button for commands that have many buttons.

### Improvements

- (`/search`) Removed "unreleased content" category, see [this message](https://discord.com/channels/1000727526194298910/1042428379120545873/1346411349999357973) for why.
- (`/characters`) Allow selecting nothing for the filters.
- Increased performance for auto tasks.

### Bug Fixes

Various bug fixes, see the changelog below for more details.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.16.0...v1.16.1) on GitHub.

## v1.16.0

### New Features

- (`/profile`) Added template previews in card settings.
- (`/profile`) Show custom image availability in card template dropdown.
- (`/notes`) Increased trailblaze power limit to 300.
- (`/notes`) Added open game buttons.
- (`/search zzz`) Added core skill level dropdown.
- (`/gacha-log import`) Compare UID of incoming logs with the UID of the account being imported to.
- Automatically set new user's language based on their Discord client's language.

### Improvements

- (`/redeem`) Improved UX by fixing no response when redeeming a redeemed code.
- (`/gacha-log`) Made account parameter required to avoid confusion.
- Show better error messages for "Missing Permissions" and "Message Blocked by AutoMod" errors.
- Simplified texts shown in account set up process.

### Bug Fixes

Various bug fixes and improvements.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.7...v1.16.0) on GitHub.

## v1.15.7

### New Features

- (`/web-events`) Added a new command to view on-going web events and set notifier to remind you when there is a new event.
- (`/notes`) Added bounty commission and Ridu weekly points notifiers for ZZZ.
- (`/about`) Added changelog button.

### Improvements

- (`/gacha-log view`) Improved gacha log page performance by fixing cache issues.
- (`/about`) Removed latest git changes.
- (`/mimo`) Sort Traveling Mimo shop items from most expensive to least expensive when auto buying.
- Improves localization for other languages.
  
### Bug Fixes

- (`/characters genshin`) Fixed KeyError caused by no-element travelers.
- (`/characters genshin`) Fixed incorrect talent level for Kamisato Ayaka.
- (`/stats`) Fixed "Record card not found for ..." error for ZZZ.
- (`/build genshin`) Fixed "No block lists to draw" error.
- (`/gacha-log view`) Fixed incorrect 50/50 win rate.
- (`/gacha-log view`) Fixed 422 validation error on web app.
- (`/gacha-log view`) Handle invalid size input.
- (`/gacha-log import`) Handle invalid banner types when importing gacha logs.
- (`/gacha-log import`) Fixed UIGF import.
- (`/mimo`) Confirm task finish status before sending notifications.
- (`/mimo`) Added sleep intervals between task completions to avoid being rate limited.
- (`/mimo`) Remove HTML tags from task names.
- (`/mimo`) Fixed error after buying an item.
- (`/profile`) Fixed card settings from different games being mixed up.
- (`/profile genshin`) Fixed extra talents being shown in team cards.
- (`/profile genshin`) Fixed validation error with Mavuika.
- (`/search`) Fixed W-engine refinement selector not updating selected value.
- (`/notes`) Fixed validation error for Honkai Impact 3rd.
- (`/challenge zzz assault`) Fixed buff icons not being shown.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.6...v1.15.7) on GitHub.

## v1.15.6

### New Features

- (`/mimo`) Added support for Genshin's Traveling Mimo (event has already ended by the time of writing).
- (`/mimo`) Added auto prize draw feature.
- (`/challenge zzz`) Added support for the Deadly Assault game mode.
- (`/profile hsr`) Added template 2.
- (`/notes`) Added bounty commission and Ridu weekly points information for ZZZ.

### Improvements

- (`/check-in`) Reduce duplicate check-in API requests.

### Bug Fixes

- (`/mimo`) Fixed notifications being sent when no tasks are completed and no points are claimed.
- (`/mimo`) Fixed how valuable items are being determined.
- (`/mimo`) Handle -510001 error.
- (`/mimo`) Fixed an issue where valuable items are being counted as decorations for HSR.
- (`/mimo`) Disable lottery draw button when the limit is reached.
- (`/challenge zzz`) Fixed wrong bangboo icons in cards.
- (`/events`) Fixed wrong Spiral Abyss progress.
- (`/gacha-log view`) Fixed wrong number of pulls from last rarity.
- Fixed static image folder creation logic.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.5...v1.15.6) on GitHub.

## v1.15.5

### New Features

- (`/mimo`) Automatically finish tasks that require commenting on a post.
- (`/mimo`) Automatically finish tasks that require following a topic.
- (`/mimo`) Added lottery feature.
- (`/mimo`) Added notification settings.
- (`/profile zzz`) Added an image setting to use Mindscape 3 arts for build cards.
- (`/profile zzz`) Added Harumasa and Miyabi card data.
- (`/search`) Hide "unreleased content" category in certain guilds.

### Improvements

- (`/mimo`) Show task progress for certain tasks.
- (`/mimo`) Show names of completed tasks in the notification.
- (`/mimo`) Improved performance of auto tasks.
- (`/challenge zzz shiyu`) Updated card layout.
- (`/challenge zzz shiyu`) Avoid fetching agent data twice.
- Show Discord server invite link in error embed footers.
- Unset item loading state upon error.
- Added on/off labels to toggle buttons.
- Improved proxy API request logic.
- Improved auto tasks error handling logic.

### Bug Fixes

- (`/mimo`) Added a sleep interval after redeeming a mimo reward gift code.
- (`/mimo`) Fixed tasks missing in task list.
- (`/mimo`) Fixed comment tasks not being completed.
- (`/mimo`) Fixed notifications being sent when no tasks are completed.
- (`/mimo`) Only show HoYoLAB accounts in the account autocomplete.
- (`/mimo`) Fixed `QuerySetError` in auto tasks.
- (`/mimo`) Fixed post comments not being deleted.
- (`/mimo`) Handle cases where Traveling Mimo is not available for a game.
- (`/profile zzz`) Fixed substat highlights not being added to the card.
- (`/profile zzz`) Fixed agents being identified as cached when they are not.
- (`/characters zzz`) Fixed wrong total agent count.
- (`/gacha-log upload`) Fixed issues with zzz.rng.moe imports.
- (`/redeem`) Fixed Miyoushe accounts being shown in account autocomplete.
- (`/build genshin`) Handle missing usage rates for some characters.
- (`/events`) Fixed future HSR warps not being shown as "not available yet".
- Adapt to new ZenlessData keys.
- Fixed issues with Hakushin API.
- Capture general exceptions in `dm_user` method.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.4...v1.15.5) on GitHub.

## v1.15.4

### New Features

- (`/build genshin`) Show information about the synergies of a character.
- (`/mimo`) Added a new command to manage Traveling Mimo.

### Improvements

- (`/build genshin`) Improved the card designs.
- (`/notes`) Use the event calendar API to check for planar fissure events.

### Bug Fixes

- (`/build genshin`) Fixed some UI issues.
- (`/events`) Fixed some issues causing the command to be inaccessible.
- (`/gacha-log upload`) Fixed `ValidationError` with UIGF data.
- (`/gacha-log upload`) Fixed `KeyError` with UIGF versions older than 3.0.
- (`/search`) Fixed duplicated autocomplete choices.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.3...v1.15.4) on GitHub.

## v1.15.3

Bad code in the previous versions caused some users to see the "too many requests" error while logging in, please see
[this article](/en/too-many-requests/) for more information.

### New Features

- (`/profile zzz`) Added a selector to select substats that you want to highlight.
- (`/profile hsr`) Added Fugue and Sunday card data.

### Improvements

- (`/redeem`) Mask redeem code links with the code itself.
- (`/challenge genshin theater`, `/challenge genshin abyss`) Show traveler's element in the cards.
- (`/accounts`) Show custom error message for "Too many requests" error.

### Bug Fixes

- Fixed an issue where commands are not being translated to other languages.
- Fixed an issue where timed out modals are not being closed properly.
- Fixed API retry logic and error handling logic.
- Fixed `ValueError` in some commands.
- Fixed modal timeout time being too short.
- Handle `KeyError` in web server redirect endpoint.
- (`/profile`) Handle `EnkaAPIError` when fetching data from Enka Network API.
- (`/profile`) Handle Enka Network API gateway timeout errors gracefully.
- (`/profile`) Fixed `BadRequestError` when generating AI images.
- (`/upload`) Fixed `BadRequestError` when uploading images.

### Changelog

See the [full list of changes](https://github.com/seriaati/hoyo-buddy/compare/v1.15.2...v1.15.3) on GitHub.

## v1.15.2 and below

Previous release notes were written in the #updates channel in our [Discord server](https://link.seria.moe/hb-dc).
