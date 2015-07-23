# Prerequisites

You need root access to your device and have a su binary installed.

Make sure you don't have any unsafed data in other apps, or in a situation where you require network access or phone functionality: the workaround can go wrong to the point that the device is no longer capable to transmit data and has to be restarted immediately.

# Enabling the Android 4.4.x workaround

In IPv6Droid, choose settings from the menu, and under routing settings, activate the option "Try workaround of Android 4.4 routing bug".
Note: If this option is greyed out, IPv6Droid detected a version of Android that should not be subject to the routing bug.

From the main view, stop the tunnel if it is currently running, and start it again. Some "toast" messages will appear, notifying you of a detected routing problem. Depending on the su setting on your device, you might be asked to grant superuser rights to IPv6Droid. This is OK in exactly this situation, so grant su access and, hopefully, another toast will show up that the routing problem has been fixed.
