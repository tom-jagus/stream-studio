# OBS scene snapshots

`current-scenes.json` is a sanitized snapshot of the OBS collection saved on
7 December 2026. It includes the working and talking scenes, Privacy, three
intro scenes, their media sources, and the background music source. The removed
`TALK - Desk + Face 2` scene is not included. It is a point-in-time snapshot,
not a complete OBS backup or an automatically synchronized export.

`working-scenes.json` is the earlier snapshot. `output-settings.ini` is an
allowlisted reference to the saved 1080p output profile, not an importable
profile. `assets/privacy.png` is the Privacy card.

The snapshot omits device identifiers, screen-capture tokens, local media paths,
playlist entries, text content, and shortcuts. Camera and microphone sources
must be reselected; the microphone is muted in the snapshot. Camera source
settings and filters remain, and may override device-level settings. Inspect
and verify them. The snapshot does not contain streaming or WebSocket credentials.

## Restore

Do not restore or switch collections during a broadcast. Close OBS and preserve
the existing configuration first. From the repository root:

```bash
bash obs/restore-scenes.sh
```

The script requires Bash, Python 3, and `pgrep`. It installs a separate
`Stream Studio Restored` collection and refuses to overwrite an existing one.
It does not activate the collection, restore an output profile, or start OBS.
This updated snapshot has not been imported or verified in OBS.

After selecting the restored collection:

1. Select both cameras and the microphone, inspect their settings and filters,
   and check audio levels and routing before unmuting. The C950 is currently
   overhead and the S600 is the face camera.
2. Select the screen and grant fresh PipeWire capture permission. Check the
   Privacy card, which points to `obs/assets/privacy.png` in this checkout.
3. Replace placeholder text and reconnect the local topic, keys, and chat
   Browser Sources as needed. See [the operating guide](../docs/topic-overlay.md).
4. Reconnect the break video, three intro videos, and four music sources in OBS.
   Their files are maintained outside this repository. The background music
   source also needs the OBS Playlister plugin and a newly selected playlist.
5. Configure the output profile separately using `output-settings.ini` as a
   reference. Inspect scenes, media playback, audio, and output-size readability.

The current live Privacy scene has been tested by Tom and works as intended.
That observation does not verify a restored collection. Privacy uses a local
image and excludes the microphone, screen, and cameras, but desktop audio can
continue. Selecting Privacy does not stop key capture; use `stream keys off`
before sensitive input. Studio Mode requires transitioning Preview to Program.

The restoration script and updated snapshot have not been tested together.
A successful installation alone would not prove source availability, visual
appearance, audio routing, or Privacy behavior in the restored collection.
