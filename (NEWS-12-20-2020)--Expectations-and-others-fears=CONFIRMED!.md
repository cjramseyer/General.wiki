**Perspective:**

I want a "smart" home.  I want a secure home.  I don't want to have that cost a fortune, but I am willing to spend where it makes sense.

A SmartHome needs to be functional, actually be "smart", but MUST NOT prevent the smart things from being used the way we expect.
A light switch can be smart, be controlled from an app, and have a central control system turn the light on/off given the desired conditions.
That same light switch, still needs to be a LIGHT SWITCH.  Someone should be able to use the light switch just as much as they can used the app or let the central control system handle it.

I have setup smart lights, some appliances, and some internet of things devices, but after moving into our house two years ago, realized some of the mistakes I made in previous setups.  Philips Hue lights ........... are controlled through an app on the phone, must be cloud connected, and might work with someone's central home automation hub of choice (i.e. Samsung Smart Things, Home Assistant, etc.).  I disagree with this approach.  Frankly, this setup makes me not want to use these for most things.

**What Happened**

This morning, Google had a relatively short but major service outage.
Though it lasted less than an hour, Gmail, Calendar, Google Home, and more were "down".

What actually happened, is that the Google Authentication system had an issue and was not working for about 45 minutes this morning (12/14/2020).
As a result, Google Home automations, and services depending on Gmail, weren't working during that time.

This is precisely, why your smart home should be cloud free as much as possible, or at the very least, be setup in such a way that the outage or unavailability of any of these services doesn't prevent the user from using the functions of the home.
One user specifically pointed out in a tweet, that she was sitting in her daughter's room with the lights out because the control, Google Home, was not working.

The issue this morning for anybody like this makes my point exactly.  The cloud is fine, as long as it is secure and you won't be impacted by an outage of that service, even briefly.  My Google Nest thermostat still functioned as a thermostat, though I would not have been able to control or change it without walking up to it.  This is minor.  Perhaps a little more than minor depending on the version.  I was chatting with a co-worker who pointed out he could not control his thermostat.  "No. It said it was heating and trying to heat but just wouldn't turn the furnace on. I reset it and and it finally turned it on after a couple of minutes." was the response when I was trying to confirm that he could not change it remotely.  Living in the upper midwest, in December it is cold.  This is kind of important (yes, I am being sarcastic).  What if this outage was more than an hour?  What if it was all morning long?

I saw a few years ago, a comment from a user who complained that there Nest one day just quit working altogether.  Though this isn't cloud related, they were fortunate to have thought ahead.  The Nest was their first "smart" device.  They were out of the home for an extended period.  They had installed a plain old mercury thermostat near the furnace in the basement set to 50 degrees.  That was their failsafe.  Because while the Nest has a built-in emergency function that will turn the heat on even in Eco mode if the temperature gets too cold, the device outright failed, even that wasn't going to save them.  If not for the "emergency" old fashioned thermostat, you can only imagine the potential damage that could have occurred if the pipes froze.

This is only a couple of examples, but important.  This confirms the point I have made before.  Forget the data bit, and for a moment even the security bit (but that may even be why this occurred, though we don't know), this was a control problem for devices that depend on the cloud in order to function.

Back to my original point, when making "things" and devices in the home smart, consider the function, the local control (make lights smart but not by making light switches dumb or non-existent.  If it is a critical function of the home (i.e. the heat in a cold climate), what dependencies will the device have and will the device work without them?  Is the thermostat cloud dependent and will it still do its job if the cloud is not working (internet connection down, Google outage, etc.)?  Is the light switch cloud connected?  Will it still work when the internet or cloud is not available?

Answer that for every device in your smart-home and you will be much better off.  Your internet connection WILL go down at some point for some reason.  Cloud based services WILL be unavailable for any number of reasons and for unknown lengths of time.  None of these things is perfect.  This is a home installation, and for most, accounting for every possible failure is expensive if not impossible.

Didn't hear about the outage this morning?  Here are some links:

- [TheVerge](https://www.theverge.com/2020/12/14/22173803/gmail-youtube-google-assistant-docs-down-outage)
- [CNN](https://www.cnn.com/2020/12/14/tech/google-youtube-gmail-down/index.html)
- [News Article](https://www.express.co.uk/news/uk/1372308/Google-down-latest-update-Gmail-crash-YouTube-error-alphabet-hack-is-google-working)

Early Monday morning, for about an hour, the majority of Google's service were unavailable.  While the individual services themselves weren't "technically" down, Google's authentication system was down preventing users from accessing the various services.  So what, you ask?  An hour early on a Monday morning... Google Classroom was not accessible for students to attend school, Gmail could not be accessed, Google Calendar to check today's appointments didn't work.

Perhaps not a huge deal for the most part, but then there is Home Automation.  What happened with home automation?  For starters, users who depend on Google Home to turn on lights, or change the temperature, those functions didn't work.  For other users trying to adjust the temperature to turn on the heat using the Google Nest thermostat, that wasn't working either in some cases.

This is not to beat up Google or it's products and services.  Far from it, I use many of them every day, Maps, Calendar, Contacts, Android, etc.
However, for the smart home, this is a "smarter" home incident to consider.  The point is, avoiding harmful effects from the outage of a cloud service even temporarily.  In my case, the ability to control things in my house by voice using our Amazon Echo devices is not a show stopper if it isn't working temporarily because of some outage.  I can use my phone, and because I observe a principle of maintain a devices original functionality (light switches should still function as light switches), an outage like this doesn't impact my home automation to any large degree.

Still there are some users, where this type of outage DOES have a large effect.  For these users, it is even more important to setup systems that have local voice-control functions so this type of outage doesn't cause larger problems.  Again, I am not advocating for eliminating the cloud from your life altogether, but consider what you are using the cloud for, which products and services, and how an outage might effect you.

For a Smart Home and major home automation, I suggest avoiding cloud dependency as much as possible.  For example, my hub is Home Assistant, while I can access it via "the cloud" when I am not at home, if our internet connection is down, all that has happened is a temporary loss of remote control.  My hub still can turn off lights, and keep track of the state of devices in the house.  When I get home, I can still control devices, even using my phone, and the internet might still not be available.  If my Home Assistant backup to dropbox doesn't happen today, no worries, it will catch up tomorrow when it is available again.


All things being equal, outages happen, expect them.  They aren't a matter of if, but a matter of when.  Unless you have lots and lots of money to spend on massive amounts of redundancy, and live somewhere that can deliver that to you, your smart home setup should account for this eventuality to minimize such events to little or no effect.




