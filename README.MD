### Top 40 Data

This contains a list of all songs played on American Top 40 (the Casey era) and Casey's Top 40 from July 10th, to 1970 to March 22nd 1998.  Data obtained from
the MP3s of [American Top 40 (70s & 80s)](http://www.charismusicgroup.com/Calendar.htm) and [Caseys Top 40](http://www.charismusicgroup.com/CT40_calendar.htm) purchased from [Charis Music Group](http://www.charismusicgroup.com/).

There may be mistakes so please feel free to contibute to help clean it up.

## Files

- `allSongs.csv` — weekly appearance log as tagged on the original MP3s (raw title/artist strings)
- `shows.json` — one record per show date
- `artists.csv` / `artist_aliases.csv` — one row per artist after mechanical clustering (case, spacing, punctuation, apostrophes, initials). Aliases map raw MP3 spellings to that artist
- `songs.csv` / `song_aliases.csv` — one row per song after the same clustering. Aliases map raw title+artist strings to that song
- `song_merges.csv` — reviewed merges (Spotify-confirmed typos). Applied when the catalog is rebuilt; `allSongs.csv` is left as tagged
- `song_spotify.csv` — Spotify track id per catalog song id, for merge review only. Not a title, album, or display source

Canonical names are the spelling that appears on the most weeks, except: artist `&` over `and`/`with`/`featuring`; artist leading `The` when both exist; title leading `The` from MusicBrainz when both exist. `&` vs `and` in titles follows week majority. Remaining letter-level typos are not merged yet.