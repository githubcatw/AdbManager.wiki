
Due to Google's terms, I cannot distribute ADB and Fastboot with this package.

But, ADB Manager still needs them

So you will need to create the ADB archive yourself.

Here's how to do that.

1. Go to https://developer.android.com/studio/.

![The Android Studio homepage](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/1.png)

2. Scroll down to "Command line tools only".

![Command line tools only](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/2.png)

3. Click on Windows.

![](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/3.png)

4. Read and agree to the Android SDK terms and conditions.

![Tick Agree and then click Download](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/4.png)

5. Extract the downloaded ZIP file.

![Showing sdk-tools folder](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/5.png)

6. Open a command prompt.

7. Navigate to '[path to extracted folder]\tools\bin'.

![Showing path](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/7.png)

8. Run 'sdkmanager "platform-tools" "platforms;android-28"'.

![Accept any licenses](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/8.png)

9. Open an Explorer window.

10. Navigate to '[path to extracted folder]\platform-tools'.

![All the files in platform-tools](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/10.png)

11. Compress the following files into a ZIP file:
- fastboot.exe
- adb.exe
- AdbWinApi.dll
- AdbWinUsbApi.dll

![The above files highlighted in platform-tools](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/11.png)

12. Rename the ZIP file to 'AM-adb.zip'.

13. Navigate to '[path to project]/[project name]/Resources'.

![Directory of the resources folder](https://github.com/githubcatw/AdbManager/blob/master/Images/Wiki/SetupAdbZip/13.png)

14. Replace the dummy 'AM-adb.zip' file with the one we created earlier.
