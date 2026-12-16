---
title: Meeting Presence and Bot Identity
summary: The Telnyx meeting bot joins as a visible participant with a configurable
  roster name, camera appearance, and optional arrival announcement. This page covers
  setting the bot name across platforms, choosing a camera identity (nothing, still
  image, or digital avatar), and supplying a static JPEG camera tile with strict format
  and size requirements.
sources:
- url: https://developers.telnyx.com/docs/meeting/presence
- url: https://developers.telnyx.com/docs/meeting/presence/still-images
updated_at: 2026-12-15T16:14:52Z
---

# Meeting Presence and Bot Identity

The Telnyx meeting bot joins as a visible participant with a configurable roster name, camera appearance, and optional arrival announcement. This page covers setting the bot name across platforms, choosing a camera identity (nothing, still image, or digital avatar), and supplying a static JPEG camera tile with strict format and size requirements.

## Roster Name

The bot joins as a visible participant with its own entry in the meeting roster. Set `bot_name` (1–100 characters) when you create the session to control the name other attendees see. You can also rename the bot before it joins with `PATCH /v2/meeting_sessions/{id}` while the session is `scheduled`.

```bash
curl -X POST https://api.telnyx.com/v2/meeting_sessions \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "meeting_url": "https://meet.google.com/abc-defg-hij",
    "bot_name": "Q3 Decisions Scribe",
    "idempotency_key": "decisions-meeting-2026-11-10"
  }'
```

### Bot name requirements by platform

Set `bot_name` to a nonblank string of 1–100 characters. Empty names and names containing only whitespace are invalid. Omit `bot_name` to use the default, `Meeting Bot`.

| Platform | Name requirements |
| --- | --- |
| Microsoft Teams | Use 1–50 characters: letters, numbers, single spaces, and the symbols `-`, `'`, `.`, `_`, and `@`. Do not use leading or trailing spaces or dots, repeated spaces or dots, ampersands, parentheses, emoji, or other punctuation. |
| Google Meet | Use a nonblank name of 1–100 characters. |
| Zoom | Use a nonblank name of 1–100 characters. |

For a name used across platforms, use letters, numbers, and single spaces, with a maximum of 50 characters. For example, use `Acme Meeting Bot` or `Sam Acme and Partners`.

The same nonblank-name requirement applies to scheduled-session name updates and calendar bot-name defaults. Set a calendar's `bot_name` to `null` to clear its override. See [Create a meeting session](https://developers.telnyx.com/api-reference/meeting-sessions/create-a-meeting-session) for the request schema.

There is no API for a custom profile picture. The bot uses the meeting platform's default profile for its account, so its roster entry is the name above plus the platform's standard bot appearance.

## Camera Identity

Choose a camera appearance from the following options:

- **Nothing** -- the default. A plain roster entry with no camera tile.
- **Still Images** -- a static JPEG shown as the bot's camera tile. See the section below for format and size requirements.
- **Digital Avatars** -- the attached AI Assistant's avatar, lip-synced to the assistant's speech.

A digital avatar takes precedence over a still image: on a session with `assistant.avatar` set, the image is ignored and its URL is never fetched.

## Still Images

`POST /v2/meeting_sessions` accepts an optional `camera_image` parameter: a static JPEG shown as the bot's camera tile for this session. It is not an account or participant profile photo, and its exact presentation can vary by meeting platform and recording configuration.

Supply exactly one JPEG source -- inline Base64 or an HTTPS URL:

```json
{
  "camera_image": {
    "format": "jpeg",
    "base64_data": "<complete RFC 4648 Base64 of the JPEG>"
  }
}
```

```json
{
  "camera_image": {
    "format": "jpeg",
    "url": "https://cdn.example.com/bot-camera.jpg"
  }
}
```

### Image contract

- `format` must be `jpeg`. Supplying both `base64_data` and `url`, or neither, is rejected.
- `base64_data` must be canonical plain RFC 4648 Base64 -- no data URIs, whitespace, or URL-safe alphabet. The encoded value is limited to 1,835,008 characters and the decoded JPEG to 1,363,148 bytes; the image itself to 4,096 pixels per dimension and 4 megapixels.
- `url` must be a public HTTPS URL of at most 2,048 characters with no credentials, fragment, or explicit non-default port. The service fetches it once before creating the bot, with a five-second timeout, no redirects, and a required `2xx` `image/jpeg` response. Signed query strings are allowed -- treat a signed URL as a credential.
- `camera_image` is write-only: neither the image bytes nor the source URL are returned on the session.

## Introductions

The bot can announce itself the moment it is admitted, by voice, in chat, or both. Because these are create parameters rather than actions, they are documented with the rest of the create request -- see Announce the Bot on Arrival.

## Related

- [Controlling the Bot](controlling-the-bot.md) -- make the bot speak, post to chat, or run an assistant
- Digital Avatars -- render the bot as a speaking avatar on camera
- Announce the Bot on Arrival -- `speak_on_enter` and `chat_on_enter`
- [Join a Meeting](join-a-meeting--part-1.md) -- create a meeting session and send the bot
