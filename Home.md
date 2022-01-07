# Welcome!

The **ADB GUI ToolKit** is a graphical frontend for the [Android SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools).

In this guide, you will find answers to questions about using the ADB GUI ToolKit.

# Using the ADB GUI Toolkit Application

## Contents
- [Application launch](#application-launch)
- [Connecting mobile devices](#connecting-mobile-devices)
- [Monkey stress test](#monkey-stress-test)
- [Settings](#settings)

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

The ADB GUI ToolKit application has two tabs: ["Monkey stress test"](#monkey-stress-test-tab) and ["Settings"](#settings).

### Monkey stress test tab

The "Monkey stress test" tab contains the following interface elements:
- [List of connected devices](#list-of-connected-devices)
- ["Random actions" mode](#random-actions-mode)
- ["Selected app" mode](#selected-app-mode)

![](img/img_005.jpg)

### List of connected devices

The interface element "List of connected devices" consists of two sub-elements:
- List of devices that are currently connected to the PC in USB debugging mode and are authorized.
- The button "Update list of devices", when pressed, the list of connected devices is refreshed.

![](img/img_006.jpg)

### Random actions mode

The "Random actions" mode contains the following functionality:
- ["Run the test" button](#run-the-test-button)
- ["Stop the test" button](#stop-test-button)
- ["Enable screen recording" option](i#enable-screen-recording-option)

![](img/img_007.jpg)

#### Run test button

Clicking the "Run the test" button launches stress testing using the Monkey functional stress testing tool. On all USB devices connected in debugging mode and authorized devices, random user actions are reproduced, without the direct participation of the user.

The results of this testing are automatically written to the "logs" subdirectory. The log file name has the following format:
`[device_name]_[test_start_date]_[test_start_time].txt`

![](img/img_008.jpg)

#### Stop test button

When you click on the "Stop the test" button, the previously started testing process is stopped.

#### Enable screen recording option

If the "Enable screen recording" option is enabled, the test video is automatically recorded. Video files are saved on the device in the following directory:
`/sdcard/Movies/`

The video file name has the following format:
`[test_start_date]_[test_start_time]`

The length of one video file depends on the value of the corresponding option set in the [application settings](#settings).

### Selected app mode

The "Selected app" mode contains the following functionality:
- ["Load applications list" button](#load-applications-list-button)
- ["Please, select the application" drop-down list](#select-the-application-drop-down-list)
- ["Run the test" button](#run-test-button-1)
- ["Stop the test" button](#stop-test-button-1)
- ["Enable screen recording" option](#enable-screen-recording-option-1)

![](img/img_009.jpg)

#### Load applications list button

When you click on the "Load applications list" button, the application requests a list of installed applications from each USB connected and authorized device in debugging mode. After that, the application compares the lists of applications on devices and excludes from the general list those applications that are not installed simultaneously on all connected devices. The result is displayed in the "Please, select the application" drop-down list.

#### Select the application drop-down list

From this list, you need to select the application for which you will stress test using the Monkey functional stress testing tool.

![](img/img_010.jpg)

#### Run test button

Clicking the "Run the test" button launches stress testing for a selected application using the Monkey functional stress testing tool. On all USB devices connected in debugging mode and authorized devices, random user actions are reproduced in a previously selected separate application, without the direct participation of the user himself.

The results of this testing are automatically written to the "logs" subdirectory. The log file name has the following format:
`[Device_name]_[Application_name]_[test_start_date]_[test_start_time].txt`

![](img/img_011.jpg)

#### Stop test button

When you click on the "Stop the test" button, the previously started testing process is stopped.

#### Enable screen recording option

If the "Enable screen recording" option is enabled, the test video is automatically recorded. Video files are saved on the device in the following directory:
`/sdcard/Movies/`

The video file name has the following format:
`[application_name]_[test_start_date]_[test_start_time]`

The length of one video file depends on the value of the corresponding option set in the [application settings](#settings).

## Settings

The "Settings" tab contains the following interface elements:
- [Monkey stress test](#monkey-stress-test-1)
- [ADB settings](#adb-settings)

![](img/img_012.jpg)

### Monkey stress test

The ADB GUI ToolKit provides the following options for customizing the Monkey functional stress testing tool:
- [Count of operations per iteration](#count-of-operations-per-iteration)
- [Video file length](#video-file-length)
- [Application filter](#application-filter)
- [Logging level](#logging-level)

![](img/img_013.jpg)

#### Count of operations per iteration

The application cyclically sends a command to the connected device to perform a predetermined number of actions, but waits for the specified number of actions to complete before sending a new command. Using the "Count of operations per iteration" option, you can change the number of actions performed on the connected device per iteration. The default is 1000 actions.

![](img/img_014.jpg)

#### Video file length

Video recording of testing from the device screen is carried out automatically. At the same time, the size of the video file is limited. After the set time has elapsed, the video recording process is restarted, but this time into a new file. The default is 180 seconds (which is also the maximum value).

![](img/img_018.jpg)

#### Application filter

Using the ["Load applications list" button](#load-applications-list-button), you can get a list of applications installed on the device. Using the "Apps filter" option, you can filter the specified list as follows:
- **All apps**. Lists all applications installed on the device. This filter value is used by default.
- **Only enabled apps**. Lists only enabled applications.
- **Only system apps**. Lists only system applications that were preinstalled on the device by the manufacturer.
- **Only third-party apps**. Lists only system applications that were independently installed on the device by the user.
- **Only disabled apps**. Lists only disabled applications.

![](img/img_015.jpg)

#### Logging level

Using the "Logging level" option, you can select one of four levels of logging: default, advanced, detailed and maximal. These four levels differ in the amount of information recorded in functional stress testing logs using Monkey. By default, the default logging level is used.

![](img/img_016.jpg)

### ADB settings

The "ADB Settings" interface element contains the "Kill ADB server when this application closing" option. If this option is enabled, then the ADB GUI ToolKit application, when closed by the user, sends the ADB application a command to shut down the ADB server. This option is disabled by default.

![](img/img_017.jpg)

# See also:
- [Version history](Version-history-of-the-ADB-GUI-Toolkit)