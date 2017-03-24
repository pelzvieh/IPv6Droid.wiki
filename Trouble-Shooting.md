### My setup suddenly stopped working at 2017-06-06

Probably you were using an AYIYA tunnel at SixXS.net. They stopped their services at this date exactly.


### No IPv6 traffic although Tunnel up, progress is showing "transmitting", no error messages

* Check if your device is running Android 4.4.x. If so, I recommend that you undo the purchase in Google Play. If you're brave, you might want to check out [[how to run on Android 4.4]]
* The problem might be with DNS lookup not working (some provider's DNS servers seem to block requests for AAAA records): call up settings, route settings and activate the option "Use Google DNS servers". Retest IPv6 connectivity, e.g. at http://test-ipv6.com/

### "This configuration will not work on this device"

* A notification will be available with additional information, please check this
* If your SixXS account has more than one tunnel enabled, you have to select the one that should be used. The tunnels will be listed on the start page, the selected one is highlighted with a tick.
* Cross-check if you SixXS account has an *enabled* AYIYA tunnel associated. It might take a few days until a tunnel request is processed by SixXS, but you can see the status in your account data on the SixXS web site.
* Cross-check that you're using the correct user name and password for SixXS
* Cross-check that you didn't misspell "tic.sixxs.net" under the hostname setting.
* Cross-check that your (IPv4) internet connection is functional.