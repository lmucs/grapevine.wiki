#Android  
Google has its own dedicated IDE, built on top of IntelliJ, called [Android Studio](https://developer.android.com/sdk/index.html) for developing for Android. You can use any text editor that you wish, but Android Studio has many powerful tools, including Git integration, virtual device support for testing on a variety of devices and screen sizes, and Android-specific tips, warnings, and syntax highlighting.  

1. To start, download the IDE from the link above and follow the on-screen instructions for adding SDK packages.  
1. Open up the root directory for the Android client in android studio. You then should see the project appear on the left hand side of the screen.  
1. There are two options for running the app. You can use Android Studio to either install the app on an Android Device plugged in to your computer, or run an emulator on your computer simulating an Android device.
  * Running on Android Device     
    1. In order to install an app on a physical device, you first need to enable developer options on the   device. Follow the instructions for doing so [here] (http://developer.android.com/tools/device.html) under the section called "Enabling On-device Developer Options".  
    1. Under the Developer options, enable "USB debugging". This allows you to install the app and debug without having to give confirmation each time you re-install and run the app from Android Studio. 
    1. In the menu bar in Android Studio, click either the run or debug button (the green sideways arrow, or the bug picture at the top.  
    1. A screen will pop up saying "Choose device", and the device plugged into the computer should appear.
    1. Make sure the phone is unlocked, click on the device, then click ok. This will install the app on the phone automatically and open the app up. Each time you re-run the app, the latest version will be installed and run.
  *Running on a virtual device
  Running the app on a virtual device is not only good if you don't have an android device, but it also allows you to simulate how the app will behave and look on a variety of hardware architectures and screen sizes, which is very important in the diverse Android ecosphere.  
    1. Most Intel and AMD processors made during the past few years support Hardware Virtualization Technology, which allows for bbetter support of virtual machines. Follow the instructions [here](http://www.sysprobs.com/disable-enable-virtualization-technology-bios) if you have an AMD or Intel processor for virtual devices to run much more smoothly.  
    ``Note: If you are developing on a Linux machine, you have to take [a few additional steps](http://developer.android.com/tools/devices/emulator.html#vm-linux) to enable VM acceleration.``
    1. We now have to create an instance of a virtual device within Android Studio's ``Virtual Device Manager``. Click on the icon in the menu bar to launch the manager.  
    1. Click the "Create virtual device" button at the bottom of the screen.  
    1. Select the category of device you wish to test on either from the pre-defined devices, or by creating your own hardware profile using "New Hardware Profile". Then click Next.  
    1. Select the version of android you wish to test on, and select the system image you want the device to have. Click next again.  
    1. Name this instance of your virtual deivce, and configure any other settings you wish. You can just leave the default settings as you start out for the first time. Click Finish to create the virtual device.
    1. Click the run or debug button in the menu bar.
    1. To start up the virtual device you just created, click "Launch emulator", and select the device you wish to run the app on. The device will then boot up in a separate window.
    1. Click the run or debug button again, and the virtual device should now appear in "choose a running device". Select the device and click ok. The app will install on the device and then automatically run. Any time you run the app on the device in the future, the most recent version of the app will automatically be installed and run.


#IOS

#Web