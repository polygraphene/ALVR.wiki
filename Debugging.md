## How to enable driver log output
1. Open "Debug" tab on ALVR.exe
2. Check "DebugLog" and restart server
3. Then you get `driver.log` file in `(Install path)\ALVR\driver`

## How to get logcat
1. Connect your headset to PC with USB cable
2. Open Command Prompt
3. Put `adb logcat -d > logcat.txt`