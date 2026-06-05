# Checklist upgrading to new bingo version

### Convert to goal list

* Make a copy of the [Bingo sheet](https://docs.google.com/spreadsheets/d/1qY9Hb4euiTxNGesjnxCrKUFrMAFPiQQwKIcacdpsmzI/edit?gid=166040247) (`File > Make copy`) and name it for example `Bingo Sheet v10.4 (archive)`
* Protect this archive sheet against editing:
    * `Data > Protected sheets and ranges >  Add a sheet or range > Sheet`
    * Select `Bingo Sheet`
    * Select `Show a warning when editing this range`. This does not prevent editing altogether, but shows a warning
      when someone tries to.
* Take the **id** and **gid** of the original Bingo sheet from the url (`...spreadsheets/d/{id}/edit#gid={gid}`) and paste it in the following format to get the **csv** url: `https://docs.google.com/spreadsheets/d/{id}/export?format=csv&id={id}&gid={gid}`.
* Paste the **csv url** in the [bingo sheet converter](https://bingosync.com/convert) to get the `goal-list.json`.
* Do the same for the **short goal list** sheet if Short Bingo has changes. Otherwise, you can also take the short goal list from the previous version.

### Frequency balancing & combine

* Use the [balanced bingo](https://github.com/scaramangado/balanced-bingo) script to add weights for frequency balancing
  to the **normal** goal list (short doesn't get balanced). Note: if there are difficulty buckets with only 1 or 2 goals in them, they will effectively be ignored during frequency balancing. Temporarily move them to a similar but fuller bucket (and temporarily change the difficulty prop) for potential better results.
* Combine the short and balanced normal goal lists into a **combined** goal list format (more info on goal list format [here](https://github.com/ootbingo/oot-bingo-generator/blob/main/doc/BALANCING.md#the-goal-list)).
* Make sure the version numbers in the combined goal list are correct (they can appear in multiple places throughout).

### Add to bingo repo

* Make sure your fork is up to date with this repo's `develop`-branch.
* In your fork of this repo, add a directory for the new versions under `versions/[parent version]/` (e.g. `versions/v10/v10.3.1`).
* Place the needed `generator.js` in the folder (can be copied from previous version if there are no changes).
* Paste the combined goal list in the folder as `goal-list.js`.
* In `api/v1/available_versions.json`, add the new version to `versions` and set the `default_version` to the new version
  as well.
* If new people worked on this version, update the credits page by editing `lib/credits.js`. Only major versions are listed for simplicity.
* If there are new or renamed goals, update the tracker. Make sure all goal names are in `trackerDefaults.js`, and set the right regexes in `trackerData.js`.
* If there are new or renamed goals, add them to the localization files (like `en.js`, `en-short.js`, `ja.js`). For Japanese translations, contact someone from the JP community.
* Create a pull request to the `develop` branch of the [bingo repo](https://github.com/ootbingo/bingo)

### Update oot-bingo-lists package

* In your fork of this repo, add the combined goal list as `src/bingoLists/{version number}.ts`.
* In `src/index.ts`, import and add the list to `bingoListPerVersion` and update the `latestBingoVersion`.
* Add the new version as a supported version to the README.
* Update the package version in `package.json`
* Create a pull request to the `main` branch of the [oot bingo lists repo](https://github.com/ootbingo/oot-bingo-lists)
* After accepting, the NPM package has to be published (xwillmarktheplace has credentials for this)

### Changelog

* Run the `printChangeLog` function from the `oot-bingo-tools` package to get the
  changelog and put it on the [bingo repo wiki](https://github.com/ootbingo/bingo/wiki/Version-release-notes). If goals have been renamed, you can put them under a separate 'Goals renamed' heading and remove them from the added and removed goals.

### BingoBot
* Ask scaramanga to update the BingoBot so it gives out cards of the new version.

### Discord

* Announce the new version in #bingo of the OoT Discord, #announcements of the BingBros server, and possibly in ongoing Bingo tournament servers.
* Update the BingBros #resources posts with the archived Goal timings sheet (ask xwill)

### Update bingo variations
Create pull requests or ask the repo owners:

* [Exploration bingo](https://github.com/ootbingo/exploration-bingo)
* [Beginner bingo](https://github.com/xwmtp/beginner-bingo)
* [4x4 bingo](https://github.com/xwmtp/4x4-bingo)