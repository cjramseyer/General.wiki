Among all the things that happen in my smart home, much of it depends on sensor data.  The temperature of a room or outside, the level of water in the pit of our sump pump, or whether someone is home (or not).  The sensors, and all the devices connected to Home Assistant combine to drive the controls and automations.

**Current Sensor integrations**

1. Sump Pump water level sensor (being updated and redesigned)
2. Presence (Who is home (or not), how many people are home (drive single user mode), and current location
3. Climate (temperature and humidity in several rooms, plus outside plus weather conditions, furnace filter tracking)
4. Home Assistant (uptime, update available, devices online, HA addons running, etc.)
5. Battery (phones needing charging, control surface devices, printer ink level)
6. Sunrise/Sunset, time of day (not time, but a period of the day like morning, afternoon)
7. Motion (nothing more to say)


**Planned sensor integrations**

1. Is someone that is working from home on the phone, in a meeting, or giving a presentation
2. Doorbell (not a smart doorbell, but a sensor when the dumb doorbell has been triggered)
3. Door/Window (duh)
4. Garage doors (used to be integrated, switching the method for this to eliminate an app and the cloud)
5. Hyperlocal climate (is it raining at our house?, is the ground a certain moisture level, humidity, etc.)
6. Garden (do plants need water, is duck bath/bird bath in need of water)
7. Driveway (entry/exit driveway - for notifications)
8. light level (more fine-grain data to control lighting, i.e. still daytime, but very low light due to whether/shade, etc.)
9. Mail delivery (rural style mail delivery, detect when we have mail instead of checking the mailbox multiple times a day)
10. package delivery
11. fridge/freezer temp
12. room based presence (via room assistant)


This list is likely to change/grow, but this is the high-level current list.
All of these different sensors will provide data to drive automations to have our home make "smart" decisions.  Irrigation device(s) will be added, and perhaps we will even plan a basic schedule, but don't water if it's raining or during times of the day/weekend when we would likely be working in the garden.  Redirect alerts/information from the package or mail sensors, when we aren't home to our phones, otherwise announce on our TTS device(s).

Some sensors will be more important to you than others.  For us, presence is the most important because it enables or disable various automations.  My daughter has a nightlight in her room, and although in the grand scheme of things relatively low energy use, why turn it on if she is not home?  Why not make sure it's on when she is home and it is dark?  Presence also drives single user mode in our house.  If there is only one person, then unless they are moving between rooms (i.e. doing laundry), turn off lights after short period of inactivity except for the room where they are currently.

The possibilities are almost endless should be custom to your home.