Welcome to the IPv6Droid wiki! &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![IPv6Droid](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/src/main/res/drawable-hdpi/ic_launcher.png)

[[Einleitung]](Deutsch)

# What is IPv6Droid?

IPv6Droid is an Android client for SixXS tunnels, in order to bring IPv6 support to Android mobile devices on networks that do not support IPv6.

You will need IPv6 to access your (smart?) home resources if you're subscribed to a "new" ISP, struggling with one-way IPv4 over DSlite, or want to use any other internet services from a provider that couldn't fetch one of the far too few IPv4 addresses.

# What is required to get IPv6 on my device?

## Get a device

No matter if it's a mobile phone or a tablet, perhaps even an Android TV (untested).

The device must run one of the following versions of Android:
* 4.0.x, 4.1.x, 4.2.x, 4.3.x
* 5.0.x, 5.1.x
* 6.0.x
* 7.0.x
(and hopefully lots to come).

**You don't need root access at your Android device.**

IPv6Droid and Android 4.4.x do not go together well because of severe bugs in these Android releases concerning VPN functionality: [[how to run on Android 4.4]] (...and you will need root access...)

## Join IPv6Droid beta one stop solution
* Join testing: [Google Play](https://play.google.com/apps/testing/de.flyingsnail.ipv6droid)
* Download and install (Google Play might need a few hours to activate the beta download for you)
* Start the app, wait a few seconds, then press the "Subscribe" button and follow the instructions of the Google purchasing app
* Select one of the 4 tunnels available from your subscription on each of your Android devices and press the start button.

You might want to test that IPv6 is working on your device, for example by calling this URL: http://test-ipv6.com

## OR Get IPv6Droid stable
* right onto your device: [Google Play](https://play.google.com/store/apps/details?id=de.flyingsnail.ipv6droid)
* or build yourself: [[how to build]]

### AND already have a SixXS.net tunnel
You'll need an account at SixXS and have a working AYIYA tunnel associated with it. You might want to check if they're again accepting new applications for tunnels from [their instructions](https://www.sixxs.net/faq/account/?faq=10steps) up to step 6 (tunnel request phase).

**Make sure you select AYIYA and nothing different!**

This service is free of cost, but you will be asked some person-related data and a statement what use you're going to make with your tunnel.

As a result, you will have an account, user name and password to log in, and an associated tunnel within a few days.

![Example screenshot of SixXS account listing](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/Documentation/Bildschirmfoto%20SixXS.png)

### First time start of IPv6Droid

Keep your SixXS account details at hand and start IPv6Droid. It will directly present the account settings. Fill in your username and password. As TIC host, fill in **tic.sixxs.net**

![Settings dialogue](https://lh4.ggpht.com/UaLi6zrYaaJC45onxe57HqHpOou1SCl28Advytz-7Ic5pqDv-xeNUSBZHkPq7s2t5X8=h900)

Back in main view, you can now start IPv6 by tapping the button **please start** (or the play icon). Please try to do this first at a location where your device has a stable network connection.

![Screenshot of main screen](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/Documentation/Bildschirmfoto%20Handy%20Start.png)

The tunnel settings will be queried and the IPv6 tunnel should build up, visualized by a progress bar and some indication of the current activity.

![Screenshot of main screen with tunnel up and running](https://lh6.ggpht.com/MHTSMXgOiWwKfmwduJqoJsd2H-_DMXHM1AmQEYIOUr14nzJ1sAPQFvtDehjeMgFlXYk=h900)

You might want to test that IPv6 is working on your device, for example by calling this URL: http://test-ipv6.com

# More reading

* Find out more in the [[user manual]]. Also, feel free to contribute!
* Join the community on [Google Plus](https://plus.google.com/communities/117623321213806991611).

# Licenses

For different parts of the app, different licenses apply.

* [[License for Android specific sources]]
* [[License for protocol specific sources]]
* [[License for Google icons]]


# Can I contribute?

I put IPv6Droid under GPL. You're very welcome to contribute!

# Privacy statement

Please find the privacy statement (in German) under the following link:

http://www.flying-snail.de/datenschutzrichtlinie.html#ipv6droid