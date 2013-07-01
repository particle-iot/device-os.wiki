### What's in the box

Congratulations on being the owner of a brand new Spark Core! Go ahead, open the box, and let's talk about what you see. Your box should include:

- *One Spark Core*. The reason you bought this thing. We'll dig in more here in a bit.
- *One breadboard*. A breadboard makes it easy to wire components to the Core without solder. Internally, the rows are electrically connected horizontally, and the "rails" along the edges are connected vertically. See the [breadboard article on Wikipedia](http://en.wikipedia.org/wiki/Breadboard) for more information.
- *One USB cable*. The included USB cable is used for two things: powering the Spark Core (by connecting it to your computer, to a USB power brick, or to a USB battery pack) and reprogramming. In the long run, reprogramming the Core will generally be done wirelessly, but we have not yet implemented this functionality, so reprogramming must be done over USB.


### Getting started

#### Step 1: Set up a simple LED circuit

(This section should explain how the user can wire up an LED and a resistor to D0 in order to control it over the Spark API)

#### Step 2: Connect your Spark Core to the internet

The Spark Core comes with software pre-installed that will connect the Core to the internet over your home Wi-Fi network and, once it's connected, let you control the Digital pins using the Spark Cloud API.

(This section should explain how the user can download the _Smart Config_ app to either their iOS or Android device, and the steps necessary to provision access to the user's local Wi-Fi network. I've included existing documentation as a starting point).

To Enter Smart Config Mode, press the BUT once.
    Both the LED should start toggling.
    Run the Smart Config App on an iPhone/itouch/Android device.
    Enter the following information:
    SSID: (Probably set automatically)
    Password:
    Gateway IP address: (Probably set automatically)
    Key: sparkdevices2013 (Hardcoded in Spark Hardware)
    Device Name: CC3000 (Hardcoded in Spark Hardware)
    When the device is connected to AP, LED2 should stop toggling and turn ON after few seconds.
    The App on phone should also display a connected successfully message.


#### Step 3: Make an API call

(This section should explain how a user can use the basic D0 to HIGH/LOW API call to turn on and off the LED connected to pin D0).
