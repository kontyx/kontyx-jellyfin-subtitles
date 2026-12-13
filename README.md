# KONTYX Subtitles for Jellyfin

An independent third-party subtitle provider plugin for Jellyfin. Connect a KONTYX account to search and download available subtitles for movies and TV episodes. Optional AI translation uses the hosted KONTYX service and may incur charges according to the account settings. The plugin is licensed GPL-3.0-only; the hosted service is separate.

## Development disclosure

The plugin was primarily developed with AI-assisted coding tools. KONTYX has tested the resulting plugin; the hosted service and its implementation remain separate from this repository.

## Install

1. Open Jellyfin Dashboard > Plugins > Repositories.
2. Add a repository named KONTYX with this URL:

   https://subs.kontyx.gr/jellyfin/manifest.json

3. Open the plugin catalog, install KONTYX Subtitles, and restart Jellyfin.
4. Sign in at https://subs.kontyx.gr/subtitles and create a Jellyfin connection token under Integrations.
5. Paste the token in the KONTYX plugin settings and save.
6. In Dashboard > Libraries > Manage Library > Subtitle Downloads, choose the desired languages and enable KONTYX.

Automatic AI translation is disabled by default. Existing available subtitles are free; new AI translations can use trial allowance or Wallet credit.

## Releases and source

| Plugin version | Tested server | Source |
| --- | --- | --- |
| 1.0.0.0 | 10.11.11 | [Source archive](KONTYX.Subtitles-1.0.0.0-source.zip) |
| 1.1.0.0 | 12.4 | [Source archive](KONTYX.Subtitles-1.1.0.0-source.zip) |

Both archives contain the corresponding published source. See the README inside each archive for build instructions. The plugin sends media identification and release metadata, not media files, to KONTYX. Keep your connection token private.

- [Website and setup guide](https://subs.kontyx.gr/jellyfin/)
- [Greek setup guide](https://subs.kontyx.gr/jellyfin/el/)
- [Repository manifest](https://subs.kontyx.gr/jellyfin/manifest.json)

Not affiliated with or endorsed by the Jellyfin project.
