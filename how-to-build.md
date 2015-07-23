# Setting up a development environment

## Prerequisites

I am using Android Studio. The build is configured towards the current releases of the IDE, Android SDK and plattform tools. Install the latest Java SDK, install all updates to your Android Studio, use the ADK manager to install the latest versions of Android SDK and plattform tools, and you should be fine.

## Setting up the project

1. In the "Welcome to Android Studio" dialogue (close any open projects if you don't get this dialogue at startup), "check out project from version control". 
2. Select GitHub and provide your GitHub login credentials.
3. The GitHub repository URL of IPv6Droid is: https://github.com/pelzvieh/IPv6Droid.git
4. Choose parent directory and a project directory name suitable to your environment

Sources should download, the IDEA project will be generated from the gradle build files, and open in a fresh window. Look out for error pop-ups, usually they contain links to resolve the problem automatically (e.g. install a different required version of gradle, Android SDK, whatever).

If your Android studio is now showing the project structure, you will be able to build the project (menu Build -> Rebuild project)

 - congratulations, you have a working development environment!

# Things to know when contributing to IPv6Droid

## What is the current state of IPv6Droid?

The software is right now in the state that should fit users with an interest in IPv6.

Please also see the open tickets!

## What are the design goals?

Goal 1: An IPv6 solution for Android without the need to root the device.

Goal 2: Keeping up the tunnel in changing networks without triggering the "do not restart the TIC client" policy of SixXS.

Goal 3: Usable by end users.

Goal 1 and 2 are met by the codebase as of 25th August 2013.

Goal 3 partially, I hope, with the release of 3rd September 2013.
