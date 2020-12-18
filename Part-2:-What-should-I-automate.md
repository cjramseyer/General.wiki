What should I automate?  This is a great question with an unlimited number of answers.  The true answer is whatever you want, really.
You can go crazy with automating things.  However, there are probably things that don't "need" to be automated.
I will go through the different automations that I have.  Some started relatively basic.  Some came later and might seem a little complex.  I will try to share insight into my thoughts on each.

**Presence***

This is probably the most important automation.  It certainly is for our home.  Knowing who is home and who is not.  Also knowing when someone is not home, where are they.  This is not a big brother based approach, though it might seem that way.  This is for driving automations in our house.

There are four people in our house total.  Two adults who live here full-time (duh!), and two kids who are split between multiple homes.
My daughter for example, even as a teenager, hates the dark.  She still has a nightlight in her room.  I would have to plug it in as we come to bedtime, and unplug it in the morning.  With a varies visitation schedule, and she typically doesn't remember to unplug it herself, this was ripe for being automated.  Enter presence detection.

I use Google Location sharing.  This had a couple of main drivers for this method.  I did not want anyone who I might include in the presence detection in HA to have to "install" anything.  Since everyone has a mobile phone, it seemed logical, they will almost always have it with them.
WiFi is another solution, but I personally turn off my WiFi when not home to save battery life on my phone until/unless I need it.  If I don't remember to turn this on, then this won't work.  This also limits the automations I can drive with presence detection.  So my presence detection is also location detection.

**Lights**

Lights are easy.  By scheduled, when someone gets home, or leaves, motion, etc.

**Climate/HVAC**

We all want to be comfortable in our homes.  Not too warm or too cold. Me?  I am always cold.


There are lots of other things to automate, from holiday lights, to sprinkler systems, to garage doors, etc.
I use Node-Red for 99% of my automations.  I have a single automation directly in HA to set the theme when the system starts.

All of my automations can be found [here](https://github.com/cjramseyer/nodered/wiki)

Check back often, because just like Home Assistant, my automations in Node-Red change frequently.

