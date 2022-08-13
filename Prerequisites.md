# Prerequisites

Here is a list of items you should have in hand before attending the workshop.

## Hardware

### Phone

**WARNING!**
- This is the most important item, as it determines the [operating system](Prerequisites#android-operating-system) you will use.
- These instructions assume you have an Android phone. If you want to use an iPhone, these instructions are not for you.
- If you have only one phone and you depend on it, do not use this phone. It may be bricked in the process. Get a spare phone.
-  Backup the phone first if you have anything important, like your kid's birthday party pictures and videos.
     
You need a phone that 
1. Does **not** have a **carrier locked** bootloader.
    - Stay away from carrier-exclusive phones! (Verizon, AT&T, Tracfon, etc.)
    - This is different from a device that is [SIM locked](https://en.wikipedia.org/wiki/SIM_lock).
    - **SEE ALSO**
        - [Can I unlock a carrier locked bootloader (T-Mobile) by using the pixel factory flash](https://forum.xda-developers.com/t/can-i-unlock-a-carrier-locked-bootloader-t-mobile-by-using-the-pixel-factory-flash.4043477/), which also talks about the differences between T-Mobile and Verizon regarding bootloader locks.
        - [SIM lock vs booloader lock](https://android.stackexchange.com/questions/44782/unlocked-device-vs-unlocked-bootloader)
1. Supports the latest release of the operating system of choice. Once again, your choice will determine which [operating system](Prerequisites#android-operating-system) and supporting files you will need to download.

<details>
<summary>
<b>Phones We Tried</b>
</summary>
<p>
We picked phones representing higher, mid, and lower ends.
<ul>
<li> <a href ="https://wiki.lineageos.org/devices/sunfish/"><b>Google Pixel 4a (Sunfish)</b></a> - This "lower-cost" premium 2020 phone has flagship features, and is currently supported by the manufacturer, `LineageOS`, `LineageOS for microG`, and `CalyxOS`.
<li> <a href ="https://wiki.lineageos.org/devices/river/"><b>Motorola Moto G7 (River)</b></a> - This mid-tier 2019 phone has some fancy features, _can_ still be found new in box, used carrier/SIM unlocked on eBay for $60, and is still supported by `LineageOS` and `LineageOS for microG`.
<li> <a href ="https://wiki.lineageos.org/devices/shamu/"><b>Motorola Nexus 6 (Shamu)</b></a> - This 2014 "developer" phone is inexpensive (We bought one on eBay last year for $60 and now it is much cheaper) in the used market, and is still supported under `LineageOS`'s 18.1 <a href="https://download.lineageos.org/shamu">nightly builds</a>. If you want to run the latest version of `LineageOS` on it, you will need to build it yourself.
</ul>
</p>
</details>


### Computer

- You will need a computer, computer-looking thing, or virtual machine (VM). We recommend using a VM, to avoid making changes to your host OS.
- For the sake of this wiki, we are going to assume you are using a laptop. Note that is not required -- one of us actually uses a VM server -- but it is easier to bring a laptop to the workshop than a server. With that said, if you lug one in, we will welcome you.

### USB Data Cable

You need a cable to connect the phone to your laptop. Yes, we are calling it out because some USB cables can only be used to charge. This may be useful if you are plugging into a USB port that may try to hack your phone through the USB port (imagine a "free power" booth at DEFCON). For our purposes, you need a cable that will allow data.



## Software

### Virtualization of some sort

**Caveat:** If you're using a new-ish "Apple silicon" MacBook... you may run into some "issues" with what we recommend here. Virtualization of `x86` and `x86_64` on `ARM` hosts, as of this writing, is not officially supported by VirtualBox. You will need to find another solution - possibly using [this _beta_ functionality](https://developer.apple.com/documentation/virtualization/running_gui_linux_in_a_virtual_machine_on_a_mac).

Technically, you do not need virtualization to run the software required to install and configure the OS and any additional packages in your phone, but we do recommend it as: 

1. It makes the installation "cleaner" - all software, aside from that used for virtualization, is installed in the virtual computer instead of your physical one. As a result, cleaning up afterward is much easier.
1. It makes the instructions more portable; we do not need to worry about how to install, say, the required tools and drivers in Microsoft Windows vs macOS.
1. Most virtualization solutions allow you to share/transfer files between the physical and the virtual computers.

We recommend running a [hypervisor](https://en.wikipedia.org/wiki/Hypervisor), specifically [VirtualBox](https://www.virtualbox.org/) since it is free and easily runs on Linux, Mac, and Windows. By "*recommend*", we mean it is the one we will be providing instructions for. You are welcome to use whatever you want as long as:

1. It works with your laptop.
1. It can run a Linux virtual machine (VM).
1. It allows you to pass your laptop's USB port through to the VM.


### Linux distribution

You need a Linux distro install media image (ISO) to install on the VM you will create. For the sake of speed and user-friendliness, we recommend the latest Xubuntu -- a "lightweight" Ubuntu Linux based desktop OS -- long term support (LTS) release. As of this writing, the latest version is 22.04 LTS (Jammy Jellyfish).

- [Download Xubuntu 22.04 LTS ISO](https://cdimage.ubuntu.com/xubuntu/releases/22.04/release)


### Android Tools

If you are using our recommended setup, the required Android tools can be installed using `apt`.


### Android operating system

In this workshop, we will focus on the following Android distros. If you are looking for the *ultimate secure distro*, you came to the wrong place. Each of the Android operating systems here represent a compromise of features and have their pros and cons regarding security, privacy, and convenience.

Choose wisely.

#### [LineageOS](https://wiki.lineageos.org): 

`LineageOS` is a fork of the discontinued CyanogenMod. It has a large user base and supports 41 devices in its 19th build. Out of the box, it is not as secure/private as `CalyxOS` in some ways - one reason is that the bootloader is not re-locked by default (and doing so can be tricky/impossible).

To identify which phones are supported by its latest release, go to the list of [supported devices](https://wiki.lineageos.org/devices/) and then disable the "Show discontinued devices" option.

#### [LineageOS for microG](https://lineage.microg.org/): 

`LineageOS for microG` is a fork of `LineageOS`, but with `microG` builtin. Some additional supporting apps are also included, to facilitate app installation and location services. It seems to have a decently large user base, and supports a fair number of devices in its 19th build (sorry, no easy way to get "supported devices" stats). Out of the box, it is also not as secure/private as `CalyxOS`. It is also "technically" not as secure as upstream `LineageOS`, because [signature spoofing](https://github.com/microg/GmsCore/wiki/Signature-Spoofing) must be enabled for `microG` to work. For some of the same reasons as `LineageOS`, `LineageOS for microG` is also not as secure/private as `CalyxOS` in some ways.

`LineageOS for microG` does not have a convenient "list of supported devices". To see if a device is supported, you'll have to visit the [download site](https://download.lineage.microg.org/) and browse device folders looking for recent builds (ex: [`river` showing `lineage-19.1-20220626-microG-river.zip`](https://download.lineage.microg.org/river/)).


#### [CalyxOS](https://calyxos.org)

`CalyxOS` is built with several enhancements found in `LineageOS` but also adds some more interesting features. Much like `LineageOS for microG`, it is also "technically" not as secure as `LineageOS`, due to the inclusion of `microG`.

**Note:** There is an option to _not_ install `microG` during setup - so, you _do_ have a choice.

The list of [supported devices](https://calyxos.org/docs/guide/device-support/) is much smaller than that of `LineageOS`, but the team is looking to add [more in the future](https://calyxos.org/news/2022/02/25/device-support). 


