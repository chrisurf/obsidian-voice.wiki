📍 [User Guide](https://github.com/chrisurf/obsidian-voice/wiki/Home) › [Providers](https://github.com/chrisurf/obsidian-voice/wiki/Providers) › **Google Cloud**

# Google Cloud

Google Cloud Text-to-Speech offers Neural2 and WaveNet voices in many languages, with native support for pauses and emphasis (SSML).

![The Google Cloud settings: API key](https://raw.githubusercontent.com/chrisurf/obsidian-voice/main/docs/images/provider-google-cloud.png)

## Set it up

1. Open the [Google Cloud console](https://console.cloud.google.com/) and select or create a project with billing turned on.
2. Enable the **Cloud Text-to-Speech API** (search for it under **APIs & Services → Library**).
3. Under **APIs & Services → Credentials**, select **Create credentials → API key**.
4. **Restrict the key** to the Cloud Text-to-Speech API. Don't add an _HTTP referrer_ restriction — it blocks the Obsidian app.
5. In **Settings → Voice**, choose **Google Cloud** in **Speech provider**, paste the key and select **Test Credentials**.
6. Choose a voice in the player.

## Good to know

- If the key is rejected, check that the API is enabled, billing is active, and there is no referrer restriction.
- Neural2 voices sound more natural; WaveNet voices cover more languages.

---

<table><tr>
<td align="left">← Previous<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/OpenAI"><b>OpenAI</b></a></td>
<td align="right">Next →<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/Azure-Speech"><b>Azure Speech</b></a></td>
</tr></table>

