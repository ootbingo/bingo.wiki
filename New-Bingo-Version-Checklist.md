# Checklist upgrading to new bingo version

### Convert to goal list

* Make a copy of the Bingo sheet, add ` (archive)` to the name.
* Protect the archive sheet against editing:
    * `Data > Protected sheets and ranges >  Add a sheet or range > Sheet`
    * Select `Bingo Sheet`
    * Select `Show a warning when editing this range`. This does not prevent editing altogether, but shows a warning
      when someone tries to.
* Rename the original sheet to new version name (e.g. `Bingo sheet v10.3`).
* Take the **id** and **gid** of the original sheet from the url (`...spreadsheets/d/{id}/edit#gid={gid}`) and paste it
  in the
  following format to
  get the **csv** url: `https://docs.google.com/spreadsheets/d/{id}/export?format=csv&id={id}&gid={gid}`.
* Paste the **csv url** in the [bingo sheet converter](https://bingosync.com/convert) to get the `goal-list.json`.
* Do the same for the **short goal list** sheet. Or if it didn't change, take the short goal list from the old version.

### Frequency balancing & combine

* Use the [balanced bingo](https://github.com/scaramangado/balanced-bingo) script to add weights for frequency balancing
  to the **normal** goal list (short doesn't get balanced). Note: if there are difficulty buckets with only 1 or 2 goals in them, they will effectively be ignored during balances. Temporarily move them to a closeby fuller bucket (and temporarily change the difficulty prop) for potential better results.
* Combine the short and balanced normal goal lists into a **combined** goal list
  format (more info on goal list
  format [here](https://github.com/ootbingo/oot-bingo-generator/blob/main/doc/BALANCING.md#the-goal-list)).
* Make sure the version number in the combined goal list is correct (it can appear in multiple places throughout).

### Add to bingo repo

* In your fork of this repo, add a directory with the name of the new version.
* Copy `bingo.html` over from the previous version.
* Place the needed `generator.js` in the folder (can be copied from previous version if there are no changes).
* Paste the combined goal list in the folder as `goal-list.js`.
* In `api/available_versions`, add the new version to `versions` and set the `default_version` to the new version
  as well.
* Check who all contributed to the new version, and add them to the `credits.html` page.
* Put the new version number in `tracker-test.js`, and `board-popout.html`.
* If there are new or renamed goals, update the tracker. Make sure all goal names are in `tracker-defaults.js` (EN and JP), and set the right regexes in `tracker-data.js`. Open `tracker-test.html` and check the console logs to verify that each goal matches the same regex for EN and JP (it may not be a problem if there are mismatches, but do look into them).
* Make a pull request to the `develop` of the bingo repo and wait for it to be accepted.

### Update oot-bingo-lists package

* Add the combined goal list as `src/bingoLists/{version number}.ts`.
* In `src/index.ts`, import and add the list to `bingoListPerVersion` and update the `latestBingoVersion`.
* Add the new version as a supported version to the README.
* Update the package version in `package.json` and **publish** the package (`npm publish`).

### Changelog

* Once the version is actually live, run the `printChangeLog` function from the `oot-bingo-lists` package to get the
  changelog and put it on the [bingo repo wiki](https://github.com/ootbingo/bingo/wiki/Version-release-notes).

### BingoBot
* Ask scaramanga to update the BingoBot so it gives out cards of the new version.

### Discord

* Announce the new version in #bingo, bingbros #announcement and possibly in ongoing Bingo tournament servers.
* Update the #resources posts with new sheets and versions
* Update the pinned resources post in #bingo

### Update bingo variations
* Exploration bingo
* Beginner bingo
* 4x4 bingo