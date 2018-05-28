* How to enable driver log output
    * Open `(Install path)\ALVR\driver\resources\settings\default.vrsettings` with text editor.
    * Insert `,"debugLog":true` before `}}` like the following.
    * Restart the server.
    * Then we get `driver.log` file in `(Install path)\ALVR\driver`
```
{"driver_alvr_server":{"serialNumber":"RG-001","modelNumber":"ALVR driver server","adapterIndex":0,"renderWidth":2048,"renderHeight":1024,"IPD":0.064,"secondsFromVsyncToPhotons":0.005,"displayFrequency":60,"nvencOptions":"-codec h264 -preset ll_hq -rc cbr_ll_hq -gop 120 -fps 60 -bitrate 30M -maxbitrate 30M","listenPort":9944,"listenHost":"0.0.0.0","sendingTimeslotUs":500,"limitTimeslotPackets":0,"controlListenPort":9944,"controlListenHost":"127.0.0.1","useKeyedMutex":true,"debugOutputDir":"(Install path)\\driver","clientRecvBufferSize":200000,"debugLog":true}}
```
