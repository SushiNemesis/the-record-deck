# The Record Deck

Use `index.html` as the entry point on any static web host. Deploy the entire folder, including `songs.json` and `songs/`. The page also opens as a local HTML file for playing songs from your device.

## Set up shared songs

1. Put your audio files in `songs/`. You can put cover images there too.
2. List the files in `songs.json`. Keep the paths relative to `index.html`.

```json
{
  "songs": [
    {
      "title": "First Song",
      "artist": "Artist Name",
      "file": "songs/first-song.mp3",
      "cover": "songs/first-song.jpg"
    },
    {
      "title": "Second Song",
      "file": "songs/second-song.mp3"
    }
  ]
}
```

`title` and `file` are required. `artist` and `cover` are optional. The shared list follows the order in the manifest. Open the deployed URL and check that each song loads, the needle starts playback, and the seek bar works. To change the shared songs, update the folder and manifest on your host.

**Add a song** lets each visitor select their own audio files. The site plays and stores those files in that visitor's browser. They do not appear on the shared shelf for anyone else. Each file becomes one song.
