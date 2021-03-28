While there are many important aspects to consider when setting up the smarter home, one of the most important, is the network.

Whether wired, wireless, or both, how the network is setup will impact how things function in the smart home space.
Many devices depend on mDNS which is a local protocol broadcast on a network to name and discover devices.
BUT.......This protocol on works within the same network (subnet) that the device is on.

If you entire home network is all in one, that's one thing.  Though, it is a generally accepted practice that IoT devices be put on a separate network to help with security.  My own network is setup this way.

Network? Subnet?  What does this mean?

A network, is simply a collections of devices that communicate in a single range.
That range, for a typical home owner might be something like 192.168.1.1 through 192.168.1.254.
192.168.1.1 would be the router and all the other devices will get a unique IP address in that range.  This is referred to as a network.
A subnet, is what defines how big or small that network is.  For a typical home setup that is usually what's called a Class C or /24 subnet.
Class C, /24, 255.255.255.0 are all common ways to refer to the same size subnet.
192.168.1.1 through 192.168.1.254 is a Class C network/subnet.  We can refer to this as 192.168.1.x/24 where x is 1-254/

Network and subnets can vary in size and number of devices.
If possible the way I suggest confiring the network (and similar to mine) is the following:

Supported by all brands a router configurations
- Network 1 (the default) - Used for initial setup and management of network devices

- Network 2 (if supported) - for private devices (phones, tablets, computers, etc.)  - These are the devices used for checking email, browsing the internet and doing daily tasks such as banking and other things that should be consider "private".

- Network 3 - IoT devices, smart switches, lights, sensors, etc. AND where your smart home hub would also be located

- Network 4 - Guest devices (phones, tablets, PCs of friends and visitors) - there is little reason for anybody visiting to have anything more than internet access.  The internet is the only thing this network should have access to


This is a great start and separates devices by major category.  Of course, this can be much more complex, and there are tons of opinions and examples.  Including splitting the IoT devices between those that require an internet connection such as the Amazon Echo and those that need no internet access such as a custom built smart sensor.


If possible, trying to setup your network similar to above.  Depending on your hardware for your network, there can be additional things to consider.  If you have a mesh network of some type and each meshpoint sets up a separate "network" for the devices connected to it, this can be a little more complex.
If this is the case, then a little more care will be needed for the smarthome configuration.




