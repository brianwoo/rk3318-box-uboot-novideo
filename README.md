# rk3318-box-uboot-novideo

A custom Armbian U-Boot build for **RK3318 / RK3328 TV Boxes** with video output disabled (`CONFIG_VIDEO=n`) to fix missing HDMI audio on boot.

## Why is this needed?
On certain RK3318/RK3328 TV boxes running Armbian, having the HDMI cable connected during the U-Boot phase causes HDMI audio to fail once the OS loads. Unplugging the cable before boot and reconnecting the cable after boot restores audio, so disabling video initialization in U-Boot allows the Linux kernel to handle HDMI properly from startup.

* **Related Armbian Forum Discussion:** [Rockchip RK3318 X88 Pro 10 - HDMI Audio Fix]([https://armbian.com](https://forum.armbian.com/topic/32493-rockchip-rk3318-x88-pro-10-in-progress/page/2/#findComment-207482)

## Installation

1. **Download** the latest `.deb` package from the [Releases Page](https://github.com/brianwoo/rk3318-box-uboot-novideo/releases/latest).
2. **Install** the package on your TV box:
   ```bash
   sudo dpkg -i linux-u-boot-rk3318-xxxxx.deb
   ```
3. **Update the bootloader** by running:
   ```bash
   sudo armbian-install
   ```
   *(Select the option to update/install the bootloader only, or follow the on-screen prompts for your storage device).*
4. **Reboot** your device. *(Note: Your screen will remain black during the U-Boot sequence until the Linux kernel loads).*

## Verification

### 1. Check U-Boot Installation
You can verify that the updated U-Boot files are installed and flashed to your storage device (e.g., `/dev/mmcblk2` for eMMC or `/dev/mmcblk0` for SD card):

* **Check the installed U-Boot binaries:**
  ```bash
  ls -la /usr/lib/linux-u-boot-*
  ```
  *Expected output showing recent timestamps:*
  ```text
  -rw-rw-r--  1 root root 122880 Dec 18 21:51 idbloader.img
  -rw-rw-r--  1 root root  57257 Dec 18 21:51 u-boot-config-target-1
  -rw-rw-r--  1 root root   2871 Dec 18 21:51 u-boot-defconfig-target-1
  -rw-rw-r--  1 root root    295 Dec 18 21:51 u-boot-metadata-target-1.sh
  -rw-rw-r--  1 root root    609 Dec 18 21:51 u-boot-metadata.sh
  -rw-rw-r--  1 root root 909824 Dec 18 21:51 u-boot.itb
  ```

* **Verify the U-Boot version flashed to your boot device:**
  ```bash
  sudo dd if=/dev/mmcblk2 bs=1M count=16 2>/dev/null | grep -a -m 5 "U-Boot 202"
  ```
  *Expected output showing the matching build date:*
  ```text
  12345678+{}|~:"~<>?2H53F6CDBAU-Boot 2026.04_armbian-2026.04-S88dc-Pd20d-H1231-V16c9-B4b06-R448a (Dec 19 2026
  ```

### 2. Test HDMI Audio
After rebooting with the HDMI cable plugged in, verify that your HDMI audio device is detected and working:

1. **Find your HDMI card and device numbers using `aplay -l`:**
   ```bash
   aplay -l
   ```
   *Example output (here, `HDMI` is **card 1, device 0** → `plughw:1,0`):*
   ```text
   **** List of PLAYBACK Hardware Devices ****
   card 0: ANALOG [ANALOG], device 0: ff010000.i2s-rk3328-hifi rk3328-hifi-0 [ff010000.i2s-rk3328-hifi rk3328-hifi-0]
     Subdevices: 1/1
     Subdevice #0: subdevice #0
   card 1: HDMI [HDMI], device 0: ff000000.i2s-i2s-hifi i2s-hifi-0 [ff000000.i2s-i2s-hifi i2s-hifi-0]
     Subdevices: 1/1
     Subdevice #0: subdevice #0
   card 2: SPDIF [SPDIF], device 0: ff030000.spdif-dit-hifi dit-hifi-0 [ff030000.spdif-dit-hifi dit-hifi-0]
     Subdevices: 1/1
     Subdevice #0: subdevice #0
   ```

2. **Run `speaker-test` using your HDMI card/device number** *(press `Ctrl+C` to stop)*:
   * **Continuous sine wave tone (440 Hz):**
     ```bash
     speaker-test -D plughw:1,0 -c 2 -r 48000 -t sine
     ```
   * **Spoken voice prompts ("Front Left", "Front Right"):**
     ```bash
     speaker-test -D plughw:1,0 -c 2 -r 48000 -t wav
     ```
