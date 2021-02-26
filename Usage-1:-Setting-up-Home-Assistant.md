You've obviously decided to start thinking about a smart home.  That's why your here, right?

I will outline the installations of Home Assistant that I have done.  I started with Home Assistant running on rPi3B+.  That installation has been steadily solid (outside of my own configuration mistakes) until recently when I began to notice a distinctly high utilization of memory.
The second, and now main, installation runs on a Dell Optiplex Mini PC

Some of the steps apply to both the Raspberry Pi and Intel NUC installations.  I suggest reading through the instructions before starting.

1. Open a browser
2. Navigate to [https://www.home-assistant.io/](https://www.home-assistant.io/)
3. Click 'Getting started'
4. Navigate to the 'Software Requirements' section
5. Click 'Download and extract....... for your device'

**NOTE:** From here, the steps vary depending on the hardware you have decided to use.

![rPi3B+](https://github.com/cjramseyer/General/blob/master/images/HA-rpi.jpg)

6. For the Pi, choose between 32-bit and 64-bit (do you need GPIO access on the Pi?  I didn't)
7. Download the appropriate image
8. Download [balenaEtcher](https://www.balena.io/etcher)
9. Use etcher to write the image to the SD Card
10. Put the SD Card in your Pi and plug it in
11. Wait about 20-30 minutes, just as it says on the website

**NOTE:** The installation of HA itself is pretty easy, but it will take a little time on the rPi.  Keep in mind, using the Raspberry Pi is fine and will work for many things.  The limitations are that you want to limit if not, avoid disk intensive things like the InfluxDB addon.  SD Card have limited writes before they become corrupt or outright fail.

## SUCCESSFUL UPGRADE!

I have finally upgraded successfully (see the miserable failure further down) to a new installation of HA on ProxMox.  Put simply, ProxMox is a virtualization platform that can do straight up virtual machines, and also containers.  This is my first experience with ProxMox, so taking it slow.  So far so good.  The installation went exactly as it should according to the instructions I followed, and I have been able to adjust my HA VM with no issue.  The next step is adding additional RAM to the machine (currently 4GB, which I have almost fully allocated to HA).

HA on ProxMox installation instructions: [https://community.home-assistant.io/t/installing-home-assistant-using-proxmox/201835](https://community.home-assistant.io/t/installing-home-assistant-using-proxmox/201835)

The only differences in my installation, were the host name and IP addresses chosen for my installation.  I was able to move from my RaspberryPi installation to this new install in just a couple hours.  I chose not to use a backup and restore method because my Pi installation was running out of memory, and the previous migration broke my Google Maps integration.  This migration so far has worked perfectly.

## FAILED! ##

**NOTE:** After a lengthy amount of time to get this stood up, it seems that the device has some sort of failure.  I was able to confirm that the failure (appears to sleep or hibernate) was not due to HA itself, but something in the hardware.  The method below does work, it's just my hardware that failed.  Now I look for another option for something to run HA that has more horsepower and an SSD.

![Intel NUC](https://github.com/cjramseyer/General/blob/master/images/HA-NUC.jpg)

6. Save the link to download the image (you will use that link in a step further on in the instructions
8. Download the [Ubuntu desktop](https://ubuntu.com/download/intel-nuc-desktop)
9. Download [balenaEtcher](https://www.balena.io/etcher)
10. Once downloaded, use balenaEtcher to burn the image to a USB stick
11. Setup your NUC with keyboard, monitor, and mouse via HDMI
12. Insert the USB stick into the front USB3.0 port
13. Power up the NUC
14. Press F2 to access the BIOS settings (Note: it goes by quickly, and I had to briefly hold the F2 button for this to work)
15. In the BIOS settings disable secure boot
16. Save the changes (F10) and reboot the NUC
17. Press F10 for the boot menu, and choose the USB (My NUC came with Win10 on it)
18. Allow Ubuntu to boot
19. At the first screen, you will have an option to install Ubuntu or Try Ubuntu, select try (there are instructions to install Ubuntu and use docker, I did not use that method since I don't know docker)
20. When Ubunutu has started, open the browser and from there navigate to the HA website
21. Locate the image for the NUC and download it
22. Also download balenaEtcher
23. Once both are downloaded, open balenaEtcher
24. Choose the image you downloaded in Etcher
25. Select the internal SSD on the NUC (Mine came with RAM and SSD drive, others do not come with so you will have to install them.  I am assuming you have already done this)
26. Select 'flash' and agree to the warnings that open

**NOTE:** The image on the HA website is NOT an installer image like it is for the Pi.  It is an actual disk image of HA.  These steps made installing HA take about 5 minutes.  Then it was off to the races to configure HA.  In my case, I was migrating an existing configuration from my rPi to the NUC