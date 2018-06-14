# Overview
Streaming PC VR Games to an Oculus Go is pretty straight forward. You’ll use ALVR to connect from your PC to your Headset. ALVR tricks the computer into thinking that your Oculus Go is a PC VR Headset. From there, you can enjoy any SteamVR Game that can be controlled by a gamepad.

If you also want to play games from the Oculus Store that are designed for the Rift, you’ll need to add one more piece of software called Revive. Revive specializes in allowing non-Oculus Rift headsets to play games from the Oculus Store. It does this by patching the executable file for each game. So let’s go over the details for setting everything up:

# Required Hardware
* An Oculus Go VR Headset ([Amazon Link](https://amzn.to/2M1XxCk))
* An iPhone or Android Phone (used to setup the Oculus Go)
* A Game Controller (we use the [Xbox One S Bluetooth Controller](https://amzn.to/2JtJveh))
* (Optional) A set of good Headphones (we like the [Insignia NS-CAHBTOE01](https://amzn.to/2JikYda))
* A Wifi Router capable of a 5 Ghz signal (your router at home may already do this)
* A VR-Ready Gaming PC with a GTX 970 or higher (no AMD support yet)

# Required Software
* ALVR Client and Server ([Link](https://github.com/polygraphene/ALVR/releases))
* Revive 1.1.6 ([Link](https://github.com/LibreVR/Revive/releases/download/1.1.6/ReviveInstaller.exe))
* Oculus PC App ([Link](https://oculus.com/setup/))  

_This Guide first appeared on_ [Flickstiq.com](http://flickstiq.com/how-to-stream-oculus-rift-games-to-oculus-go/)  

# Setup your Oculus Go
* Download the Oculus App on your Smartphone and complete the initial setup of your Oculus Headset (the App will guide you through these first steps).
* Once your Oculus Go is setup, visit [ALVR’s website](https://alvr-dist.appspot.com/) and grab a free code for the ALVR App for Oculus Go. Copy it.  

![](http://flickstiq.com/wp-content/uploads/2018/06/7-1-768x271.png)  

* Visit the [Oculus Store webpage](https://secure.oculus.com/redeem-code), sign in, and enter your ALVR Key in the Redeem Code Section.  

![](http://flickstiq.com/wp-content/uploads/2018/06/8-1-768x375.png)  

* After Redeeming your Code, restart your Oculus Go headset. Once it’s ready, click on _Library_ and choose _Not Installed_ from the menu on the left. The ALVR App should be available to install. Go ahead and install it on your headset. This will add the App to your main Library on the Oculus Go.  
# Setup your Computer  
After Redeeming your Code, restart your Oculus Go headset. Once it’s ready, click on Library and choose Not Installed from the menu on the left. The ALVR App should be available to install. Go ahead and install it on your headset. This will add the App to your main Library on the Oculus Go.  
* Open Steam and go to _Tools_ under the _Library_ Menu. Scroll down to _SteamVR (beta)_ and right click it. Choose to install it.  

![](http://flickstiq.com/wp-content/uploads/2018/06/11-768x466.png)  

* Download the [ALVR Server App](https://github.com/polygraphene/ALVR/releases) and extract to a location on your computer.
* Open the extracted ALVR folder and launch ALVR App. Make sure that the ALVR driver installed under the _About_ menu.  

![](http://flickstiq.com/wp-content/uploads/2018/06/9-1.png)  

* This is a good time to connect your gamepad to your PC if it’s not already connected (it’s fine if is).
* Install the [Oculus App](https://oculus.com/setup/) on your PC. This is a large download, and will take some time.  

![](http://flickstiq.com/wp-content/uploads/2018/06/1-1-768x576.png)  

* Log into the Oculus PC App when prompted. From there, you are welcome to browse the Oculus Store to download any game(s) that look interesting. Make sure that the games that you download support a gamepad and not just Oculus Touch controllers. _Lucky’s Tail_ is a good free game that everyone can download (search for it).
* Allow any game downloads to complete before moving on to the next step.
* Install [Revive](https://github.com/LibreVR/Revive/releases/download/1.1.6/ReviveInstaller.exe) on your PC. Make sure that you only use the 1.1.6 version. Newer versions may not work with your ALVR software.
* Launch Revive from your Desktop or Start Menu.
* Make sure that your ALVR Server is running (the headset doesn’t need to be connected yet). Open the System Tray and right click on the Revive App. Choose the _Patch_ option from the right click menu.  

![](http://flickstiq.com/wp-content/uploads/2018/06/4-1.png)  

* From the Revive prompt, navigate to where you chose to installed the Oculus App (C:\Oculus Apps\Software by default). Open the folder for the game that you’d like to play. Click on the executable file for your game and click _Open_.  

![](http://flickstiq.com/wp-content/uploads/2018/06/3-1.png)  

NOTE: This process will patch your Game’s executable file so that it works with ALVR. You’re welcome to add a shortcut for your game to your desktop.  
* Make sure that the ALVR server is running and that Steam VR is also running on the PC (SteamVR should automatically launch when you start the ALVR server). Connect your Headset to the ALVR server.  

![](http://flickstiq.com/wp-content/uploads/2018/06/5-1.png)  

* From here you can launch your selected Game on the computer.  

![](http://flickstiq.com/wp-content/uploads/2018/06/6-1-768x489.png)  

* You can see from the above screenshot that it looks very jumbled. On your headset, you’ll only see the Game that you launched. That’s it! You’re ready to play.  

# Limitations  
Right now ALVR is an impressive example of VR Game Streaming. It’s still in development and some features haven’t been implemented yet. It does not currently stream sound through the Oculus Go’s speakers (sound comes out of the computer). It also doesn’t work with controllers that are connected directly to the Oculus Go. You can get around these limitations by using wireless headphones and a wireless controller that are connected directly to your computer. The developer of ALVR plans to add audio support in the future.

