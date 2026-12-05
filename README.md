<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/logos/SVG/jellyfin-horizontal--color-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/logos/SVG/jellyfin-horizontal--color-on-light.svg">
    <img src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/logos/SVG/jellyfin-horizontal--color-on-light.svg" width="320" alt="Jellyfin logo">
  </picture>
</p>
<p align="center">
  Jellyfin is the Free Software Media System that puts you in control of managing and streaming your media.<br>
  <a href="https://jellyfin.org/">https://jellyfin.org/</a>
</p>

# Jellyfin Installation and Configuration on a QNAP NAS

This tutorial outlines the installation and configuration of [Jellyfin](https://jellyfin.org/) on a QNAP TS-433, running in [Container Station](https://www.qnap.com/en-us/software/container-station) as a Docker Compose application. The server is set up for **Direct Play**, with [Tailscale](https://tailscale.com/docs/features/subnet-routers) used for access away from home so the NAS itself is never exposed to the public internet.

Commands and settings below follow the official Jellyfin and QNAP Container Station documentation. Replace placeholders such as `<nas-ip>`, `<YourDataVolume>`, `<YourShare>`, and `<Your/Timezone>` with values from your own network and NAS.

## Overview

To set up Jellyfin on the NAS, you will need to do the following:

1. Update QTS and reboot, then install Container Station from the App Center.
2. Create persistent config and cache folders, and note the real path of your media share.
3. Create a Container Station **Application** from a Docker Compose YAML file, using host networking and a read-only media mount.
4. Complete the setup wizard at `http://<nas-ip>:8096`, then add libraries and let metadata scan.
5. Install official clients on your phone, computer, and console.
6. (Optional) Leave an existing Plex server running while you test, then stop Plex once you are satisfied.
7. (Optional) Reach the server away from home through a Tailscale subnet router, with no port forwarding, UPnP, or myQNAPcloud.

## Hardware and Direct Play

- **Hardware:** QNAP TS-433, a four-bay NAS with a 64-bit ARM Cortex-A55 quad-core 2.0 GHz CPU, a Mali-G52 GPU, and 4 GB of RAM (not expandable).
- **Operating system:** QTS, kept up to date, with Container Station installed from the official App Center.
- **Network:** Give the NAS a reserved or static IPv4 address on your LAN so clients always know where the server lives. This guide uses `<nas-ip>` as a placeholder for that address.

This chip does not have reliable **hardware transcoding** for Jellyfin. Jellyfin's documented hardware acceleration methods are Intel Quick Sync, NVIDIA NVENC, AMD AMF, VA-API, Apple Video Toolbox, and Rockchip RKMPP. The TS-433 is not in that list, so Jellyfin cannot lean on the GPU the way QNAP's own multimedia tools sometimes can. Software transcoding on a quad-core Cortex-A55 with 4 GB of RAM is also a poor fit: a single 1080p or 4K convert can stall playback and crowd out other NAS work.

The practical approach is [Direct Play](https://jellyfin.org/docs/general/clients/codec-support/): the client plays the file as it is stored, with no video encode on the server. 4 GB of RAM is plenty for that, because the server is mostly reading files from disk and handing them to the client.

To stay on Direct Play:

- Prefer clients that can Direct Play the formats you actually keep, especially **H.264** (widely supported) and **HEVC / H.265** (well supported in the official iOS app, [Jellyfin Media Player](https://jellyfin.org/downloads/), Safari, and the Xbox app; support in some browsers is limited or needs a vendor extension).
- Official apps generally Direct Play more than a web browser. On a Mac, Jellyfin Media Player is usually a better match than Chrome or Firefox, particularly for HEVC, MKV, and a wider set of audio codecs.
- Watch the subtitle format. Text subtitles such as **SRT** can often be overlaid by the client. Image-based subtitles such as **PGS** or **VobSub**, and some styled **ASS/SSA** tracks, may force the server to burn the subtitles into the video. That is one of the heaviest things Jellyfin can ask a CPU to do. If playback starts transcoding when you turn subtitles on, switch to a text track, pick a client that can render the existing track, or leave subtitles off.
- After a title starts, open **Playback Info** (or the equivalent on that client) and confirm it says Direct Play. If you see a transcode, the client, container, audio, or subtitles are the first things to change, not the server hardware.

<!-- screenshot: Playback Info showing Direct Play -->

## What you need

- QNAP TS-433 (or another QNAP NAS that can run Container Station)
- Media already stored in a regular shared folder on the NAS
- A computer on the same LAN, used to update QTS, create the application, and finish the setup wizard
- (Optional) Official Jellyfin clients on an iPhone, a Mac, and an Xbox
- (Optional) A device on the LAN that already advertises your LAN as a Tailscale subnet route, if you want access away from home. This guide uses a Raspberry Pi for that role; the subnet router steps live in the [Pi-hole repository](https://github.com/Aaron-Myers011/Pi-Hole)

## Update QTS and install Container Station

Before adding any containers, install pending QTS updates and reboot if the NAS asks you to. A current firmware release avoids starting from a known-buggy Container Station or Docker engine.

Then open the **App Center**, find **Container Station**, and install it. Open Container Station once so it can finish its first-run setup.

<!-- screenshot: App Center, Container Station installed -->

## Create folders and find the media path

Jellyfin needs two writable directories for its own data, plus a mount of the folder that already holds your videos.

On a QNAP NAS, Container Station's default shared folder is `/share/Container`. Create the config and cache directories first, either in File Station or over SSH:

```bash
mkdir -p /share/Container/jellyfin/config /share/Container/jellyfin/cache
```

The media mount should point at the **actual** folder that contains your files, not at QNAP's Multimedia app share. If you already point another media server such as Plex at those folders directly, use the same path. A typical layout is a `Videos` folder with `Movies` and `Anime` underneath it.

QNAP often exposes a friendly path such as `/share/<YourShare>` that is a symlink into the volume, for example under `/share/<YourDataVolume>/`. Either path can work if it resolves to the same files, but the YAML should use a path you have confirmed. Over SSH:

```bash
ls -l /share
```

```bash
readlink -f /share/<YourShare>
```

In File Station, the folder's Properties window is another way to confirm where that share lives on disk. Replace `<YourDataVolume>` and `<YourShare>` in the YAML with the values you find. If the media lives at `.../<YourShare>/Videos`, that is the path to mount.

<!-- screenshot: File Station, Videos folder properties showing the share path -->

## Create the application from YAML

In Container Station, applications are Docker Compose stacks defined by a YAML file. This is the path used here, rather than creating a single container through the click-through form.

1. In Container Station, open **Applications** and click **Create**.
2. Set the application name to `jellyfin`. Names may be 1–32 characters and can include lowercase letters, numbers, hyphens, and underscores.
3. Paste the YAML below, then click **Validate** so Container Station can highlight any formatting errors.
4. Click **Create** and wait for the image to pull. The official `jellyfin/jellyfin` image is published for multiple architectures, including 64-bit ARM, so Container Station should pull an ARM build for the TS-433.

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    network_mode: host
    volumes:
      - /share/Container/jellyfin/config:/config
      - /share/Container/jellyfin/cache:/cache
      - /share/<YourDataVolume>/<YourShare>/Videos:/videos:ro
    environment:
      - TZ=<Your/Timezone>
    restart: unless-stopped
```

<!-- screenshot: Container Station YAML editor -->

What each line is doing:

- **`image: jellyfin/jellyfin:latest`** uses the [official Jellyfin container](https://jellyfin.org/docs/general/installation/container/). The `latest` tag tracks the current stable release, including major and minor updates. You can pin a major or minor tag later (for example `10` or `10.11`) if you want slower, more predictable upgrades.
- **`container_name: jellyfin`** gives the container a fixed name in Container Station and in Docker.
- **`network_mode: host`** puts the container on the NAS network stack instead of a private bridge. Jellyfin then listens on the NAS itself at port **8096** (HTTP) and can use UDP **7359** for local client discovery. Official Jellyfin docs note that host networking is required for DLNA; it also avoids a separate port-mapping step. Do not also add a `ports:` list when host networking is set, because those mappings are ignored.
- **`/share/Container/jellyfin/config:/config`** and **`.../cache:/cache`** persist Jellyfin's database, settings, and cache on the NAS share. If you remove the application and create it again from the same YAML, those folders are reused and you do not have to repeat the setup wizard.
- **`.../Videos:/videos:ro`** bind-mounts your media into the container at `/videos`. The `:ro` flag is read-only, so Jellyfin can read and stream the files but cannot modify or delete them on disk.
- **`TZ=<Your/Timezone>`** sets the container time zone to an [IANA time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) in `Area/Location` form, so scheduled tasks and timestamps match the rest of the household.
- **`restart: unless-stopped`** starts the container again after a reboot or a crash, unless you have stopped it yourself.

Once the application shows as running, the web UI should be reachable at `http://<nas-ip>:8096`.

### Editing the application later

To change the YAML (a new mount, a pinned image tag, and so on), open the application in Container Station and use the menu next to **Edit**, then **Recreate**. Update the YAML, then click **Update**.

You can also remove the application and create it again from the same file. Because `/config` and `/cache` live on the share, the admin account, libraries, and watched-status data survive either path. Do not delete those two folders unless you intend to start over.

## Setup wizard and libraries

Open `http://<nas-ip>:8096` in a browser on your LAN. The [setup wizard](https://jellyfin.org/docs/general/post-install/setup-wizard/) walks through the first run.

1. Choose the language for this browser session.
2. Create the administrator account and give it a strong, unique password. This account can change server settings; later you will add separate accounts for everyday watching.
3. Add media libraries, or skip this page and add them afterward. To add one, click **+**, set a **Content Type** and **Display Name**, then add a folder.
   - **Movies**, content type **Movies**, folder `/videos/Movies`.
   - **Anime**, content type **Shows**, folder `/videos/Anime`. Anime is a show library because it is stored and scanned as series and episodes, not as a flat movie list.
4. Set a preferred metadata language. This is only a default; each library can override it later.
5. On the networking page, leave **automatic port mapping** off. That option uses UPnP, which Jellyfin recommends disabling unless you specifically need it, and this setup does not. You do not need to publish the server to the public internet. If a client that reaches the NAS through a VPN or subnet router is later treated as remote, you can enable **Allow remote connections** in the dashboard while still leaving UPnP and router port forwarding off.

<!-- screenshot: setup wizard, administrator account -->

<!-- screenshot: adding the Movies library -->

<!-- screenshot: adding the Anime library with content type Shows -->

The server then scans the folders and downloads metadata. That can take a while the first time, especially for a large anime library. You can watch progress from the dashboard. To add another library later, go to **Dashboard > Libraries** (under Server), click **Add Media Library**, and use the same content-type and folder pattern, for example `/videos/TV` as **Shows**.

<!-- screenshot: dashboard after the metadata scan -->

If a folder you mounted does not appear in the folder picker, the usual causes are a typo in the volume path, mounting QNAP's Multimedia share instead of the real folder, or creating the application before the config directories existed. Fix the YAML, Recreate the application, and try again. Read-only (`:ro`) is not the problem here; Jellyfin only needs write access to `/config` and `/cache`.

## Running alongside Plex

Jellyfin and Plex can run at the same time while you test. They use different ports (Jellyfin is **8096**; Plex is typically **32400**), and both can read the same media folders, especially when Jellyfin's mount is read-only. Point each client at the server you mean to use, compare Direct Play and library results, and stop Plex from the Plex settings or the QNAP App Center once you are ready to make Jellyfin the daily driver.

## Clients

Install an official client and sign in with the server address `http://<nas-ip>:8096`. A current list is on the [Jellyfin downloads page](https://jellyfin.org/downloads/).

- **iPhone:** [Jellyfin for iOS](https://jellyfin.org/downloads/) from the App Store.
- **Mac:** the web app in a browser at `http://<nas-ip>:8096`, or [Jellyfin Media Player](https://jellyfin.org/downloads/), the official desktop client. Jellyfin Media Player is the better default for Direct Play.
- **Xbox:** the official [Jellyfin for Xbox](https://jellyfin.org/downloads/) app from the Microsoft Store. Use the same server address. This is straightforward on the home LAN; a console that cannot join the tailnet will not use the remote-access path in the next section.

<!-- screenshot: official client connected (iPhone, Mac, or Xbox) -->

On the first launch, if the app does not discover the server automatically, add it manually with `http://<nas-ip>:8096`. Discovery uses UDP port 7359 and only works on the local network.

## Remote access with Tailscale

Do not forward port 8096 (or 8920) on the router, do not enable UPnP or Jellyfin's automatic port mapping, and do not publish the NAS through myQNAPcloud. Opening a Jellyfin port to the public internet is [not recommended](https://jellyfin.org/docs/general/post-install/networking/).

Remote access here uses a **Tailscale subnet router** on a Raspberry Pi that already sits on the LAN. The Pi advertises the home LAN to the tailnet, so a phone or laptop that is connected to Tailscale can open `http://<nas-ip>:8096` from anywhere, using the same address as at home. The NAS does not run Tailscale itself, and it does not need an inbound port on the public internet.

The full subnet router steps, including IP forwarding, advertising the LAN, approving the route in the Tailscale admin console, and enabling **Use Tailscale subnets** on each client, are in the [Pi-hole Installation and Configuration](https://github.com/Aaron-Myers011/Pi-Hole) guide. Follow that write-up rather than repeating the commands here. In short: advertise `<your-LAN-subnet>` from the Pi, approve the route, and turn on subnet use on the client. After that, `http://<nas-ip>:8096` should load on cellular or another network just as it does on the LAN.

<!-- screenshot: a tailnet client opening the Jellyfin UI at the NAS address, with addresses cropped or omitted -->

## Security notes

- Keep **QTS** and Container Station up to date, and reboot when the NAS requires it for an update.
- Install and periodically run QNAP's **Security Counselor** and **Malware Remover** from the App Center.
- Use a strong, unique password on the Jellyfin administrator account. Do not reuse it for day-to-day watching.
- Add separate, non-admin users under **Dashboard > Users** for everyone who only needs to watch. Give each account its own password, and leave server-management privileges off. You can also limit a user to specific libraries, and leave media deletion disabled unless you have a reason to allow it.
- Do not expose the admin account, the Jellyfin port, or the QTS UI to the public internet. Stay on the LAN or on the tailnet.

## Troubleshooting

### The web UI does not load

- Confirm the application is **running** in Container Station, then retry `http://<nas-ip>:8096` from a device on the same LAN.
- Confirm the NAS still has the reserved address you expect, and that you are not adding an extra path such as `/web` by hand unless the UI redirects you there.
- Host networking means the port is on the NAS itself. If something else is already bound to 8096, the container may not listen correctly; check the application's **Logs** tab.

### Libraries are empty or the folder picker is missing `/videos`

- Recheck the media volume in the YAML. The right-hand side of the mount is `/videos`, so library folders are `/videos/Movies` and `/videos/Anime`, not the NAS path.
- Confirm you mounted the regular shared folder that actually holds the files, not the Multimedia app's library view.
- Recreate the application after fixing the path. Config in `/share/Container/jellyfin/config` is left in place.

### Playback stutters, or the dashboard shows a transcode

- Open **Playback Info** and see whether the client is Direct Playing. If it is transcoding, try Jellyfin Media Player or another official app, a file in H.264 or HEVC that the client supports, or a text subtitle track instead of PGS, VobSub, or a styled ASS/SSA track.
- On this NAS, a transcode is a signal to change the client or the file, not to turn on hardware acceleration.

### It works at home but not away

- Confirm the phone or laptop is connected to Tailscale, the subnet route is approved, and **Use Tailscale subnets** is enabled on that client. See the [Pi-hole guide](https://github.com/Aaron-Myers011/Pi-Hole) for the exact checks.
- If the page loads but Jellyfin refuses the login, enable **Allow remote connections** for that user (and on the server, if you left it off in the wizard). Leave automatic port mapping off.

### The container did not start after a QTS update

- Open Container Station and start the `jellyfin` application if it is stopped. `restart: unless-stopped` should bring it back after a normal reboot, but a major firmware update can leave applications stopped until you start them once.

## What I learned

- The media already lived in a regular shared folder, with Plex pointed at those folders directly. Mounting that folder is the right approach; QNAP's Multimedia share is an extra layer this setup does not need.
- On a TS-433, Direct Play is the whole performance plan. Official client apps and compatible files matter more here than any transcoding toggle.
- 4 GB of RAM is comfortable when the server is only Direct Playing. It would not be comfortable as a software transcoding box.
- Defining Jellyfin as a Container Station application from YAML makes the setup easy to read and easy to rebuild. Because config and cache live on the share, removing and recreating the application is safe.
- Jellyfin and Plex can share the same files on different ports, which makes it possible to test one without committing to tearing the other down on day one.
- Remote access does not require opening the NAS to the internet. A Tailscale subnet router on the Raspberry Pi was enough for a phone or laptop to use `http://<nas-ip>:8096` away from home.

## Future ideas

- **More libraries.** Add TV, music, or other folders the same way as Movies and Anime, once those collections are organized on the share.
- **Pin an image tag.** Switching from `latest` to a minor tag such as `10.11` would make upgrades a deliberate YAML change instead of a surprise on the next pull.
- **Config backups.** A periodic copy of `/share/Container/jellyfin/config` would make a full NAS restore, or a move to another host, much less painful.
- **Hardware with real transcoding.** If a future client cannot Direct Play some titles, that is a reason to look at a different transcoding host. It is not something to force onto this ARM NAS.
- **Upgrade notes in this repo.** A short record of Container Station or Jellyfin version bumps, and any YAML changes that went with them, would keep this guide honest over time.

## References

- [Jellyfin documentation](https://jellyfin.org/docs/)
- [Jellyfin container installation](https://jellyfin.org/docs/general/installation/container/)
- [Setup wizard](https://jellyfin.org/docs/general/post-install/setup-wizard/)
- [Libraries](https://jellyfin.org/docs/general/server/libraries/)
- [Managing users](https://jellyfin.org/docs/general/server/users/adding-managing-users/)
- [Networking](https://jellyfin.org/docs/general/post-install/networking/)
- [Codec support and Direct Play](https://jellyfin.org/docs/general/clients/codec-support/)
- [Hardware acceleration](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/)
- [Jellyfin clients and downloads](https://jellyfin.org/downloads/)
- [How to use Container Station 3](https://www.qnap.com/en-us/how-to/tutorial/article/how-to-use-container-station-3)
- [QNAP TS-433](https://www.qnap.com/en-us/product/ts-433)
- [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [Pi-hole, Unbound, and Tailscale subnet router on a Raspberry Pi](https://github.com/Aaron-Myers011/Pi-Hole)
