# Welcome!

The **ADB GUI ToolKit** is a graphical frontend for the [Android SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools).

In this guide, you will find answers to questions about using the ADB GUI ToolKit.

# Using the ADB GUI Toolkit Application

## Contents
- [Application launch](#application-launch)
- [Connecting mobile devices](#connecting-mobile-devices)
- [Monkey stress test](#monkey-stress-test)
- Settings

## Application launch

To launch the ADB GUI Toolkit application, run the "adbgtk.exe" file from the application directory.

![](img/img_001.jpg)

After launching the ADB GUI Toolkit, it also launches the ADB server, with which you can manage mobile devices based on the Android operating system.

![](img/img_002.jpg)

## Connecting mobile devices

After launching the application, connect your Android mobile device to your computer using a USB cable.

On your mobile device, open the Settings system application. Open your phone information. Find the Build Number field. Click on it several times in a row, until the menu item "For Developers" is turned on.

![](img/img_003.jpg)

In the menu for developers, activate the item "USB debugging".

![](img/img_004.jpg)

## Monkey stress test

Monkey is a functional stress testing tool for Android devices and Android applications by automatically replaying random user actions without direct user input.

The ADB GUI ToolKit application has two tabs: ["Monkey stress test"](#monkey-stress-test-tab) and "Settings".

### Monkey stress test tab

The "Monkey stress test" tab contains the following interface elements:
- [List of connected devices](#list-of-connected-devices)
- "Random actions" mode
- "Selected app" mode

![](img/img_005.jpg)

### List of connected devices

The interface element "List of connected devices" consists of two sub-elements:
- List of devices that are currently connected to the PC in USB debugging mode and are authorized.
- The button "Update list of devices", when pressed, the list of connected devices is refreshed.

![](img/img_006.jpg)

### "Random actions" mode

The "Random actions" mode contains the following functionality:
- "Run the test" button
- "Stop the test" button
- "Enable screen recording" option

![](img/img_007.jpg)

# See also:
- [Version history](Version-history-of-the-ADB-GUI-Toolkit)