---
id: B004
status: In progress
---

# Local presentation and stream scenes

## Outcome

Provide local informational overlays and OBS presentation for preparation,
work, conversation, Break, Ending, and Privacy.

## Why

Preparation, breaks, and endings need useful presentation without revealing the
desktop. Privacy provides the current holding screen for Break and Ending.

## Boundaries

This is the third agreed step, after Working and Talking. OBS handles capture,
audio, composition, and encoding. The local service owns presentation state and
Browser Source content; it does not replace OBS.

For now, the existing intro scenes support preparation and Privacy also serves
as Break and Ending. A shared illustrated room, scene-specific text, and later
environmental variation are deferred ideas, not requirements for the current
setup. Working and Talking remain free of the room background.

Privacy conceals desktop and camera captures and excludes the microphone
without stopping the broadcast. Tom accepts the current scene for Break and
Ending as well. Desktop and music audio may continue, and on leaving Privacy the
microphone may become audible if it was not separately muted. The saved Fade
and unverified output checks are documented in Slice 4.

The first presentation feature is a Python local service and a transparent topic
Browser Source, operated through a `stream` command. Store topic state under
`~/.local/share/stream-studio` and any needed configuration under
`~/.config/stream-studio`. OBS owns placement. The topic overlay is independent
of TTS and does not replace browser-independent Privacy. See
[Slice 6](S006-local-topic-overlay.md) for the accepted topic-overlay delivery
and its verification limits. The agreed read-only YouTube chat overlay is
specified in [Slice 9](S009-youtube-chat-overlay.md). A separate desktop preview
shows topic, keys, and chat. It is part of full-monitor capture; an opaque OBS
sidebar can visually cover it but does not exclude it.

Other approaches remain open, including separating room backgrounds from
informational overlays and using layered SVG or transparent artwork with
HTML/CSS text. Possible context includes an agenda, Now / Next, break message
or timer, and ending summary. Use original or appropriately licensed assets.
Keep controls local and OBS credentials outside browser-delivered content.

## Acceptance criteria

- Intro scenes, Working, Talking, and Privacy support the current stream
  purposes, with Privacy also used for Break and Ending. Saved configuration
  and guidance allow restoration.
- Working and Talking remain free of an illustrated room background.
- The local service supplies usable Browser Source content and the agreed
  session information without requiring weather or other external data.
- Privacy is browser-independent, hides desktop captures, and excludes the
  microphone without stopping the broadcast. Tom accepts the current scene and
  its documented verification limits for Break and Ending as well.
- Browser-visible assets, versioned configuration, and inspected OBS exports do
  not expose OBS credentials or confidential information.
- Shared presentation state and styling avoid unnecessary duplication, and
  artwork has documented permission for its intended use.

## Open questions

- Should a future presentation add room artwork or more session information?
- How should session information beyond the topic be edited locally?
