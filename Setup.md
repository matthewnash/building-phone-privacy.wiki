# Setup

1. Install a current version Xubuntu (baremetal, or virtual machine... or container, if you wish!).
    - [Create a bootable USB](https://ubuntu.com/download/iot/installation-media) and Install Xubuntu on baremetal  
    **or**
    - [Install Xubuntu in VirtualBox](http://www.fixedbyvonnie.com/2015/07/how-to-setup-xubuntu-linux-in-virtualbox-step-by-step/) (as a virtual machine)
        - [Set up a USB Filter to attach your phone to the VM](https://www.virtualbox.org/manual/UserManual.html#settings-usb)
            - You can set up a ["wildcard" filter](virtualbox-wildcard-usbfilter.jpg)  
              **Note:** this will attach any newly-connected USB devices to the VM
1. Obtain Android Tools  
    ```bash
    $ sudo apt install android-tools-adb android-tools-fastboot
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
        3. Run `lsusb` again. If you are using a data USB cable and the phone is turned on, it should now show up as a new entry in the USB chain. In this example, the phone is shown as "Google Inc. Nexus Device", since it is a Nexus 6.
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
            * With the phone powered off, hold \[Volume Down\] + \[Power\] until you see a screen with an "opened" Android robot
        3. Connect the phone to your computer (or VM) via USB
        4. On your "computer thing", open a terminal and:
            1. List connected devices
                ```bash
                $ fastboot devices
                [DEVICE_SERIAL_NUMBER]	fastboot 
                ```
        1. Unplug the phone from USB
        1. On the phone, tap \[Volume Up\] or \[Volume Down\] until you see "Power Off", then press \[Power\] to turn the phone off.
1. Download the operating system you selected to install in your phone and its required support packages. Some combinations of phones/OS require more files than others.
    1. LineageOS for microG. We are only listing some of the phones we tested.
       - [Motorola Moto G7 (River)](https://download.lineage.microg.org/river/) 
         1. Download the copy-partitions package (for "A/B slot" devices)
             - [copy-partitions-20200903_1329.zip](https://androidfilehost.com/?fid=8889791610682929240)
         1.  Download [Team Win Recovery (TWRP)](https://dl.twrp.me/river/) 
       - [Motorola Nexus 6 (Shamu)](https://download.lineage.microg.org/shamu/) Note that you only have 18.1 available to shamu.
          - Download [Team Win Recovery (TWRP)](https://dl.twrp.me/shamu/) 
    1. CalyxOS
       - [Non-Verizon](https://calyxos.org/install/verizon/) [Pixel 3](https://calyxos.org/install/) or later phones

## END
If you made it this far, and still have all your fingers, congratulations! You are well-prepared for the workshop.
