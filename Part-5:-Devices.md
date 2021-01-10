Now that I have explained my philosophy behind the how I set everything up, the next logical discussion is about the different devices.
To start that conversation, we need to look at what do we want automated in our house.  The list is very long.  Here are highlights

### Lights

This is usually where most will start, and this is a good place to start.  Fairly easy to install and setup with the appropriate hardware, and super easy to automate.  Turn them on/off based on a schedule, or trigger them with a motion sensor, etc.  Tons of possibilities.

The array of devices that covers lights is vast.  Switches, bulbs, 3-way switches, dimmers, lamps (new AND old).

- Switches - on/off, 3-way switches, and dimmers in different setups and combinations.  Each of these can be made smart.  As I continue to say, instead of buying the "smart" version of these, I make the original basic device smart.  I am not replacing the wall switches with a smart iot version of itself.  Rather I am using the basic devices and adding the ability to automate, control, and monitor it through the use of an add-on device.  In my case that is a [Shelly](https://shelly.cloud/)  While not the only solution, I chose this for 3 main reasons.  First, cloud is an option, not a requirement.  Second, while technically possible, there is no need to flash the device.  Lastly, the device fits in the same box as the original switch itself.  SO the versatility for our home is huge.  The longest part is connecting the wires to it, then it automatically shows up in Home Assistant.
- Bulbs - "smart" bulbs are a different journey.  Different manufacturers, different technology, different connectivity.  All of this must be considered before someone just goes to buy a bunch of them.  Think of how your house is used, not how you want it used (smart home technology should revolve around you not the other way around).  For us, my original attempts at using smart bulbs was main room lighting and no "manual" controls.  This had a big impact on the desire to use them at all.  Another attempt after we moved to a new house, has been much more successful, mostly because I gave the how to use this technology more thought.  More thought about how these fit into our home life.  These are not main lights, a pair of these are used for wake lights connected to home assistant for a gentle awaking of the individual user instead of lighting the whole room if the other person is still sleeping.  The other pair are being used in my office in a lamp where there is no switch to turn them on/off.
- Dimmers & Lamps - This last group is special because these require a little more care.  Dimmers require bulbs or strips that are "dimmable" and lamps have a huge number of variations.  Do your research when you get to the point where you want "smart" dimmers.  For my approach, the standard wall dimmer doesn't have a direct replacement.  Remember, if the hub fails, I should still be able to manually control the device.  Smart dimmers are frequently bulky, and some are relatively expensive.  I have a 90 year old house, and 2 existing dimmers that I want to be made smart.  Lamps are even more complicated, not only by the aesthetics, but the ability/desire to "change" them.  I am not going to make an antique lamp "smart" directly without ruining the basic lamp.


### Doors

Through a simple contact sensor, or old fashioned magnetic reed switch, determine whether doors are opened or closed.  These can be wired or wireless, though typically wireless.


### Climate

Usually climate follows lights.  Many different heating/cooling systems in perhaps hundreds of configurations.  While light are straightforward, climate control is a little harder.  For standard 24v systems with a single thermostat or even a couple thermostats, this is easier.  Then for multi-zone non 24v systems, the many variations of systems, installations, setups and desired controls make it much more challenging.  So the range for this is anywhere from easy (24v HVAC with Nest Thermostat installed, single zone, this will take less than 30 minutes from start to finish) to difficult but not impossible (a multi-zone multi systems installation, using a heat pump, multi-zone radiant heating and not using 24v thermostat).


### Multi-media

Multimedia setups also have lots of variations between the different devices that someone has, and the multitude of ways that things can be setup.


### Security

There is a large desire for security cameras.  There are as many different systems on the market to meet that desire.  Wired, Wireless, individual feed, battery vs powered, DVR/NVR, etc.  


### Sensors

Then there is a vast array of sensors for everything from motion, temperature and humidity to pool controls, and garden management.  Many prebuilt devices exist, but usually for a cost.  Most of these things can be done mostly or entirely DIY.  The DIY route is usually cheaper.  Purpose built (not more than someone may need), and generally much more reliable in my experience.


Make a list of what you want to monitor, control, and automate, then start to prioritize that list.  Once you start thinking about what you want to have for your smarthome, chances are you will add to that list as you go.
