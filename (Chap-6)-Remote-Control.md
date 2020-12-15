Many different devices, and a different app for each one on your phone.  Or maybe, just ONE!

There is an app for the Wemo, and one for Philips Hue, and one for Shelly, and one for Amazon Echo, and one for Google, and on and on.
These apps don't talk to each other, so there is one failure.  One app can't trigger something in another (yes, they can, what about IFTTT).

STOP!

I love technology and figuring things out.  Others do not enjoy this and just want something they can use where it is relatively easy to find what they need.  When we moved into this house, that quickly became one of the goals.

That goal?  Have a single app that can control everything.  Enter Home Assistant and it's companion app.  This is what I use, but not the only solution.
I have eliminated almost all of the separate applications for all the different devices.  I don't install or set anything up that I can't integrate into Home Assistant.  In doing so, I only need to install the Home Assistant Companion app on our phones to control it all.  I still use the other apps myself for installation or initial configuration/integration.  Outside of that, I have eliminated the need for most of the apps.

But how is it remote control?  This is a great question.
Since HA does not require the cloud, how can you control it remotely?  But wait, yes, I said HA doesn't require the cloud to function.
Certainly some of the integration I have depend on internet connectivity (weather for example), but HA itself doesn't have a dependency on something in the cloud in order to function itself.  Amazon Echo, Google Nest, and many others require the cloud.
Home Assistant has a "cloud" offering so it can be accessed remotely.  For one, it's cheap.  Secondly, it isn't for something to have access to the data on your HA, it is strictly to access it remotely and securely.  There are other ways too that don't have a cost, and don't depend on another thing on the internet in order to work.  You can expose your HA instance (if you need too) to the internet, and set it up to be accessed when you aren't home.
Personally, I use the cloud option since it is built-in, inexpensive, it's secure, and I don't have to make ANY changes to my home network for it to work.

Single app to control everything?  Achieved!
