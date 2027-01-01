# AraOS for the iOptron iMate

<img src="docs/araos-logo.png" alt="AraOS logo" width="240">

AraOS for the **iOptron iMate** (OrangePi 3 LTS / Allwinner H6): an
[Armbian](https://www.armbian.com/)-based **Debian 13 (Trixie)** image on a
mainline kernel - with the iMate's WiFi access point, full GPIO/power-port
support, and [AlpacaBridge](https://github.com/open-astro/AlpacaBridge)
preinstalled and ready to use.

You flash one image to a microSD, boot the iMate once, and it **installs itself
to the internal eMMC** - then you pull the SD and it runs from internal storage.
No SSH, no scripts, no configuration.

## Supported hardware

| Device | SoC | Storage | Status |
|--------|-----|---------|--------|
| iOptron iMate | Allwinner H6 (OrangePi 3 LTS) | 29 GB eMMC | Supported |

## Install

> ⚠️ **Installing erases everything on the iMate, including your photos.**
> The first time it starts from the SD card, the installer wipes the internal
> storage (eMMC) by itself. It doesn't ask first and doesn't make a backup.
> **Before you insert the SD card, copy your photos and anything else you want
> to keep to another computer.** The stock iOptron system can be put back later
> (see [Restore stock iOptron firmware](#restore-stock-ioptron-firmware)), but
> your files can't.

### 1. Download + flash

Grab the latest `openastro-imate.img.xz` from the [Releases](../../releases) page and
flash it to a microSD card (8 GB+) with [Raspberry Pi Imager](https://www.raspberrypi.com/software/),
[balenaEtcher](https://etcher.balena.io/), or `dd`:

```bash
xzcat openastro-imate.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
```

### 2. First boot - from the SD card (installs to eMMC)

**This step erases the internal storage.** If your photos are still on the iMate,
stop and copy them off first.

Insert the SD card, power on the iMate, and **watch the status LED**:

| LED | Meaning |
|-----|---------|
| 🔴🟢 **Red & green blinking** | Booting from the SD card - **do not remove the SD** |
| 🔴 **Red blinking** | Installing to eMMC - **do not remove the SD** |
| 🟢 **Solid green** | Install complete - power off and remove the SD card |

### 3. Second boot - without the SD card

With the SD card removed, power the iMate back on:

| LED | Meaning |
|-----|---------|
| 🔴🟢 **Red & green blinking** | Booting from the device (eMMC) |
| 🔴 **Solid red** | Normal operation (powered on) |

### 3. Remove the SD - done

When the LED is **solid green**, power off, **remove the microSD**, and power back on.
The iMate now boots AraOS from its internal eMMC. The SD card is no longer needed.

## First boot defaults

| Setting | Value |
|---------|-------|
| Hostname | `openastro` (`openastro.local` via mDNS) |
| Login | `astro` / `astro` - **change immediately:** `passwd` |
| WiFi AP | `OpenAstro-XXXX` (5 GHz, XXXX = last 4 hex of the WiFi MAC), password `12345678` |
| AP address | `172.24.1.1` (DHCP for clients) |
| Ethernet | DHCP |
| Status LED | Solid red = on |

**Connecting**

- **On the hotspot** (`OpenAstro-XXXX`): `ssh astro@172.24.1.1`. This works
  while the hotspot is on. It's off while the iMate is joined to a WiFi network.
- **On your network** (Ethernet or WiFi): `ssh astro@openastro.local`, or the
  IP address your router assigned. `.local` names work on macOS, iOS,
  Windows 10/11 and most Linux desktops.
- **`openastro.lan`** works only if your router registers device names
  (OpenWrt and GL.iNet do; many routers do not).
- **If you change the hostname**, use `<new-name>.local`.

## WiFi: what works on 2.4 GHz and 5 GHz

The iMate has one WiFi radio. It can use either band, but it does one job at a time: run its own hotspot, or join your WiFi network.

| | 2.4 GHz | 5 GHz |
|---|---|---|
| **Run its own hotspot** | ✅ Yes, switch to it in AlpacaBridge | ✅ Yes. It starts this way after installing |
| **Join your WiFi network** | ✅ Yes | ✅ Yes |
| **Hotspot and your network at the same time** | ❌ No, the WiFi chip can't | ❌ No, not with one on each band either |
| **Search for networks while the hotspot is on** | ❌ No, it lists what it found at startup | ❌ No, it lists what it found at startup |
| **Join a network that only allows WPA3** | ❌ No, set your router to WPA2 | ❌ No, set your router to WPA2 |
| **WiFi in general** | Reaches farther, slower (52 Mbit/s link in our test) | Shorter reach, faster (292 Mbit/s link in our test, joined to a network) |

✅ works, tested on a real iMate · ❌ no

The iMate can't see 6 GHz networks. If you have a WiFi 6E or 7 router, use its 2.4 or 5 GHz network.

**Which one should I use?**

- **At a dark site:** the hotspot. Switch it to 2.4 GHz if you need more reach, or if a device can't see it on 5 GHz.
- **At home:** join your 5 GHz network if the signal is good where the iMate sits, otherwise your 2.4 GHz network.
- **Hotspot and your network together:** connect the iMate to your network with an Ethernet cable and leave the hotspot on. If you saved a WiFi network before, press **Forget** next to it first. Otherwise the iMate joins it after a restart and the hotspot stays off.

### WiFi: hotspot and your home network

Everything is done from the **WiFi** card in the AlpacaBridge web UI (**Server Info** tab): pick a network, join it with its password, and manage the **Personal Hotspot**. No command line needed.

- While joined to your home network, the `OpenAstro-XXXX` hotspot is **off**.
  Reach the device through your network instead: the AlpacaBridge web UI is at
  `http://openastro.local:6800/` (or `http://<device-ip>:6800/` - find the
  address on your router).
- When your network is out of range - e.g. at a dark site - NetworkManager
  brings the hotspot back **automatically**; no action needed.
- To force the hotspot back while your network is in range, toggle
  **Personal Hotspot** on in the AlpacaBridge WiFi card (this disconnects the
  device from your network).
- **Don't switch Personal Hotspot off before you join a network.** Joining turns the hotspot off for you, and it can still come back at a dark site. If you switch it off yourself, it stays off, also after a restart, and away from home you then need an Ethernet cable to reach the iMate.
- **After a wrong WiFi password**, press **Forget** next to the network before you try again. Otherwise AlpacaBridge uses the same wrong password without asking ([AlpacaBridge #4415](https://github.com/open-astro/AlpacaBridge/issues/4415)).
- The iMate can't search for networks while the hotspot is on. The list then
  shows the networks it found when it started, and can take about half a minute
  to fill after a restart. If yours is missing, restart the iMate near your
  router. With an Ethernet cable connected you can also turn **Personal
  Hotspot** off and press **Scan Again**. The hotspot then stays off until you
  turn it back on.
- **After a restart**, the iMate looks for your saved network for about 30
  seconds, then starts the hotspot if it can't join. If your router comes on
  later than that, for example after a power cut, restart the iMate or join
  the hotspot and pick your network in AlpacaBridge. (Images up to `v2026.12.19`
  don't wait and can start on the hotspot even with your router in range.)

### Changing the hotspot band or name

In the **WiFi** card, choose **2.4 GHz** or **5 GHz** under **Personal Hotspot**. Your phone loses the connection for a moment; join the hotspot again. The image sets your country to US, so if you're somewhere else, choose your country there too.

**Only change the hotspot's name, password or band while the hotspot is on.** If you change them while the iMate is joined to a WiFi network, AlpacaBridge saves the hotspot as off. It then stays off, also after a restart, until you turn **Personal Hotspot** on again ([AlpacaBridge #4414](https://github.com/open-astro/AlpacaBridge/issues/4414)).

When you switch bands, the channel is picked from the hotspot's name. You can't choose it in AlpacaBridge. An iPhone joined on 2.4 GHz channel 6 and on 5 GHz channels 40 and 149 (2026-12-31).

On images up to `v2026.12.19`, changing the hotspot in AlpacaBridge can stop it from starting again. Newer images don't have this problem.

## AlpacaBridge

AlpacaBridge comes **preinstalled** (from the OpenAstro apt repository, which is
configured in the image - `apt update && apt upgrade` gets you future releases).
The appliance works out of the box, even at a dark site with no internet.

The hotspot is a NetworkManager profile (`OpenAstro-AP`), so the AlpacaBridge
**Personal Hotspot** card manages it natively - name, password, band and
on/off all work from the web UI, same as on the other AraOS boards. (The
iMate's UWE5622 firmware rejects the PSK-SHA256 key-management variant that
NetworkManager advertises by default; the image ships a dispatcher hook,
`/etc/NetworkManager/dispatcher.d/90-uwe5622-psk-only`, that pins the hotspot
to plain WPA2-PSK - without it, clients get stuck in a password loop.)

`libgpiod` (v2) is in the image too, so the **iMate PowerBox** works immediately -
add it in the AlpacaBridge web UI as a **Switch → iOptron → iMate PowerBox**
(it drives the DC ports over `/dev/gpiochip1`).

### DC power ports

| Port | Control |
|------|---------|
| DC1, DC2 | Switchable via the AlpacaBridge **iMate PowerBox** Switch device |
| DC3 | Always on (hardwired pass-through) |

## Restore stock iOptron firmware

AraOS lives on the eMMC, so to go back to stock use iOptron's official SD card
recovery image: [Restore/Update iMate IMG File](https://www.ioptron.com/Articles.asp?ID=366).
After restoring, the stock login is `imate` / `imate` and the WiFi password is `12345678`.

## Build the image yourself

The release image is built from a stock Armbian *Orange Pi 3 LTS* image plus the
AraOS layer. On an **aarch64** host (another arm64 Debian/Armbian box, or the
iMate itself - it's a native chroot, no emulation):

```bash
# 1. grab the upstream Armbian "Orange Pi 3 LTS" (Trixie, current kernel) image
wget -O armbian.img.xz https://dl.armbian.com/orangepi3-lts/Trixie_current_minimal

# 2. bake in the OpenAstro layer and repack
sudo apt install parted e2fsprogs
sudo build/build-openastro-image.sh armbian.img.xz images/openastro-imate.img.xz
```

- [`build/build-openastro-image.sh`](build/build-openastro-image.sh) - customizes the
  Armbian image in a chroot and produces a compressed, flashable `.img.xz`.
- [`openastro/openastro-setup.sh`](openastro/openastro-setup.sh) - the AraOS layer
  (NetworkManager WiFi + hotspot, libgpiod/GPIO, dark-for-imaging LEDs, eMMC auto-installer). Idempotent;
  also runnable directly on a booted Armbian board.
- [`openastro/openastro-emmc-install.sh`](openastro/openastro-emmc-install.sh) - the
  first-boot SD→eMMC self-installer.

## Hardware documentation

See [`hardware/imate-h6/inventory.md`](hardware/imate-h6/inventory.md) - GPIO map,
WiFi/BT chipset, and partition layout.

## License

See [LICENSE.md](LICENSE.md).
