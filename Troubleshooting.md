## General troubleshooting tip: Try moonlight before anything else.

ALVR works by using the NVENC encoder of newer Nvidia graphic cards. If you want to make sure your network is sufficient and that your GFX will work then try Moonlight (https://play.google.com/store/apps/details?id=com.limelight&hl=en) beforehand. You can test both your network and your gfx's capabilities with Moonlight before trying to troubleshoot ALVR. It uses the same technology.

## Got the error: "Failed to initialize CEncoder. All VideoEncoder are not available. ..."

Try to switch `Codec` or to lower the `Resolution` in the `Video` tab. If it does not work that means your GPU is too old to support the codecs for ALVR. AMD GPU support is experimental. It has been reported that AMD Radeon R9 390 works only for resolution 75% and below.

## Got a gray "Server is down" message after start server.

#### 1. Check the requirements

- Geforce GPU supports NVENC
    - Geforce GTX 600 series or newer is required. Some laptop GPU like 940MX is not supported.
- Windows 10 64bits
- SteamVR is installed and the install path is `C:\Program Files (x86)\Steam\steamapps\common\SteamVR`

#### 2. Try to terminate `vrserver.exe`, `vrcompositor.exe`, `vrmonitor.exe` from Task Manager and retry.

## Got "A key component of Steam VR isn't working properly" error

#### 1. Check if the graphic driver is updated - Download from Geforce Experience and not Windows Update

#### 2. Try disabling sound from ALVR

#### 3. Check that your GPU does support NVENC

## Experience packet loss. (i.e. Got some visual artifacts or broken video frame.)

#### 1. Try the followings.
- Connect with 5GHz 802.11ac Wi-Fi or connect wired LAN to headset
- Lowering video bitrate
- Enlarge video buffer
- Check the router QoS config 
   - https://www.reddit.com/r/theNvidiaShield/comments/2rkzgr/shield_portable_gamestream_tips_that_helped_out_a/

## IP Address is not displayed on ALVR.exe

### 1. You need to debug network issue

- Confirm that the headset and PC are connected in the same LAN
- Check the firewall settings (Permit UDP/9944 and UDP/9943 port)
    - Alternatively, you can run `C:\Program Files\ALVR\add_firewall_rules.bat` as administrator.
- Run `ping (IP Address of your headset)` on command prompt to check connectivity.
- If you can use adb, run `adb shell ping -c 5 (IP Address of PC)` then check success of ping
- Use a tool like [iperf](https://iperf.fr) to test your local wireless bandwidth, especially UDP.

#### Use [Wireshark](https://www.wireshark.org/) to check if you correctly receive packet from client. 
- Open Wireshark while client shows loading scene.
- Capture packets and apply filter `udp.dstport == 9944` (or `udp.dstport == 9943`)
- You will see the packet like following:
- ![Wireshark packets](https://user-images.githubusercontent.com/2751376/41591277-382d6b1e-73f4-11e8-85e6-7a7e890d3e98.png)

## You see a horizontal blue/green/white line right in the middle of your view.
Do steam room setup and enter your height using your keyboard. That line is the safety zone indicator and steam places your head right on the floor if you don't set it up correctly.

## Submitting Bug Reports and Getting Help
#### 1. Use the Issue Tracker in this repositry
- Read [Open Issues]( https://github.com/polygraphene/ALVR/issues) and see if you can find help there.
- Read [Closed Issues](https://github.com/polygraphene/ALVR/issues?q=is%3Aissue+is%3Aclosed) and see if someone else solved the same problem you are having
- If there is an open thread with the same problem you are having and it is unresolved, subscribe to the thread and report the symptoms you are seeing as well.
- If you do not see your issue/bug in the issue tracker, submit a new issue and include the following:
  - Error messages or problems you are seeing
  - When these errors occur and how frequently
  - Basic system specifications (CPU, GPU, memory, wired or wireless to the host PC, wireless router brand/model if it's a network issue) 
