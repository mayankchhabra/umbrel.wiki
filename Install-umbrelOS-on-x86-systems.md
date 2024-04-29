> [!NOTE]
> umbrelOS is specifically built for Umbrel Home. Support for other hardware configurations is best-effort and not guaranteed. Compatibility issues may arise due to the differences in hardware, drivers, and such.
>
> For a seamless plug-and-play experience with official support, consider getting the [Umbrel Home](https://umbrel.com/umbrel-home).

---

## Minimum System Requirements

- **CPU:** Dual-core 64-bit Intel or AMD processor. (Quad-core or higher recommended)
- **RAM:** 4GB. (8GB+ recommended)
- **Storage:** 32GB. (Storage needs depend on your use case. For instance, running a Bitcoin node typically requires 1TB or more, while file/media storage needs can be estimated based on your cloud services usage.)

## How to install

#### Step 1: Prepare a bootable USB stick
- First, download umbrelOS 1.1 USB installer file [umbrelos-usb-installer-amd64.img.xz](https://download.umbrel.com/release/1.1.1/umbrelos-usb-installer-amd64.img.xz) on your computer.
- Then download and install [Balena Etcher](https://www.balena.io/etcher/) on your computer.
- Plug a USB stick (at least 32GB) into your computer. Ensure that it doesn't contain any important data as it will be formatted.
- Use Balena Etcher to flash the `umbrelos-usb-installer-amd64.img.xz` file to the USB stick.
![](https://global.discourse-cdn.com/standard14/uploads/getumbrel/optimized/2X/2/2c35e1c62f8113490a6efd198074b010bd3e840d_2_1380x894.png)

#### Step 2: Boot from USB stick
- Remove the USB stick from your computer, and insert it into your device.
- Connect a display and keyboard to your device (for desktops or NUCs/Mini PCs). 
- Plug an Ethernet cable into your device and connect it to your internet router.
- Turn on the device. It should automatically boot from the USB stick.
> If your device doesn't automatically boot from the USB stick, you might need to change the boot priority order in your its BIOS settings.

#### Step 3: Install umbrelOS on internal storage
- After the system boots (~5 minutes), it will present you with the following screen:
![](https://global.discourse-cdn.com/standard14/uploads/getumbrel/original/2X/c/ca5f7937fb4bafaf5b21305de9f46eece3ec545f.png)
- Identify the correct internal storage device where you intend to install umbrelOS, and note its corresponding number. For instance, in the above screenshot, we wanted to install it on the 'ATA' drive, which has a capacity of '238.5G'. So, we type '1' (without the quotes) and pressed Enter.

#### Step 4: Finalize installation

- After the flashing process is complete, turn off the device by running:  `sudo poweroff`
- Remove the USB stick, keyboard, and display.

#### Step 5: Boot up!

- **Important:** Ensure that the USB stick is no longer connected to the device. Also, double-check that the Ethernet cable is connected between your device and the router.

- Turn on your device.

- The first boot will take ~5 minutes. After booting up, you can access umbrelOS by navigating to `http://umbrel.local` on any device connected to the same network.
`<image>`

> [!TIP]
> If you cannot access `http://umbrel.local`, and you are using a Windows computer, try accessing `http://umbrel`. Alternatively, use your router's admin dashboard or a network scanning tool like 'Fing' to find your device's IP address on your local network. If needed, you can connect a display and a keyboard to your device, log in, and run `hostname -I` to find its IP address. Then, enter this IP address directly into a web browser to access umbrelOS.

## Support

For support or to share your experiences with others, please join our [community forum](https://community.umbrel.com) and [Discord server](http://discord.gg/efNtFzqtdx).