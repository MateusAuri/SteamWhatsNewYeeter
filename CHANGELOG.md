# Changelog

## TODO
- `closesteam` function checks twice for processes, fix that
  - I had changed that already but then ctrl+Z'd it out accidentaly and just noticed it
  - leaving this memo here because I don't wanna make another release just for that
  - forgot to fix this again, uuugh

## 202612161542
- Now working with stable client v 1797451042, build date Dec 16 2026
  - Hotfix for new css filename and class name
   - `sp.css` became `chunk~5ad53110ba.css`
   - `._17uEBe5Ri8TMsnfELvs8-N` became `.txLryFC2Jig-`
- Thanks to @EvanRowls for the help!

## 202610141405
- Now working with stable client v1791918634, build date Oct 13 2026
  - Hotfix for new css filename. `chunk~2dcc5aaf7.css` became `sp.css`.

## 202606060230
- Now working with stable client v1780352834, build date Jun 01 2026
  - *it seems that a recent update added different heights for the WN shelf depending on the display size in the settings*
  - *so an older version of the script might still work depending on what you picked there*
- Now it only affects the specific CSS class used by the WN shelf, instead of doing it to whatever classes happened to be 324px tall
  - *I still have no clue what that other class that used to be affected was, honestly... I couldn't find it when inspecting the library's HTML*
- Now it asks if you want Steam to be force-closed and reopened, instead of just doing it, which was a bit rude in hindsight
- Code is less of a mess overall
- Reworded a few things

## 202312290855
- Now checks if Steam is running and closes it before modifying files
- Reopens Steam after it's done
- Checks if file exists
- Checks if file is already modified
- Added shameless begging at the end of the script

## 202311192247
- First working version
