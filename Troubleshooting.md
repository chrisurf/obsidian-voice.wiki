📍 [User Guide](https://github.com/chrisurf/obsidian-voice/wiki/Home) › [Help](https://github.com/chrisurf/obsidian-voice/wiki/Help) › **Troubleshooting**

# Troubleshooting

## Quick fixes

Most problems are solved by one of these:

1. **Test your credentials.** Open **Settings → Voice** and select **Test Credentials**. A confirmation means you're connected.
2. **Check your internet connection.** Speech is generated online by your provider (unless you run a [server of your own](https://github.com/chrisurf/obsidian-voice/wiki/OpenAI-compatible-servers)).
3. **Open a note.** Voice reads the note in the active pane.
4. **Restart Obsidian** after installing or updating the plugin.

## Messages and the red bar

While Voice works, a progress bar fills in the [status bar](https://github.com/chrisurf/obsidian-voice/wiki/Status-bar-controls) (desktop) or the [control bar](https://github.com/chrisurf/obsidian-voice/wiki/On-iPhone-iPad-and-Android) (mobile). When something goes wrong, the bar turns red for a moment:

![The status bar after an error](https://raw.githubusercontent.com/chrisurf/obsidian-voice/main/docs/images/error-status-bar.png)

and a notice at the top explains what happened:

![An error notice: the server can't be reached](https://raw.githubusercontent.com/chrisurf/obsidian-voice/main/docs/images/error-notice.png)

Everything resets after a few seconds — fix the cause and press ▶️ again.

## Common problems

| Problem                                       | Likely cause                                        | What to do                                                                                                                                                    |
| --------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nothing happens when I press ▶️               | No note open, or the note is still being generated  | Open a note; watch the ring around ▶️                                                                                                                         |
| **Test Credentials** fails                    | Wrong key, wrong region, or the API isn't enabled   | Copy the key again; check the region; see your [provider's page](https://github.com/chrisurf/obsidian-voice/wiki/Providers)               |
| The voice list is empty                       | Credentials not tested yet                          | Enter the key and select **Test Credentials**                                                                                                                 |
| It sounds wrong or in the wrong language      | The voice speaks another language                   | Pick a voice for your note's language ([Voices and languages](https://github.com/chrisurf/obsidian-voice/wiki/Voices-and-languages)) |
| Acronyms are spelled (or not) unexpectedly    | The **Spell** toggle or the profile's list          | Switch **Spell**, or edit the [speech profile](https://github.com/chrisurf/obsidian-voice/wiki/Speech-profiles)                      |
| A new voice isn't used                        | **Cache** reuses the audio the note already has     | Turn **Cache** off and press ▶️                                                                                                                               |
| "Still being generated"                       | A long note is generating; Voice won't interrupt it | Wait, or stop it with the red ✕                                                                                                                               |
| Google Cloud key rejected                     | An HTTP-referrer restriction on the key             | Remove the restriction ([Google Cloud](https://github.com/chrisurf/obsidian-voice/wiki/Google-Cloud))                                  |
| Azure key rejected                            | The region doesn't match the Speech resource        | Choose the resource's region ([Azure Speech](https://github.com/chrisurf/obsidian-voice/wiki/Azure-Speech))                            |
| A local server works on desktop, not on phone | `localhost` is the phone itself on mobile           | Use the computer's network address ([OpenAI-compatible](https://github.com/chrisurf/obsidian-voice/wiki/OpenAI-compatible-servers#on-mobile))  |
| Bookmarks don't appear in a file              | The file is WAV                                     | Use MP3 — WAV files can't hold bookmarks                                                                                                                      |

## Report a problem

If none of this helps, [open an issue on GitHub](https://github.com/chrisurf/obsidian-voice/issues). Include your Obsidian version, your device, the provider and the exact message. Never include your API key.

---

<table><tr>
<td align="left">← Previous<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/Help"><b>Help</b></a></td>
<td align="right">Next →<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/FAQ"><b>FAQ</b></a></td>
</tr></table>

