This document details the steps necessary to install SigkSens onto your ESP8266/ESP8285 board (referred to from now on as "the MCU", for Micro-Controller Unit) and have it send data from one or more sensors to your SignalK Node Server. If you want only an overview of SigkSens, [click here](https://github.com/mxtommy/SigkSens/wiki/Overview). If you've been through this document already, and are now ready to add an actual sensor, [click here](https://github.com/mxtommy/SigkSens/wiki/Add-A-Sensor).

### Prerequisites
* You have the latest version of the Arduino IDE, or PlatformIO, installed and working. SigkSens currently works with either of these IDE's - you need only one of them.
* You have one of the fully supported MCU's listed below.
* You have successfully installed and run at least one program on the supported MCU. Even the most basic "Blink" program is fine, as this proves that your IDE is set up correctly and your computer and the MCU can communicate with each other. If you're using the Arduino IDE, Wemos has instructions for getting the Wemos D1 / D1 mini to work in the Arduino IDE, [here](https://wiki.wemos.cc/tutorials:get_started:get_started_in_arduino).
* You have successfully installed the SignalK Node Server (probably on a Raspberry Pi), and it's currently running. If you can bring up the SignalK Dashboard, it's installed and running. [Click here for instructions for installing SignalK Node Server on a Raspberry Pi.](https://github.com/SignalK/signalk-server-node/blob/master/raspberry_pi_installation.md)

### Supported MCU's
For now, the only fully supported MCU's are the *Wemos D1 mini* and *Wemos D1 mini Lite*. Once the installation process is fully documented for these, other boards will be added to the list as they are tested and proved to work.

If you want to try the following installation on a different ESP8266/ESP8285_(1)_ board, please do._(2)_ But first, make sure the pin assignments on it are the same as on the supported boards, or change them in ../SigkSens/config.h. There are several pins and related settings you need to make in that file - read it carefully to be sure you get them all.

_(1) According to [this article](https://hackaday.com/2016/06/21/espressif-releases-esp8266-killer/), the ESP8285 is an ESP8266 with flash memory onboard, so it should work, too._
_(2) The board must have at least 1 meg of RAM, and if you connect more than 1 sensor to it, you may need more than that._

### Installation Using Arduino IDE
(If you're using PlatformIO, skip to [here](#installation-using-platformio)

1. Plug the board into your computer with the USB-serial cable, then start the Arduino IDE. 
a. Make sure you've selected the correct board: Tools - Board: Wemos D1 R2 & mini, or Wemos D1 mini Lite.
b. Make sure the "Flash size" (Tools - Flash Size) includes some amount for SPIFFS. SPIFFS is the file system, where some of the configuration is stored. You probably won't have a choice smaller than 32K or even 64K - choose the smallest one offered, as long as it's at least 8K.

2. Go to File - Preferences and see what your "Sketchbook location" is. Mine is /home/butch/Documents/Arduino/mySketches, so I'll use that for the examples in the rest of the instructions. Yours will obviously be different.

3. Log into [the SigkSens repository on GitHub](https://github.com/mxtommy/SigkSens). (_These instructions will tell you how to Download, but if you know how to use the "clone" feature, that's OK, too. As long as you end up with the same files in the correctly named folders when you're done._) Click the [Clone or Download] button, then  Click "Download ZIP", and when prompted, select your Sketchbook folder. (In my example, /home/butch/Documents/Arduino/mySkethes.) When the file has been downloaded, extract / unzip it to the same folder you downloaded it to. (If you have an option to "Extract to here", choose that.)

4. A folder called SigkSens-master should be created in your Sketchbook folder, and all of the files in the project will be extracted inside it, including files in three sub-folders: _hardware_, _Libraries_, and _SigkSens_. You should also see several individual files.

5. Rename the folder _SigkSens-master_ to _SigkSens_. The Arduino IDE requires that the name of the sketch file (SigkSens.ino) and the name of the folder it's in be the same (without the .ino extension, of course). Be sure to match the case and spelling exactly.

6. Exit the Arduino IDE, then restart it, and open the /<your Sketch folder>/SigkSens/SigkSens/SigkSens.ino file. The file should open, and you should NOT be prompted to create a folder named SigkSens - if you are, you did something wrong in Step 3, 4, or 5. Fix whatever you did wrong so that you have a SigkSens folder under your Sketch folder, and it has everything in it described in step 4. NOTE: there are two _SigkSens_ folders, one under the other.

### Install Libraries
If you're new to the Arduino IDE, you may not know about libraries yet. A library is a collection of code that does something complicated in a much simpler way, and SigkSens uses a number of them. There are several ways to install a library from the IDE, but we'll use only the two easiest ways below.

1. Install the Reactduino library (steps 2 - 5). You'll find it [here on GitHub](https://github.com/Reactduino/Reactduino).

2. Click the [Clone or download] button, then click "Download ZIP". When prompted for the location to save it, select wherever you keep your Arduino-related files, or wherever you normally download files - this location isn't critical. A file called Reactduino-master.zip will be downloaded there. You can close the GitHub page now.

NOTE: If you have any trouble locating, or downloading the ZIP file for, any library that's used in SigkSens, you'll find a folder in the ../SigkSens/Libraries folder for each one. (TODO: Issue #37 - replace all the individual library files in the repo to only the ZIP files for each one, OR, delete all of them from the project, and leave it up to each user to find them.)

3. Open the SigkSens sketch file in the Arduino IDE (it may still be open from a few steps ago - if so, that's OK).

4. From the main menu, select Sketch - Include library - Add .ZIP Library. Browse to wherever you saved Reactduino-master.zip in step 2, click on it, then click on [OK].
![install zip library](https://user-images.githubusercontent.com/15186790/44798977-de631880-ab80-11e8-8d14-f36a998bfb20.png)

5. The ZIP file will be extracted to the folder where the Arduino IDE wants all of its library files, and you'll see "Library added to your libraries. Check 'include library' menu." in the middle of the IDE screen. (You don't need to check anything, though.)
![after adding a library in ide](https://user-images.githubusercontent.com/15186790/44798885-a3f97b80-ab80-11e8-8c8c-46d689fd9238.png)

6. Install the following libraries using the "download and install from a ZIP file" method you just did in steps 2 - 5.
* ESPAsyncTCP - [here on GitHub](https://github.com/me-no-dev/ESPAsyncTCP).
* ESPAsyncWebServer - [here on GitHub](https://github.com/me-no-dev/ESPAsyncWebServer).

7. Install the WiFiManager library. This time, it's going to be even easier, because WiFiManager is one of the libraries included in the Arduino Library Manager. In the Arduino IDE, select Sketch - Include Library - Manage Libraries. After a few seconds, a very long list of Arduino libraries will appear. In the "Filter your search" field (upper right corner), type *wifimanager*, and click on the one called "WiFiManager", authored by _tzapu_. The latest version will be selected automatically, so click the [Install] button. The library will be installed, and the word "INSTALLED" will appear beside the name of the library. Leave Library Manager open - you're going to use it several more times.

8. Install all of the following libraries using Library Manager. In each case, if there is a "Version" selection to be made, select the most recent one that's NOT a "beta" version.
* ArduinoJson (by _Benoit Blanchon_)
* WebSockets (by _Marcus Sattler_)
* Adafruit ADS1X15 library (by _Adafruit_)
* Adafruit Unified Sensor library (by _Adafruit_) (There are a LOT of Adafruit sensor libraries - this one is the one that's called exactly "Adafruit Unified Sensor".)
* Adafruit BMP280 library (by _Adafruit_)
* MAX31850 OneWire library (by _Adafruit_)
* MAX31850 DallasTemp library (by _Adafruit_)

9. Close the Library Manager.

10. Everything should now be ready to compile, so in the IDE, click the "Verify" button (the checkmark in a circle), or select Sketch - Verify/Compile from the main menu. It will likely take a minute or more to compile, especially the first time, so be patient, and watch the progress gauge. When it's finished, it will display "Done compiling", with some details about memory and variables. If you don't see "Done compiling" (see screenshot), something's wrong, and you can't continue, so you'll have to sort that out first.

11. Click the "Upload" button (the right arrow in a circle), or select Sketch - Upload from the main menu. The compiled sketch should be copied to the board. When you see "Upload completed", you know it worked. Leave the MCU plugged into your computer - you're going to try to connect to it next.

12. Hold in the Reset button on your MCU for at least three seconds, then release it.

13. Skip to [*Configure Network Settings*](#configure-network-settings)

### Installation Using PlatformIO
(Skip this section if you use the Arduino IDE)

TODO: write the instructions for PIO

### Configure Network Settings
1. Bring up a list of available wifi networks on your computer, phone, or tablet. One of them should be "Unconfigured Sensor" - select it. It's an open connection (no password), so it should connnect.

2. A new browser tab or window may open automatically, or you may need to open one manually, then go to http://192.168.4.1. You'll see four choices:
![initial config screen](https://user-images.githubusercontent.com/15186790/44798975-da36fb00-ab80-11e8-8146-ce05f6e7867d.png)
* Configure WiFi (this scans for available networks)
* Configure WiFi (No Scan) (this one doesn't, but it has an option to do so if you need to)
* Info (shows a bunch of technical details about your device and your network)
* Reset (resets your wifi configuration, which you can also do [this way](#reset-wifi-configuration).

3. You probably know which network you want to connect to - it's got to be one that your SignalK Node Server has access to - so select "Configure WiFi (No Scan)". (It's faster than the one that scans.)

4. Enter the SSID of the network, and the password. Enter the name you want to give your MCU - no more than 16 characters, all letters and/or numbers. If you will have more than one MCU on your boat running SigkSens, be sure to use a descriptive name for each, like PortEngine, AftBilge, etc.

![wifi config ready to save](https://user-images.githubusercontent.com/15186790/44799015-f175e880-ab80-11e8-9d0f-25c9562c6fd5.png)

5. Click "Save". The info will be saved to the memory on the MCU, and the MCU will be restarted, and attempt to login to your network with the new information.

TODO: document what happens if it can't login, maybe because of an incorrect SSID or pw.

### First Test
You're ready to see if everything is working! 

1. In your IDE, bring up the Serial Monitor. You'll probably see a whole bunch of data scrolling by really fast - that's good! But it's not enough to know that SigkSens is properly communicating with the SignalK Node Server.

2. Push and hold the "Reset" button on your MCU, and while it's held down, uncheck "Autoscroll" at the bottom of the Serial Monitor, and click the [Clear output] button. Now release the "Reset" button and the MCU will restart. 
(TODO: add PIO instructions for allowing you to see just the first lines of the output easily.)

3. The Serial Monitor output should look something like the screenshot below. (It's from the Arduino IDE - the PlatformIO output will look different, but the output should be the same.)
![sigksens serial monitor after successful connection](https://user-images.githubusercontent.com/15186790/44798984-e1f69f80-ab80-11e8-968d-f684da726400.png)

Near the top, there are several lines that begin with "#WM". The last of those is the IP address that's been assigned to your MCU - you'll need that below.

Look at the following lines in your output:
* hostname - this is the hostname for your MCU, that you set in ["Configure Network Settings"](#configure-network-settings).
* signalKHost - this should be the IP address of your SignalK Node Server, which was automatically discovered by mDNS at startup of the MCU. If yours is blank, see below. (TODO: Resolve this with mxtommy - is it blank if it hasn't been manually configured?)
* signalKPort - this should be 80, or 3000, or whatever other port you configured your SignalK Node Server to use. It was detected automatically by mDNS at startup of the MCU. If you know your SignalK Node Server's HTTP Port is something other than what you're seeing, see below. (TODO: Resolve with mxtommy.)
* signalKPath - defaults to /signalk/v1/stream, and should probably never be any different, unless you've done a non-standard installation of SignalK Node Server.
* signalKToken - this will be blank (two empty quotes) at this point, since you haven't configured it yet.

If any of the above don't appear to be set correctly, you can configure each of them manually. This would happen if mDNS isn't able to automatically detect everything properly, or if you simply want to change the hostname of your MCU. See the section below "Configure the MCU with the API". 

4. You need to request a security token from the SK node server, and then tell SigkSens what that token is. From a command line on the computer running your SK node server, enter:

   signalk-generate-token -u _yourSignalKusername_ -e "99y" -s ./.signalk/security.json

Now, the trick is to get the correct path to the security.json file. It's in the .signalk directory, which is typically a directory under your "user" directory in Linux, but I'm not sure where you'll find it on your computer. Basically, make the last parameter in this command line be the full path to the _security.json_, and you should be good. The result will be a really, really long text string made of all kinds of characters. That's your "token". "99y" is for "99 years" - so you don't have to worry about it again.
 
5. Now that you have the token, you need to tell SigkSens what it is. Do this from your browser (replace 1.2.3.4 with your MCU's IP address, which is displayed in the first several lines of the Serial Monitor output each time SigkSens restarts):

   http://1.2.3.4/setSignalKToken?token=<_your token here, not in brackets or quotes or anything_>
   example:
   http://10.10.0.108/setSignalKToken?token=3kdieltjiele99trl30kkll (your actual token will be much longer)

Restart your MCU, and you should see the new token in the Serial Monitor output, as part of the logging in messages described above.

6. (TODO: Resolve this with mxtommy) SK node server defaults to HTTP port 3000, but SigkSens defaults to 80. These have to be the same. If mDNS ran properly on your MCU, it would have found the HTTP port used by SK node server, and would have set that in SigkSens. But if you have any suspicion that SigkSens is not using the same HTTP port as SK node server, you can set it manually in SigkSens with:

   http://[your_mcu_ip_address]/setSignalKPort?port=3000   (or whatever port your SK Node Server is listening to for HTTP)

The entire "sensors" section should look just like it does in the screenshot above, except for the three "value" numbers. Those are from the "Local" sensor, which isn't a sensor at all. Rather, it's data from your MCU (the clock speed of the processor, the amount of free memory at the moment, and the number of seconds since the last reset), formatted like it's data from an actual sensor. It's always there, and always on, so you always have some data flowing for testing purpsoses.

The next six lines (starting with the "mDNS responder" line) all show the status of the startup of SigkSens. The last line of status reporting is the one that starts with "[WSc] Connected to url: /signalk/v1/stream?subscribe=none" shows you that your MCU has connected to your SignalK Node Server.

Everything after that is data, from the "Local" sensor, flowing to your SignalK Node Server. It submits data once per second, so if you scroll down in the Serial Monitor, you should see a LOT of data.

If everything looks OK in the Serial Monitor, the only thing left is to see if the data is making it to the SignalK Node Server. So open the SignalK Dashboard, and you should see, in the "Provider activity (deltas/second)" section, something like the screenshot below . The "ws" means this data is coming from a WebSocket connection (that's how SigkSens connects to the SignalK Node Server), and "butch" is the SignalK username through which SigkSens is logged in. The 0.8 is the number of new data submissions that are happening per second, and the 3 (under "Number of Signal K Paths") is the number of sensors that are currently reporting data (systemHz, freeMem, and uptime, from the "Local" sensor).
![sk dashboard](https://user-images.githubusercontent.com/15186790/44798991-e753ea00-ab80-11e8-8bfa-7ad74e74a54d.png)

Congratulations! Your MCU is sending data to your SignalK Node Server, and the Node Server is displaying it! That's pretty much everything you could want SigkSens to do for you, isn't it? Well, except for reporting _actual_ data from _actual_ sensors. And that's covered in the [Add A Sensor document]().

One last thing. Here's a quick way to see what your MCU is doing at any time (what data it's sending, or at least trying to send, to the SignalK Node Server):

http://[your_mcu_IP_address]/index.html   Displays something like this:
![last delta page](https://user-images.githubusercontent.com/15186790/44800760-31d76580-ab85-11e8-96d1-bf8bd0a62936.png)

### Stuff You May or May Not Need to Ever Do

The rest of this document covers some things you may need to know how to do to get your MCU talking to your SignalK Node Server, or to change some of your configuration later. If you've gotten this far and everything is working, you can skip it.

### Configure the MCU with the API

Hopefully you won't have to do any of this, but if any of the settings aren't correct in the Serial Monitor output, you will. No worries: it's simple, and should have to be done only once for each MCU, unless you make changes to your setup that aren't detected automatically.

In each case, you run a url in a browser, from a phone / tablet / computer connected to the same network that you MCU is connected to. In the examples below, you must replace "1.2.3.4" with the IP address of your MCU. (It's displayed in the first several lines of output in the Serial Monitor whenever SigkSens starts.)

*/setNewHostname*
Set your MCU's hostname. Replace "myMCUname" with the name you want for your MCU. Limited to 16 characters, numbers and letters only. (This would have been set in your initial configuration, but maybe you want to change it.)

example: http://1.2.3.4/setNewHostname?hostname=myMCUname

*/setSignalKHost*
Set the IP address of the computer that your SignalK Node Server is running on (your SignalK Host). Replace "10.10.0.100" with yours.

example: http://1.2.3.4/setSignalKHost?host=10.10.0.100

*/setSignalKPort*
Set the HTTP Port that your SignalK Node Server is listening on. The default for SigkSens is 80, but the default for the SignalK Node Server is 3000, and yours could be either, or something else.

example: http://1.2.3.4/setSignalKPort?port=3000

*/setSignalKPath*
Set the url of your SignalK Node Server, at your SignalK Host. Default is /signalk/v1/stream, and it really shouldn't be anything else, but it's possible.

example: http://1.2.3.4/setSignalKPath?path=/signalk/v1/stream

### Reset Wifi Configuration

For any number of reasons, you may want to reset the wifi configuration of your MCU. The most likely reason is that you've changed the SSID or password of the wifi network you want it to connect to. From any phone / tablet / computer connected to the same network as your MCU, run this in a browser:

http://1.2.3.4/resetConfig    (replace 1.2.3.4 with the IP addres of your MCU)

This will erase the SSID and password of the network you have been connecting to, as well as the hostname of your MCU. If you use the hostname in any other program, be sure to write down the name before you do the reset, so you can re-enter it exactly the same as before. It will also restart the MCU in AP (access point) mode, with the network named "Unconfigured Sensor". See ["Configure Network Settings"](#configure-network-settings) for what to do next.

