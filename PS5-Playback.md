# Watching TV on PS5

These screenshots show three playback sources in Leonida. **Playing** marks the active item. The number in the top right shows its position in the list.

## Jellyfin movie

Open **All channels** and select a movie. Here, *American Psycho* is playing as entry 13 of 17. Movies and episodes stream from Jellyfin without the live TV plugin.

![American Psycho playing in Leonida’s All channels menu](https://raw.githubusercontent.com/gr33k/Leonida-MP3-Builder/refs/heads/master/assets/ps5-jellyfin-movie.jpg)

## Jellyfin live TV

Tuner channels appear in the same list. Selecting channel 621, National Geographic, starts a live stream through [Leonida Live](Leonida-Live). The Windows builder can stay closed.

![National Geographic channel 621 marked Playing on PS5](https://raw.githubusercontent.com/gr33k/Leonida-MP3-Builder/refs/heads/master/assets/ps5-jellyfin-live.jpg)

## Local video

Open **All videos** for files stored on the console. Here, *Cow Tipping* is playing from the PS5. Local files need no Jellyfin connection.

![Cow Tipping playing in Leonida’s All videos menu](https://raw.githubusercontent.com/gr33k/Leonida-MP3-Builder/refs/heads/master/assets/ps5-local-video.jpg)

## If a local video stalls

In Media Builder, right-click the local video and choose **Re-encode for compatibility…**. Run **Sync TV**, then select the new copy by name. We verified this profile with *Wall of Youth*. The screenshot shows the short test filename at position 9; the original remains at position 1.

![Wall of Youth compatibility copy marked Playing at position 9](https://raw.githubusercontent.com/gr33k/Leonida-MP3-Builder/refs/heads/master/assets/ps5-wall-of-youth.jpg)

Reopen the list after adding a file and check the total count. Long names can be truncated. If a video plays from the beginning but fails on subsequent attempts, check `/data/leonida/tvm.log` for the filename, starting offset and a `nothing for 12 s` message. A repeated stall at the same offset may indicate a resume problem. Keep logs private because they may contain authenticated URLs. Avoid deleting the entire `.resume` file: it stores positions for multiple videos.
