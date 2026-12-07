# Camera script backups

These are sanitized backup copies of the personal Hyprland dotfiles scripts,
not the active scripts. The active copies are under
`~/.config/hypr/personal/scripts/` in the separate dotfiles checkout.

`camera-settings` applies the recorded camera controls. Its device identifiers
have been replaced with placeholders. Before using a copy, select the correct
`/dev/v4l/by-id/` capture node for the C950 overhead and S600 face cameras.
The default invocation also requests 1080p MJPEG at 30 fps; `--controls-only`
leaves the video mode alone. Settings are best effort and a failure returns a
nonzero status. OBS can override the settings or keep the devices busy.

`streaming-control` is the companion shortcut script. It expects the camera
script beside it, Stream Studio, and Omarchy's desktop environment. It is not
a standalone installation procedure. These backups and the updated startup
sequence have not been tested for restoration.
