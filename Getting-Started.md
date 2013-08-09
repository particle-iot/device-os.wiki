### What's in the box

Congratulations on being the owner of a brand new Spark Core! Go ahead, open the box, and let's talk about what you see. Your box should include:

- *One Spark Core*. The reason you bought this thing. We'll dig in more here in a bit.
- *One breadboard*. A breadboard makes it easy to wire components to the Core without solder. Internally, the rows are electrically connected horizontally, and the "rails" along the edges are connected vertically. See the [breadboard article on Wikipedia](http://en.wikipedia.org/wiki/Breadboard) for more information.
- *One USB cable*. The included USB cable is used for two things: powering the Spark Core (by connecting it to your computer, to a USB power brick, or to a USB battery pack) and reprogramming. In the long run, reprogramming the Core will generally be done wirelessly, but we have not yet implemented this functionality, so reprogramming must be done over USB.


### First steps

#### Step 1: Set up a simple LED circuit

Wire up an LED and a resistor between pin D0 and GND per the following diagram.  Make sure the short leg of the LED, the cathode, on the flattened/cut side of the LED, is pointing toward the GND pin.

![Spark Core, resistor, and LED on a breadboard](https://s3.amazonaws.com/spark-assets/spark-blinky_bb.png)

#### Step 2: Connect your Spark Core to the internet

The Spark Core comes with software pre-installed that will connect the Core to the internet over your home Wi-Fi network and, once it's connected, let you control the Digital pins using the Spark Cloud API.

- Power your Core with a Micro USB cable to any USB charger or your computer.
- Quickly click the BTN on the Core once to put it in Smart Config mode.  After a brief delay, two LEDs will rapidly flash slightly out of phase with each other.
- If you have an iOS device, install the free "TI WiFi SMARTCONFIG" app from the iTunes store:
https://itunes.apple.com/us/app/ti-wifi-smartconfig/id580969322?mt=8
(More info below if you don't have an iOS device.)
- Open the app, enter your Wi-Fi network password and the key sparkdevices2013 — also make sure to check that circular "checkbox" (checkcircle?) to the right of the key.  Leave the device name the default CC3000.  Watch:
  - LED2 off means the Core got the credentials and is trying them.
  - LED2 back on solid should coincide with an alert on your phone that the Core is connected to Wi-Fi.
  - When LED1 stops blinking and stays on, your Core is connected to the Spark Cloud.

The Android app isn't in the Google Play store yet, but you can download the APK here: http://www.ti.com/tool/smartconfig

TI also recently released a Java applet to for use on a PC.  Download it at that same link.

Unfortunately TI packages these downloads as .exe files in order to ensure you agree to a license.  If, like me, you're an Android user with a Mac laptop, you'll need a friend with Windows to pop open the .exe for you.


#### Step 3: Make an API call

Turn on the LED from the interwebz!!! Open up a terminal window and run this [curl](http://curl.haxx.se/) command, replacing "elroy" with your device's ID.

    curl https://api.sprk.io/v1/devices/elroy -d pin=D0 -d level=HIGH

Feel the power.  Change the level to LOW when you're ready to turn the LED back off.

If you get a certificate error "curl: (60) SSL certificate problem: unable to get local issuer certificate" you might need to go with a -k to turn off curl's certificate verification

Want to toggle a lot of I/O fast? Try these web apps:

1. http://sparkcore.herokuapp.com/
2. http://zacharycrockett.com/spark-pin-twiddler.html

Check out the full API documentation:
http://docs.sparkdevices.com/