### No IPv6 traffic although Tunnel up, progress is showing "transmitting", no error messages

* Check if your device is running Android 4.4.x. If so, I recommend that you undo the purchase in Google Play. If you're brave, you might want to check out [[how to run on Android 4.4]]
* The problem might be with DNS lookup not working (some provider's DNS servers seem to block requests for AAAA records): call up settings, route settings and activate the option "Use Google DNS servers". Retest IPv6 connectivity, e.g. at http://test-ipv6.com/
* Call up http://test-ipv6.com/ and let the tests complete
* Still not working? 

### "This configuration will not work on this device"

* A notification will be available with additional information, please check this.
* Your account usually has more than one tunnel enabled, you have to select the one that should be used. The tunnels will be listed on the start page, the selected one is highlighted with a tick.
* Call up "subscription" from the menu; this will update your subscription information, plus information if the subscription is expired. (this is *not* relevant if you run your own server)
* If running your own server  &mdash; you would know if you do &mdash; also check the following:
** Cross-check that you're using the correct user name and password for your server
** Cross-check that you didn't misspell your servers hostname under the hostname setting.
** Cross-check that your (IPv4) internet connection is functional.

### My setup suddenly stopped working at 2017-06-06

Probably you were using an AYIYA tunnel at SixXS.net. They stopped their services at this date exactly.

### I'm still having trouble not listed here ###

Please send an e-mail to support@flying-snail.de. Please include, as far as possible, the following information:
* as much detail on the problem and its context as possible, but do NOT include personal data, passwords, credit card details or other sensitive information
* a screenshot of the disturbed dialogue or 3rd party app (remember to erase sensitive information if applicable)
* a screenshot of IPv6Droids statistics page
* in case IPv6Droid reports the tunnel as running, call https://test-ipv6.com, wait for the tests to complete and include a screenshot of the result