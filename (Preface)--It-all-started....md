Home Automation, Smart home, lights, camera.......wait....

In this series of posts I want to start you on a journey.  Journey along with me as we talk through this project, if not fascination of mine, with smart home tech and home automation.  It isn't just lights and cameras and doorbells.  It is and can be so much more.

First, a little of my background.  I started getting paid for my career when I was 14 years old.  I have been in IT/technology for 30+ years.  I have always been interested in computers, gadgets, technology, and figuring out how things work.  I took apart a color TV while I was still young and living at home.  The old tube type, trying to figure out just how it worked.
In my career I have done everything from desktop support, helpdesk, to systems design and administration.  I have had lots of great experiences, but that by no means makes me an expert.  In this ever changing world of electronics, and solutions, there is also a great deal of information and thought that needs to go into this as well.

I started with "Smarthome" and home automation like lots of other people, I setup lights that I could control with a remote.  At that point it was likely an IR remote, instead of a smart phone.  From there I went down the proverbial rabbit hole.  Before going down that rabbit hole, ask yourself what you want to achieve.  If you are just looking to have some lights that can be controlled through a smart phone and that is as far is you go, fine.
But if you go the route I did, it becomes much more than that.  My advice?  Take your time, don't rush.  It will come together.  But do your due diligence, and keep some key things in mind.

1. Security MUST be a priority (I say that a lot because it's true)
2. Privacy is also important
3. Function over ease of installation usually makes the most sense.

In this series of posts, I will talk about my smarthome setup in detail.  Perhaps too much detail.  But I want to share with you not only the things you can do, but why I did them the way I did, and the device choices I made.  As I note in the readme of this repository, this is forever a work in progress.  One that is likely to never be truly finished.


A New House...

We bought a new house in November of 2018 and moved in December 15.  I had been doing some smart home tech and always had things I want to do and stuff that I started.  This time, I was starting fresh, in a house that had no "smarts" at all.  A fresh start.
First, Philips Hue lights.  We had the Philips Hue and 4 of the color lights.  This had previously been light for the laundry room (bad idea), and and lamp (another poorly executed plan).  This time, I took a different approach.

The first thing I learned, or rather realized is the difficulty that the previous installation created.  It was also the reason, that I would decide the Philips Hue lights need to go and be replaced.  The setup I used in the laundry room required us to use the Philips Hue app (which certainly worked) or our Amazon Echo (more on that later).  The switch on the wall had to be on all the time, and it often got turned off.
I would not proceed with such a setup.  Every plug or "light" in the new house that is smart, retains a functional switch on the wall.

The carriage lights on the front and side of our house, turn on at sunset, and off in the morning, but I can still turn them on and off manually, from an app, with our Echo dot(s) in any combination of steps.  This is a priority.  I still have the Hue lights, but they are destined to find a new home.

The next hurdle to tackle is automating what happens (at least to the smart devices) based on whether we are home or not.  Enter finding a home automation hub.  Lots of options.  Philips Hue offers options for this.  So does Samsung Smart Things, and others.  Each have pros and cons.  I find that most of the commercial (some cheap, some expensive) options lack flexibility.  Philips Hue generally demands using "their" products, which are (probably by design) more expensive.  Samsung Smart Things (I have not used this personally), sounds like it is more flexible and compatible with more "things", so perhaps that is an option.  Belkin Wemo?  See Philips Hue.  There are others.  No need to list them all here.  I have gotten rid of all my Belkin Wemo devices by the way (another discussion and sad ending to them).

Enter Home Assistant.  I found Home Assistant following a conversation at the office.  Looked into it, and I was almost instantly hooked.  Here is my shameless plug.......It's awesome, [check it out for yourself here](https://www.home-assistant.io/)  I also heard about another hub called openHab.
I went the Home assistant route.  It's free (my favorite cost), it is in constant development with a VERY active community.  It also runs on a Raspberry Pi that I already had at the time (rPi 3B+).

Time to get started.  I knew nothing of YAML.  I knew nothing of Python.  But I was determined to set this up and at least try it out.  Nearly two years later, and it is going strong.  I set it up, got it installed, and started figuring out how everything worked.  When I started with HA, it was at version 0.83.x.  Compare that to now (0.118.5).  Much of it had to be configured manually via YAML with a few meaningful (to me) integrations.
That is now tons of integrations, many that I am using (Philip Hue - for now), Shelly (also awesome), openweather, themes, and lots more.

I started with some lighting.  Our house sits on 1 acre, has a barn and pole barn, and a huge back yard (last house was 1.2 acre property and a added garage at the far back).  We have lights for the front porch, side porch, and several flood lights in the back.  Those lights are connected to Shelly 1 devices (1 for each switch), and are automatically turned on and off based on Sunset and Sunrise.  We can still turn them on and off manually, with our phones, using an Echo Dot.  The automation is there, the "remote" control is there, the manual control is also there.  This has become the gold standard for setting things up.  Keep the original function, and typical control while making things smart.

Our setup now includes all of the following:

1. Exterior lighting (Carriage Lights, "Landing" lights) - Sunset to Sunrise
2. Presence (who is home?, if not home, how far away is each person)
3. Wake up alarm/light automation
4. Motion detection (evening/night lighting in kitchen)
5. Holiday lighting automation (turn on/off the lighting display outside given the Christmas or Halloween time of year)
6. Sump Pump water level (nodeMCU)
7. Leak sensors (nodeMCU)
8. Weather (openweather)
9. Google Calendar
10. Security cameras
11. Weather radar images (real-time)
12. weekly reminders for trash, recycling, and yard-waste (seasonal)
13. Climate control (thermostat)
14. Audio/Video (Roku, Chromecast)
15. Energy monitoring
16. Printer ink monitoring
17. HaveIbeenpwned monitors

Some of these are still being developed into something more sophisticated like the Audio Video controls.  That is intended for lighting/scene control at some point.  Alerts for things like our sump pump (stops working, overfills, etc.)
Others work perfectly such as our exterior lighting.

The saga continues with more devices being added, and as I do more automations.  Follow [along](https://github.com/cjramseyer/General/wiki/(Chap-1)-A-Smarter-Home-project)