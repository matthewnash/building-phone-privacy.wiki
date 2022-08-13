## Enabling OEM Unlocking

The first step in "liberating" your phone is to enable OEM Unlocking.
This feature allows the device's bootloader to be unlocked, and thus a new operating system to be installed.

### Start up Android

That requires finding the power button. Sometimes it is on the top, other times by the volume buttons. We have yet to find one where the power button is on the bottom of the screen; if you have something like that, we would love to know about it.


### Enable Developer Options
Navigate to `Settings -> About Phone`, then scroll down to "Build number" and tap it seven (7) times... or just keep tapping maniacally until you see a toast saying `You are now a developer!`.

As you get closer to the magic number, you will see a message counting down how many "steps" (taps) are left to reach developer-dom.
  <p align="center">
    <img src="Images/almost-oem-unlocked.jpg" alt='Screen capture showing "you are now 4 steps away from being a developer" message'/>
  </p>
  <p align="center">
    <img src="Images/finally-oem-unlocked.jpg" alt='Screen capture showing "you are now a developer" message'/>
  </p>

### Enable USB debugging
Navigate to `Settings -> System -> Advanced -> Developer Options -> USB Debugging` and flip the toggle to enable.

Now we need to authorize the computer to talk with the phone via `adb`:
1. Connect your phone to your computer (or VM) and keep the screen on (swipe up/down, etc.)
1. On your "computer looking thing", open a terminal. Stop touching the phone's screen and run the following command to start `adb`:
   ``` bash
   adb devices
   ```
   When you run the command for the first time, it will say it needs to start the adb daemon and then list all the devices it can see. 
   - If no device is listed, as shown below, stop. Check you cable and USB connection settings both in phone and "computer looking thing" before continuing.
      ``` bash
      android@androidev:/$ adb devices
      * daemon not running; starting now at tcp:5037
      * daemon started successfully
      List of devices attached
      android@androidev:/$ 
      ```
   - If the device's status is listed as `unauthorized`, go to the next step.
      ``` bash
      android@androidev:/$ adb devices
      * daemon not running; starting now at tcp:5037
      * daemon started successfully
      List of devices attached
      21d5f9b1acc0ffee      unauthorized
      android@androidev:/$ 
      ```
1. You should see a dialog similar to the figure below appear on your phone's screen. This is a security mechanism that requires the device to be unlocked and the dialog to be acknowledged before USB debugging and other `adb` commands can be executed against the device.
    <p align="center">
      <img src="Images/adb-auth.jpg" width="35%" />
    </p>
1. Tap "Ok" to allow
    - For those curious, this process performs a RSA public key exchange between the phone and computer.
    - The public key stored at `.android/adbkey.pub` on your computer (generated the first time you run `adb`) will be stored on the phone at `/data/misc/adb/adb_keys` (accessible on a rooted device).
    - Unless you revoke this authorization (`Settings -> System -> Developer options -> Revoke USB debugging authorizations`), you will not be prompted again when connecting to this computer.
      - So, if you use `adb` from someone else's computer... maybe revoke after you're done.
1. Back in your terminal you should see output similar to the following:
    ``` bash
    List of devices attached
    emulator-5556 device
    emulator-5554 device
    21d5f9b1acc0ffee      device
    ```
    If you still do not see the `device` status for your phone, stop and figure out what is going on before continuing.

### Enable OEM Unlocking
After completing the previous step, scroll to `OEM unlocking` and flip the toggle to enable.

This step might fail if there is no internet connection. If so, follow these steps:
  - Connect to a WiFi network you trust (bonus points for a VPN'd hotspot) and set the connection as `metered` (to avoid downloading Android software update)
  - Remove any SIM cards (if present)
  - Go back to `Developer Options` and try toggling `OEM Unlocking` again

If you still are unable to enable `OEM Unlocking`, you may have a carrier locked bootloader - [1](https://forum.xda-developers.com/t/can-i-unlock-a-carrier-locked-bootloader-t-mobile-by-using-the-pixel-factory-flash.4043477/),[2](https://calyxos.org/install/verizon/). Unfortunately... this may be the end of the road for you.

### Power off the device


