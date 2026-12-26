# Leonida Live for Jellyfin 1.0.0 — live TV plugin

The download is `Leonida.Live.v1.0.0.zip`. Jellyfin lists the installed plugin as **Leonida Live**. Version 1.0.0 refers to the plugin; the tested server version is Jellyfin 12.2.0.

Install this optional plugin **on the Jellyfin server** to watch live tuner channels from Leonida's PS5 TV menu. After the first sync, you can close Leonida Media Builder and turn off the Windows PC. Jellyfin and the tuner must stay online. If your PC hosts Jellyfin, that PC still needs to run the server.

Skip the plugin for radio, local videos, Jellyfin movies and episodes, or direct HLS and MPEG-TS streams.

**Downloads:** [Leonida Live ZIP](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/Leonida.Live.v1.0.0.zip) · [Windows builder](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/Leonida.Media.Builder.exe) · [Leonida Menu v0.7.1](https://github.com/gr33k/Leonida-Media-Builder/releases/download/v0.3.0/LeonidaMenu_v0.7.1.zip)

The ZIP is for manual installation. You don't need a plugin repository, a separate service or the .NET SDK. Install the DLL only on the machine running Jellyfin. For the console menu, follow the `README.txt` inside the separate menu archive.

## Before installing

- **Tested versions:** Jellyfin Server 12.2.0, Leonida Media Builder 0.3.0 and an HDHomeRun PRIME. The playlist targets Leonida Menu v0.7.1. Other Jellyfin versions may require a different plugin build.
- In Jellyfin, open **Dashboard → Live TV**. Configure your tuner and confirm a channel plays in Jellyfin's own player. Allow live TV and video/audio transcoding for the playback user.
- Use a server address reachable from **both** the builder and PS5. Prefer HTTPS with a trusted certificate. `localhost` on the PS5 would point to the console itself.
- The plugin uses Jellyfin's existing internal HTTP port on `127.0.0.1` inside the server or container. It adds no listening port. Keep the internal listener available even if a reverse proxy handles HTTPS.
- **Protect the API key.** The PS5 playlist and exported M3U files contain a working Jellyfin key in plain text. FTP is unencrypted. Use a dedicated, revocable key on a trusted network. Treat playlist backups, URLs, screenshots and proxy logs as sensitive.

### First-time tuner setup

1. Sign in to Jellyfin as an administrator. In **Dashboard → Live TV**, add a tuner device. For an HDHomeRun, choose the discovered device or enter its LAN address. Save and let Jellyfin import the lineup.
2. In **Dashboard → Users**, open the playback account. Check Live TV access and permission to play audio and video that require transcoding. Under **Dashboard → Playback → Transcoding**, use the same working FFmpeg settings as your other clients.
3. Open **Live TV → Channels** in Jellyfin itself. Play a channel, change channels and stop playback to free the tuner. Resolve any tuner or transcoding error here before installing the plugin.

### Find the right plugins folder

In the Jellyfin dashboard, open **Paths** or check the startup log for **Program data path**. Append `plugins` to that path. These are examples; the path reported by your instance takes priority.

| Server | Where to copy the extracted folder | How to restart when idle |
| --- | --- | --- |
| Windows service | Usually `C:\ProgramData\Jellyfin\Server\plugins\`. For a tray or portable install, use its reported data path. | Open Services, select Jellyfin Server and choose **Restart**. For a tray install, exit and start Jellyfin again. |
| Linux package | Usually `/var/lib/jellyfin/plugins/`. Ensure the `jellyfin` service user can traverse the folder and read the DLL. | Restart `jellyfin` in the service manager or run `sudo systemctl restart jellyfin`. |
| Docker / Compose | Inspect the container's **Mounts**. If the data path is `/config`, use `plugins/` under the host's `/config` mount. For `/config/data`, use `data/plugins/` under that mount. | Restart only the Jellyfin container from your container manager or use `docker compose restart jellyfin` if the service is named `jellyfin`. |
| Synology / NAS | In Container Manager, open Jellyfin's volume settings. Use File Station to open the host folder mapped to `/config`, then follow the Docker rule above. | Restart Jellyfin in Container Manager. Keep the configuration volume attached. |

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

1. In Jellyfin **Dashboard → API Keys**, click **+**, enter `Leonida Media Builder` as the app name and save. Copy the key privately. An existing dedicated key also works. Jellyfin API keys have broad server access; a separate key lets you revoke this one independently.
2. Open **TV Stations → Jellyfin**. Enter your Jellyfin address, including its base path if configured, and the API key. **Remember in Windows Credential Manager** is optional and protects the saved PC copy only.
3. Select **Live TV channels**. For on-demand playback also select **Movies and episodes**. Click **Fetch**, search the **Live TV**, **Movies** and **TV Shows** tabs, tick your choices, then choose **Add selected**. Existing entries are hidden. If you already have a lineup, use **Apply settings** to update its key.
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
- **Missing or incompatible plugin:** Check **Dashboard → Logs** after restart for `Leonida Live`. Verify the server version, service permissions and folder depth. On Windows, if the downloaded ZIP has an **Unblock** checkbox under Properties, verify the release checksum before unblocking and extracting again. Do not install a second copy from the EXE.
- **No channels in Fetch:** Confirm the server has imported the tuner lineup, Live TV is selected and the entries are not already in the builder. Try clearing the tab search.
- **Changing a key:** Create a replacement, use **Apply settings**, then **Sync TV** and check playback. Revoke the old key and discard any exported playlists containing it. If a key was exposed, revoke it immediately.
- **Login / HTTP 401 or 403:** Update the dedicated key under **Jellyfin → Apply settings**, verify permissions and sync again. Revoke exposed keys immediately.
- **HTTP 502 or 503 / no picture:** Test the channel in Jellyfin. Check tuner availability, recordings, transcoding logs and the internal HTTP listener. A channel may take several seconds to tune. Protected broadcasts may be unavailable.
- **PC works but PS5 fails:** Verify the server URL resolves from the PS5 network and the console can reach the server. Check the playlist path and reload the TV menu. An **OK** probe verifies a short sample; it cannot confirm in-game playback.

## Upgrade or remove

Wait for playback and recordings to end. Stop Jellyfin, move the old Leonida Live folder outside `plugins`, install the replacement folder if upgrading, then start Jellyfin. Verify the plugin status and test a channel. To roll back, restore the previous folder with the server stopped.

Removing the plugin disables its live links. Remove those channels from the builder and sync the remaining streams. If no streams remain, use **Library → Manage PS5 files → Remove tv.m3u** to remove the old managed playlist. Revoke the dedicated key if no other Jellyfin links need it.
