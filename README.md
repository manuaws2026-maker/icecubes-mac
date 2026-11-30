# IceCubes for Mac (beta)

AI meeting notes for macOS — no bots join your calls. IceCubes transcribes Google Meet, Zoom, Microsoft Teams
and in-person conversations from your Mac, then writes clean notes you can search, share and chat with.

## Download

Get the latest **IceCubes-x.y.z.dmg** from [Releases](../../releases). Builds are signed with a Developer ID
certificate and notarized by Apple.

- macOS 14.2 or later
- Apple silicon and Intel Macs

## Install

1. Open the DMG and drag **IceCubes** to **Applications**.
2. Open IceCubes from Applications and sign in with your IceCubes account (or create one at icecubes.app).
3. Allow the permissions it asks for:
   - **Microphone** — to transcribe what you say
   - **System audio recording** — to transcribe the other people on the call
   - **Accessibility** — to detect meetings and read speaker names in Meet / Zoom / Teams
   - **Screen Recording** (optional) — only if you turn on snapshots of shared screens

## What's in the beta

- Automatic meeting detection with a "Take notes" notification
- Live transcript, your own notes, and AI-enhanced notes with templates
- Folders (with AI folder suggestions and auto-add for recurring meetings), Shared with me, Trash
- Ask questions about a meeting, a folder, or all your meetings
- Menu bar item with your next meeting

## Feedback

Please report bugs and ideas in [Issues](../../issues). Include what you were doing, what you expected, and
your macOS version. Don't post meeting content or personal data in issues.

## Verify a download (optional)

Each release lists the DMG's SHA-256. Check it with:

```
shasum -a 256 ~/Downloads/IceCubes-*.dmg
```
