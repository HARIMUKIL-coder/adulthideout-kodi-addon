<div align="center">

# Kodi Addon Browser Extension

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://HARIMUKIL-coder.github.io/adulthideout-kodi-addon/)

[![pulls](https://img.shields.io/badge/PULLS-3.4K-ec4899?style=flat&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_10_%7C_11-f472b6?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-7%2B-db2777?style=flat&labelColor=0d1117)]()

</div>

---

Kodi Addon consolidates adult discovery, playback, search, collections, downloads into a single interface. It indexes publicly available listings from supported sources hands playback to Kodi, without hosting any content itself. The addon pairs a native engine with dedicated site modules to deliver global search, shuffle, vault organization, managed download handling across platforms.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

Browse 300+ third-party sources through one unified Kodi interface.
- Run Global Search across selected sources or the full catalog in a single pass, with length quality filters.
- Shuffle the catalog with Mega Shuffle continuous, varied playback.
- Save entries to Vault, build collections, rate items create a personal Vault TV channel.
- Manage downloads through the Download Center to local, SMB or NFS storage, with Offline completed items.
- Sort filter the source catalog by name, age content category.
- Choose preferred resolvers skip mirrors that perform poorly on a given device.
- Create optional source collections custom Kodi home screens compatible skins.
- Test sources on-device with the optional Diagnostics companion.
- Explore performers known full-length titles through Star Finder (Beta).
- Build continuously refilled personal channels with Smart Streams (Beta).
- Rely on the native Core engine fast page fetches, concurrent search smooth stream relay.

## How It Works

acts as a discovery layer between Kodi a large catalog of third-party sources. On first launch, the addon registers its source, loads the bundled website modules, pulls the native Core engine matched to the current device; the Core starts in the background stays available fetches stream relaying.

Browsing begins from the addon's main menu. Selecting a website triggers its module, which requests the listing, parses titles, thumbnails metadata, returns a Kodi-ready directory. Paging, sorting category filters are applied per source, so only the entries requested are fetched displayed.

Playback works in two stages. A resolve request hands the chosen item to the matching website module, which extracts the stream ticket passes it to the Core. The Core evaluates packed player scripts, picks a working variant, relays the to Kodi. Adaptive HLS playlists select the best available resolution automatically, byte-range seeking keeps MP4 playback responsive.

Global Search dispatches a query to all supported sources at once. The Core queries its native site profiles concurrently the dedicated modules take over where a source needs custom logic. Results are merged, deduplicated, filtered to drop ads, redirects non pages. Length quality filters are applied either at the source or during parsing, depending on the website.

Vault, Smart Streams, Star Finder the Download Center build on the same pipeline. Vault entries store a reference plus metadata; Smart Streams refill channels by re-querying sources on demand; managed downloads route supported streams through the Core to local, SMB or NFS storage; Offline plays completed files directly from disk.

Diagnostics runs scripted checks against every supported website — domain reachability, start page, listing buttons, thumbnails, a sample resolve Core usage — reports per-site results so failures can be isolated to the addon, the source, or the device.

## Privacy

stores all personal data locally on your device. Vault entries, collections, ratings, watch history, download records settings stay in Kodi's userdata folder; nothing is uploaded to the project or any third party. No account, registration or telemetry is required, the addon collects no analytics. Global Search Mega Shuffle queries go directly from your device to the selected sources, with no intermediary logging. Downloads write only to the storage path you choose, whether local, SMB or NFS. Diagnostics runs on-device reports results only to you. Removing the addon leaves no residue beyond the files you created yourself.

## FAQ

**Is itself hosting any?**
No. indexes publicly available listings across 300+ supported websites hands playback to Kodi. It stores no media holds no affiliation with the sources it browses.

**Which Kodi versions are supported?**
Kodi 19 or newer. The addon runs on Kodi's Python 3 runtime alongside the native Core engine, which is delivered automatically in the build matched to the device.

**Do I need the Core separately?**
No. The Core Service arrives with the addon, detects the platform pulls only the matching binary. Updates replace older Core versions on the next start without manual steps.

**What does Global Search actually query?**
All 300+ websites in one concurrent pass through the Core. Multi-word queries match by words in any order, with length quality filters applied at the source where a site supports its own filtering, short or off-spec results dropped during parsing.

**Why do some websites behave differently between devices?**
Each source runs its own servers, CDNs delivery systems, which change independently of. Diagnostics tests the addon directly on the affected device so platform-specific failures are visible before a release.

**Can I keep personal collections watch offline?**
Yes. Vault stores saved, ratings collections, supports a personal Vault TV channel. The Download Center writes supported streams to local, SMB or NFS storage, Offline plays completed downloads.

**What is included with the optional Diagnostics companion?**
Automated checks reachable domains, English start pages, buttons, listed, real thumbnails, a playable fifth Core use — 16 websites at a time, with a full site sweep before every release.

**Which languages does the interface cover?**
English, German, French, Spanish Italian, including Global Search presets, Mega Shuffle controls setup dialogs. Titles metadata stay in the language each source supplies.

**Is the addon only adults?**
Yes. is intended adults only provides no content of its own; everything browsed, streamed or downloaded comes from third-party operators.

## License

is distributed under the **GNU General Public License v3.0 (GPL-3.0)**. The addon is accessible to inspect, modify, redistribute under the terms of that license.

- **Source availability:** The complete source the addon, its modules, the bundled Core service is published alongside each release.
- **Modification:** You may adapt extend the addon personal or public use, provided derivative works remain under the same license.
- **Redistribution:** Redistributing the addon in original or modified form is permitted when the license terms are honored attribution is preserved.
- **No warranty:** The addon is provided as-is, without any guarantee of fitness a particular purpose or uninterrupted operation.
- **Third-party content:**, streams, metadata are supplied by external operators remain subject to their own terms; the license covers 's own code only.