# Leonida Media Builder v0.3.0

## Live TV with the builder closed

**Leonida Live 1.0.0** is an optional plugin for Jellyfin Server 12.2.0. It opens a tuner when a channel is requested and releases it on disconnect. Jellyfin and your tuner must remain online. Movies, episodes, radio and direct streams work without the plugin.

- **Windows:** Download `Leonida.Media.Builder.exe`. It includes the plugin DLL under **TV Stations → Library → Jellyfin live TV…**.
- **Jellyfin administrators:** Download `Leonida.Live.v1.0.0.zip`, open `INSTALL.md` and copy the enclosed `Leonida Live_1.0.0.0` folder to the server's active `plugins` directory. Use one installation method only.
- **Verification:** `SHA256SUMS.txt` lists the checksums for both downloads.

Restart Jellyfin when idle, confirm the plugin is active, then open **TV Stations → Jellyfin** and add live channels. Existing users can keep their lineup. Run **Sync TV** once to publish reusable links. The playlist contains a plaintext API key and FTP is unencrypted. Use a dedicated key on a trusted network.

Tested with eight HDHomeRun PRIME channels on Jellyfin 12.2.0, including switching back to a previous channel. In-game PS5 playback was confirmed for National Geographic (channel 621), the Jellyfin movie *American Psycho* and a local episode of *Beavis and Butt-Head* (*Cow Tipping*).

## Other changes

- Jump through Jellyfin movies and episodes with the preview timeline or skip ten seconds with the left and right arrow keys. The PS5 still receives the console-compatible stream.
- Right-click a local video and choose **Re-encode for compatibility…** to create a separate copy. The converter now selects this profile automatically for non-square pixels, high frame rates and unsupported pixel formats.
- Interrupted radio downloads preserve the previous local file until the new file has the expected size.

- Manage eight personal radio stations alongside Leonida Play. Import whole folders without the old 256-song cap. Leonida documents 2,000 songs per personal station.
- Preview local, PS5 and Jellyfin media in the app. Browse Live TV, Movies and TV Shows separately.
- Sync radio, TV or both. The v0.7.1 TV playlist goes to `/data/leonida/mods/tv/m3u/tv.m3u`; the legacy root playlist is preserved.
