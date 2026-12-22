# Content refresh — 22 December 2026

Added 656 video IDs (991.0 hours) relative to the pre-refresh snapshot. 20 previous entries were removed during metadata revalidation. The dedicated-show channels remain exclusive to their named shows. Bollywood retains its video-song policy.

**Status: incomplete.** 64 of 125 channels meet the 168-hour distinct-video-ID runtime floor. This is not a certification of 168 hours of different footage: reuploads, compilations, and internally looping videos may overlap. Do not advertise a repeat-free week for every channel.

## Saved history

- [Complete pre-refresh catalogues](content-history/2026-12-22T06-16-36-757Z/catalogs.json)
- [Source configuration and runtime manifest](content-history/2026-12-22T06-16-36-757Z/manifest.json)
- [Machine-readable coverage audit](weekly-content-audit.json)

## Refresh notes

- Soul fell 52 seconds below the 168-hour floor after two unavailable Booker T. & The MG's uploads were removed.
- Classic Music remains above the floor after three new uploads.
- Flamenco's configured playlist `PLOmtfLQC0_e0D6G3yIs-elWDnVWP-hm5G` returned no playlist metadata (`playlistNotFound`). The previous 24-video list was retained.
- Jungle Book, Shaktimaan, Ramayan, Bollywood, Cricket, DD Classics, and Taarak Mehta Ka Ooltah Chashmah received no new IDs. Mahabharat added 49 Pen Bhakti scene uploads whose titles include Mahabharat.
- After that refresh, Channel 001 Bollywood was recurated for New Year week. The previous 472-video list is archived in `content-history/2026-12-22-bollywood-before-new-year/`. The live list now schedules official party, New Year, and Best of 2026 video jukeboxes into the current broadcast window and continues through the earlier library. Current Bollywood coverage is 519 videos / 252.5 hours.
- Channel 017 was renamed from Craft to Art and Craft for Kids. The previous woodworking list is archived in `content-history/2026-12-22-craft-before-kids-art/`. The live list is kids drawing, paper crafts, and vacation activities. Current coverage is 1,366 videos / 199.7 hours.

## Remaining shortfalls

| Channel | Current hours | Hours short |
|---|---:|---:|
| Cricket | 62.5 | 105.5 |
| Jungle Book | 17.0 | 151.0 |
| Shaktimaan | 162.8 | 5.2 |
| Ramayan | 46.3 | 121.7 |
| Football | 104.4 | 63.6 |
| Dogs | 95.4 | 72.6 |
| Formula | 7.7 | 160.3 |
| Good News | 65.6 | 102.4 |
| Dance | 164.1 | 3.9 |
| Cats | 52.0 | 116.0 |
| Ocean | 159.1 | 8.9 |
| Mountains | 29.2 | 138.8 |
| Desert | 5.1 | 162.9 |
| Aurora | 32.5 | 135.5 |
| Clouds | 6.6 | 161.4 |
| Stars | 156.2 | 11.8 |
| Whales | 15.2 | 152.8 |
| Pandas | 25.5 | 142.5 |
| Bees | 20.9 | 147.1 |
| Farm | 24.2 | 143.8 |
| Choir | 66.3 | 101.7 |
| Soul | 167.9 | 0.1 |
| Blues | 36.3 | 131.7 |
| Reggae | 46.8 | 121.2 |
| Flamenco | 9.9 | 158.1 |
| Gospel | 4.0 | 164.0 |
| Disco | 4.2 | 163.8 |
| Funk | 21.1 | 146.9 |
| Score | 10.3 | 157.7 |
| Celtic | 2.4 | 165.6 |
| Sitar | 18.7 | 149.3 |
| Kora | 11.2 | 156.8 |
| Fado | 8.5 | 159.5 |
| Gagaku | 1.8 | 166.2 |
| Mariachi | 5.6 | 162.4 |
| Highlife | 124.9 | 43.1 |
| Gamelan | 75.8 | 92.2 |
| Harp | 14.5 | 153.5 |
| Organ | 5.6 | 162.4 |
| Ink | 25.6 | 142.4 |
| Paris | 76.3 | 91.7 |
| Venice | 125.3 | 42.7 |
| Kyoto | 70.6 | 97.4 |
| Marrakech | 48.8 | 119.2 |
| Havana | 44.9 | 123.1 |
| Seoul | 114.8 | 53.2 |
| Cairo | 68.1 | 99.9 |
| Andes | 39.0 | 129.0 |
| Iceland | 33.3 | 134.7 |
| Lisbon | 101.1 | 66.9 |
| Tai Chi | 2.2 | 165.8 |
| Rocks | 97.5 | 70.5 |
| Peloton | 152.4 | 15.6 |
| Camp | 167.1 | 0.9 |
| Bookshop | 0.6 | 167.4 |
| Vinyl | 83.3 | 84.7 |
| Dawn | 17.5 | 150.5 |
| Dusk | 43.6 | 124.4 |
| Wind | 23.0 | 145.0 |
| Puppets | 41.8 | 126.2 |
| Lakes | 85.5 | 82.5 |

## Constraints and verification

The user explicitly requires named-show channels to stay exclusive. Jungle Book, Shaktimaan, and Ramayan remain below a week; additional distinct episodes from those same shows are required. Renaming channels, adding unrelated shows, duplicating uploads, and inflating durations are not acceptable substitutes.

All 125 current catalogues were revalidated through YouTube metadata. New playlist additions were checked for public/embeddable status, India availability, duration, and configured topic filters. This screening does not replace watching and fingerprinting the underlying media.

Build passed. The content audit exits nonzero because 61 channels remain short. Unit tests: 571 passed, 3 failed. Bundle tests: 12 passed, 1 failed. The same four failures are already present on `main` before this refresh: Channel 013 tests still expect 100 episodes, the cricket catalogue already contains an interview title, and the DD Era guide test still expects 6 channels. Changes are local; no deployment was performed.

