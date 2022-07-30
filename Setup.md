# Setup

1. Install a current version Xubuntu (baremetal, or virtual machine... or container, if you wish!).
    - [Create a bootable USB](https://ubuntu.com/download/iot/installation-media) and Install Xubuntu on baremetal  
    **or**
    - [Install Xubuntu in VirtualBox](http://www.fixedbyvonnie.com/2015/07/how-to-setup-xubuntu-linux-in-virtualbox-step-by-step/) (as a virtual machine - **Note:** this guide is based on 14.04, but it's close enough)
        - [Set up a USB Filter to attach your phone to the VM](https://www.virtualbox.org/manual/UserManual.html#settings-usb)
            - You can set up a ["wildcard" filter](Images/virtualbox-wildcard-usbfilter.jpg) (click to show screenshot)  
              **Note:** this will attach any newly-connected USB devices to the VM
1. Obtain Android Tools  
    ```bash
    $ sudo apt install android-sdk-platform-tools-common
    ```
1. Verify ability to interact with the phone over USB
    1. Ensure that you are using a data USB cable. Some cables are only good to provide power; those are great at DEFCON, but not so useful here.
    1. Find the phone in the USB chain.
        1. Run `lsusb` **before** attaching the phone to your Xubuntu computer.
            ```bash
            $ lsusb
            Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
            Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
            Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
            Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            ```
        1. Plug the phone into one of your computer's USB ports.  
           Note: If your "computer thing" is a VirtualBox VM, and the chosen port is USB 3.0, you will need to enable the "USB 3.0 (xHCI Controller)" in the VM's USB settings.
        3. Run `lsusb` again. If you are using a data USB cable and the phone is turned on, it should now show up as a new entry in the USB chain. In this example, the phone is shown as "Google Inc. Nexus Device", since it is a Nexus 6 (We added `<--[PHONE]` to the output to make it easier to see it).
            ```bash
            $ lsusb
            Bus 002 Device 012: ID 18d1:4ee1 Google Inc. Nexus Device (MTP)  <--[PHONE]
            Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
            Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
            Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
            Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
            ```
    1. Confirm ability to interact with the phone using `fastboot`
        1. Power on the phone in Bootloader mode
            * With the phone powered off, hold `[Volume Down]` + `[Power]` until you see a screen with an "opened" Android robot
        3. Connect the phone to your computer (or VM) via USB
        4. On your "computer thing", open a terminal and:
            1. List connected devices
                ```bash
                $ fastboot devices
                [DEVICE_SERIAL_NUMBER]	fastboot 
                ```
        1. Unplug the phone from USB
        1. On the phone, tap `[Volume Up]` or `[Volume Down]` until you see "Power Off", then press `[Power]` to turn the phone off.
1. Download the operating system you selected to install in your phone and its required support packages. Some combinations of phones/OS require more files than others. We are only listing the combinations we tested.
    1. LineageOS for microG
       - [Motorola Moto G7](https://download.lineage.microg.org/river/) (codename `river`)
         1. Download the `copy-partitions` package (for "A/B slot" devices)
             - [copy-partitions-20210323_1922.zip](https://www.androidfilehost.com/?fid=2188818919693768129)
               - SHA-256 sum: `200877dfd0869a0e628955b807705765a91e34dff3bfeca9f828e916346aa85f`
         1.  Download [Team Win Recovery (TWRP)](https://dl.twrp.me/river/) 
       - [Motorola Nexus 6](https://download.lineage.microg.org/shamu/) (codename `shamu`)
           - Download [Team Win Recovery (TWRP)](https://dl.twrp.me/shamu/) 
           - **Note**: `shamu` only has active support up to LineageOS 18.1
    1. CalyxOS
        - Available for [non-Verizon](https://calyxos.org/install/verizon/) [Google Pixel 3 or later](https://calyxos.org/docs/guide/device-support/) phones
         1. Download the latest CalyxOS image for your phone of choice (current as of 2022-07-22)
             - Pixel 3 (blueline): https://release.calyxinstitute.org/blueline-factory-22307002.zip
             - Pixel 3 XL (crosshatch): https://release.calyxinstitute.org/crosshatch-factory-22307002.zip
             - Pixel 3a (sargo): https://release.calyxinstitute.org/sargo-factory-22307002.zip
             - Pixel 3a XL (bonito): https://release.calyxinstitute.org/bonito-factory-22307002.zip
             - Pixel 4	(flame): https://release.calyxinstitute.org/flame-factory-22307002.zip
             - Pixel 4 XL (coral): https://release.calyxinstitute.org/coral-factory-22307002.zip
             - Pixel 4a (sunfish): https://release.calyxinstitute.org/sunfish-factory-22307002.zip
             - Pixel 5 (redfin): https://release.calyxinstitute.org/redfin-factory-22307002.zip
             - Pixel 4a (5G) (bramble): https://release.calyxinstitute.org/bramble-factory-22307002.zip
             - Pixel 5a (5G) (barbet): https://release.calyxinstitute.org/barbet-factory-22307002.zip
             - Pixel 6 (oriole): https://release.calyxinstitute.org/oriole-factory-22306002.zip
             - Pixel 6 Pro (raven): https://release.calyxinstitute.org/raven-factory-22306002.zip
         1. Download the latest `device-flasher` [script v1.0.4](https://release.calyxinstitute.org/device-flasher/1.0.4/device-flasher.linux) (current as of 2022-07-22)



## END
If you made it this far, and still have all your fingers, congratulations! You are well-prepared for the [next steps](Liberating).


