Welcome to the IPv6Droid wiki!

# What is IPv6Droid?

IPv6Droid is currently an Android client for SixXS tunnels, in order to bring IPv6 support to Android mobile devices on networks that do not support IPv6 (specifically, all mobile networks in Germany at the time of writing).

# What is required to get IPv6 on my device?

## Get a device

No matter if it's a mobile phone or a tablet, perhaps even an Android TV (untested).

The device must run one of the following versions of Android:
* 4.0.x
* 4.1.x
* 4.2.x
* 4.3.x
* 5.0.x
* 5.1.x
(and hopefully lots to come).

**You don't need root access at your Android device.**

IPv6Droid and Android 4.4.x do not go together well because of severe bugs in that Android releases concerning VPN functionality: [[how to run on Android 4.4]] (...and you will need root access...)

## Get IPv6Droid
* right onto your device: [Google Play](https://play.google.com/store/apps/details?id=de.flyingsnail.ipv6droid)
* or build yourself: [[how to build]]

## Get a tunnel
You'll need an account at SixXS and apply there for an AYIYA tunnel. Follow [their instructions](https://www.sixxs.net/faq/account/?faq=10steps) up to step 6 (tunnel request phase).

** Make sure you select AYIYA and nothing different! **

This service is free of cost, but you will be asked some person-related data and a statement what use you're going to make with your tunnel.

As a result, you will have an account, user name and password to log in, and an associated tunnel within a few days.

## First time start of IPv6Droid

Keep your SixXS account details at hand and start IPv6Droid. It will directly present the account settings. Fill in your username and password. As TIC host, fill in **tic.sixxs.net**

Back in main view, you can now start IPv6 by tapping the button **please start** (or the play icon). Please try to do this first at a location where your device has a stable network connection. The tunnel settings will be queried and the IPv6 tunnel should build up, visualized by a progress bar and some indication of the current activity.

You might want to test that IPv6 is working on your device, for example by calling this URL: http://test-ipv6.com

# Misc.
I am using Android Studio already to develop. I didn't test yet to build the project from a fresh checkout, so some required resources might be missing. If so, this is not intentional, and I'll be happy to help out solving the problem.

# What is the current state of IPv6Droid?

The software is right now in the state that should fit users with an interest in IPv6.

Please also see the open tickets!

# How to use

Using IPv6Droid is pretty straightforward. After installing via Google Play and opening, you will be presented the settings dialogue. Here you must enter user name, password, and URL of the TIC server of your tunnel provider - usually this will be tic.sixxs.net.

After entering this, you can start the tunnel from the main dialogue, by pressing the button "please start", or the "play" button in the icon bar. For the very first start, please choose a location with stable network connection of the phone as this is a multi-stage process, and any problems related to instable network might be difficult to track down.

The tunnel settings will be queried and the IPv6 tunnel should build up, visualized by a progress bar and some indication of the current activity.

Two exceptions from this rule apply:
1. If you don't have a AYIYA tunnel available at your tunnel provider, things won't work. In case of sixxs.net, please note that a few days might pass until your request of a tunnel gets approved!
2. If you have more than one AYIYA tunnel available, starting the tunnel will be interrupted and you have to choose one of the tunnels listed in the main screen before starting again.

## Loading updated tunnel settings

If there are relevant changes to your AYIYA tunnels and your previously selected tunnel configuration is no longer functional, this will generally be detected, and tunnel configuration reloaded automatically.

However, as long as your existing configuration is proven to work, no reload will occur. This might be undesirable in rare circumstances, e.g. if you have an additional tunnel configuration available and you want to use this with your device.

For such a case, you can force a reload of the tunnel configuration from the extended menu (either press the menu button of your device, if available, or press the ... button at the right of the button bar). Please use this function with consideration, only if there's reason to believe a change to the list of tunnels might have occurred.

# What are the design goals? Why have you written this tool?

Goal 1: An IPv6 solution for Android without the need to root the device.

Goal 2: Keeping up the tunnel in changing networks without triggering the "do not restart the TIC client" policy of SixXS.

Goal 3: Usable by end users.

Goal 1 and 2 are met by the codebase as of 25th August 2013.

Goal 3 partially, I hope, with the release of 3rd September.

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

# Default stuff that may be useful

The wiki uses Markdown syntax.