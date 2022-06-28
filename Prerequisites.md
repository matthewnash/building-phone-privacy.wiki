# Prerequisites

Here is a list of items you should have in hand before attending the workshop.

## Hardware

### Phone

**WARNING!**
- This is the most important item, as it determines the 
[operating system](Prerequisites.md#android-operating-system) you will use.
- These instructions assume you have an Android phone.
If you want to use an iPhone, these instructions are not for you.
- If you have only one phone and you depend on it, do not use this phone. 
It may be bricked in the process.
Get a spare phone.
-  Backup the phone first if you have anything important, like your
kid's birthday party pictures and videos.
     
You need a phone that 
1. Does **not** have a **carrier locked** bootloader.
    - Stay away from carrier-exclusive phones! (Verizon, AT&T, Tracfon, etc.)
    - This is different from a device that is [SIM locked](https://en.wikipedia.org/wiki/SIM_lock).
    - **SEE ALSO**
        - [Can I unlock a carrier locked bootloader (T-Mobile) by using the pixel factory flash](https://forum.xda-developers.com/t/can-i-unlock-a-carrier-locked-bootloader-t-mobile-by-using-the-pixel-factory-flash.4043477/), which also talks about the differences between T-Mobile and Verizon regarding bootloader locks.
        - [SIM lock vs booloader lock](https://android.stackexchange.com/questions/44782/unlocked-device-vs-unlocked-bootloader)
1. Supports the latest release of the operating system of choice. 
Once again, 
your choice will determine which [operating system](Prerequisites.md#android-operating-system)
and supporting files you will need to download.

<details><summary><b>Phones We Tried</b></summary>
<p>
We picked phones representing higher and lower ends. The fact that both are Motorola brand is completely coincidental; we first had the G7 and then looked for the cheapest phone we could get that was supported by LineageOS 18.1.
<ul>
<li> <a href ="https://wiki.lineageos.org/devices/river/"><b>*Motorola Moto G7 (River)</b></a> - This is a mid-tier 2019 phone with some fancy features, that can still be found new in box.
<li> <a href ="https://wiki.lineageos.org/devices/shamu/"><b>Motorola Nexus 6 (Shamu)</b></a> - This is a 2014 phone that was reasonably inexpensive in the used market (carrier/SIM unlocked on eBay for $60).
</ul>
</p>
</details>


### Computer

- You will need a computer, computer-looking thing, or virtual machine (VM). We recommend using a VM, to avoid making changes to your host OS.

- For the sake of this wiki, we are going to assume you are using a laptop. 
Note that is not required -- one of us actually uses a VM server -- 
but it is easier to bring a laptop to the workshop than a server. With that 
said, if you lug one in, we will welcome you.

### USB Data Cable

You need a cable to connect the phone to your laptop.
Yes, we are calling it out because some USB cables can only be used to charge 
somewhere you are not sure they may be trying to hack into your 
phone though the USB port (think DEFCON or your average hotel/airport).

## Software

### Virtualization of some sort

Technically you do not need some kind of virtualization 
to run the software
required to install and configure the OS and any additional packages in your
phone, but we do recommend it as 

1. It makes the installation cleaner: the software, besides the virtualization
one, is installed in the 
virtual computer instead of in your physical one.
As a result, cleaning after yourself is much easier.
1. It makes the instructions more portable; we do not need to worry about
how to install, say, the required Google packages in Microsoft Windows vs
OSX.
1. Most virtualization solutions allow you to share/transfer files between
the physical and the virtual computers.


We recommend running a
[hypervisor](https://en.wikipedia.org/wiki/Hypervisor),
specifically [VirtualBox](https://www.virtualbox.org/) since it runs on Linux, 
Mac, and Windows.
By "*recommend*" we mean it is the one we will be providing instructions.
You are welcome to use whatever you want as long as

1. It works with your laptop.
1. It can run a Linux virtual machine (VM).
1. It allows you to pass your laptop's USB port through the VM.


### Linux distribution

You need a current Linux distro install media to use in the VM you 
will create.
We recommend the latest Xubuntu -- a "lightweight" Ubuntu Linux based desktop OS -- long term (LTS) release, which as of this 
writing is 22.04 LTS (Jammy jellyfish).  
- [Download Xubuntu 22.04 LTS ISO](https://cdimage.ubuntu.com/xubuntu/releases/22.04/release)

### Android Tools

If you are using our recommended setup, you are able to install the 
Android tools using apt.

### Android operating system

In this workshop we will focus on two Android distros:

#### [LineageOS](https://wiki.lineageos.org): 

LineageOS is a fork of the discontinued 
CyanogenMod. It has a large user base and supported 136 devices in its
18.1 build.
Out of the box, it is not as secure/private as CalyxOS.
To identify which phones are supported by its latest release, go to the 
LineageOS list of [supported devices](https://wiki.lineageos.org/devices/) 
and then disable the "Show discontinued devices" option.
#### [CalyxOS](https://calyxos.org)

CalyxOS is built on LineageOS but adds more
interesting features. 
[supported devices](https://calyxos.org/news/2022/02/25/device-support) is
much smaller than LineageOS's.

