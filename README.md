# KONTYX Subtitles for Jellyfin

An independent third-party subtitle provider plugin for Jellyfin. Connect a KONTYX account to find available subtitles for movies and TV episodes in your preferred language. The KONTYX service supports 80 language codes; subtitle availability depends on the source, media edition and language.

Optional AI translation uses the hosted KONTYX service. The plugin is licensed GPL-3.0-only; the hosted service is separate.

## Install

1. Open Jellyfin Dashboard > Plugins > Repositories.
2. Add a repository named KONTYX using this URL:

   https://subs.kontyx.gr/jellyfin/manifest.json

3. Open the plugin catalog, install KONTYX Subtitles, and restart Jellyfin.
4. Sign in at https://subs.kontyx.gr/subtitles and create a Jellyfin connection token under Integrations.
5. Paste the token in the KONTYX plugin settings and save.
6. In Dashboard > Libraries > Manage Library > Subtitle Downloads, choose the desired languages and enable KONTYX.

Automatic AI translation is disabled by default. Keep your connection token private.

## Latest plugin versions

| Plugin version | Jellyfin compatibility | Package | Corresponding source |
| --- | --- | --- | --- |
| 1.0.1.0 | 10.11.11 | [Download](https://subs.kontyx.gr/jellyfin/releases/KONTYX.Subtitles-1.0.1.0-jellyfin-10.11.11.zip) | [Source archive](https://subs.kontyx.gr/jellyfin/source/KONTYX.Subtitles-1.0.1.0-source.zip) |
| 1.1.1.0 | 12 series (target ABI 12.0.0.0) | [Download](https://subs.kontyx.gr/jellyfin/releases/KONTYX.Subtitles-1.1.1.0-jellyfin-12.zip) | [Source archive](https://subs.kontyx.gr/jellyfin/source/KONTYX.Subtitles-1.1.1.0-source.zip) |

The current versions introduce download protocol 2, including duplicate checks without downloads, explicit final delivery, and pricing and Wallet messages. The repository URL above provides the current installation manifest. See the README inside the corresponding source archive for build instructions.

## Pricing

Plugin installation is free. The current service includes five free subtitle downloads per month per account. Additional eligible new subtitle downloads cost €0.05 through the KONTYX Wallet (minimum top-up €5). Optional new AI translations are charged separately according to the service terms and account balance.

[Sign in](https://subs.kontyx.gr/subtitles/login) | [Create account](https://subs.kontyx.gr/subtitles/signup) | [Download pricing](https://subs.kontyx.gr/subtitles/download-pricing)

## Development disclosure

The plugin was primarily developed with AI-assisted coding tools. KONTYX has tested the resulting plugin; the hosted service and its implementation remain separate from this repository.

The plugin sends media identification and release metadata, not media files, to KONTYX. See the service [privacy policy](https://subs.kontyx.gr/subtitles/legal/privacy) and [terms](https://subs.kontyx.gr/subtitles/legal/terms).

## Previous versions

- [1.0.0.0 source archive](KONTYX.Subtitles-1.0.0.0-source.zip)
- [1.1.0.0 source archive](KONTYX.Subtitles-1.1.0.0-source.zip)

Not affiliated with or endorsed by the Jellyfin project.
