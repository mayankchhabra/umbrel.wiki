# How to install umbrelOS on x86 systems

umbrelOS for x86 systems is based on the same operating system image that is shipped on the Umbrel Home, optimized for a wider range of hardware configurations. 

> [!NOTE]
> While we strive to support a wide variety of hardware, testing on every possible configuration is beyond our scope. The following guide is provided on a best-effort basis and assumes a basic understanding of hardware and software operations, along with familiarity with Terminal for any troubleshooting.
>
> If you're interested in a seamless plug-and-play experience with official support, consider looking into the Umbrel Home.

---

## Minimum System Requirements

- **CPU:** Dual-core 64-bit Intel or AMD processor. (Quad-core or higher recommended)
- **RAM:** 4GB. (8GB+ recommended)
- **Storage:** 32GB. (Storage needs depend on your use case. For instance, running a Bitcoin node typically requires 1TB or more, while file/media storage needs can be estimated based on your cloud services usage.)

## Pre-installation Checklist
- Download the latest `umbrelos-amd64.img.xz` from our [GitHub releases](https://github.com/getumbrel/umbrel/releases) on your computer.
- Download and install [Balena Etcher](https://www.balena.io/etcher/) on your computer.

## How to Install
There are two ways to install umbrelOS on your device, depending on whether you can physically access your device's internal SSD (or HDD):

<details>
  <summary><b>1. Installing directly on the internal SSD</b></summary>
 
  #### Step 1: Prepare the SSD
- Remove the internal SSD from your device and connect it to your computer using a USB-to-SATA or USB-to-NVMe adapter.

#### Step 2: Flash umbrelOS
- Open Balena Etcher.
- Select the downloaded `umbrelos-amd64.img.xz` file and the connected SSD as the target.
- Start the flashing process. This will erase all existing data on the SSD.

#### Step 3: Reinstall the SSD
- Once the flash is complete, safely eject the SSD from your computer and reinstall it in your device.

#### Step 4: Boot Your Device
- Plug an Ethernet cable into your device and connect it to your internet router, then turn on the device.

#### Step 5: Accessing umbrelOS
- The first boot will take ~5 minutes. After booting up, you can access umbrelOS by navigating to `http://umbrel.local` on any device connected to the same network.
</details>
<details>
  <summary><b>2. Installing via a USB stick if the internal SSD cannot be accessed directly</b></summary>

  #### Step 1: Prepare a USB Stick
- Plug a USB stick (at least 64GB) into your computer. Ensure that it doesn't contain any important data as it will be formatted.

#### Step 2: Flash umbrelOS to USB Stick
- Use Balena Etcher to flash the `umbrelos-amd64.img.xz` file to the USB stick.

#### Step 3: Boot from USB Stick
- Remove the USB stick from your computer, and insert it into your device.
- Connect a display and keyboard to your device (for desktops or NUCs/Mini PCs). 
- Plug an Ethernet cable into your device and connect it to your internet router.
- Turn on the device. It should automatically boot from the USB stick.
> Note: if it doesn't automatically boot from the USB stick, you might need to change the boot priority order in your device's BIOS settings.

#### Step 4: Install umbrelOS on Internal Storage
- After the system boots (~5 minutes), it will present you with `umbrel login` on the screen.
- Login with `umbrel` username and `umbrel` password.
- Download the umbrelOS image by running:
  ```bash
  wget https://download.umbrel.com/umbrelos-amd64.img.xz
  ```
- Identify the correct internal storage (SSD/HDD) by running `lsblk`. Usually it is `/dev/nvme0n1` for NVMe SSDs, and `/dev/sda` for SATA SSDs and HDDs.
- Flash the image to the internal storage:
  ```bash
  xz --decompress --stdout umbrelos-amd64.img.xz | sudo dd of=/dev/nvme0n1 status=progress
  ```
  > Replace `/dev/nvme0n1` with the correct device identifier.

#### Step 5: Finalize Installation
- After the flashing process is complete, run `sudo poweroff` to turn off the device.
- Remove the USB stick, keyboard, and display. 
- Make sure the Ethernet cable is still attached, then turn on the device.

#### Step 6: Accessing umbrelOS
- The first boot will take ~5 minutes. After booting up, you can access umbrelOS by navigating to `http://umbrel.local` on any device connected to the same network.
</details>

## Troubleshooting

If you cannot access `http://umbrel.local`, and you are using a Windows computer, try accessing `http://umbrel`. Alternatively, use your router's admin dashboard or a network scanning tool like 'Fing' to find your device's IP address on your local network. If needed, you can connect a display and a keyboard to your device, log in, and run `hostname -I` to find its IP address. Then, enter this IP address directly into a web browser to access umbrelOS.

## Support

For support or to share your experiences with others, please join our [community forum](https://community.umbrel.com) and [Discord server](http://discord.gg/efNtFzqtdx).