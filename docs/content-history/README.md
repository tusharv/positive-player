# Content history

Each refresh saves an immutable, dated snapshot before changing the deployed programme lists.

- `catalogs.json`: complete previous lists, keyed by channel name, with video IDs, editorial titles, and durations.
- `manifest.json`: channel numbers, source playlists, topic filters, archive timestamp, and unique duration totals.

The first snapshot, `2026-10-10-before-weekly-refresh`, preserves all 125 channels before the weekly expansion. Consult these snapshots when curating future additions; compare video IDs across snapshots to distinguish new content from material used before. These are metadata archives, not downloaded videos, and are outside the website bundle.

Do not overwrite or delete past snapshots. New refreshes use a new timestamp. Reusing an archive name is an error.

A week's coverage means at least 604,800 seconds of distinct video IDs per channel, using actual durations. Different uploads or compilations can contain overlapping footage; metadata uniqueness alone does not prove editorial uniqueness. Never fill a shortfall with duplicated IDs, inflated durations, or unrelated programmes.

## 21 October 2026 refresh

The complete pre-refresh state is in `2026-10-21-before-refresh/`. Consult `2026-10-21-all-additions.json` for all newly introduced IDs and source links, and `2026-10-21-additions.json` for the history-checked discovery batch. The user requires dedicated-show channels to stay exclusive to their named show. Do not broaden them to fill runtime gaps. See [the audit](../content-audit-2026-10-21.md) for unresolved shortfalls.

## 23 November 2026 archive and refresh attempt

The complete lists for all 125 channels are backed up in `2026-11-23-before-refresh/`, ahead of the week of 30 November–6 December 2026. The archive was verified against every current channel list.

The refresh could not fetch YouTube metadata because DNS resolution for `www.googleapis.com` failed (`ENOTFOUND`). No channel lists changed. `refresh-attempt.json` records the failed attempt; the previous published audit remains unchanged. Retry `npm run refresh:weekly` when network access is available, using its default timestamp to preserve this archive.

## 22 December 2026 refresh

The complete pre-refresh state is in `2026-12-22T06-16-36-757Z/`. The archive was verified against every channel list that was live before this refresh. See [the audit](../content-audit-2026-12-22.md) for additions, removals, and unresolved shortfalls.

## 22 December 2026 Bollywood New Year week

The previous Bollywood list is in `2026-12-22-bollywood-before-new-year/`. Channel 001 now schedules official party jukeboxes, New Year dance songs, and Best of 2026 video collections into the current broadcast window, then continues through the existing video-song library.

## 22 December 2026 Channel 017 kids art and craft

The previous Craft list is in `2026-12-22-craft-before-kids-art/`. Channel 017 is now Art and Craft for Kids, with drawing lessons, paper crafts, and vacation activities from kids art and activity publishers.
