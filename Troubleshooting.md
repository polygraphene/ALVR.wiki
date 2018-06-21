### Got a gray "Server is down" message after start server.

#### Check the requirements

- Geforce GPU supports NVENC
    - Geforce GTX 600 series or newer is required. Some laptop GPU like 940MX is not supported.
- Windows 10 64bits
- SteamVR is installed and the install path is `C:\Program Files (x86)\Steam\steamapps\common\SteamVR`

### Experience packet losses. (i.e. Got some artifacts or broken video frame.)

- Try the followings.
    - Lowering video bitrate
    - Enlarge video buffer
    - Check the router QoS config 
        - https://www.reddit.com/r/theNvidiaShield/comments/2rkzgr/shield_portable_gamestream_tips_that_helped_out_a/
