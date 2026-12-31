# YouTube Android channel playlists

Tested on an Android 16 emulator, signed out, with YouTube 20.10.41.

## Reaching the Playlists tab
1. Open the channel page from its channel card in search results.
2. Take a fresh snapshot. When the tab row is wider than the screen, tabs past the right edge are missing from the snapshot and a tap by the text "Playlists" fails with `not_found`. Swipe left along the tab row (at the height of the visible tab labels), then tap "Playlists". Don't open a neighboring tab just to scroll the row.
3. Wait for the list to settle before tapping. Rows can keep loading after a scroll, so a ref can go stale. Take one new snapshot and use the new ref.
4. After tapping a row, check that the playlist itself opened before you scroll. After a failed tap, scrolling moves the Playlists tab instead and loses your place.

## Reading the list
- The tab can mix playlists, podcasts and courses. Each row's description holds the type, title, channel and total, for example `Playlist - <title> - <channel> - 12 videos`. The type can be missing, as on some series.
- Read the total here before opening a row. This answers count and comparison tasks without opening anything.
- Before tapping a row, check that it is clear of the bottom bar. Tapping a row that is partly behind the bar can open Subscriptions instead. If the row is low on the screen, scroll it up first.

## Reading an opened playlist
There are two layouts:
- **Standard playlist:** the header shows the total, such as "36 videos". Rows have no position number, so count them from the top. Don't use numbers in the titles ("Lec-12") as positions, because later rows may have none.
- **Series:** the page has "Play episode" and a "Season 1" menu. Each row's description holds the full title, "Season 1, Episode N" and the exact length. Use the episode number as the position. The total may not be shown here, so take it from the Playlists tab.

In both layouts the screen cuts off long titles, but the snapshot has the full title. You don't need to open the video or take a screenshot to read a title or length.

## Finding the Nth or the longest video
1. Start at the top. Take a snapshot, scroll down once, and repeat.
2. Keep one ordered list. Each new snapshot should repeat at least one video from the one before. If none repeats, scroll back up a little, because a row may have been skipped.
3. A row at the top or bottom edge can show its title without its length, or its length without its title. In a standard playlist the length comes just before its own title. Fill any gap from the next snapshot, and never pair a length with a different row.
4. For the Nth video, stop once row N shows both title and length.
5. For the longest video, go on until a scroll adds no new rows. Check that your row count equals the total and that every row has a length.

## Staying read only
Don't tap "Play all", "Save playlist", "Share", "Download" or a row's menu unless the task asks. Press Back once to return to the Playlists tab, which keeps its scroll position.
