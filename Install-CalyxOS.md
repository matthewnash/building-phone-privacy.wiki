## Installing CalyxOS

In the following steps, you'll be guided through the process of downloading the necessary files/tools and instlling CalyxOS.


### Download CalyxOS Files

The next step is obtaining a CalyxOS image and a tool to help "flash" it on to the phone.

#### Download Flashing Tool
Part of why we like CalyxOS is its relative ease of installation. The Calyx Institute provides images that can be installed using a `device-flasher` script. This script (available for Linux, macOS {"OSX","Darwin"}, and Windows) provides a near "set it and forget it" experience, and guides you through the installation process.

As of **July 22, 2022**, the latest release is **1.0.4** - available [here](https://release.calyxinstitute.org/device-flasher/1.0.4/device-flasher.linux))

After downloading the script, run the following command in a terminal to check the file's integrity:
```bash
echo "5367712159b76e06bdca04f9feafc6391e26ffbc197ef7d2f686ced15941874e device-flasher.linux" | sha256sum --check
```

The resulting output should be:
`sunfish-factory-22307002.zip: OK`

#### Download Your Device's "Factory" CalyxOS Image
This is an important step, as a particular image is only designed to work with a specific device. Attempting to flash the wrong image can "brick" (destroy) your phone.

As of **July 22, 2022**, the latest CalyxOS image for the `Google Pixel 4a` (codename `sunfish`) is available [here](https://release.calyxinstitute.org/sunfish-factory-22307002.zip). The accompanying `sha256` digest is `614b3a66ebea598f2e34d30dde581fa9554cc73db6cf19ef1d8e7fde41185933`.

After downloading the image, run the following command in a terminal to check the file's integrity:
```bash
echo "614b3a66ebea598f2e34d30dde581fa9554cc73db6cf19ef1d8e7fde41185933 sunfish-factory-22307002.zip" | sha256sum --check
```

The resulting output should be:
`sunfish-factory-22307002.zip: OK`

### Running the Flashing Script

**!!!WARNNING!!!**  
To reiterate: part of this script's functionality will unlock your device's bootloader. This ***will*** wipe all data. Please, please ensure you have backed up anything you care about. Also, be aware that unlocking the device's bootloader will ***likely void warranty*** and ***may be irreversible***. Even if it is, you may get warnings and/or never be able to unlock after re-locking. It may make your phone incompatible with "device security" checks/tools - such as mobile device management (MDM), etc. It may also be against your cellular carrier's terms of service. It may violate laws in your locale. It might even require forfeiture of your first-born. Ok, probably not... but everything else applies!

1. Move the CalyxOS image and the `device-flasher` script to the same folder
1. Run the following command to mark the script as executable:
  ```bash
  chmod +x ./device-flasher.linux
  ```
1. Ensure that your phone is powered on in `Bootloader` mode
  - With the phone powered off, hold `[Volume Down]` + `[Power]` until you see a screen with an "opened" Android robot
1. Connect the phone to your computer (or VM) via USB and run the following command to verify connectivity:
  ```bash
  fastboot devices
  ```
  You should see output similar to the following:
  ```bash
  [DEVICE_SERIAL_NUMBER]	fastboot 
  ```
1. Execute the `device-flasher` script with the following command:
  ```
  ./device-flasher.linux
  ```
1. Follow any prompts on-screen

  At some point, you will be presented the bootloader unlock screen. That screen will look like this:
  <p align="center">
    <img src="Images/unlock-bootloader.jpg" />
  </p>
  
  Tap `[Volume Up]` or `[Volume Down]` to select the "UNLOCK THE BOOTLOADER", and press `[Power]` to continue with that option.
  
  **Note**: If your phone's bootloader is already unlocked, this screen will not be displayed. Installation will proceed auto-magically.
  
1. Once the script completes its magic, you should be greeted with a fully-functional CalyxOS device.
1. If you get a strange error, or the script hangs, you may have a faulty USB cable or your USB port is not playing nicely. Try using a different USB cable or plugging into a different port on your computer. Additionally, if you're using a VM, you may need to tweak the USB Controller settings.

&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
&nbsp;  
  
These instructions were adapted from the official CalyxOS documentation, available at: https://calyxos.org/install/devices/sunfish/


