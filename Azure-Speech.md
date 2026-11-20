📍 [User Guide](https://github.com/chrisurf/obsidian-voice/wiki/Home) › [Providers](https://github.com/chrisurf/obsidian-voice/wiki/Providers) › **Azure Speech**

# Azure Speech

Microsoft Azure's Speech service offers hundreds of neural voices. Voice loads the full list from your account, grouped by language.

![The Azure Speech settings: region and key](https://raw.githubusercontent.com/chrisurf/obsidian-voice/main/docs/images/provider-azure-speech.png)

## Set it up

1. In the [Azure portal](https://portal.azure.com/), create a **Speech** resource (search for _Speech services_).
2. Open the resource → **Keys and Endpoint**. Copy **Key 1** and note the **Location/Region**, for example `westeurope`.
3. In **Settings → Voice**, choose **Azure Speech** in **Speech provider**.
4. Choose the same **Region** as your resource — the key only works there.
5. Paste the key and select **Test Credentials**. Voice now loads every voice your account offers.
6. Choose a voice in the player; the list is grouped by language.

## Good to know

- Select **Test Credentials** again later to refresh the voice list.
- Azure reads headings, emphasis and pauses natively (SSML).

---

<table><tr>
<td align="left">← Previous<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/Google-Cloud"><b>Google Cloud</b></a></td>
<td align="right">Next →<br><a href="https://github.com/chrisurf/obsidian-voice/wiki/MiniMax"><b>MiniMax</b></a></td>
</tr></table>

