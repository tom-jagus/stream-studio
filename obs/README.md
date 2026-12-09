# OBS profiles and scene collections

The repository contains two sanitized OBS setups:

| Setup | Profile directory | Scene collection | Canvas and output |
|---|---|---|---|
| 1440p | `profiles/Stream-Studio-1440p/` | `scenes-1440p.json` | 2560 x 1440 |
| 1080p | `profiles/Stream-Studio-1080p/` | `scenes-1080p.json` | 1920 x 1080 |

Both profiles use 30 fps, x264, the `veryfast` preset, and a 13,500 kbps video
bitrate. The 1080p collection is a scaled copy for a native 1080p canvas, not
1440p output scaling. Tom's first visual inspection found both setups correct.
A representative streaming comparison and a clean import and restoration
check have not been completed.

OBS profiles and scene collections are independent. Select the matching
profile and collection in their respective menus before streaming. Switching
one does not select the other.

## Restore

Do not import or switch profiles or collections during a broadcast. Preserve
existing OBS settings first. The profiles are allowlisted settings, not complete
backups. The collections omit device identifiers, screen-capture tokens, local
media paths, playlist entries, text content, and shortcuts. They contain no
stream or WebSocket credentials. Inspect the files again before sharing them;
a pattern scan is not a guarantee that every sensitive value was found.

1. In OBS, use **Profile > Import** and select the appropriate profile directory
   above. Repeat for the other profile if wanted. Configure the stream service
   and credentials separately when needed.
2. Select the matching profile, then use **Scene Collection > Import** to import
   its JSON file. Select the imported collection. Repeat for the other setup.
3. In each collection, select the face and overhead cameras and the microphone.
   Inspect source settings and filters, audio routing, and mute state before
   going live. The S600 is the face camera and the C950 is overhead.
4. Select the screen and grant fresh PipeWire permission. Select
   `obs/assets/privacy.png` for the Privacy image. Replace placeholder text and
   reconnect external media and playlists as needed. `slow-linger-long` is
   currently unused and can remain unset.
5. Install [Playlist Deck](https://github.com/angeloruggieridj/obs-playlist-deck)
   for background music. In its dock, select `Background music - playlist deck`,
   add the music folder through the playlist's right-click menu, and choose
   Shuffle. Folder addition includes subfolders. The playlist and local media
   paths are not included in these scene collections. Check the source binding
   in each collection. Install JetBrains Mono and start the Stream Studio
   service for its Browser Sources. See the [operating guide](../docs/topic-overlay.md).
6. Check scenes, media, audio, browser sources, controls, and text readability
   at the actual output size. Check the composed Program output, not only
   Preview. Repeat for the other profile and collection.

Importing these artifacts has not been verified as a full restoration. The
current installed copies were created separately and Tom reports that both
look correct at first glance. Device re-selection, media, layout fidelity, and
Privacy after a clean import still need verification. The Playlist Deck source
and its copied compressor filters also need an off-air check in both collections,
including a recording with scene transitions.

## Privacy and earlier snapshots

Tom accepts the current Privacy scene and uses it for Break and Ending as well.
It excludes the screen, cameras, and microphone, but desktop audio and music can
continue. The saved transition is a 100 ms Fade, and immediate entry and the
full audio path have not been independently verified. On leaving Privacy, the
microphone may become audible if it was not separately muted. Use
`stream keys off` before sensitive input or Privacy; changing scenes does not
stop key capture. Studio Mode requires transitioning Preview to Program.

`current-scenes.json` is the earlier sanitized collection, and
`working-scenes.json` is older still. `output-settings.ini` records the former
1440p-canvas, 1080p-output profile. `restore-scenes.sh` installs only the
`current-scenes.json` collection as `Stream Studio Restored`; it does not
install the two profiles or the two newer collections. That script and snapshot
have not been tested together. These older files are historical alternatives,
not the two-setup restoration path above.
