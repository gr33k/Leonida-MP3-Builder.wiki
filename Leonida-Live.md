# Leonida Live 1.0.0 — Jellyfin server plugin

Install this optional plugin **on the Jellyfin server** to watch live tuner channels from Leonida's PS5 TV menu. After the first sync, you can close Leonida Media Builder and turn off the Windows PC. Jellyfin and the tuner must stay online. If your PC hosts Jellyfin, that PC still needs to run the server.

Skip the plugin for radio, local videos, Jellyfin movies and episodes, or direct HLS and MPEG-TS streams.

## Before installing

- **Tested versions:** Jellyfin Server 12.2.0, Leonida Media Builder 0.3.0 and an HDHomeRun PRIME. The playlist targets Leonida Menu v0.7.1. Other Jellyfin versions may require a different plugin build.
- In Jellyfin, open **Dashboard → Live TV**. Configure your tuner and confirm a channel plays in Jellyfin's own player. Allow live TV and video/audio transcoding for the playback user.
- Use a server address reachable from **both** the builder and PS5. Prefer HTTPS with a trusted certificate. `localhost` on the PS5 would point to the console itself.
- The plugin uses Jellyfin's existing internal HTTP port on `127.0.0.1` inside the server or container. It adds no listening port. Keep the internal listener available even if a reverse proxy handles HTTPS.
- **Protect the API key.** The PS5 playlist and exported M3U files contain a working Jellyfin key in plain text. FTP is unencrypted. Use a dedicated, revocable key on a trusted network. Treat playlist backups, URLs, screenshots and proxy logs as sensitive.

## 1. Install once

1. Download `Leonida.Live.v1.0.0.zip` from the Leonida Media Builder v0.3.0 release and extract it to a temporary folder. The archive contains this guide and a folder named `Leonida Live_1.0.0.0`.
2. Find the **active Jellyfin data directory** using the server dashboard or startup log. Open its `plugins` directory. The right directory usually contains folders for your other installed plugins.
3. Copy the extracted `Leonida Live_1.0.0.0` folder into `plugins`. Check that the DLL is exactly one level below `plugins`:

   ```text
   plugins/
     Leonida Live_1.0.0.0/
       Jellyfin.Plugin.LeonidaLive.dll
   ```

   For Docker or a NAS, copy it into the persistent host folder mapped to the container's data directory. For example, if `/config` maps to `/volume1/docker/jellyfin` and Jellyfin reports `/config/data` as its data directory, use `/volume1/docker/jellyfin/data/plugins/`. Other images may use `/config/plugins/`. Check the actual data directory before copying. Give Jellyfin read access to the DLL and write access to its plugin directory.
4. When no one is watching or recording, restart Jellyfin or its container. In **Dashboard → Plugins → My Plugins**, verify **Leonida Live** is active. There is no separate plugin configuration page.

**Windows app alternative:** In **TV Stations → Library → Jellyfin live TV…**, save the bundled DLL. Create the folder shown above yourself and put the DLL inside it. Both methods install the same plugin; use only one. The PS5 only needs the playlist.

## 2. Configure Media Builder

1. In Jellyfin **Dashboard → API Keys**, create a key for Leonida. Keep it private. An existing dedicated key also works.
2. Open **TV Stations → Jellyfin**. Enter your Jellyfin address, including its base path if configured, and the API key. **Remember in Windows Credential Manager** is optional and protects the saved PC copy only.
3. Select **Live TV channels → Fetch**. In **Live TV**, search and tick the channels, then choose **Add selected**. If you already imported the channels, skip this step. Fetch hides existing entries.
4. In **Settings**, set the PS5 FTP address and port, test the connection and save. Start FTP on the console if necessary.
5. Click **Sync TV**. Review the replacement and key warning. If the app says live channels will be skipped, decline and check the troubleshooting section. Otherwise approve the update. **Sync all** runs the same operation plus radio sync.

The builder detects the plugin and selects a Jellyfin user with live-TV access, preferring an administrator. The app writes reusable channel links to `/data/leonida/mods/tv/m3u/tv.m3u`. It leaves the legacy `/data/leonida/tv.m3u` in place. No tuner is reserved during sync.

## 3. Verify playback

1. In **Library → Compare with PS5**, look for **In playlist** beside each live channel.
2. With the plugin active, run **Playlist → Check all sources** to test the server links one at a time. This temporarily uses a tuner. A desktop preview alone can work without the plugin.
3. Close the builder. Open **TV Menu → M3U channels** on PS5, select a channel, change channels, then return to the first. Use the in-game TV controls to switch past Weazel News to custom TV.

When you select a channel, the plugin opens a tuner session, streams through Jellyfin and requests release when you disconnect. It targets H.264 up to 720p30 with stereo AAC in MPEG-TS. You only need another sync after changing channels in your lineup, server address, playback user or key. Normal channel switching requires no desktop action.

## Troubleshooting

- **Needs plugin / plugin unavailable:** Confirm the correct folder, one copy of the DLL, server restart and active plugin status. Check the API key, server address and live-TV permission. If using a reverse proxy, allow the Jellyfin base path plus `/Leonida/Capabilities` and `/Leonida/Live/`, preserve query parameters and allow long streaming responses. Disable response buffering for live video.
- **Login / HTTP 401 or 403:** Update the dedicated key under **Jellyfin → Apply settings**, verify permissions and sync again. Revoke exposed keys immediately.
- **HTTP 502 or 503 / no picture:** Test the channel in Jellyfin. Check tuner availability, recordings, transcoding logs and the internal HTTP listener. A channel may take several seconds to tune. Protected broadcasts may be unavailable.
- **PC works but PS5 fails:** Verify the server URL resolves from the PS5 network and the console can reach the server. Check the playlist path and reload the TV menu. An **OK** probe verifies a short sample; it cannot confirm in-game playback.

## Upgrade or remove

Wait for playback and recordings to end. Stop Jellyfin, move the old Leonida Live folder outside `plugins`, install the replacement folder if upgrading, then start Jellyfin. Verify the plugin status and test a channel. To roll back, restore the previous folder with the server stopped.

Removing the plugin disables its live links. Remove those channels from the builder and sync the remaining streams. If no streams remain, use **Library → Manage PS5 files → Remove tv.m3u** to remove the old managed playlist. Revoke the dedicated key if no other Jellyfin links need it.
