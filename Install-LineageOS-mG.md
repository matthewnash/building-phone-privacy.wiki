## Installing LineageOS for microG

As an alternative to CalyxOS, you may choose to install LineageOS for microG.

This is a special build of LineageOS, with microG built in. Other apps are also pre-installed, such as the `F-Droid` app store, and the location providers `MozillaNlpBackend` and `NominatimNlpBackend`.

For this installation guide, we will assume you have chosen a `Motorola Moto G7` (codename `river`) as your phone.

Devices from other manufacturers will not require some of these steps - particularly around unlocking the bootloader. Further, other devices may not use "A/B slots" (mentioned later) - in that case, you won't need to worry about the `copy-partitions` steps. `LineageOS` guides that may be helpful for unlocking/installation (caution: possibly incorrect/outdated information) on other devices can be found [here](https://wiki.lineageos.org/install_guides). 


### Unlocking Motorola Moto G7 (`river`) Bootloader

**!!!WARNNING!!!**  
To reiterate: unlocking your device's bootloader ***will*** wipe all data. Please, please ensure you have backed up anything you care about. Also, be aware that unlocking the device's bootloader will ***likely void warranty*** (it is quite possible Motorola is keeping track of unlock requests) and ***may be irreversible***. Even if it is, you may get warnings and/or never be able to unlock after re-locking. It may make your phone incompatible with "device security" checks/tools - such as mobile device management (MDM), etc. It may also be against your cellular carrier's terms of service. It may violate laws in your locale. It might even require forfeiture of your first-born. Ok, probably not... but everything else applies!

#### Boot into Bootloader Mode
1. Power on the phone in Bootloader mode (hold `[Volume Down]` + `[Power]`)
1. Connect the phone to your computer (or VM) via USB

#### Verify Connectivity
1. On your "computer thing", open a terminal and:
    1. List connected devices
        ```bash
        $ fastboot devices
        [DEVICE_SERIAL_NUMBER]	fastboot 
        ```

So... the bootloader unlocking process on "modern" Motorola devices like the Moto G7 is a bit "interesting", in that Motorola requires some additional steps:
- Retrieve some data and send it to Motorola
- They email (seems secure, right?) a device-unique "open sesame" code
- You provide this code when unlocking

#### Get OEM unlock data
1. In your terminal, run the following command to retrieve unlock data:  
   
    ```bash
    $ fastboot oem get_unlock_data
    ```
    This will return 4 hexadecimal strings (the first one is actually just numbers) separated by `#` characters (Note - this is example data) :
   ```bash
    $ fastboot oem get_unlock_data
    ...
    (bootloader) Unlock data:
    (bootloader) 0000000000000000#
    (bootloader) AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA#
    (bootloader) BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB#
    (bootloader) CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
    OKAY [  0.028s]
    finished. total time: 0.028s
    ```
1. Create the `OEM unlock data` string:
   1. Copy the lines between the `(bootloader) Unlock data:` and the `OKAY` ones into a notepad 
   1. Remove `(bootloader)`, including any blank spaces after the closing parenthesis, from the beginning.
   1. Concatenate the resulting lines into a single line of text, keeping the `#` characters. 
   1. Trim any spaces you missed. The resulting string should only contain hex characters and `#`
   Using the fake data from the above output, you should end up with something like this:
    ```
    0000000000000000#AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA#BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB#CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
    ```
