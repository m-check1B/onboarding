# Live voice

> Talk to a Bot out loud with the mic button in the composer, and why the mic can be off.

Live voice lets you speak with the Bot in a direct Talk. The mic button sits at the right of the composer.

## How do I talk to a Bot by voice?
Select the mic button in a direct Talk. Its tooltip reads **Start live voice** when it is ready.

While it runs, the tooltip says **Connecting live voice**, **Live voice is listening** or **Live voice is speaking**. Select it again to **Stop live voice**.

Each spoken turn is saved in the Talk as text, your words and the reply.

## Which voice lab does Live voice use?
Live voice does not depend on the Bot's model. It uses the workspace voice lab chosen in **Settings › Voice**: **Gemini Vertex** (default), **OpenAI Live** or **xAI (Grok)**.

## Consent: when is the microphone on?
The microphone is on only while a voice session runs, after you select the mic button. Your browser asks for microphone access the first time.

When you stop, Jack releases the microphone. When voice is not ready, the mic stays off and the button is disabled.

Guardian Angel never starts voice for you.

## Why is the mic button disabled?
_Matching UI messages:_ `Live voice is available in direct chat only`; `Seat unavailable. Live voice stays off.`; `Live voice needs an active session.`; `Select or message a Bot first. Live voice stays off.`; `Live voice status missing. Mic stays off.`; `Live voice is not configured on this server. Mic stays off.`

Hover the mic to see why.

- **Direct chat only**: live voice does not work in a group Talk.
- **Needs an active session** or **Seat unavailable**: Jack is not connected. Reload and sign in.
- **Select or message a Bot first**: this Bot has no live Talk yet. Send it a message first.
- **Not configured on this server**: the operator configures live voice on this host.
- **Status missing**: Jack could not read the voice status. Try again later.

If this seat does not have voice, there is no mic button.

## Dictation does not type anything
_Matching UI messages:_ `Dictation needs microphone and speech access. Allow Agent Jack in System Settings › Privacy & Security, then try again.`; `Dictation stopped without hearing anything. If macOS asked for microphone or speech access, allow it, then try again.`; `Dictation didn't hear anything. Try again.`; `Dictation needs an internet connection.`; `Dictation could not start.`; `Dictation stopped. Check microphone access.`

**Dictate** types what you say into the message box; nothing is sent until you press Enter. It works with any Bot.

The first time, macOS asks to allow microphone and speech recognition. Allow both. If you missed it, open **System Settings › Privacy & Security**, allow Agent Jack under **Microphone** and **Speech Recognition**, then select **Dictate** again.

## Voice could not start
_Matching UI messages:_ `Voice session could not start.`; `Live voice could not start.`; `Microphone permission was denied.`; `Live voice connection failed.`; `Live voice connection closed.`; `Live voice returned an invalid event.`; `Live voice reported an error.`; `Live voice is temporarily unavailable. Try again shortly.`; `Live voice session ended unexpectedly. Try again.`; `Live voice hit an error. Try again.`; `Live voice transcript could not be saved to Talk.`

The session did not open. The tooltip changes to **Retry live voice**. Select the mic again.

**Microphone permission was denied.** means your browser blocked the mic. Allow the microphone for Jack in the browser's site settings, then try again.

**Connection failed** or **closed**: the voice session dropped. Start it again. **Transcript could not be saved**: that turn was not saved in the Talk.
