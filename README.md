# Lemonary adblock data

Compiled adblock rule files downloaded by the Lemonary Android app. These files are **not** bundled in the Lemonary APK; the app downloads `lemonary-adblock.zip` from the latest release of this repository (falling back to the original upstream sources if this repository is unavailable).

## Sources and licenses

- `adblock_*.txt`: compiled from EasyList, EasyPrivacy, and uBlock Origin filter lists.
  - EasyList / EasyPrivacy: GPLv3 and Creative Commons Attribution-ShareAlike 3.0 — https://easylist.to/
  - uBlock Origin filter lists: GPLv3 — https://github.com/uBlockOrigin/uAssets
  - See `NOTICE.md`, `GPL-3.0.txt`, and `CC-BY-SA-3.0.txt`.
- `blocklist_hosts.txt`: snapshot of StevenBlack/hosts (MIT) — see `blocklist_LICENSE.txt`.

## Release asset

`lemonary-adblock.zip` contains the flat compiled rule files:

- `blocklist_hosts.txt`
- `adblock_hosts.txt`
- `adblock_allow_hosts.txt`
- `adblock_host_paths.txt`
- `adblock_urls.txt`
- `adblock_rules.txt`
- `adblock_exceptions.txt`
- `adblock_regex.txt`
- `adblock_regex_exceptions.txt`
- `adblock_cosmetic.txt`
- `adblock_cosmetic_domains.txt`
- `adblock_cosmetic_exceptions.txt`
- `adblock_scriptlets.txt`
- `adblock_domain_flags.txt`

The archive also includes the license/notice files. Lemonary extracts the rule files into its private app storage and keeps this repository's license terms with them.