1. Submit `OEM unlock data` to Motorola and obtain unlock code:
   1. Create a dummy "legit" email account (most temporary email services won't work)... or use your personal, your call :)
   1. Visit <https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a>
   1. Read and acknowledge all the warnings
   1. Click "Next" at the bottom
   1. Sign up for a Motorola ID using whatever email address you prefer
   1. Follow instructions
   1. Enter the string we created (in Step 2) where the page tells you to
   1. Check email and retrieve unlock code

#### Unlocking the Bootloader

**THE NEXT STEP WILL WIPE DATA**

1. Back on your terminal:
   1. Tell the phone "open sesame" (or something like that)
      ```
       $ fastboot oem unlock [20CHAR_UNLOCK_CODE]
       ...
       (bootloader) Warning: Unlocking your device will void your warranty
       (bootloader) and erase your personal data from the device.
       (bootloader) Run "fastboot oem unlock" again to confirm.
       (bootloader) Device still locked.
       OKAY [  0.001s]
       finished. total time: 0.028s
      ```
      ```
       $ fastboot oem unlock [20CHAR_UNLOCK_CODE]
       ...
       (bootloader) Erasing personal data. This could take a while...
       (bootloader) Erasing cache...
       (bootloader) Erasing userdata...
       (bootloader) Unlocking...
      ```
1. Power off phone
1. Remove SIM card(s)

### Installing LineageOS for microG
1. Transfer files from computer to Micro-SD card or USB storage
    1. `copy-partitions-20200903_1329.zip`
    1. `lineage-19.1-20220626-microG-river.zip`
    1. `twrp-installer-3.5.2_10-0-river.zip`
    1. Optional: Moto G7 bootlogo Zip  
       (if you care about a stock-ish looking boot screen)
1. Power on phone in bootloader mode
    1. Hold `[Volume Down]` + `[Power]`
1. Temporarily boot into TWRP and wipe data 
    1. On terminal:
        ```
         $ fastboot boot [/path/to/]twrp-3.5.2_10-0-river.img
         downloading 'boot.img'...
         OKAY [  6.646s]
         booting...
         OKAY [  1.025s]
         finished. total time: 7.671s
        ```
    1. On phone (within TWRP):
        1. Read and acknowledge warnings
        1. "Swipe to Allow Modifications"  
        **THE NEXT STEP WILL WIPE DATA**
        1. Click "Wipe" > "Format Data" > type "yes"
        1. Click the check mark
        1. Return to home screen of TWRP
        1. Click "Reboot" > "Bootloader"
    1. On terminal:
        ```
         $ fastboot boot [/path/to/]twrp-3.5.2_10-0-river.img
         downloading 'boot.img'...
         OKAY [  6.646s]
         booting...
         OKAY [  1.025s]
         finished. total time: 7.671s
        ```
    1. On phone (within TWRP):
        1. Read and acknowledge warnings
        1. "Swipe to Allow Modifications"  
        **THE NEXT STEP WILL WIPE DATA**
        1. Click "Wipe" > "Advanced Wipe"
        1. Tick "Internal Storage", "System", "Data", "Cache"  
           Essentially, everything except "Micro SD Card" and/or "USB-OTG"
        1. "Swipe to Wipe"
        1. Return to home screen of TWRP
        1. Click "Reboot" > "Bootloader"
        1. "Swipe to reboot"

1. Install `copy-partitions` package
    1. On terminal:
        ```
         $ fastboot boot [/path/to/]twrp-3.5.2_10-0-river.img
         downloading 'boot.img'...
         OKAY [  6.646s]
         booting...
         OKAY [  1.025s]
         finished. total time: 7.671s
        ```
    1. On phone (within TWRP):
        1. Read and acknowledge warnings
        1. "Swipe to Allow Modifications"  
        **If using USB storage, unplug USB cable and plug in storage**
        1. Click "Mount"
        1. Tick "Micro SD card" or "USB-OTG"
           (depending on what you copied files to)
        1. Click "Select Storage" > Select "Micro SD card" or "USB-OTG" > click "OK"
        1. Return to home screen of TWRP
        1. Click "Install"
        1. Locate `copy-partitions-20210323_1922.zip` and click on it
        1. "Swipe to confirm Flash"
        1. Return to home screen of TWRP
        1. Click "Reboot" > "Bootloader"
        1. "Swipe to reboot"  
        **If using USB storage, unplug  and plug in USB cable**
1. Install LineageOS and TWRP recovery
    1. On terminal:
        ```
         $ fastboot boot [/path/to/]twrp-3.5.2_10-0-river.img
         downloading 'boot.img'...
         OKAY [  6.646s]
         booting...
         OKAY [  1.025s]
         finished. total time: 7.671s
        ```
    1. On phone (within TWRP):
        1. Read and acknowledge warnings
        1. "Swipe to Allow Modifications"
        1. Click "Mount"
        1. Tick "Micro SD card" or "USB-OTG"
           (depending on what you copied files to)
        1. Click "Select Storage" > Select "Micro SD card" or "USB-OTG" > click "OK"
        1. Return to home screen of TWRP
        1. Click "Install"
        1. Locate `lineage-19.1-20220626-microG-river.zip` and click on it
        1. "Swipe to confirm Flash"
        1. Once it's finished, go back  
        **This next step has to be done _after_ flashing LineageOS, because it installs its own recovery**
        1. Locate `twrp-installer-3.5.2_10-0-river.zip` and click on it
        1. "Swipe to confirm Flash"
        1. Return to home screen of TWRP
        1. Click "Reboot" > "Recovery"
        1. "Swipe to reboot"  
        **You will see a screen saying "Your device has been unlocked and can't be trusted..." - this is expected, because we've unlocked the bootloader and installed a new OS**
    1. Verify that TWRP boots properly
        1. If the "untrusted" screen bothers you, you can flash a new boot image; if not, skip these steps
          1. Flash a new boot logo: Click "Install" > Locate your chosen bootogo.zip > etc.
        1. At the home screen of TWRP, click "Reboot" > "System"
        1. "Swipe to reboot"
