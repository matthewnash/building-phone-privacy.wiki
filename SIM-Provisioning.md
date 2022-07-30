## SIM Provisioning

This is not really "liberating", but is probably necessary if you're planning to actually use this device as a "phone".

Carrier stuff should be properly provisined before installing an alternative OS (sadly, usually better done on a factory OS).

1. Insert an activated SIM and let your carrier provision stuff
1. Because you're now on a mobile connection, Android system update will probably start downloading.  
    (`<sarcasm>`Makes sense, right? Let's respect "metered" Wi-Fi, but burn away on mobile data.`</sarcasm>`)
    - There may be a way to stop it, but we haven't investigated. Provisioning should be pretty quick, and we're going to wipe the phone anyway... 
1. Check to make sure [VoLTE](https://en.wikipedia.org/wiki/Voice_over_LTE) and whatnot is working  
   1. Open phone dialer
   1. Key in `*#*#4636#*#*` (`*#*#INFO#*#*`)
   1. Check that the following parameters have values and that look right:
      - `IMEI`
      - `Phone Number`
      - `Current Network`
      - `Roaming`
       - `Data Service`
      - `Data Network Type`
      - `Voice Service`
      - `Voice Network Type`
1. Power off the device


