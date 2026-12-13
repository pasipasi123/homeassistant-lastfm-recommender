# Last.fm Recommender

Rediscover forgotten favorites from your Last.fm history. Runs locally as a Home Assistant OS app.

**Last.fm Pro required:** the account that owns your Last.fm API key must have an active Pro subscription for history sync and album metadata updates. Since 1 December 2026, these read methods require Pro even though scrobbling remains free. Without Pro, Last.fm returns HTTP 403 / error code 33. Previously imported history and recommendations remain available locally. [Last.fm's announcement](https://support.last.fm/t/api-update-pro-will-not-be-required-to-use-scrobbling-methods/121188).

For the recommended setup, enter your Last.fm username/API key and Spotify Client ID/Secret in **Configuration**, set `spotify_market` to your Spotify account country, then start the app. Spotify credentials enable automatic album-link discovery; without them, album links need to be pasted and confirmed manually. Playback uses your existing SpotifyPlus integration and its own authentication.

Enable **Show in sidebar**, open **Music**, then select and save your SpotifyPlus player in Music's **Settings**. Album matching runs gradually in the background; review uncertain editions under **Album library**.

Choose **Light**, **Dark** or **Colorful** under **Music → Settings → Appearance**. The theme applies immediately and is remembered in this browser.

See [DOCS.md](DOCS.md) for installation, options, API and SpotifyPlus playback setup.
