To actually get the code onto the robot, we have a few ways of doing it:
# The Inconvenient Way that Works Every Time - Wired Connection
The easy way to connect your robot is through a wired connection. Simply plug the control hub into your computer using the control hub's USB-C port, then click the triangle button at the top of your screen to upload the code. When it says the upload is completed, unplug the control hub and you're all set.

# The Convenient Way that Breaks Easily - ADB Wireless Connection
The first step to uploading your code wirelessly is to download the ADB Wifi plugin for Android Studio. To do this, click the settings button at the top of your screen in Android Studio, and go to "Plugins." Type "ADB Wi-Fi" into the search bar and install this option

<img width="403" height="91" alt="image" src="https://github.com/user-attachments/assets/665d6661-bf09-4fa8-9b1b-820ac374d517" />

Once its installed, plug your robot into your computer (you'll only have to do this once), and upload code. Click the Wifi Icon on the side of the Android Studio window (This is called the ADB screen). You should see that a "REV Robotics Control Hub v1.0" appears in that screen. 

Now you can connect to the robot without plugging it in. With the robot on, go to the wifi screen on your computer. You should see the robot Wifi (you may have to disconnect from the real wifi to see it). Once the wifi is connected, you can go to the ADB screen and click "Connect" on your REV Robotics Control Hub v1.0. Then, you can upload code, just like you would if your robot is plugged in. Just try to avoid turning the robot off while the green "Disconnect" button is showing in the ADB screen. If you want to turn the robot off, just click that button to avoid breaking ADB.

## If ADB breaks

You'll know if ADB has broken if, when you click the "connect" button in the ADB screen, it loads for a second then goes back to saying "connect," instead of turning green and saying "disconnect." Everyone's computer tends to respond differently to this for some reason, and there's also a theory that it's actually Waring's wifi that breaks it. Regardless, my process for fixing this is: 

1. First, try again, sometimes it takes a second try to fix it.
2. Turn the robot off. Go to task manager and close the "adb (32 bit)" task (it should be near the top of your background tasks, and when you click "end task," it may not disappear, and a second one might even appear. Don't worry if this happens, and don't try to keep ending the task.) Turn the robot back on and connect to the wifi, and repeat the process.