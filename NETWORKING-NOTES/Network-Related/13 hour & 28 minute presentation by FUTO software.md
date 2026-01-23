rewrite, reformat and organized per topic file and folders set it up obsidian style , Introduction to a Self Managed Life: a 13 hour & 28 minute presentation by FUTO software
Main Page
Discussion
Read
Edit
Edit source
View history

Tools
Appearance hide
Text

Small

Standard

Large
Width

Standard

Wide
Welcome! This page is very large and there are many steps, please take your time. If you would like to edit (you're welcome to fix errors even without any account!), please read this first. Thank you!


Preface

Dedication
Thank you to Tim Gilles, aka Slipperman, whose remarks on what makes someone a “real professional” stuck with me for a lifetime. I listened to Tim on the mixerman radio show. Tim wanted to demystify his craft in a way that anyone could understand; that would inspire EVERYONE to pick up a microphone & a tape machine and give it a shot themselves. He did this with his own “unique” writing style. His work inspired me to do the same with everything I’ve done, from board repair to self-managed servers. Tim passed away two years ago. I hope his legacy lives on through everyone who tries to open doors for the next generation rather than gatekeep information via ego inflating elitism.



Intro
I started using GNU/Linux in 2002, back when I saved up the $79.99 necessary to buy SuSE Linux 8.1 Professional as a boxed set from the Best Buy across the street from the Staten Island mall for my 14th birthday. I started hosting my own servers in 2005, and put together systems for my own business’ use since early 2011. I didn’t do everything outlined here immediately; it was slowly built piece by piece over a long time. I never documented it in a way that would allow my grandma to use it. In 22 years, I can’t remember reading GNU/Linux documentation that felt like it was designed for normal people. That’s what I’m looking to do here.


From 2002 to the present, two things remain true:

You can do cool things with GNU/Linux
These cool things are hidden behind a labyrinth of
Half baked software
Horrible UI
Forum elitists & gaslighting assholes who will make you think YOU’RE the crazy one for expecting things to work.
People that will tell you to “RTFM” with no regard for whether that documentation actually works.
black boxes. I mean literally hidden behind actual black boxes. For six months. Unfixed. On the stable version of a server operating system (that bug is present in 24.10 long-term-stable even today).
So much of the open source user experience is not designed for normal people. Whether it was using NDISwrapper 20 years ago to get wifi to work or messing with SCSI emulation to burn a CD, GNU/Linux is pain. It’s all pain.

It’s painful enough that people will happily trade their data, sovereignty, privacy, and their rights to avoid ever having to deal with it; and I can’t blame them.

This has to change. As of 2024, most of you live your life:

Dependent on closed source software.
Running on someone else’s server where you can be kicked off at any time.
Forced into forced arbitration or your device won’t work anymore.
With no privacy.
Training AI with your creations.
Now is a time like no other for you to feel empowered to build systems that you control & understand.

My goal with this guide is not to tell you the way you HAVE to do something, or to imply that my way is the best. My goal is to inspire you by showing you what’s possible. You don’t have to be a computer engineer or someone with an IQ of 160 to figure this all out. And, admittedly, to inspire capable developers to look at the pain points scattered throughout this guide (of which there are many) and decide “enough is enough; let’s make this better.”

The fun here is in building your own system, your own way. This is my sovereign cloud; there are many like it, but this one is mine. I can’t wait to see how you build yours.


Why Build Your Own Sovereign Cloud?
Apple and Google push users into closed ecosystems while removing options for personal control over data. Think back to when smartphones had microSD card slots, so you could store your photos, videos, & music locally & cheaply. As these companies started pushing paid cloud services, microSD slots disappeared from every phone. Apple no longer gives you a working “delete” button, and Google has mistakenly flagged people as criminals for sending photos a doctor requested of their sick child during COVID lockdowns. These issues come up because you don’t own the software or services you’re using. If you can’t review the source code, it’s not your software. If you can’t host the service yourself, it’s not really yours.


 

FUTO is looking to change that. We want to provide solutions that let you take back control, whether it’s running your own cloud or hosting your own services. Many of these services have 1% adoption (if they’re lucky!) because of the barriers to use.

One example is Immich; it’s photo gallery software that uses local AI, so you never have to worry about your personal data being analyzed by some remote server. It’s incredibly fast & efficient! I think it’s the best in its field. Right now, if you want to use it, you need to set up your own GNU/Linux server and use Docker to get everything running. You either become a GNU/Linux sysadmin or you sell your data (and your soul) in exchange for a half-decent UI.

Until now!


FUTO’s belief in self managing your own servers.

We believe that any piece of software we create or offer that has a client, must be accompanied by server source code that allows you to run your own server. You have to have control over your devices. At the same time, if we throw the source code at you and tell you “have fun!”, have we really enabled you to run your own system? That’s akin to throwing a party and saying “hey, anyone who wants to join us is allowed in!” when you only tell your best friends where the door is. We want the door to the party to be open to everyone; and for all of you to know where it is. So, let’s see if we can put spicy brownie’s concerns to rest.


The Rabbit Hole to Hell
I’m going to show you exactly how to set this up because that’s been a common question in the comments. I’m going to show you how to set up Immich. To do that, I need to show you how I get my files from my phone to my server. If I’m doing that, I’m connecting to my server from outside, which means I have to show you how to set up a VPN tunnel. I’m not going to forward ports for all these random services. If I’m doing that, I might as well show you how to set up a router that will always get updates, which means building your own.

While I’m at it, I might as well show you how to block all ads, even when you’re connected from your phone. While we’re in there, let’s show you how to set up something similar to Google Docs, Google Sheets, calendar, contacts, home surveillance with notifications, self-hosted mail, a business phone system that curses out annoying customers for you, and everything else.

Warning: This becomes a rabbit hole very quickly because there are so many items to cover. I’m not going to breadcrumb you. I want to provide you with everything, which means we have to start from the BEGINNING!


A Long Journey Ahead
This isn’t going to be a 10-minute video, nor will it be a 10-page guide. It’ll probably be a ten-hour video, and a 1000-page guide. You’ll get to figure out how much I hate you based on whether or not I provide you with timestamps or a table of contents.


Understanding the Basics: Modem, Router, Switch, and Wireless Access Point
Before we dive into discussing building a router, I want you to understand the key components of your home network: the modem, router, switch, and wireless access point. These devices work together to connect you to the internet and allow multiple devices to communicate with each other. Most consumer products package the router, switch, and wireless access point all in one, hiding from you what each component is for. You might even have a modem that includes all three, meaning you have one device on your home network! Let’s break down the purpose of each device.


Modem
The modem is your gateway to the Internet, connecting your home to your Internet service provider (ISP).

What a Modem Does:

Translates the signal from your ISP (e.g., cable, fiber, or DSL) into a format your devices can use. However, typically, the interface for fiber is called an optical network terminal (ONT).
Acts as the bridge between your ISP’s network and your home network.
Types of Modems:

Cable Modem: Connects to your ISP via a coaxial cable.
DSL Modem: Connects via a phone line.
Fiber Modem: Connects via a fiber-optic cable. More properly called an optical network terminal (ONT)
Important: A modem typically has only one Ethernet port, which is why you need additional devices like routers and switches to connect multiple devices in your home. A modem may have a phone jack to attach a standard telephone.


 

 

 


Router
The router manages traffic between your local network (your home devices) and the internet (outside world).

What a Router Does:

Allows you to have more than one device on your network.
If you attach your computer to your modem directly, you are simply connecting to the “outside” world’s network. This is referred to as “WAN” - Wide Area Network is a network that connects multiple LANs over large distances, while a LAN is a network confined to a local area. This can work, but when you do this you do not have an internal network. The computer you attached to your modem is the only computer in your home that can go online with this configuration.
Routers create a 2nd internal network for your devices so you can attach more than one thing to the internet (WAN). Wouldn’t it suck if you could only have one wired device attached to your home internet? This is why most people need a router!
Routes Traffic: Directs internet traffic from the OUTSIDE (this is called the “WAN”) to the correct device on the INSIDE, your home network (this is called the “LAN”), and vice versa. Now, multiple devices (e.g., computers, phones, smart TVs) can communicate with the internet through your modem, and with each other within your home.
Provides NAT (Network Address Translation): Translates your devices’ private IP addresses into a single public IP address provided by your ISP.
Note: The router you get from your ISP or buy from a store, 99% of the time, is a combo device that looks like this: includes a router, switch, and wireless access point all in one box. Understanding their roles separately is key when setting up a more advanced system like pfSense.


Traditional wired router:
Below is a traditional wired router. This combines a router & a switch but has no wireless access point.



Cheap Walmart Wi-Fi router:
This is a TP-Link wireless router: a router, switch, and wireless access point all in one. This is most likely what you have in your closet right now, covered in wires, under the set of workout pants you bought six months ago after your failed New Year’s resolution to go running every morning, that has slow speed unless you’re 2 feet from it. These often come with SIP-ALG (a component that transforms Voice-over-IP packets, which generally isn't needed any longer today) on by default, and will mess with your phone systems endlessly even if you try turning it off. Avoid the Walmart routers.



Switch
A switch expands the number of devices you can connect to your local network using Ethernet cables.

What a Switch Does:

Expands Connectivity: If your router only has a few Ethernet ports, a switch allows you to connect more wired devices (e.g., computers, gaming consoles, network-attached storage).
Forwards Data: A switch is smarter than a basic splitter. It knows which devices are connected to each port and forwards data to the correct device, improving network efficiency.
The type of basic switch I am using for this example is the smaller type to the left, that has no advanced routing features, settings, or web interface to mess with. It’s just a dumb switch. We use it to get more ports on our home network than the one port on the pfSense router.
Switches come in different sizes, from small 4-port models to large 24-port (or even larger) models used in business environments. The small Netgear switches that cost $15 are more than adequate for most people’s home networks & will not cause random disconnects or issues with our router setup.



Cheap switch
This is a basic Netgear switch that you get for $15. It allows you to connect four devices to your pfSense router. You would attach the LAN port on the pfsense router to a port on this switch(any port is fine) & then connect your wired devices(wireless access point for wifi, computers, etc) to other ports on the switch. Some points to note:

This switch is gigabit - meaning, 1 gbps.

1 gbps = stuck transferring around 100 megabytes per second real world performance(aka the speed of ten year old hard drives)
This means even if you have a fast solid state drive in the server & your personal computer, transfer speed will be around 100-120 megabytes per second
If you have a gigabit internet connection & are downloading a file at 1 gbps, you can’t also grab a file from your server without slowing your download.
This has no Power over Ethernet(PoE)

If you want to power wireless access points, office voice over IP(VoIP) phones, or cameras, you have to plug them into something or get PoE injector later.
A Power over ethernet switch can power devices you plug the ethernet cord into which is very cool for setting up security cameras, only have to run 1 wire.
These cheapies will usually not have Power over Ethernet to power cameras & wireless access points & office desk phones, nor will they usually support configuring ports for VLANs (we will get into that in the wifi section at the end). This is a good starter switch since it is reported to pass VLAN tags, so if you bought wifi access points or switches that supported creating isolated networks this switch would pass those tags(we’ll get into that at the end of the guide); no need to worry about that right now.

These cheap switches work great, and also come in 8 port versions for a few bucks more.



Expensive switch
The Netgear XS724EM switch is an expensive, fancier switch.

Speed
Supports 2.5 gigabit or 10 gigabit per second ethernet on its ports.
If you have a network interface card(NIC) that supports 2.5 gbE on each end(these are becoming more common), you can get over 270 megabytes per second transfer rate(more than 2x a normal gigabit switch)
If you have a network interface card(NIC) that supports 10 gbE on each end(your computer does not have this unless you bought it separately & installed it), you can get over 800 megabytes per second even with a poorly tuned setup. This is likely faster than any of the drives inside your computer unless you bought fancy NVMe drives.
Power
Can power a bunch of cameras, phones, wireless access points over ethernet
Ports
Has 24 ports instead of 5, can connect a lot more stuff.
COMPATIBILITY of the ports - does 10 GbE over standard ethernet plugs/jacks. If you wire your house with good cat6a and put good 10 gbE network interface cards in the machines you’re working with you can get 800 megabyte per second networking all around your house without digiorno connectors.
Virtual LAN support
Allows you to create separate networks on the same switch.
Can keep your untrusted internet of things(IoT) devices like cheap light bulbs & cameras & thermostats on isolated separate networks from your trusted devices.
The VLAN support is a big one because later on when we connect wifi access points that are advanced we are going to do far more than just make a “guest network”; we are going to make a network that your IoT devices (bulbs, thermostats, cameras, etc) can connect to and isolate them in a way where your computer running your security cameras & home automation can connect to them, but they are isolated from connecting to anything else. This isn’t necessary though and a bunch of you will probably skip the VLAN part at the end, since that gets a little too complicated for a home setup.

This is an expensive switch. There are many inbetween, but I thought it’d be useful to show an example of the cheap side & expensive side to show what is available & what you can get for the money. If you are ok with gigabit ethernet you can easily get by with way cheaper; right now you can either buy gigabit switches cheaply, or 2.5 gbe & 10 gbe switches at crazy high prices. There isn’t much inbetween.


1. Wireless Access Point (WAP)
A wireless access point (WAP) provides Wi-Fi access to your network, allowing devices like phones, tablets, and laptops to connect wirelessly. You could add a wireless access point like the ones below, to the old blue Linksys router above, to turn it into a “wireless router.”

What a Wireless Access Point Does:

Provides Wireless Connectivity: The WAP connects to your router (or switch) and broadcasts a Wi-Fi signal, letting wireless devices connect to your network.
Doesn’t Route Traffic: It’s important to note that a WAP doesn’t perform the same function as a router. It simply extends your network by adding wireless connectivity.

These are mesh network access points. They allow you to connect each to your switch and place them in separate areas of your home to make sure you have great connectivity everywhere.


The way these work is you would place the access points on different parts of your house and have an ethernet wire going to each one. The access points intelligently work together to figure out which one you should be connected to based on which provides the strongest signal to your laptop/phone where you are right now. You’d place one on the side of your house, one in the basement, one on each side of each floor in your home, and wire them all to your switch & you’ll get amazing wifi connectivity from anywhere. Good wireless access points will switch over so seamlessly that your file transfer does not stop or fail as it is happening.

These setups are more expensive since proper mesh equipment that works right costs more & you are buying multiple access points.


This is an ancient wired router with no wifi.


This is a cheap ass wireless access point. I don’t recommend any of these especially when something like a TPLink EAP6120 is about $50 used & offers much better seamless roaming if you want to add access points later, VLAN functionality, etc. I know it’s tempting to buy the lame ones because they are in stock at best buy & walmart for instant gratification but you’ll regret it later.


This is an ancient wireless router that is a legend. The unbreakable, unbeatable, Linksys WRT54G. It is a router, a switch, and a wireless access point all in one.


Internet Protocol addresses
You have an address on the front of your building. You have a phone number - this is how people find you. Your modem will be how you get an IP address from your internet service provider. It usually looks like 64.91.255.98 or 8.8.8.8 - you may have seen this before.

Most of you with a home internet connection have something called a Dynamic IP. This means that your IP can change.

Your IP address may change for a number of different reasons:

When you unplug your modem [for a long period of time].
When you plug your modem into a new router.
Every day, just for the hell of it!
This can make things more difficult than when you have a static IP - static IPs do not change. You get an internet protocol address, and that’s what you’re stuck with, for better or for worse.

For home users, most people don’t need a static IP. Static IPs are for when I want something to “stay put”. I want my phone number to stay put so people know where to find me. I want my home address to stay put so the mailman knows where to find me (and so I know where to go home!) and, in this case, I want my IP to stay put so I can always find my home server, no matter where I am in the world.

If you are reading this - you likely have a dynamic IP provided by your home internet service provider. We will have a workaround for this that allows you to be able to find your server at the same place every time you go to use it no matter how often its IP changes.


How These Devices Will Work Together in Your Setup
For this setup, you’ll use a dedicated pfSense router instead of the combo device provided by your ISP. Here’s how the connections work:


2. Modem to Router
The modem takes the signal from your ISP and passes it to your pfSense router via an Ethernet cable.
The modem will be connected to the WAN (Wide Area Network) port on the router.

3. Router to Switch
Your pfSense router manages traffic between your devices and the internet.
Since the Intel NUC running pfSense has only two Ethernet ports, you’ll connect the second port (the LAN (Local Area Network) port) to a switch to connect multiple devices.

4. Switch to Devices
The switch is connected to the LAN port of your pfSense router.
Any wired devices (like computers, gaming consoles, or network storage) can be connected to the switch using Ethernet cables.
This allows multiple devices to communicate with each other and access the internet through the pfSense router.

5. Adding Wireless Access
This will allow your phones, laptops, and other wireless devices to connect to the network without wires.

If you only plan to have wireless devices on your network, you can attach your wireless access point directly to the LAN port on your pfSense router.
If you wish to have a combination of wired & wireless devices on your network, you would attach a wired switch to the LAN port on your pfSense router, and then plug the Wi-Fi access point into a port on your switch.
If you have no plans to have wireless devices on your network, you do not need a wireless access point.

A Common Home Network Setup vs. Your New Setup
Common Setup (with ISP Combo Device):

Modem → ISP-provided combo device (modem + router + switch + WAP)
All devices (wired and wireless) connect to the combo device.
Your New Setup (with pfSense):

Modem → pfSense Router (dedicated firewall/router)
pfSense Router → Switch (for wired devices)
This new setup gives you better control over your network, improved security, and the ability to block ads with pfSense and tools like pfBlockerNG. It is important that you know what each component does & their purposes. By understanding what each component does, you’ll be better equipped to set up and manage your new pfSense-based network!


Why Build Your Own Router?

Regular Security Updates & OpenVPN
Let’s start at the very beginning with OpenVPN. We are not opening ports to the internet for ANYTHING, except for receiving self-hosted mail. We’re running a bunch of different open source services that less than 0.1% of the population (if I’m being generous) actually use. I LIKE Immich, Home Assistant, Syncthing, FreePBX, OnlyOffice, Nextcloud, Mailcow, Frigate. But I don’t want them just open to the internet.

They’re nice software, but they’re used by 0.0001% of the population. Further, even if they WERE secure, by opening ports to the internet, I am letting every Tom, Dick & Harry who wants to peek in see what I am running on my IP address.

OpenVPN is used by companies in the S&P 500, banks, and governments; it’s everywhere! The beauty of OpenVPN is that if there’s ever a security breach, it’s going to get found and fixed because there are tens of millions of eyes on it at any given moment. There is too much investment in OpenVPN for it to wither on the vine and become fundamentally insecure. OpenVPN is as secure as it gets, and while it’s not perfect, we are massively reducing our RISK of being hacked & exploited by utilizing OpenVPN to get into our home network vs. opening ports willy nilly to 10 different pieces of software.

I don’t want people to be able to see that these services are all running on my server. That means there are four, six, eight, or 15 different points of failure. I’d rather have one point of failure that’s managed properly. And that’s what a VPN is for—a way to create a secure, encrypted tunnel between your phone and your server.


Why can’t I buy a $30 router at walmart?

Short lifespan for firmware updates
Consumer routers you find in stores may offer features like OpenVPN, but the problem is that many stop receiving updates shortly after you buy them.


Buggy
Many of the lower end store routers are buggy and can cause problems with what I am showing you how to set up. Certain TP-Link routers have randomly messed with SIP traffic in the middle of a call, and the router that Spectrum and Verizon provide have SIP-AlG turned on by default; which will mess with our phone system. They don’t let you turn it off in the configuration settings either!

Back to my point; using a router where you are at the mercy of the manufacturer to provide you with updated firmware leaves you vulnerable to security risks as new exploits are discovered. For example, three years down the line, there might be a very important update for OpenVPN, but your router’s manufacturer might have stopped supporting your model after just six months. Now you’re screwed.


Increased likelihood of getting hacked over time
You’re making it harder for yourself by using a router that will become vulnerable to exploits in OpenVPN. OpenVPN is exceptional software: these holes get plugged, and they get plugged fast.

…if the manufacturer actually updates the firmware. They often don’t. Think about it;

You already paid for the router.
Providing you with updated firmware costs them money & time.
But they already have your money
so they don't care
You might think I’m being bombastic; what’s so bad about using an older version of OpenVPN?


OpenVPN exploits:
A CVE is a common vulnerability & exploit - aka, a way to hack into something. These are a small number that have occurred over the years. Finding CVEs isn’t a bad thing, every piece of software ever created is going to have security vulnerabilities. It is only bad if you are running hardware that you cannot update once a fix has been released.


6. CVE-2024-27459, CVE-2024-24974, CVE-2024-27903, CVE-2024-1305
Discovered: March 2024
Description: Multiple vulnerabilities were found, mainly affecting OpenVPN’s client-side on Windows, Android, iOS, macOS, and BSD. These included stack overflow, unauthorized access, & plugin flaws leading to potential remote code execution (RCE) and local privilege escalation (LPE). Users were advised to update to OpenVPN versions 2.6.10 or 2.5.10 to mitigate the risks. You can only update OpenVPN versions if your router lets you.
Terminology note: “client-side” means the part of the software that runs on your device (like a computer or smartphone), as opposed to “server-side,” which would be the part running on a remote server (Apple/Google’s server).

“Remote Code Execution (RCE)” is a vulnerability that lets a hacker run code they want to run on your device. “Local Privilege Escalation (LPE)” means a vulnerability that lets a hacker get higher permissions (i.e. becoming an admin rather than being a regular user) allowing them to do things they shouldn’t or gain full control over your system.

Sources:
Cybersecurity News
OpenVPN Security Advisory
Campus Technology

7. Code Signing Key Intrusion (OpenVPN 2.5.8)
Discovered: December 2022
Description: An intrusion was detected involving OpenVPN version 2.5.8. There’s no evidence suggesting the key was misused & OpenVPN proactively re-released the software signed with a new key for security. This is why updates matter.
Sources: OpenVPN Security Advisory

8. CVE-2022-0547
Discovered: February 2022
Description: Enabled authentication bypass in external authentication plug-ins when more than one of them makes use of deferred authentication replies, which allows an external user to be granted access with only partially correct credentials. aka, I can have a sawed off copy of your house key & still get in.
Sources: OpenVPN Community

9. CVE-2020-15077, CVE-2020-36382
Discovered: 2020
Description: These vulnerabilities affected OpenVPN Access Server, with risks of information leakage and potential denial-of-service (DoS). Patches were released fast to address these security issues, which requires you have a router that allows you to continue updating it after the manufacturer has given you the middle finger & told you to buy a new one.
Sources: OpenVPN Security Advisory

10. CVE-2018-9334
Discovered: 2018
Description: A denial-of-service vulnerability in OpenVPN’s handling of authentication processes, potentially allowing attackers to disrupt services was patched.
Sources: OpenVPN CVE List

11. CVE-2017-7521
Discovered: 2017
Description: A memory exhaustion flaw was found where an attacker could exploit OpenVPN’s message handling to cause service disruption.
Sources: OpenVPN CVE List

Guaranteed long term compatibility & updates
Even a cheap 10-year-old desktop PC can be a good router for the next ten years; as long as it has a good network interface card. If it runs out of RAM or new network technologies come out, you won’t throw it away; you’ll buy a new network card for $40 or more RAM at a yard sale. Ten years from now, going from 2 GB of RAM to 8 will probably cost less than $10.

Using a standard x86 PC as a router, with known good Network Interface Cards, means you are less likely to encounter compatibility or longevity issues when using any of these open source router systems. It gives you more control, and if you’re reading this, you probably have an old desktop PC in the garage or closet you’re not using anyway. Get it two good network interface cards and get it back in commission!


What about OpenWRT?
There are open source packages like OpenWRT doing the lord’s work to keep these routers going. This is a good project, run by good people. I do not want to denigrate them in any way; what I am about to say is in no way their fault. They do their best to keep routers running with their firmware for as long as possible, but eventually, it becomes too difficult or untenable to provide updates for older chipsets & hardware, and they fall off the list. Those old routers will only work with older versions of OpenWRT.(especially for those 4/32 device)

But it’s a lot of work to support 100s of different makes & models, all using their own specific hardware. When we build a router using a standard computer, we can install router software like pfSense or OPNsense, which means the chances of our hardware not getting updates/not being supported shrinks to almost nothing. These open source projects do not have to support a gazillion different hardware configurations. They support x86, and if you have x86 (most normal desktop computers are x86), you’re good. It makes it easier to maintain on a mass level & provide regular updates to. The likelihood of your “hardware not being supported” with an open source router distribution when it is a desktop PC with a good network card shrinks to near 0.

By building your own router using pfSense, an open-source firewall, and cheap, dedicated hardware, you guarantee long-term support and control over your setup. With pfSense, you can get regular updates, customize your network settings, and even block ads across all devices using pfBlockerNG.


Building Our Own Router
Let’s dive into the first step: setting up pfSense on an Intel NUC (a small-factor barebone PC, Next Unit of Computing) to serve as your router. We’ll be setting this up with OpenVPN, which is very important for connecting securely to your home network.

As for the hardware, I’m using an Intel NUC because it’s compact, reliable, and it has two Ethernet ports, which are necessary for setting up a router. One port is used for your WAN (internet), and the other for your LAN (internal network). For a pfSense router, we must choose a machine with TWO ethernet ports, not one!


Why pfSense?
I chose pfSense ten years ago because:

It’s open-source.
It’s fast.
It gets regular updates for security issues.
The parent company has paid corporate & business clients relying on their software, which is based on an open source core. The developments with regards to making certain network cards work well with FreeBSD get included upstream to the free versions.
This means that me, as a scrub who didn’t pay for it, get something that is very similar to what corporate clients who are paying $10,000 or more are getting.
If I mess something up with my very unusual custom setup, I can pay the developers of the software to fix it for me. This level of support is not common in many open source projects. If I want to cry uncle & pay them an annual fee, they will respond to my questions & provide me with REAL answers rather than tell me to go “rtfm.”
It comes with features like pfBlockerNG to block ads, scams, and malware at IP & DNS level with regular updates.
I use pfSense now because:

I’m used to it.
The idea of redoing my complicated setup from scratch gives me hives.
See #2, in regard to becoming acquainted with the unique quirks of other open source software.
I had very good reasons for choosing pfSense ten years ago – and I have good reasons to use it today. That doesn’t mean it’s the best. Feel free to use whatever you want to use. For the purposes of this guide, I will be using pfSense.

There’s a bit of a debate between pfSense and OPNsense. TL;DR, the developers of pfSense are not the nicest people sometimes. If this bothers you, consider checking out OPNsense. Since I’ve been using pfSense for a decade, I’ve built much of my infrastructure around it. I am well aware of its quirks and don’t feel like setting up my network from scratch, so I am using pfSense for this tutorial. Regardless of the developers, you are infinitely better off using pfSense on your own hardware than standard routers.


Choosing the Right Hardware

Why an Intel NUC?
When searching for hardware to build a pfSense router, you’ll often come across a variety of mini PCs on platforms like Amazon. However, there are several issues with these options:

Inconsistent Quality: You’ll find reputable brands like Mikrotik listed alongside unknown generic random stuff. I trust Mikrotik - I don’t trust random junk. Amazon allows random junk from unverified, untrusted vendors to show up routinely at the top of the search results.
Unreliable Reviews: Amazon’s review system has known issues:
Reviews from unrelated products (e.g., digital picture frames) applied to air conditioners.
Vendors bribing customers for positive reviews without consequences.
Potentially fake or misleading reviews.
Safety Concerns: Amazon has a history of selling mislabeled or dangerous products, including:
Incorrectly rated electrical fuses
Faulty electrical crimps
Litter boxes that kill cats
…and the list goes on. This guide is going to be 600+ pages when done; do you want to do all of this work only to have the primary component be a piece of junk from a website that sells cat guillotines? No.


The Better Alternative: Repurpose an Old Desktop PC
Instead of risking your project with unknown mini PCs, consider using an old desktop computer:

Reliability: A 10-12 year old desktop is likely more reliable than no-name mini PCs.
Choice of Network Card: Desktop PCs offer PCI Express slots for additional network cards, so YOU can choose the network interface card for your setup. You often do not know what chipsets are used in the no-name-mini-PCs. pfSense & other FreeBSD-based routers are sensitive to poor-quality chipsets.
Cost-Effective: You can re-purpose an old desktop you already have & save money on purchasing new hardware.

Choosing the Right Network Interface Cards (NICs)

 

 

To transform your old desktop into a capable router:

Add Quality NICs: Install high-quality network cards, preferably Intel-based.
pfSense Compatibility: Check the pfSense forums for compatible chipsets and cards.
Examples of Good NICs:
Intel X540
Intel 350

Caution When Purchasing NICs
Avoid Realtek at all costs: Read pfSense and FreeBSD forums to learn about the issues from people who use Realtek network interface cards. Sometimes you’ll get something working, but often you will get headaches and nightmares that are not worth the cost savings. Realtek network cards are best avoided in pfSense & similar setups due to known issues with poor performance & compatibility. Intel network interface cards are preferable for reliability & better support in open-source projects like pfSense.
Note of Appreciation: pfSense developers have created drivers for network interface chipsets like the 225 (citation 1, citation 2) that didn’t exist before. Intel network interface cards are known to have better performance & reliability in FreeBSD systems than Realtek chipsets. The ecosystem of open source firewalls are invested in providing support for these chipsets, providing solutions when the manufacturer doesn’t.

This is an excellent argument in favor of paying money for open source software. The igc driver for the i225 Intel network chip was made available to everyone! Commercial users, non-paying users of pfSense, and other FreeBSD based routers/firewalls all benefit from people paying for open source software. Top notch programmers wrote these drivers because they were able to pay their rent & bills doing so.

When you pay for open source software, you are sending a message that it makes sense for top notch programmers to spend money developing open source code that doesn’t abuse you rather than going to work for facebook.

Buy from Reputable Vendors: Avoid counterfeit products by purchasing from trusted sellers. There are many counterfeit cards out there.

 

Vendors don’t know the difference: Many vendors selling knockoff cards do not even know they are doing it. Wholesale liquidators operate with low profit margins while selling a wide variety of equipment and lack the time and expertise to vet all of what they sell. As a result, many vendors sell counterfeit and fake Intel network cards.
Recommended: The Art of Server on eBay (link)
Example product: Intel X540 (link)
Verify Compatibility: Make sure the card fits your PC’s available slots.

Be wary of non-standard form factors or connectors.
HINT: Buying cards that are branded from server re-sellers is a good way to avoid fakes. For instance


Don’t buy Digiorno

 

 

Buying used network cards, and used hardware, is ok. Actually, it’s encouraged; it’s a great way to buy better hardware than you’d otherwise be able to afford, and it avoids senseless waste. However, be careful to not buy Digiorno. There are amazing deals to be found in the used server world, but it is also a jungle ready to eat you alive if you’re naive enough to believe those crazy folks have any respect for the civilized world of standardized connectors.

Good vendors will be able to tell you the difference between normal hardware and Digiorno. If they do not know the difference, YOU DO NOT WANT TO BUY FROM THEM!

Building a DIY pfSense router with an old desktop PC and quality Intel NICs is likely to provide a more reliable and expandable solution than generic mini PCs. With a random mini PC, if you get a bad network interface card, you’re out of luck. With your old desktop PC, you can choose the network interface card. Want 2.5GbE? Get another card. Want 10 Gbps? Get another card. Want fiber? Get another card. Have a card with the wrong chipset? Swap in another card.

We are going down a 10+ hour rabbit hole of hell setting up all sorts of confusing, crazy GNU/Linux software. Even a 1% increase in the likelihood of this being more difficult as a result of random garbage Amazon hardware isn’t worth it to me for $100-$200 in savings.

I chose an Intel NUC because it has two quality NICs, and I was able to find one affordably. You do not have to buy the computer I bought to use as a router: this is your journey!

Note: There is no one “right” way to do this. As long as you use a stable, quality computer with GOOD network interface cards that the pfSense & FreeBSD community approve of, you are set!


 

 

 


Step 1: Downloading pfSense and Preparing a Bootable USB Drive

 

 


1.1 Download pfSense
pfSense’s website has unfortunately become cancer in recent years. While I am all for paying for software, the concept of having to add to cart, checkout, and insert billing information to download a free image… no. Avoid using this version of the website. Instead, go here. Feel free to buy it and pay for their support, but don’t jump through stupid hoops.

Open your web browser and visit the pfSense mirror site.
Choose the correct architecture for your system (usually amd64 for most modern computers, including Intel NUCs). If you don’t know what the difference is between these, pick amd64.
Select the USB installer image (.img.gz) from the available options.

1.2 Unzip the Downloaded pfSense File
After the download completes, you’ll need to uncompress (unzip) the file.
The file typically ends with .gz. Use the right tool for your operating system:
Linux or macOS: Open a terminal and run the following command:

gzip -d pfSense-CE-memstick-*.img.gz
Windows: Use a tool like 7-Zip. Right-click the file, choose “Extract Here,” and let the tool unzip it.


1.3 Create a Bootable USB Drive with the pfSense Image
Warning: This process will erase everything on the USB drive.

Insert a USB flash drive (at least 4GB in size) into your computer.
Use one of the following methods to write the pfSense image to the USB drive:

Windows:
Download and install [Rufus|https://en.wikipedia.org/wiki/Rufus_(software)].
Open Rufus and select your USB drive.
Click the “SELECT” button and choose the unzipped .img file you downloaded.
Click “Start” and let Rufus create the bootable USB.

GNU/Linux or macOS:
Open the terminal and type the following command:

sudo fdisk -l
Make note of drives in the system. Do not erase these.

Plug in the flash drive.

Open the terminal and type the following command again:

sudo fdisk -l
Make note of the drive that was not present before. Write it down.

Double-check size/brand/model to make sure this new device is the device you plugged in.

Now, unplug the drive you just plugged in.

Run:

sudo fdisk -l
Does the drive you wrote down in step 5 still appear? If so, you made a mistake, and you’re on your way to deleting all of your data. Don’t do that. Do not pass go, do not collect $200 – back to the beginning. If not, you can now plug your drive back in.

Run:

sudo fdisk -l
If the drive that did not appear last time, appears this time, and is the same device as in step 5, you are likely on your way to not erasing your entire system. Good job, that makes you less of an idiot than me; a low bar, but it’s something.

Run the following, replacing /dev/sdX with your drive, and replace the pfSense img file with the filename of your image file:

sudo dd if=pfSense-CE-memstick-serial-*.img of=/dev/sdX bs=1M
Your bootable USB drive with pfSense is now ready for use! If you managed to erase your entire computer by writing pfSense’s image to your operating system drive EVEN AFTER all of this, congratulations, you’re almost as stupid as me.


Step 2: Disable Secure Boot and Install pfSense on the Intel NUC
Before you can install pfSense, you’ll need to disable Secure Boot if you are using a modern computer. Many modern computers, especially those pre-installed with Windows 10 or 11, come with Secure Boot enabled, preventing you from booting into an operating system that isn’t signed by Microsoft initially. Since pfSense is open-source and unsigned, we need to disable Secure Boot to start our installation.


 


12. Disabling Secure Boot in BIOS
Insert the USB Drive
Plug in the USB drive containing the pfSense installation image into one of the USB ports on your Intel NUC.
Make sure this is done before you power on the device.
Enter the BIOS
Power on the Intel NUC and immediately start pressing F2 (or the designated key for your system) to access the BIOS settings.
Keep pressing this key until you enter the BIOS. On some systems, the BIOS key may be different (e.g., Delete or Esc), but F2 is common for most systems.
Disable Secure Boot
Inside the BIOS, navigate to the Boot section.
Locate Secure Boot and toggle it to Off. Depending on your BIOS, Secure Boot may be located under the Security or Boot sections.
Once Secure Boot is disabled, you’re ready to install pfSense.
Set Boot Priority
In the BIOS, go to Boot Priority settings.
Set your USB drive as the first boot device. This will allow the system to automatically boot from the USB drive containing the pfSense installer.
Alternatively, you can press F12 (or the appropriate key) during boot to manually enter the boot menu & select the USB drive each time.
Save and Exit BIOS
Press F10 to save your changes and exit the BIOS, or whatever key does it on your machine.
The system will now reboot, and if the USB drive is set as the first boot option, it should boot directly from the USB flash drive and load the pfSense installer.

Step 3: Installing pfSense on the Intel NUC

Boot from the USB Flash Drive

1.1 Power on the Intel NUC
Make sure the USB drive containing the pfSense installer is still plugged into the Intel NUC.
Power on the NUC and press F10 (or the relevant boot menu key) to select the USB drive as the boot device.

1.2 Select the USB Drive in Boot Menu
In the boot menu, you’ll see a list of available boot devices. Select the USB flash drive that contains the pfSense installer.
Press Enter to boot from the USB drive.

Begin the pfSense Installation

2.1 pfSense Installer Menu
After a few moments, the pfSense installer menu will appear.
Use the arrow keys on your keyboard to select Install and press Enter to begin the installation.


2.2 Choose Installation Method
The installer will guide you through the process. When prompted to choose an install method, select Auto (ZFS) for the file system.
ZFS is a great file system that offers data integrity, snapshots, and other advanced features. You probably won’t use most of them, but it’s still an excellent choice.

 


Select the Correct Installation Drive
Raidz1 is a good option in that it allows one of the drives in your machine to die, and the router to keep going. This requires you have not one, but two drives inside your router machine. This is not a bad idea. You should be making a backup file of your router anyway so that you can restore regardless of what happens to any and all of the hardware on this one: but, this will allow the router to keep working even if a single drive dies. I am using stripe, no redundancy, which is the option you will be picking if you have only one drive in the router.



3.1 Select Internal SSD or Hard Drive
The next step is to select the disk where pfSense will be installed. This is a very important step, so pay close attention.
You will see a list of drives. The USB drive will usually appear as a small capacity device (e.g., 4GB or 8GB).
Choose the larger drive that represents your Intel NUC’s internal SSD or hard drive (e.g., 256GB, 512GB).
Important: “generic-mass-storage-class” is usually your external USB flash drive. If you’re using a PC with an internal drive, there’s a 99% chance that “generic-mass-storage-class” is NOT what you want to select unless you’re intentionally installing to a USB mass storage device (which is not recommended for a permanent installation).
In my case, the Micron SSD was my internal SSD. Your drive name may be different, but look for a larger capacity drive that matches what you know is inside your NUC or PC.
Use the arrow keys to highlight the correct drive, then press Enter to confirm your selection.

3.2 Confirm Erase and Installation
Once the correct internal drive is selected, the installer will ask if you want to erase the drive and proceed with the installation.
This will erase all data on the selected drive. Make sure you’ve backed up any important data before proceeding.
Confirm by selecting Yes. The installer will now copy files and set up pfSense on the internal drive. This may take a few minutes.

Complete the Installation and Reboot

4.1 Remove the USB Flash Drive
After the installation is complete, you’ll be prompted to reboot the system.
Before rebooting, remove the USB flash drive from the Intel NUC. This makes sure it boots from the newly installed pfSense system on your internal drive.

4.2 Reboot and Load pfSense
After removing the USB drive, press Enter to reboot the system.
The Intel NUC will now boot into pfSense from the internal drive, and you’ll be greeted with the pfSense console screen.
Now that pfSense is installed, you’re ready to proceed with the initial configuration. This includes setting up your WAN (external network) and LAN (internal network) interfaces to make the NUC function as your network router.


Step 4: First-Time Configuration of pfSense
Now that you have pfSense installed on your device, it’s time to set it up and configure the basic settings. This step will cover configuring the WAN (internet) and LAN (local network) interfaces, setting IP addresses, and making sure everything is ready for further setup.


13. Connecting and Booting Up pfSense

1.1 Connect Your Devices:
Plug your cable modem into one of the Ethernet ports on your pfSense device.
Plug your desktop computer (the one you’re using to set everything up) into the other Ethernet port.
At this point, you don’t need more than these two connections.

1.2 Power On and Watch the Boot Process:
Turn on your pfSense device.
You’ll see a lot of text scrolling on the screen as the system boots up. Don’t worry if it seems overwhelming—this is normal.
Pay close attention to the information displayed, especially towards the end of the boot process. Look for any text related to an IP address or interface name, like what is pictured below:
NOTE: Interface names can be ascertained by looking at what is going on as the machine boots. This is helpful for later! Refer to images below.


14. Initial Configuration Steps

2.1: VLAN Setup Prompt

- One of the first prompts you’ll see is: “Should VLANs be set up now?”


2.1: VLAN Setup Prompt
What is a VLAN? VLAN stands for Virtual Local Area Network. It’s a way to create separate networks within your network. For example, if you have a switch with 52 ports and want to have five different networks all connected to your router with just one cable, you’d use VLANs. However, this is way too advanced for what we’re doing here.
You may see a bunch of random text appear before you have a chance to respond. Don’t worry, you haven’t missed your opportunity to input. You can still type ‘n’ and hit enter when you’re ready.
This is just normal open-source nerd UI/UX that is not designed for normal people. You will see a lot of this. That is why we’re here!
For now, press ‘N’ to skip VLAN setup. We’re setting up just one local network, so VLANs aren’t necessary at this stage. You may do this later with the wifi section to have segmented wifi networks for trusted & untrusted devices & to limit their access, but that does not have to be done right now and can be done later!

2.2: WAN and LAN Interface Assignment

Next, pfSense will show you which interfaces are available on your device. This is where you assign the Ethernet ports for WAN (internet) and LAN (internal network).
Pay close attention to the bottom third of the screen. You’ll see information about which interface (e.g., em0 or igb0) has received an IP address. The interface that received an IP address is most likely your WAN interface. In my case, em0 is the interface attached to Spectrum cable internet; makes sense that it’s sad…
Your desktop PC is not going to “provide” an IP address to the router; it is going to try to retrieve an IP address from the router. This is how we determine that the interface that has received an IP address is the WAN interface connected to our modem.
The names of these interfaces may vary depending on your hardware and pfSense version. Don’t worry if they don’t match exactly what you see in this guide.
When prompted:

Enter WAN Interface Name:
Input the name of the interface that received an IP address (e.g., em0).
Enter LAN Interface Name:
Input the name of the other interface (e.g., igb0).
Confirm the interface assignments when prompted. This tells pfSense which port to use for WAN (internet) and which for LAN (local network).

NOTE: This is the IP address that you would be accessing the pfSense web interface on. This is also your “gateway” address, i.e., what your computer connects to in order to get an IP address, and before it connects to any IP outside of this subnet (subnet = other devices on your LAN, e.g., cellphone, TV, file server, etc.).


15. Configuring LAN IP Address


3.1: Default LAN IP
After assigning interfaces, pfSense will show you the default LAN IP address, usually 192.168.1.1.

This is the IP address of your router (pfSense) within your local network.

Any device that connects to the router will be assigned an IP address in the 192.168.1.x range by default. For instance, your PC may grab an IP of 192.168.1.46, 192.168.1.16, etc., if set to connect automatically via DHCP (Dynamic Host Configuration Protocol).

DHCP means when you connect to a router it grabs an IP address/DNS server/etc. to you by default, “Plug N Play” style. This is the default configuration of most devices you will ever connect to the internet unless you went out of your way to re-configure them. This includes your computer, cellphone, game console, IoT devices, security cameras, etc. They’re all connecting via DHCP.


3.2: Changing the LAN IP (Optional)
Requirements:

You don’t need to change this unless you have a specific reason to do so, such as conflicts with other networks you’re using. I have chosen to change it, and will be working with the following configuration throughout this guide. You do not have to follow what I am doing, but if you want to be able to copy & paste along with me addresses of things, feel free to do it this way, it won’t hurt.

Set Interface IP address
The number for the LAN interface was 2 in my case
Configure the new LAN IPv4 address via DHCP
Choose n
This isn’t referring to having DHCP so that clients who connect can get an IP address. This means should this interface have a dynamic IP itself, meaning the the router/gateway would have a different IP each time we connect to it. There is no need for this.
Enter the new LAN IPv4 address
192.168.5.1 is my LAN IPv4 address that I will choose for my router.
This is where your pfSense router will be accessible via web browser. This will be your gateway address, and this will be your DNS server.
Enter LAN IPv4 subnet bit count
24 is the subnet bit count
(This is shorthand for a subnet mask of 255.255.255.0).
IPv4 upstream gateway address
Press enter for none.
Configure IPv6 address for LAN interface via DHCP6
Press y , we’re not using IPv6 in this guide anyway.
I hit y, you can hit n and specify an address manually, but I will not be using IPv6 so it makes no difference to me, no need to specify an address I have to remember for something I will never use.
You’re welcome to set up an IPv6 home network if you want; I am not covering that here.

3.3: DHCP Setup
DHCP (Dynamic Host Configuration Protocol) automatically assigns IP addresses to devices on your network. This makes it easier to connect new devices without manually configuring IP settings on each one. This is what allows clients to be able to get an IP address automatically as soon as they connect via Wi-Fi or with an ethernet cord into your switch. You want this so that by default people can go online without having to specify their IP manually.
When asked if you want to configure DHCP, choose Yes.
Set the DHCP range. This is the range of IP addresses that will be assigned to devices on your network. For example:
Start Address: 192.168.5.2
End Address: 192.168.5.254
Since we have our router on 192.168.5.1, the next address that’s available is 192.168.5.2 which is the start, and 192.168.5.254 as the end.
For Do you want to revert to HTTP as the webconfigurator protocol, choose n. No need to use HTTP instead of HTTPS. We’re never going to connect to this without a VPN anyway, so HTTP vs HTTPS isn’t the biggest security deal in the world, but it’s a good practice to use HTTPS whenever possible.
This allows up to 254 devices on your local network, which is more than enough for most home setups. If you have more than 254 devices at home, you’re likely not reading a beginner’s guide from a board repair person cosplaying as a sysadmin.

If you want to go crazy, you can do a different setup entirely: change the LAN IP to something even less common if you want to avoid conflicts, such as 172.16.10.1 as a LAN IP, subnet 24. This would allow 254 devices that would be given IPs such as 172.16.10.2, 172.16.10.30, etc.—and your pfSense router web interface would be accessible on 172.16.10.1. When you connect to other people’s networks, if you don’t disable LAN access in the OpenVPN android client, and their network has a 192.168.1.1, and yours has a 192.168.1.1… You see where this is going. Chances are they don’t have a 192.168.5.1 though.

NOTE: If both your home network and a remote network you’re connecting from via VPN use the same IP range, you can end up with routing & connectivity issues. Let’s say you’re at a coffee shop. You connect via wifi. On their network, you are 192.168.1.3. You connect to your home network via your VPN, and you want to connect to your local mailserver… but you both have the same pos linksys wrt54g router, which defaults everyone to 192.168.1.*. so you try to connect to 192.168.1.3. Do you see where this is going?

Changing your home network to a less common IP range can mitigate this risk. Always check the IP range of networks you frequently connect to and adjust your home network accordingly. Or, just make yours some weird-ass number that nobody else will be using. The latter works for me.


16. Finishing Up
At this point, the basic configuration is complete. You can now:

Unplug the monitor, keyboard, and mouse from your pfSense device.
Put away your keyboard and mouse.
Turn your cable modem off for a minute or two, and then plug it back in. Some modems get mad when you plug in a new router.
NOTE: Configuring the LAN IPv4 address and subnet mask sounds confusing if you’re used to plugging in your 50 year old Linksys WRT54G & getting going. It’ll get easier with time, but for now, let’s go over what some of these pieces do. You can always come back to this later.

What is the LAN IPv4 Address? The LAN IPv4 address is the IP address assigned to your router on your local network. All your devices from your computer, phone, or smart TV(if you are reading this and still using a smart tv…) use that address as the “gateway” to get to the internet & also to communicate with each other. The default configuration is that pfSense assigns 192.168.1.1 as the LAN IP address. This is the norm for most routers.

This address is special because it tells devices where to send data when they want to leave your network. For example, if your PC needs to visit apple.com, it sends the request to the router’s LAN IP (192.168.1.1, otherwise known as the gateway), which then forwards it to the internet.
If you’re not changing anything, you can stick with the default (192.168.1.1). I change it because everyone uses 192.168.1.1. If you use a VPN or other networks frequently, changing it to something like 192.168.5.1 can avoid headaches down the line. If I am trying to connect to 192.168.1.1 on my home network, but 192.168.1.1 is the gateway IP of the wifi router my phone is connected to at my friend’s house… you see where this gets confusing.
What is a Subnet Mask? A subnet mask is what defines the “size” of your local network. Your LAN is like a neighborhood; the subnet mask is like a property line that goes over how many houses can fit in the neighborhood.

The default subnet mask for most home networks is 255.255.255.0. This tells your router that there can be up to 254 devices(playstations, phones, computers, etc) connected to your network. That’s a lot. If you have more than 254 devices in your house, you’re probably not reading this guide.
This subnet mask is written abbreviated as /24 because the first 24 bits (the 255.255.255 part) of the address are fixed while it’s only the last 8 bits are available for device addresses.
Why Configure a Static LAN IP? When you assign a static LAN IP to your router, you’re making sure that its address never changes. It would make no sense to have a router IP that changes constantly. Your servers & devices all need to connect to the router, so keep the router where it is. Moving it around senselessly makes no sense. It would be akin to Walmart changing its address every day.

Imagine your router’s address was constantly changing. One moment it’s at 192.168.1.1, and the next, it’s at 192.168.1.87. Your devices would be as confused as I am when I call a New York state tax office.
By giving a static IP like 192.168.5.1 to the router, I’m making sure that everything in your network knows where to go.
Step-by-Step explanation if you’re still confused:

Set Interface IP Address: - When it asks you to “Set interface IP address,” this is where you’re assigning the LAN IPv4 address. Think of it as giving your router its permanent address in your local network. Enter 2 to configure the LAN interface.

Configure the New LAN IPv4 Address: - Here, you’re telling pfSense what address you want to use for the router. For example, 192.168.5.1 makes your router accessible at that address. - Remember: This is the gateway address that all your devices will use to connect to the internet. Write it down somewhere because you’ll need it later to log in to the pfSense web interface.

Enter LAN IPv4 Subnet Bit Count: - This is where you specify the subnet mask abbreviated. For most home setups, the bit count is 24, aka 255.255.255.0. This allows up to 254 devices to connect to your network. If you’re just starting out, stick with /24. - To keep it simple when you see 192.168.5.0/24 what they mean is everything from 192.168.5.1 to 192.168.5.254. - Why not use a bigger subnet? Because you’re reading a beginner’s guide. How about you get one device to work in your broom closet before going for over 254?

IPv4 Upstream Gateway Address: - This is asking if your LAN interface needs a separate gateway to reach the internet. Since your router is the gateway for your LAN, just press Enter to leave this blank. - Your LAN doesn’t need to forward traffic anywhere else because the router handles it.

Configure IPv6 Address for LAN Interface via DHCP6: - You’re not using IPv6. Forget about IPv6 for now. We’ll get to how this makes using your VPN a nightmare later on. If you are not a datacenter or a sysadmin for amazon web services, you have no need for ipv6 in your life at this stage.


17. Accessing the pfSense Web Interface
Now that the basic network setup is complete, you can access the pfSense web interface to configure more advanced settings.

On your desktop computer (connected to the LAN port), open a web browser.
Go to https://192.168.5.1 or https://pfSense.home.arpa.
You may see a security warning in your browser. This is because pfSense is using a self-signed SSL certificate, which is fine for local networks. Click “Advanced” and proceed to the site.
Log in with the default credentials:
Username: admin
Password: pfsense
Once logged in, you’ll be prompted to change the default password. Set a strong password to secure your router.

 

 

 

 


5.1: Initial Web Setup Wizard
Set the Hostname:
Choose a hostname for your pfSense router. This can be something simple like “pfsense” or “home-router.” You will be able to access the router at pfsense.home.arpa once we set everything up with DNS later, instead of having to visit the router’s web interface based on its IP address. If you typed roflcopter into this box, you would be able to access your router at https://roflcopter.home.arpa rather than typing in https://192.168.5.1 – you get the idea.
Set DNS Servers:
For now, you can use a public DNS provider like Google DNS (8.8.8.8), but we’ll replace this with AdGuard DNS or similar later for ad-blocking.
Uncheck the option to “Allow DNS server list to be overridden by DHCP/PPP on WAN,” so your ISP cannot override the DNS settings you choose.
Time Zone:
Set the correct time zone for your location (e.g., US Central if you’re in Texas).
Final Steps:
Once these settings are configured, hit “Next.” It’ll ask you to configure the WAN interface. Unless you have a funky setup, you need not change anything here. This is not for you to mess with.
It’ll ask you to configure the LAN interface again, but you need not touch anything, remember we already did this and the settings you put in earlier should be what shows up.
It’ll ask you to make a secure password; it is a good idea to set a secure password and save it in a password manager. No post-it note on the monitor nonsense!
You’ll be taken to the final page where you can apply the settings and restart the web interface.

18. Final Check and Preparing for the Next Steps
At this point, pfSense is fully installed, and the basic configuration is complete. Here are some final steps and checks:

It’s a good idea to restart your cable modem when you make these changes, especially if it was previously connected to another router.
You might want to reset the internet connection on the device you’re using to access the pfSense web interface, especially if it was connected to a different network before.
Before we move forward to setting up additional features (like ad-blocking), make sure your internet connection is stable and working as expected.
Test your internet connection by browsing the web from a device connected to the LAN.
Remember, you can now manage everything through the web interface. You shouldn’t need to directly connect to the pfSense device with a monitor and keyboard again unless something breaks. Put the keyboard, mouse, and monitor plugged into that pfSense device away; we’re (hopefully) never touching that again. If you are, that means something bad has occurred.
If you encounter any issues, re-check everything you did.
Congratulations! Your pfSense router is now set up and ready for use. Now the real fun begins. :)


Setting Up FreeDNS for Dynamic DNS

Why Do You Need Dynamic DNS?
Your IP address changes.

Your IP address is like your home address or phone number. You want this to be static - as in, doesn’t change. Imagine if all of the road names and highway exits changed each day, or if your friend’s phone number changed every day. This would be a mess. How would you know who to call? It would be very confusing. This is how it is when you have a dynamic IP.

Most of you setting up a home server likely have a residential internet plan from providers like Spectrum, AT&T, or Verizon. Unlike professional hosting services with static IPs, residential plans assign dynamic IP addresses that change as often as the relationship partners of people with borderline personality disorder. This can be a problem when you want to access your home network remotely.

What if you had a speed dial button that automatically kept track of that friend’s changing number, and just allowed you to reach your friend every time you pressed on their name? That’s how a dynamic DNS works.

Even if you DO manage to memorize 33.484.382.1, imagine having to memorize a new number every week. Or every day!

And what if it changes in the middle of the day? Imagine having to check your IP address every day, or calling home & going “hey honey, can you go to whatismyip.com and give me the number so I can add something to my calendar? Thanks!”

That would be horrible.

What you want to do is go to chrisserver.mooo.com or mysite.ddns.net and it takes you right to your server, every time. This is possible because someone else can do the work of keeping track of your router’s IP address and assigning it to that domain name. Or, something. That thing is a dynamic DNS provider.

This is where Dynamic DNS comes in handy. It automatically updates a friendly hostname to point to your current IP address, so you can always access your home network using a consistent address.


Setting Up FreeDNS

Step 1: Register on FreeDNS
We’re going to use a service called FreeDNS. It’s free, easy to use, and even has some fun domain options.


 

 

 

 


1.1 Create a FreeDNS account
Visit FreeDNS: Go to freedns.afraid.org.
Register: Click on “Sign up Free” in the lower center of the page.
Fill out form: Fill in the required fields (username, password, and email) and click “Create Account”.
Verify your account by clicking the link in the confirmation email.

1.2 Log into FreeDNS & create subdomain
Continue with the steps to set up your subdomain as needed.

This is going to be the “website name” we associate with our home server internet connection. When you visit rossmanngroup.com, this actually means 208.113.140.53. When you type http://rossmanngroup.com in your browser, you’re asking your browser to go to 208.113.140.53 and knock on port 80 to serve us a website. When you type https://rossmanngroup.com in your browser, you’re saying we’re going to 208.113.140.53 and knocking on port 443 to be served a website with https/ssl.

The subdomain enclosed in red in the screenshot above is the first part of the website name, and the domain enclosed in green is the second part of the website name. The destination enclosed in blue is where our combined website name leads us. So, louishomeserver.chickenkiller.com in the configuration above, would lead us to 8.8.8.8

After clicking the activation link from the FreeDNS email, you should be immediately logged in. You should save the username & password they gave you in a password manager.
Add a New Subdomain: Once logged in, click on “Add a subdomain” in the middle of the screen from the main menu. Or, click Subdomains on the left side menu.
Fill out the fields:
Subdomain: Choose a custom name (e.g., “louishomeserver”). That’s the part I circled in red in my screenshot above.
Domain: Select one of the available free domains (e.g., chickenkiller.com). This is the green field in my screenshot above. You can get your own pretty, custom named .com address, but you’ll have to pay for it.
Destination: Here’s the trick - put in a WRONG IP address on purpose (e.g., 8.8.8.8). This will help us confirm if our setup is working later.
The entire point of this is for our router to constantly update FreeDNS by telling it what our IP address is. If we put what our IP address is RIGHT NOW in this field, we won’t know for sure if pfSense is working properly with FreeDNS. We’d have to debug it through log files. Ew.
Click “Save” to create your hostname.
NOTE: Setting an incorrect initial IP address lets us test that pfSense is correctly updating the dynamic DNS entry. This diagnostic step is an important one; screw things up & make sure that the system you put into place to auto-fix-it fixes it. This is far less dangerous than the alternative, which is “assuming that it works.”


1.3 Get the update URL from FreeDNS
The update URL is the URL pfSense will access to tell FreeDNS that your domain name’s IP address has changed & should change to the IP that your router is accessing that FreeDNS URL from.

After saving, click “Dynamic DNS” from the upper left menu of choices.
You’ll see your new subdomain at the bottom.
Right-click on the “Direct URL” link next to your hostname and copy the link address.
This URL is how we will update our IP address automatically. DO NOT SHARE THIS WITH ANYONE OR THEY WILL BE ABLE TO MESS WITH YOU ENDLESSLY BY CHANGING THE IP THAT YOUR NEW WEBSITE NAME ATTACHES TO AWAY FROM YOUR SERVER!!
NOTE: The Direct URL contains what is like a “password” necessary for updating your dynamic DNS record. Keep this URL secure and don’t share it publicly unless you want your dynamic dns domain name redirecting to goatse


1.4 Leave FreeDNS page open & make sure it has the WRONG IP for you.
Either the dynamic DNS page on FreeDNS OR the subdomains page on FreeDNS. Make sure the IP address is as we entered before, which is 8.8.8.8.
IT IS IMPORTANT THAT THIS IP ADDRESS NOT BE YOUR IP ADDRESS! WE WANT IT TO BE WRONG!
Make sure it is still set to the 8.8.8.8 I told you to set it to before.
If it is not, set it to 8.8.8.8.
Reload both pages. Still 8.8.8.8? Good.
We want this to be wrong – it changing from “wrong” to “not wrong” when we finish our work will mean that our setup works.
Why are we doing things this way? It takes an insignificant amount of extra time to do things like this, as a check against everything; from software glitches to my own carelessness and absent-mindedness.

Starting with the assumption that nothing works properly allows us to figure out at the very beginning if everything has been configured properly. Starting with the assumption that nothing works will allow us to figure out if our system ACTUALLY works BEFORE WE NEED IT TO WORK!!

You’ll see when we are testing certain features and functionalities and software like syncthing later that this comes in very handy. In the video, a connection will work & have a green checkbox the first time, but local discovery will not work the second time, even though the server & client IPs remain unchanged.

NEVER ASSUME A FIX WORKS WITHOUT BREAKING THE THING IT IS SUPPOSED TO FIX AND SEEING WHAT IT DOES.

Assume that nothing works, especially your own brain, and you will create systems that guard against much more than your own human error!


Step 2: Configuring pfSense for Dynamic DNS

 

 

 

pfSense has to talk to FreeDNS regularly to tell it our IP.


2.1 Log into pfSense
Open the pfSense web interface and log in, at https://192.168.5.1 or https://pfsense.home.arpa


2.2 Enter Dynamic DNS settings
In the pfSense dashboard, there is a menu on the top. Go to Services > Dynamic DNS.


2.3 Enter Dynamic DNS entry
Click the “+ Add” button to add a new entry.
Configure the Settings:
Service Type: Select “Custom” from the dropdown. This might seem counterintuitive since “freedns” exists as an option in this dropdown menu, but trust me here. You trust me… right? This is the green box in the screenshot I provided above.
Interface to Monitor: Select WAN (your external internet connection), this is the part circled in purple above.
Interface to send update from: Select WAN, the part circled in purple above.
HTTP API DNS Options: I check “Force IPv4 DNS resolution” because I have been scarred by my residential internet service provider’s issues with IPv6 before Spectrum bought Time Warner Cable. You don’t have to check this, but I check it because I hate IPv6 & have it turned off entirely in my own setup. I shouldn’t be passing my prejudices onto my children. But here I am passing this one onto you :’(
Update URL: Paste the Direct URL you copied from FreeDNS. Everything after the question mark in this URL is like your password and username combined.
   IF YOU ARE USING CLOUDFLARE, you need to use your Zone ID as the username and the token you just created (with the Zone.DNS - Edit permission) as the password. Otherwise, if you use the token alone, the status will always appear green, but you won’t be able to connect. You might end up spending four hours, like I did, debugging all sorts of issues until you finally find the answer in a four-year-old Reddit post. Also, make sure you disable proxy on cloudflare.
Max Cache Age: When will this run? By default, this runs when an update is forced by you or when the router notices the WAN address (the IP address your ISP assigned to you) has changed. I see no harm in having it update once per day. If there’s any sort of stupid bug or issue or crap where it tried to update & failed because the wind was blowing the wrong day, packet loss, etc… It costs literally nothing to do this, we’re in 2024, even people in the middle of nowhere have 768/128k DSL… There is zero downside to setting this to check at the minimum allowed interval, of once per day. “Inspect what you expect” as my stepmom would say, who was director of the Brookfield library. :) She could tell you firsthand that….. Nothing you expect people (OR COMPUTERS) to do, will they actually do.
Description: Add something like “FreeDNS IP Update” to remember what this is for.
Save the Configuration: Click “Save and force update” to store your Dynamic DNS settings.
If it went well, the two areas I circled in red above should look similar to mine. A green checkmark under “status”, and the “cached IP” should be your actual IP address that you see when you go to a site like whatismyip.com


Step 3: See if Dynamic DNS actually works
We purposely put an incorrect IP of 8.8.8.8 in there rather than our real IP address to make sure this actually works. Now we’re going to see what happens when we try to get it to work.

Go to the pages I had you keep open before, the dynamic DNS page on FreeDNS OR the subdomains page on FreeDNS.
The IP was 8.8.8.8 before. Has it changed to the IP address that you see when you visit whatismyip.com, that is the WAN address in pfSense? If it is, you did good.
Another way: Force an IP Change:
Disconnect and reconnect your home internet connection to force your ISP to assign a new IP address.
You can do this by rebooting your modem or temporarily disconnecting your internet connection.
Sometimes, you may not be able to get a new IP, and that’s ok!
Sometimes, you can’t get a new IP from your ISP immediately.
As long as you input an incorrect IP address into the FreeDNS field for your subdomain when adding your subdomain to FreeDNS, and you saw it change to your WAN IP when you set up FreeDNS dynamic DNS in pfSense, you are fine.

Verify DNS Resolution
To make sure your new hostname resolves to your home IP address, perform a DNS lookup from any device:

Open a Terminal or Command Prompt:

On Linux or macOS, open Terminal.
On Windows, open Command Prompt.
Run an nslookup Command:

nslookup louishomeserver.chickenkiller.com
Replace louishomeserver.chickenkiller.com with your actual hostname.

Verify the Result:

The output should show your current public IP address associated with your hostname.
This confirms that your dynamic DNS is working correctly.
You could also just use ping.
ping louishomeserver.chickenkiller.com
Does it ping your IP address? You’re good.


Why This Setup Is Important
With this dynamic DNS setup, you no longer have to remember or manually track your public IP address, even when it changes. By using a hostname like louishomeserver.chickenkiller.com you can always access your home network remotely, no matter where you are or how often Spectrum goes down & changes your IP on you.

This is useful for accessing home servers or services from outside your network via OpenVPN (next section!). pfSense Dynamic DNS service with FreeDNS makes sure that my chosen hostname always points to my current IP address. No matter how often my IP changes, I don’t have to change configuration settings in my programs.


OpenVPN: Setting up Secure Access from Anywhere

Why OpenVPN? Why do I need this?
Because opening ports for personal use is a bad idea!

“but louis, every website & hosting provider opens ports!”

Webhosts and datacenters open ports so that millions of people can access their services. You’re opening ports to access a porn server in your closet. You’re not the same.


Listing the ports we’d have to open.
Each one of these things needs its own open port on your router. That’s like having a house with 15 different doors, each one made of cardboard with a cutout in the middle allowing them to see in. No, we’re not doing that.

Immich to do machine learning on your photos, because your self-image isn’t bad enough as it is.
Home Assistant to pretend you’re Tony Stark
Syncthing because screw Google.
MailCow because you think you can run email better than Google (if you’re reading this guide, you probably can’t)
Frigate to catch your neighbor stealing your packages
OnlyOffice because you’re too cheap for Microsoft 365
FreePBX because… actually, I don’t know why you’d torture yourself with that. Lenny makes it worth it. Maybe

Why Opening Every Port is Dumber Than an 820-2330 Macbook’s hinge design
Here’s why exposing all of this directly is a terrible idea:

You’re Advertising What You’re Running: Any script kid with a port scanner can see exactly what you’re running.

Your Software is Probably Full of Holes: These projects are great, but they have 10,000 users, 5 of which believe they are entitled to 25 years of updates & bugfixes after a $3 donation, maintained by one person in their spare time, whose users are assholes that think feeding yourself off of your work is too much to ask for.


If I were smart (and evil), I could make a list of:

Every IP address
What software they ran
What version they ran
Then, I’d keep up with exploits/vulnerabilities that are announced in the news. I’d go back to my list & double check to see who’s running that software, and see if they work. At best, you become part of a botnet and waste some electricity mining my crypto. At worst, I’ve stolen all of your data & use it to blackmail you.

I like these programs; they’re fun software! But, similar to my taste in relationships; it isn’t about who I like. It’s about who I trust. The software I have the most fun with isn’t who I’d trust with banking credentials (or my future children). Maybe I got that the wrong way around….


OpenVPN: Only 1 Port to open, with better security:
One Port to Worry About: Instead of 15 points of failure, we have one potential point of failure.

NOTE: OpenVPN uses a single port for all traffic, which is usually port 1194 UDP. Most OpenVPN servers will default to port 1194. Make sure your ISP didn’t block this. Bad ISPs will block ports commonly used for running servers so you pay 5x as much for the same internet unless you buy a “business”(extortion) plan. I paid $409.99/mo for 10 mbps upstream when I had a store in New York; hint, you’re not paying extra for better internet..

Stealth Mode: To the outside world, you’re just running OpenVPN. They can’t see your unpatched version of hellanzb from 2007. (shout out to pjenvey if he’s reading this today!)


OpenVPN security in four pictures:
Here is what it’s like opening ports to a bunch of random open source projects people make in their spare time:



Here is what it’s like only opening a port for OpenVPN.



When you use OpenVPN, you are opening one port to get access to your network, with a door that many commercial interests have a stake in keeping strong. When you open ports for random crap, you have windows people can look through, and doors that look like… Well… Yeah. And 2 guys watching them.


Decreasing Attack Surface with OpenVPN is a best practice
OpenVPN isn’t a hobby project coded by your cousin’s methhead roommate. This is used by everyone, from companies with more money than sense to just about anyone who doesn’t want their data plastered all over the internet:

Having ONE service open to the public rather than 10 means a smaller attack surface.
Having one service
OpenVPN is designed with one purpose in mind, a secure connection.
It is over 20 years old.
Commercial interests (aka people actually paying money for software that rely on it for their infrastructure, not this guy) use & rely on it.
There are more eyes on the code of OpenVPN than hellanzb.

Marketing wankery? …Kind of, but they’re not lying here.


Is this 100% accurate? No. Are more people for whom millions of dollars rides on the security of their software using OpenVPN than hellanzb. Yes!

Having a home server is cool. But the programs we’re talking about are used by 0.0001% of 0.000001% of the world. OpenVPN can still have vulnerabilities; it isn’t perfect! But remember, in the world of network security, nothing is perfect! This isn’t about being perfect. It’s about controlling what we can control, and minimizing risk & attack surface every chance we can. A UFC fighter makes a better bodyguard than a mall cop, regardless of the fact that they’re equally useless against a bomb or a comet.

This guide walks you through the process of setting up OpenVPN on pfSense. OpenVPN allows you to access your home network as if you were there.

All of the services we want to use require having access to this network we are placing our server on, from anywhere. This setup will make sure that all traffic from the phone is routed through the VPN with no DNS leaks, which will be important for our adblocking-via-router section that comes after.


Setting up OpenVPN within pfSense for secure access

Step 1: Install OpenVPN Client Export package in pfSense
This will make it way easier for us to create the files necessary for clients to connect. You click a button and it’ll generate a file that you put on your phone or laptop. You open the OpenVPN client, import the file, put in your username & password, & boom – you’re set.


 

 

 

 


1.1 Log into pfSense:
Open your browser and go to your pfSense IP address (e.g., https://192.168.5.1 or https://pfSense.home.arpa).
Log in with your credentials (default: admin / pfSense unless changed).
1.2 Install the package

Go to System > Package Manager > Available Packages.
Search for “openvpn-client-export”.
Install the OpenVPN Client Export Utility.

Step 2: Set up Certificates

2.1 – Make a Certificate Authority
The Certificate Authority (CA) is what signs and verifies the server and client certificates used to establish secure connections. You don’t have to have any idea what that means to use a VPN. Here’s how we create the CA in pfSense:




Log into pfSense:
Open your browser and go to your pfSense IP address (e.g., https://192.168.5.1 or https://pfSense.home.arpa).
Log in with your credentials (default: admin / pfSense unless changed).
Navigate to the Certificate Manager:
Go to System > Cert Manager in the top navigation menu.
Create a New CA:
Under the CAs tab, click the + Add button to create a new Certificate Authority.
Fill in the CA Details:
Descriptive Name: OpenVPN-CA (or any name you choose)
Method: Create an Internal Certificate Authority
Key Length: 4096 bits (recommended for strong security)
Digest Algorithm: SHA-512 (for secure hashing)
Lifetime (days): 3650 (about 10 years)
Distinguished Name:
Country Code: Your country’s two-letter code (e.g., US for the United States)
State or Province: Your state or province
City: Your city or locality
Organization: Your organization name
Common Name: OpenVPN-CA (or another descriptive name)
Save the CA:

2.2 - Creating the OpenVPN Server Certificate
Next, create the server certificate that the OpenVPN server will use for secure client connections.


 

 

Navigate to the Certificates tab in Cert Manager.

Add a New Server Certificate:
Click + Add/Sign to create a new certificate.

Fill in the Server Certificate Details:

Method: Create an Internal Certificate

Descriptive Name: OpenVPN-ServerCert – name it something that makes it easy to identify as a SERVER certificate later for OpenVPN

Certificate Authority: Select OpenVPN-CA (the CA you just created)

Key Length: 4096 bits

Digest Algorithm: SHA-512

Certificate Type: Server Certificate.

WARNING: Make sure you do not leave this set to user certificate, which is the default option.

Lifetime (days): 3650

Distinguished Name: Match the details you used for the CA

Common Name: louis.chickenkiller.com (you can use whatever you put for your dynamic DNS domain name here)

Click Save. You should now see OpenVPN-ServerCert listed under the Certificates tab.


2.3 Create a VPN Group for your VPN users
To connect your Android phone to the VPN, create a user account with an associated client certificate.


 

 

 

Log into pfSense:

Open your browser and navigate to your pfSense IP address (e.g., https://192.168.5.1 or https://pfSense.home.arpa or pfSense.home.arpa).
Log in using your admin credentials.
Open User Manager:

Go to System > User Manager.

Add a New Group:

In the Groups tab of User Manager, click the + Add button to create a new Group.
Fill Out the Group Information:
Group name: Choose a group name that makes sense for VPN users (e.g., vpnusers).
Click Save.

2.4 Create a VPN user



In the Users tab of User Manager, click the + Add button to create a new user.
Fill Out the User Information:
Username: Choose a username (e.g., vpnuser1).
Password: Enter a strong password.
Add the user to the vpnusers group you just made.
For Certificate, check “Click to create a user certificate”. DO NOT FORGET TO CREATE A USER CERTIFICATE FOR THE USER.
Create a name for the user certificate, such as vpnuser_client_cert so you can recognize it as the USER cert later.
BEFORE YOU HIT SAVE:

Before you hit save on adding a new user account:

Scroll to the Certificates section of the user creation form:
Click + Add to generate a new certificate for this user.
Configure the User Certificate:
Certificate Authority: OpenVPN-CA
Key Length: 4096 bits
Digest Algorithm: SHA-512
Save the user with the certificate:
Click Save.
Verify User Creation. You should now see the user listed under System > User Manager > Users.

Step 3: Configure OpenVPN Server


 

 

 

 

 

 

 

 


3.1 Open the OpenVPN Wizard, and set settings according to what you see below in section 3.2 and in images above
Log into pfSense:
Go to VPN > OpenVPN.
Click on the Wizards tab.
Fill out details according to what you see above. Keep in mind that when you are DONE, you will have to go back in & edit settings for that VPN server that were NOT EDITABLE while you were creating the VPN.

3.2 OpenVPN Server Configuration

 

 

After you have finished, go back and edit that server you just made to make sure all of this matches:

Description: openvpn server itself
This is for your reference only. You can name it something descriptive like “HomeVPN” or “MyVPNServer.”
Protocol: UDP on IPv4 only
UDP is faster and more efficient for VPN traffic, and IPv4 only is typically sufficient unless you have a specific need for IPv6.
Interface: WAN
This setting makes sure that your OpenVPN server will listen for incoming VPN connections on the WAN interface.
Local Port: 1195
Default is 1194 and TOTALLY FINE. I chose 1195 because I already use 1194 for another system.
TLS Authentication: Enabled
Cryptographic Settings

DH Parameters Length: 4096 bits
Stronger than the default 2048-bit encryption.
Data Encryption Algorithms:
The following algorithms are listed in the priority you selected:
AES-256-GCM
AES-128-GCM
CHACHA20-POLY1305
Fallback Data Encryption Algorithm: AES-256-CBC
Used for compatibility if a client doesn’t support GCM encryption algorithms.
Auth Digest Algorithm: SHA-512
SHA-512 provides a high level of integrity protection for your VPN packets, making sure that the data hasn’t been altered.
Hardware Crypto: Intel RDRAND engine - RAND
Tunnel Settings

IPv4 Tunnel Network: 192.168.6.0/24
This is the virtual network that your VPN clients will use.
Redirect IPv4 Gateway: Checked
This forces all client traffic through the VPN tunnel.
IPv4 Local Network: 192.168.5.0/24
This allows VPN clients to access your local network.
Allow Compression: Refuse any non-stub compression (Most Secure)
Type-of-Service: Unchecked
Inter-Client Communication: Unchecked
Duplicate Connections: Unchecked
Client Settings

Topology: Subnet
DNS Default Domain: newvpn
DNS Server 1: 192.168.5.1
DNS Server 2: 94.140.14.14 (AdGuard DNS)
DNS Server 3: 94.140.15.15 (another AdGuard DNS server)
Advanced Client Settings

Dynamic IP: Checked

Advanced Configuration:

Custom Options:

tun-mtu 1200; mssfix 1160; push "dhcp-option DNS 192.168.5.1";
Gateway Creation: IPv4 only

For the Gateway creation OpenVPN server setting: CHOOSE IPv4 only This will save you lots of hassle and misery later! Explanation at the end of the OpenVPN section.

NOTE: Let’s talk about RDRAND. This is the hardware random number generator (RNG) built into Intel processors. It’s fast, easy to use & pfSense might already be using it. WARNING: For 99% of the people reading, this will be a total waste of time.

19. What is RDRAND? Why care?

RDRAND makes random numbers using your CPU. but it’s a closed source black box. You can’t see how it works, and there have been [concerns that some random number generators might not be as random as you’d like. There are all sorts of pissing matches going on over this stuff on the internet by people way smarter than you or I.

Point being, if you care about privacy or you’re handling sensitive data, you might not want to rely solely on a system you can’t inspect. At the same time, if you’re reading this guide, you’re enough of a newbie that rdrand is not going to be how someone “gets” you.

20. Why not use just RDRAND?

While it is fast, if the hardware random number generator fails or is compromised, your security goes down without noticing. A VPN depends on top-notch randomness for encryption, so you need more than one source of entropy to stay safe.

21. How do I make it safer?

pfSense already mixes entropy from several sources which includes rdrand. In most cases, you’re good to go.

22. Should I disable it?

Probably not. RDRAND is fine. Think of it as an ingredient rather than the entire thing.

23. THen why did you mention it?

The “uhm, akshually” people. They’re in the bushes, always waiting.

TL;DR: RDRAND isn’t bad, but don’t trust it alone. Let pfSense do its thing and mix it with other entropy sources. If you’re running anything highly sensitive and don’t like trusting Intel, you can disable it—but for most people, you’ll be fine with the default settings.


Step 4: Get .ovpn file to connect your phone to the VPN

 


4.1 Export the OpenVPN Client Configuration for Your Android Device
Go to VPN > OpenVPN > Client Export.
For “remote access server,” choose the OpenVPN server you made.
For “Host Name,” enter the URL you made on FreeDNS for dynamic DNS. In our case, this was louishomeserver.chickenkiller.com.
Under Export Type, choose Android - OpenVPN Connect.
Download the configuration file (e.g., vpnuser1-android.ovpn).















4.2 Import the Configuration into OpenVPN Connect on Android – SECURELY!!!!!
Transfer the .ovpn file to your Android device. DO THIS SECURELY.
Install the OpenVPN Connect app from the Play Store.
Import the configuration file and connect to the VPN.
VPN connectivity can be done with a certificate alone, without a username or password. This means that if you misconfigured something, and this file gets into the wrong hands, any Tom, Dick or Harry has access to your home network!

Don’t upload the file to public file transfer sites

Don’t do this. Do not store the key to your front door on megaupload.

Instead, do this:

Connect your phone directly to your computer with a USB cable to transfer the file; simple and secure.
Or, use an encrypted messenger you trust. Just make sure it’s actually secure, not just convenient.
Why the extra caution?

This .ovpn file is sensitive. It’s part of what allows access to your server.
If someone gets this file & figures out your password, they’re in. Not good.
And if there’s a config mistake (it happens), they might not even need the password.
Without this file, even if someone knows your username & password, they’re not getting in.
Treat this file like your bank details. Don’t put it on a post-it note to the 4:3 monitor in front of your Windows XP Service Pack 1 computer.

Don’t leave it lying around in your downloads folder. Don’t share it casually.

The chances of someone intercepting this file and using it maliciously are low, but we don’t take unnecessary risks with security. It’s not paranoia, it’s good practice.

Do it right, and you’ll save yourself potential headaches down the road. Plus, you’ll have the satisfaction of knowing you’ve set things up properly.


4.3 Edit Settings on OpenVPN Android Application
Open the OpenVPN Connect application.
Go to the three lines in the upper left corner and tap Settings.
Scroll down to Advanced Settings.
Switch security level from “legacy” to “preferred”.
Uncheck “DNS fallback”.
NOTE: Disabling “DNS fallback” keeps the VPN connection from going back to using non-ad-blocking(and usually google) DNS when something fails. When your setup breaks, I want you to KNOW - by way of it not working. I don’t want it to training-wheels you back to a working setup using Google’s DNS.

You now have an OpenVPN server on pfSense you can connect to from anywhere in the world; your Android device will have all its traffic routed through the VPN. You’ll fully benefit from pfBlockerNG’s ad-blocking via IP blocking and DNS domain name blocking when you’re logged in through the VPN, and you’ll have access to all of the services we will be setting up for calendar, contacts, email, backup, office, home automation & surveillance, business phone, password management & more.


IPv4 vs IPv4+IPv6 & VPN nightmares:
Choosing IPv4 + IPv6 can cause issues. I’ve seen this cause random disconnects after about 10 minutes of connection that is miserable to figure out.

In my case, I am combining two of the worst things in the world: American residential cable broadband & T-Mobile on a Pixel phone. I lose 5G when I walk under a tree, and my internet goes down more often than yours.


Why using IPv4 & IPv6 with OpenVPN for this setup is discouraged.
Enabling both IPv4 and IPv6 may be the way to go for enterprise class connections. If you’re reading this, you might be stuck on horrible residential broadband & unable to pick a better ISP. In these environments, the 1% benefit IPv6 enables

NAT64/DNS64 Compatibility Issues: Mobile networks often use NAT64/DNS64 for IPv6-only networks. This can clash with your VPN’s IPv6 routing, causing random failures.
Path MTU Discovery (PMTUD) Quirks: IPv6 relies heavily on PMTUD. If there are issues along the path, you can have connectivity problems that are hard to diagnose.
ISP IPv6 Implementation: Some ISPs (spectrum) can have less-than-great IPv6 implementations. This can lead to unstable connections when you’re trying to use both IPv4 and IPv6.
Dual-Stack Timeout Issues: When both protocols are available, your devices might try connections on both. If IPv6 is unstable, you’ll experience timeouts and apparent connection failures. THIS MAKES UP FOR ANY & ALL POTENTIAL BENEFITS OF IPv6, WHICH YOU WILL NEVER NOTICE IN EVERYDAY USAGE.
Carrier-Grade NAT (CGN) Interactions: The interplay between CGN for IPv4 and IPv6 routing through your VPN can lead to connection state inconsistencies.

The Practical Solution
You have two main options:

Live In a Nightmare: Dive deep into network engineering, potentially spend $150,000 backhauling fiber to your house to get around your horrible cable company.
A Practical Approach: Click “IPv4 only” in OpenVPN server settings.
Option #1 can gargle my balls.


Setting Up pfBlockerNG for Ad-Blocking in pfSense

Why adblock at the router?
Why not?? Isn’t this beautiful?

louis@happycloud:~/Downloads/frigate$ ping googleadservices.com
ping: googleadservices.com: Name or service not known
Seeing Name or service not known trying to contact a google ad server warms my heart. :D

Ad-blocking at the router level offers several advantages:

Simplicity: Instead of installing ad-blockers on every device, you can block ads network-wide.
Complete coverage: Blocks ads on devices where traditional ad-blockers can’t be installed (smart TVs, Android/iOS apps). Somewhere, there is probably some piece of garbage application that has an ad in it that you can’t install ublock origin onto. What if it were blocked from connecting at the router level?
Control: You can manage internet connectivity and ad-blocking for all connected devices from a single point.
We’ll use two methods for blocking:

IP address blocking - blocking 103.31.6.184
Domain name blocking - blocking googleadservices.com
This dual approach makes sure more effective ad-blocking, as it covers both static IP addresses and changing domain names associated with ad servers.


Step 1: Measure our Baseline

1.1 Install stock Google Chrome

No ad-blocking extensions, no privacy protections. We want to test our ROUTER’S ability to block ads – not our browser’s. The browser is going to be the “constant” here. In an ideal setup, we want to block ads at the router level (which we CAN control) in order to not see ads in random Android apps & unreliable smart TVs (which we can’t always control).

You won’t always be able to block ads with certain hardware or software. And even if you can, can your boyfriend, your mother-in-law, your kids? Imagine having kids that grow up in a household with no ads. :)

Don’t use your normal web browser with all the ad-blocking stuff built-in because then we can’t tell if what we did actually worked. We’re starting by installing stock, vanilla Google Chrome, no extensions installed, and running a couple of quick tests. Something tells me Google’s business model isn’t going to provide us an ad-free web browsing experience by default…


1.2 Run adblock & DNS tests

 

 

adblock-tester.com
d3ward.github.io/toolz/adblock.html -> This project is no longer maintained and has been archived.
dnsleaktest.com
My Initial results:

Ad-block tester: 38 points out of 100
D3Ward Ad Block testing: 6 blocked out of 135
DNS: Using home device (pfSense DNS resolver)
Your mileage will vary.


Step 2: Install pfBlockerNG

 

 

 

Log in to your pfSense web interface.
Navigate to System > Package Manager > Available Packages.
In the search bar, type “pfBlockerNG”.
Find pfBlockerNG-devel and click the Install button (you want the devel version because it receives more updates &, as AvE would say, is more betterer).
Wait for the installation to complete.

Step 3: Configure pfBlockerNG General Settings

 

 

 

After installation, go to Firewall > pfBlockerNG.
Under General Settings:
Enable pfBlockerNG: Make sure this is checked.
Click IP next to general.
For Outbound Firewall Rules, make sure both LAN and OpenVPN interfaces are selected for REJECTING.
I had you set up OpenVPN before pfBlockerNG explicitly because it makes this option automatically be checked for you, but double check just in case!
Click Save at the bottom.

Step 4: Set Up DNSBL (DNS Blacklists)

Navigate to Firewall > pfBlockerNG > DNSBL.
Enable DNSBL: Check this box to enable DNS-based blocking.
DNSBL Mode: Set to Unbound Mode to use pfSense’s DNS Resolver for DNSBL.
Go down to DNSBL Configuration, make sure some random bs IP is in virtual IP address (LIKE 10.10.10.1), this is where we are directing requests to ad-ridden domain names to.

Step 5: Add DNSBL Feeds & IP blocklist feeds (Lists of Ad Domains)

 

 

Let me explain how these feeds work in pfBlockerNG because the interface can be intimidating for a newbie.

The feeds tab has two main sections: IP address feeds at the top (for blocking specific IPs) and DNS feeds at the bottom (for blocking domain names like googleadservices.com).

When you’re looking at the feeds, you’ll see these checkboxes and plus signs that can be a bit confusing. Here’s what they mean:

If you see a checkbox on the left, that means it’s a GROUP of feeds. If you see a blue checkbox next to “PRI1” that means all the feeds under that group are already enabled.
Individual feeds will have their own checkboxes to show if they’re active.
The plus signs let you add new feeds to your configuration.
When you want to add feeds, click the plus sign to add the feed.

For IP blocklists, make sure the action is set to “Deny Both”.

For DNS blocklists, set the action to “Unbound”.

Even if you see something’s already checked, sometimes clicking “Enable All” can catch feeds that weren’t properly activated. I’ve had weird situations where I thought I added everything in a group but missed some - the interface isn’t always super clear about what’s actually enabled.

For what to block: I avoid blocking things like Tor or torrent trackers. Why would you block that? That’s like DDoSing Pornhub - they’re giving you free stuff! One of them blocks AWS, avoid that unless you want non-functional internet (sadly the world runs on AWS whether we like it or not).

It is very easy to block too much and then not be able to log into youtube, receive email, visit your bank, etc. More isn’t better here.

Go to Firewall > pfBlockerNG > Feeds.
Scroll to the DNSBL Feeds section.
Add multiple feeds by clicking on different categories and enabling relevant lists.
For each selected feed:
For DNS block lists, set “Action” to Unbound.
For IP lists, set “Action” to Deny Both.
There is a blue “ENABLE ALL” method at the bottom that will often save you a lot of time.
Recommended categories to add:
Easylist
Malicious
Phishing
Malware
Suspicious
Trackers
Spam (for email)
Avoid adding feeds that might block legitimate services (e.g., AWS, public DNS servers, Tor).
After selecting feeds, click Save to apply these DNSBL lists.
Don’t enable/turn them on one by one. When you click on a list of feeds, note the blue “enable all” button. Don’t be like Louis of 2018 & toggle each line to “on” manually like an idiot (I actually did this :’( )

Step 6: Update and Apply Lists

Navigate to Firewall > pfBlockerNG > Update.
Select “Force” option.
Set “Reload” option to “All.”
Click “Run” to download and update all lists (both DNSBL and IP lists).
This process can take a while.


Step 7: Testing and Verifying Ad-Blocking Effectiveness

 

Clear cache and cookies in your test browser.
Revisit the ad-blocking test sites:
adblock-tester.com
d3ward.github.io/toolz/adblock.html -> This project is no longer maintained and has been archived.
Expected results:

Ad-block tester: Improved score (e.g., 78 out of 100)
D3Ward Ad Block testing: Many more blocked (e.g., 119 out of 135)

Step 9: Implement AdGuard DNS

 

 

 

Visit adguard-dns.io and go to the “Routers” section.
Copy the DNS server addresses that block ads and trackers.
In pfSense, go to System > General Setup.
Uncheck “Allow DNS server list to be overridden by DHCP/PPP on WAN.”
Remove existing DNS servers and add the AdGuard DNS servers. Use what is on AdGuard’s site: at the time of this writing, they were as follows. Only use the below servers if you see them on adguard-dns.io:
Primary DNS: 94.140.14.14
Secondary DNS: 94.140.15.15
You checked AdGuard’s site rather than copy & paste from here, right? RIGHT?
Save changes.

Step 10: Configure the DNS Resolver

 

 

Go to Services > DNS Resolver.
Enable DNS Resolver: make sure this is checked.
Click Enable Forwarding Mode.
Save and apply changes.
Reload the DNS Resolver service.

Step 11: Verify adblocking from Desktop

 

 

 

 

Clear DNS cache and browser data.
Rerun the ad-blocking tests.
Visit dnsleaktest.com and run an extended test to confirm you’re using AdGuard DNS. You should see something like the figure above. Your DNS should be DIFFERENT than it was before! If not, something went wrong.
Redo your adblock test:
adblock-tester.com
d3ward.github.io/toolz/adblock.html
You should see adblocking become even more better, or more betterer as AvE would say, than what you had prior to installing pfBlockerNG, depending on the feeds you’ve chosen.

Step 13: Verify adblock on mobile via VPN







To make sure ad-blocking works on mobile devices connected through VPN:

Clear browser data on your phone.
Disconnect from the VPN we attached to earlier.
Visit the following websites and note the results:
adblock-tester.com – should have horrible results
d3ward.github.io/toolz/adblock.html – also horrible results
dnsleaktest.com – should show AdGuard DNS, same as what you saw in the above figure on your PC
Go over to the OpenVPN app & connect to VPN
adblock-tester.com – should have better results
d3ward.github.io/toolz/adblock.html – should have better results
dnsleaktest.com – should show your mobile provider’s DNS servers
Double-check that you’re using the pfSense DNS on dnsleaktest.com & NOTHING ELSE!! You do not want your ISP’s server, or anyone else’s server, to show up. If in doubt, research the IP address & hostname of the DNS that is coming up.

Compare results to those without a VPN connection.
Expected results:

Much more ad-blocking on mobile when connected to VPN
Confirmation that you’re using AdGuard DNS through the VPN


Step 14: Verify VPN allows connectivity to home network.
Try to visit your router’s IP address https://192.168.5.1/ once you have connected to the VPN – and make sure you are connected to the CELLULAR network only, not your home Wi-Fi!!

Congratulations; you’ve set up an ad-blocking system that blocks a ton of ads before your internet connection even wastes bandwidth loading them, for all devices on your network. Blocking ads in a browser using uBlock Origin is fun, but nothing compares to the feeling of blocking ads they think you can’t block. It’s beautiful. :D This means that even inside of Android apps that have ads, you can block them all—it just takes the right feed. :D

REMEMBER: THIS IS YOUR JOURNEY!!! FIND THE FEEDS THAT MAKE YOU HAPPY, YOU DO NOT HAVE TO USE THE SAME ONES THAT I DID!


Installing Ubuntu Server with RAID 1, LVM, and LUKS Encryption
Now it’s time to install the operating system on our host server. I’ll walk you through the process of installing Ubuntu Server with a nice configuration including RAID 1 for boot drive redundancy, encrypted LVM for flexibility in expanding storage if we move this setup to a larger set of drives, and LUKS encryption for security. This setup makes sure your server can boot even if one drive fails, while keeping your data secure. Even if someone breaks into your house & steals all of your stuff, all they have is encrypted crap. Unless they’re the NSA, in which case you’re screwed, but if you’re reading this guide, you’re probably not that important.


Installing Ubuntu Linux
For our server’s operating system, we’re going with Ubuntu Linux. Why Ubuntu? If you’re watching this, you’re probably more of a newbie than an expert. Ubuntu is user-friendly, has good documentation, and has a huge community ready to help. It’s widely renowned as the first “newbie friendly” GNU/Linux distribution, dating back to 2006 when it was one of the few distros that didn’t require torturing yourself with ndiswrapper to get wifi working. Robert Storey put it best:

“The huge collection of Linux/BSD systems listed on DistroWatch is a testimonial to how difficult it is to make a decision. However, after spending weeks trying to get XYZ distro to recognize your wireless card, it’s really nice to have an OS that just works.”

Imagine having a laptop as your only computer, before smartphones with tethering were widely available. You don’t have access to a wired connection. Where were you getting your drivers from? Maybe you do have access to a wireless connection, but your only CAT5 cable is 5 feet long. And your router is in an un-air-conditioned garage. In the middle of summer. So you go to your 98°F garage, sit on the floor, googling only to find a plethora of threads where elitist douchebags tell you to RTFM to get wifi to work.

And they wonder why people used closed source operating systems…

In 2005, the concept of anything in GNU/Linux “just working” was a joke. If you wanted to burn a CD you had to set up something called SCSI emulation to use the optical drive on your computer. From the ground up, GNU/Linux was fundamentally not designed for normal people. Ubuntu changed that in a radical way and continues to have a reputation for being a newbie-friendly “gateway drug” to GNU/Linux. It’s not the best and it has its flaws, but it is designed and developed with ease of use for normal people in mind. For a beginner’s guide, that matters.


Why Not Arch or Gentoo?
I use Arch Linux now, SuSE from 2002-2004, and Gentoo from 2004-2015. I enjoy making my life difficult for no good reason. In my 30s, I’ve come to realize that I derive sick pleasure from making my life difficult for no good reason; but I wouldn’t recommend that for beginners (or anyone). With Ubuntu, you get a system that’s easy to set up and maintain without the extra hassle, designed to be as idiot-proof as possible, and designed for normal humans to use. If you wish to use another distro, GO FOR IT! There is NO one “right way” to do any of what I am doing here!


Installing with RAID 1: Choosing Your OS Drive
We are going to be using RAID 1. RAID 1 is a mirroring setup, where we use two drives for the operating system instead of one. This means one of the drives can completely fail and the server continues running. I would suggest that you find not one, but TWO SSDs for this purpose. We will be using MDADM for RAID. Ubuntu allows you to do this upon install without having to edit configuration files.


Why software RAID using MDADM instead of hardware RAID with a RAID controller card?
RAID controller cards are for people with datacenters that have hundreds of drives and need maximum performance/resilience for specific applications, that want the task of managing these drives separate from the software running the computer. This was also very useful back when machines were powered by Pentium 1 processors.

NOTE: Some hardware RAID controllers will give you improvements in performance, but it’s not worth the downside. There are controllers where when they fail, you have to replace it with the exact same controller for your setup to work again - aka, digiorno all over again. Using software RAID like MDADM means you can take drives out of a pentium 4 and put them into a macbook and it’ll just detect it & work.

It is 2024, and even a ten-year-old computer will do software RAID just fine with no perceivable penalty in performance.


Why not use RAID built into my motherboard?
That is called “fake RAID.” Fake RAID is cancer. It is not “hardware” RAID, it is just software RAID by another name.

When you create a RAID array using the garbage built into your motherboard, the RAID configuration is sometimes stored in a proprietary format that is only readable by that specific manufacturer’s RAID implementation. I used the word “sometimes” because it depends on your system. I have no idea what system you have. I want ALL of the people reading this to have a system that works if they transfer these drives to another system, not “some” of you. It costs you nothing to use mdadm, which offers certainty of compatibility when you transfer these drives to other hardware.

When certainty & uncertainty have the same price, all other things being equal, I’ll take the certainty!

MDADM software RAID is a standardized system that transfers across computers – I am not using hardware RAID, I am not using whatever RAID is in the BIOS of your computer, because I have no idea what they are using or whether it is something standard or something that will be aggravating later. If you have to take these drives and put them in another computer, there will be less hassle using software RAID than there is using hardware RAID, it’s literally plug and play (well, you may have to use a liveCD to run grub-install to register the bootloader with the new machine’s UEFI, but… The RAID part will work at least!).


Drive recommendation for OS:
We’re going to have two drives in RAID 1. You can use more if you like – RAID 1 need not be two drives! I like Micron SSDs; they have always had consistently lower failure rates than Samsung’s budget “EVO” line for me with regards to NVME devices. I’ve RMA’d the same 2 TB Samsung EVO 970 five times now… Five… Times. You can get two budget 4 TB SSDs for under $500 now – I recommend these.

We are going to be using these SSDs for virtual machines that perform many tasks. Here are some of the storage-intensive ones:

Self-hosted mail. Your inbox may be 50+ GB like mine.
Complete phone backup of everything – can easily eclipse 2 terabytes. Mine is 1.4.
FreePBX phone system – call recordings over time can go over 50 GB easily.
I suggest buying drives for your operating system disk that are considerably fast and have enough space to store all of this. With regards to security camera recordings, and the backup of your 40 terabytes of recipes stored as .mkv files – that, we’ll do on an array of hard drives. You don’t need to get SSDs.


RAID IS NOT A BACKUP!
IMPORTANT NOTICE: RAID 1 IS NOT A BACKUP!

Many people incorrectly believe that RAID 1 is a “backup.” It is not! RAID 1 sets up your machine so that the operating system is installed on TWO drives rather than one, with each drive being an exact mirror of the other. This way, if one drive fails while you’re using your server, it will still run. Think of RAID 1 like the green goo you can put in your tire to plug up a hole, or a spare wheel, allowing you to limp to a service center for repairs.

Here are a few reasons why RAID 1 is not a backup:

Backups allow you to restore your system if you accidentally mess something up. RAID 1 is a perfect mirror, so it applies to everything you break.
RAID 1 means you’re attaching two hard drives to your computer to install the operating system on instead of one. These drives are both connected to the same computer. If your computer’s power supply fails and sends incorrect voltages to the drives, both get fried.
When one drive in a RAID 1 array fails, the other often fails soon after, especially if they’re the same brand and were purchased at the same time.
RAID 1 works so well that you might not notice when one drive fails until the second one also fails, leaving you with no data.
NOTE: MDADM does work well enough that you won’t tell when a drive fails. Later in this guide we’re going to set it up so that your machine is constantly checking & emails you the moment there is any issue with your drive using mdadm’s monitor command.


Step-by-Step Installation Guide
What you should have

Two identical SSDs (e.g., Samsung 870 EVO 250GB), but bigger will be better here since we’ll be using this to backup everything on your phone + many other things.
A USB drive to put the Ubuntu installation image on
An old computer to use as a server (even a 10-year-old desktop or laptop can work)

 

 

 

 

 

 

 


24. Prepare the Installation Disk
Warning: This process will erase everything on the USB drive.

Insert a USB flash drive (at least 4GB in size) into your computer.
Go to ubuntu.com and download the LTS (Long Term Support) version of Ubuntu Server.
Use one of the following methods to write the Ubuntu image to the USB drive:
Windows:

Download and install Rufus.
Open Rufus and select your USB drive.
Click the “SELECT” button and choose the unzipped .img file you downloaded.
Click “Start” and let Rufus create the bootable USB.
GNU/Linux or macOS:

Open the terminal and type the following command:

sudo fdisk -l
Make note of drives in the system.

Plug in the flash drive.

Open the terminal and type the following command again:

sudo fdisk -l
Make note of the drive that was not present before.

Double-check size/brand/model to make sure this new device is the device you plugged in.

Run the following, replacing /dev/sdX with your drive, and replace the ubuntu-server.iso file with the filename of your image file. Make sure you use the right PATH, that is the directory your image is in.

sudo dd if=/path/to/ubuntu-server.iso of=/dev/sdX bs=4M status=progress
Your bootable USB drive with Ubuntu Server Linux is now ready for use!


25. Boot from the USB Drive

 

Insert the USB drive into your server.
Power on the server and enter the boot menu (usually by pressing F12 or another function key).
Select the UEFI option for your USB drive.

26. Begin the Ubuntu Server Installation

 

 

Choose “Try or Install Ubuntu Server” from the boot menu.
Select your language and keyboard layout.
Choose “Install Ubuntu Server” (not the minimized version).
Select “Search for third-party drivers” for better hardware support. Don’t check this box if you want to live Richard Stallman’s ethics. Check this box if you want to reduce the chances of random things in your computer not working. I check the box. I’m going to hell, I know….

27. Configure Network


4.1 Why a Static IP?
We are going to set up a server that we are going to consistently access. This means we always want it to be at the same place.

Imagine trying to deliver mail to someone who lives on 20 Main Street today, and 90 Chandler Avenue tomorrow. Imagine trying to frequent a restaurant whose address changes every week. It would be annoying, inconvenient, and perhaps downright impossible.

We want our server to always be at the same address. The “D” in “DHCP” means “dynamic” – as in, changing. We don’t want that. We want a “static” IP, meaning it does NOT change.

When setting up your server, we need to give it a static IP, so we always know where to find it, and it never changes. How do we know what IP to give it? Go back to pfSense’s DHCP server configuration page & you can find it by going to Services —> DHCP Server. The “subnet range” tells you the list of available IPs. Keep in mind that you cannot use the IP address of your pfSense router here.

Router Gateway: My router’s IP is 192.168.5.1. This is the gateway address.
Address Pool Range: My address pool range is from .15 to .245, leaving .246 to .254 and .2 to .14 available. This setup provides a buffer of IPs for servers and other devices.
Why the Buffer? I don’t want any conflicts where someone plugs in their computer while mine is rebooting and steals my IP. We will be setting up STATIC MAPPINGS so that nobody else can grab the IP address of my server – the IP we choose for our server will be reserved for our server’s specific network interface card and not some hated brother in law that thinks he’ll play games when your spouse has him over. However, this is still good practice.


4.2 Choosing a Static IP

 

 

 

 

 

For my servers, I pick an IP between 192.168.5.2 and 192.168.5.14. This ensures no one else can sneakily take my server’s IP while it’s rebooting.

In your pfSense router, go to Services > DHCP Server.
Understand your subnet. For example, 192.168.5.0/24 covers IPs from 192.168.5.1 to 192.168.5.254
Your router’s IP is typically 192.168.5.1. We can’t use that. Since we made the address DHCP pool range 192.168.5.15 192.168.5.245, this means that we have 192.168.5.2 through 192.168.5.14 free – no computer connecting with DHCP (which is the default for 99.9999% of all network devices in your home) will be using these, so they’re free for the taking.
Choose the network interface that’s connected (usually the one that has already received an IP via DHCP).
Change the configuration from DHCP to Manual:
IP Address: Choose an address outside your DHCP pool (e.g., 192.168.5.2)
Subnet: Usually 255.255.255.0 (or /24 in CIDR notation)
Gateway: Your router’s IP (e.g., 192.168.5.1)
Name servers: Use your router’s IP as the DNS server

Please note: if you skip step 4 by choosing Continue without network, you not be able to set up your internet connection later.


28. Prepare the Drives

 

 

 

 

 

 


5.1 Format the drives
In the installer, locate your two SSDs (ignore the USB installer drive).
For each SSD:
Select the drive and choose “Reformat”.
Select “Use as boot device” – this will create an EFI partition on each.

5.2 Configure EFI Partitions

 

 

 

 

 

 

For each SSD:

Locate the automatically created EFI partition (usually 1GB).
Edit the size to 512M.
Make sure it’s set to mount at /boot/efi.

5.3 Create Boot Partitions for RAID

 

 

 

 

On each SSD:
Create a new 1GB partition.
DO NOT FORMAT IT. CHOOSE "Leave unformatted".
DO NOT CHOOSE A MOUNT POINT. This is important for setting up RAID 1 later.
Set Up RAID 1 for /boot

 

Select “Create software RAID (md)”.
Choose both 1GB partitions you just created (one from each SSD).
Set RAID Level to “RAID 1 (mirrored)”.
Name it “bootraid” or something meaningful to you.
Select “Create”, hit enter.

5.4 Create Root Partitions for RAID

 

 

 

On each SSD:
Create a partition using all remaining space. Don’t fill in the “size” text box; it will automatically use the rest of the space on the drive.
DO NOT FORMAT IT. CHOOSE "Leave unformatted".
DO NOT CHOOSE A MOUNT POINT. This is important for setting up RAID 1 later.

5.5 Set Up RAID 1 for Root

 

Select “Create software RAID (md)” again.
Choose both large partitions you just created.
Make sure RAID Level is set to “RAID 1 (mirrored)”.
Name it “osdriveraid” or something meaningful to you.
Go to “Create” & hit enter.

5.6 Configure the /boot Partition

 

Select the “bootraid” you created.
Format it as ext4.
Set mount point to /boot.

5.7 Set Up LVM on Root RAID

 

Select the “osdriveraid” you created.
Choose “Create volume group”.
Name it “ubuntuvolumegroup” or something meaningful to you.
When selecting the device for the LVM, you’ll encounter a bug in the installer: > The installer will show multiple devices without clear identifiers. This is a known issue that persists in the non-beta release of a stable, mission very important server operating system. Welcome to the world of open source software; this is part of the fun of using open source! Remember: it wouldn’t be open source if it worked!
To select the correct device:
Look for the option that’s around the size of your install (e.g., 231 GB for 250 GB SSDs).
Choose the largest option, which should correspond to your RAID 1 array for the root partition.
Ignore the smaller sizes, as they likely represent other partitions or devices.
Pray.
After selecting the correct device, proceed with creating the volume group.

5.8 Create Encrypted Volume
With the LVM volume group selected, choose “Create encrypted volume”.
Set a strong password. Consider using a password manager.
It’s recommended not to create a recovery key, as this could be a potential security risk.
Optionally, create a recovery key. If you do this, realize the recovery key can be used to decrypt your volume. Don’t do this unless you have a place to hide it that not even your cat can get to!

5.9. Create Logical Volume for Root
Select the encrypted volume you just created.
Choose “Create logical volume”.
Name it “ubunturootvolume” or something meaningful to you.
Use the maximum available size.
Format it as ext4.
Set the mount point to / (root).

5.10 Review and Confirm
Double-check your configuration. For two 250 GB SSDs, it should look like this:
Root (/): ~231GB on encrypted LVM which is on RAID 1
/boot: ~1GB on RAID 1
/boot/efi: 512MB on each SSD
If everything looks correct, click “Done”.

5.11 Complete the Installation
Carefully review the summary one last time. Remember we are erasing everything on these drives, to a point where even Rossmann Repair can’t recover it. If you create an encrypted volume, write over it, and then want the data back… good luck with that one.
If you’re sure you want to proceed, click “Continue”.
Follow the remaining Ubuntu Server installation prompts.
Set up your username.
Install OpenSSH server.
NOTE: Installing OpenSSH allows you to remotely access your machine to install things, use it, mess with it, etc, rather than sit in front of your server in your unairconditioned garage when it’s 117f outside. When you see me on video installing things via terminal, I am almost never in front of the actual machine(or vm) I am using, I am remoting in using ssh.

NOTE: Do not install Docker via Snap in the next menu when it asks you to. We will install Docker later, and it won’t be the miserable snap version of DOCKER_. If you install Docker using Snap accidentally, this is understandable. If you install docker via snap by CHOICE, you’ll be in hell, & you’ll have earned it.


5.12 Reboot & log in
Click reboot now at the end.
Once it is done shutting down Ubuntu Linux, unplug the installation USB.
When it boots up, it will ask for the encryption password to unlock the root partition, type this in.






5.13 Set Up Static IP Mapping in pfSense (Post-Installation)

Set Up Static IP Mapping in pfSense
Log into your pfSense router.
Go to Diagnostics > ARP Table.
Find the MAC address associated with your server’s IP (e.g., 192.168.5.2). Mine was e0:d5:5e:a8:7f:b5.
Go to Services > DHCP Server.
Scroll to the bottom and click “Add static mapping”.
Enter the MAC address and IP address of your server.
Figure 17: This is what my setup looks like when I’m done configuring my partition structure. Yours should resemble mine. Ubuntu makes it as difficult as possible to use encrypted LVM with RAID 1 on boot devices, but we can beat their interface with some good ol’ ingenuity.

Give it a descriptive name (e.g., “Happy cloud server static IP”).
Save and apply changes.

Identifying Devices on Your Network
Let’s take a quick break to discuss the importance of static mappings, hostnames, and the DNS resolver.

What you type into the hostname field when setting the DHCP static mapping in DHCP server settings is what you can use to connect to the device instead of the IP address. For instance, if you set the hostname to happycloud, instead of having to type 192.168.5.2 to connect to this device, you can type happycloud.home.arpa.

By default, on pfSense installations, the default domain is home.arpa. When you combine the hostname of happycloud with the domain of home.arpa, you get happycloud.home.arpa.

This is more convenient for connecting to devices because it is easier to remember happycloud than it is to remember 192.168.5.2 for sane people, who reserve their brains for useful data rather than useless macbook trivia. Further, similar to dynamic DNS, if you change the IP address of this server later, all of your services & bookmarks that point to this server do not have to be changed!

You can name your servers however you want! You can choose IP addresses for your servers however you want! I will be using the same IP addresses & hostnames/domains throughout this guide so it is easy to follow, but you don’t HAVE to follow mine!






Why ISC DHCP Matters in pfSense (and How to Set It Up)
The world wants you to switch to Kea DHCP, but there’s a very good reason we’re using ISC instead. It does something important that new DHCP server doesn’t. Let’s get into it.


Why ISC DHCP Is Actually Useful
Hostname Resolution: Use hostnames instead of memorizing IP addresses.
Works with DNS Resolver: Registers DHCP stuff automatically! You know, like it should.
Simplifies Things: Makes managing your network a lot easier.

Setting Up ISC DHCP in pfSense

29. Make Sure You’re Using ISC DHCP
Log into pfSense.
Go to System > Advanced > Networking.
In DHCP Server, select ISC DHCP.
If it complains about deprecation, just ignore it. Click the checkbox to ignore the annoying warning.
Hit “Save”.

30. Configure DNS Resolver
Go to Services > DNS Resolver.
Check these boxes:
☒ “Register DHCP leases in the DNS Resolver”
☒ “Register DHCP static mappings in the DNS Resolver”
☒ “Register connected OpenVPN clients in the DNS Resolver”
Save and apply changes.

31. Set Your Domain
Navigate to System > General Setup.
Set your “Domain” (like “home.arpa” or “local”).
Save if you made changes.
This setup lets you use hostnames for all your devices, static IPs, and even VPN clients. It’s simple, it works, and it’ll save you a headache later. Sometimes the old way just works.

Static mappings make sure that this IP address of 192.168.5.2 is reserved for this computer to connect to, so that no other device can take it (unless they are spoofing MAC addresses but if someone inside your house is doing just to mess with you, you have bigger problems, that likely end in them getting punched in the mouth).

NOTE: Static IP mappings aren’t a big deal when you have a few phones & game consoles attached to your network at home. IF you are running a server, you are running something where clients(aka other phones/computers) are going to want to consistently know where to access it.

Think of your server like your favorite store. When you visit, do you want to have to look through maps to figure out what address they changed to that day? You could… but… wouldn’t it be better if they were at the same place each time you needed to go?

You’ve now set up an Ubuntu Server with a redundant, encrypted secure storage configuration. This setup gives you:

Boot drive redundancy with RAID 1
Flexibility for future storage management with LVM – we can resize this later if we want to get a bigger drive setup.
Enhanced security with full-disk encryption (except /boot and /boot/efi).
There are the “uhm akshually” people who will say that if you don’t encrypt boot there’s no point in all of this… just shut up.

Why I Used Virtual Machines Instead of Docker for Some Parts of My System

FEEL FREE TO SKIP THIS SECTION & SCROLL DOWN TO “Understanding the basics of Docker” section
This is another section that is completely unnecessary to read if you simply want to get to a working system. Feel free to fast forward to the “Understanding the basics of Docker”. This is here to provide insight into why I structured the guide the way I did.

Docker is a great way to managing programs in lightweight, isolated environments. It changed how sysadmins deploy and maintain their systems. Virtual machines are going out of fashion for many sysadmins; but in this guide, you’ll notice that I’ve grouped certain services into virtual machines instead of using Docker for everything. Let me explain why


32. Building My System Piece by Piece
Back when I started getting into self managing my own servers 15 years ago, my setup wasn’t built all at once. It was cobbled together using the hardware I had lying around; old laptops, physical servers & spare drives. As these machines aged, broke, or were bashed in with a titanium nightstick when they frustrated me, I started turning their hard drives into virtual machines. This was as simple as using ddrescue to create an image of the working hard drive, then using Virtual Machine Manager to run that image.

Why not Docker? By the time docker even came out(around 2013), I already had 3 virtual machines that were created from disk images of machines that were running in my closet or my store. At the time, Docker didn’t even exist. Rebuilding everything using docker from scratch once it came out wasn’t an efficient use of time while running a business & wasting most of my spare time fighting my state’s incompetent government.

33. Time-Efficient Migration from Physical to Virtual
Taking a physical server and turning it into a virtual machine takes no effort.

Pull drive out of physical server.
Run ddrescue -f -d -r 3 /dev/sdb phonesystem.iso
Open virtual machine manager
Enter a few commands in terminal to create a bridge network interface so the virtual machines work; once done, I never have to do this again for any other virtual machine.
Import the phonesystem.iso file as a virtual machine.
Mess with BIOS/UEFI settings if necessary in virtual machine manager to get it to work.
Assign the virtual machine the amount of CPU cores/RAM I think it should have based on what it is doing.
Run it.
Be happy.
It only takes a few seconds to type the commands & click the icons necessary in virtual machine manager. Compare that to re-architecting the entire system for Docker: it would have taken way more effort, downtime, etc. for an improvement in performance I will never notice as a person who has a few users for my server.

Some of these servers were running years before Docker was a thing, & fixing what wasn’t broken made no sense. Virtual machines offered a way to keep my systems running as they were once the hardware died & have them set to back up with no extra work on my part.

Over the years, I changed to using programs that were in docker exclusively. I went from a normal nextcloud deployment where I manually installed everything from scratch(including dependencies) to immich for images which was all docker. I went from self-managed email where the individual components(mailcot, dovecow, mysql, rspamd, etc.) were all installed from scratch to mailcow. Along the way, I just installed the dockerized version of the program on the virtual machine that was assigned to that “group” of services


34. Certain Programs Aren’t Built for Docker
Not every program is Docker-friendly. For example:

FreePBX (or PBXinaflash): You could theoretically create a custom Docker setup for these, but it would involve a ridiculous amount of work with little to no benefit for someone with my number of users(1, me, or 1 or 2 other people sometimes). For my use case (& most home users), the performance penalty of using FreePBX in a virtual machine instead of dockerized is as noticeable as using Gentoo Linux with emerge to compile the entire thing from a stage 1 tarball vs. using gentoo with apt to install programs.
Home Assistant: The developers themselves recommend using their pre-built VM image (HaOS) instead of Docker. If the devs think it’s better, I’m not going to argue. I can barely write a zfs health monitoring email script. Who am I to argue with the developers of the best home automation software on earth on the best way to run their program?
Even if I wanted to use Docker for everything, I’d still have at least two VMs running. Adding another one or two doesn’t bother me.


35. Idiotproof backups - the most important one
This is a beginner’s guide. Backing up Docker volumes, containers, networks, images, and configs is 100% doable. But let’s be honest, it requires some degree of competence. Backing up a virtual machine, on the other hand, is completely idiot-proof.

A virtual machine backup is just a single .qcow2 disk image and a single .xml configuration file. Drag and drop those two files to another system, import them into Virtual Machine Manager, and the virtual machine runs.
There’s no need to rebuild Docker containers, recreate volumes, or edit docker-compose.yml files. It’s so simple that someone with absolutely no technical expertise could do it in one click.
Infact it is so easy that even I can do it. If I can do it, it is truly idiotproof.
The backup script I provide is one I use myself. Once a week, it backs up all of my virtual machines as well as their configuration files to a ZFS pool which will continue running even if several hard drives fail. If I screw something up, it is two terminal commands or a few clicks in the GUI & I’m back up & running as if nothing stupid ever happened.

For beginners, when it comes to backups, simplicity is priceless.

Added complexity means you are less likely to use your backup system & less likely to understand how restoring from a backup works.


Why this guide uses virtual machines
In this guide, I’ve grouped services into virtual machines because it mirrors how I built my system over the past 15 years. This approach makes it easier for total beginners to back up and restore their setups without worrying about the complexities of Docker. Here’s how I’ve organized the VMs:

Android Services: Alternatives to Google Drive, Google Photos, and Google Docs.
Identity and Communication Services: Alternatives to Gmail, Google Calendar, Google Contacts, and Google Chrome’s password manager.
Phone System: FreePBX for managing calls.
Home Automation: Home Assistant for smart home management.

You do not have to do anything this way if you don’t want to.
You’re welcome to adapt this setup, or not. If you prefer Docker, you can combine many of these services into one host system. However, I still recommend using virtual machines for the following:

FreePBX: The extra effort required to make this work in Docker isn’t worth it.
Home Assistant: The HaOS image is the easiest and most reliable way to run Home Assistant, as per the developers’ recommendations.
This guide wasn’t about doing everything new - it was about all of you asking how I had set up my system. Since my system works for everything under the sun & has continued to for longer than I’ve been allowed to buy alcohol, I keep it going.


Understanding the basics of Docker

FEEL FREE TO SKIP THIS SECTION & SCROLL DOWN TO “Configuring Our Server’s Networking for Virtual Machines” section
You do not need to read this section to install the software in this guide. You can simply copy & paste along commands as I provide them to you, or follow the documentation from the program’s developers. This section is not required reading, but rather here to help you understand the how and the why behind the installation methods for the programs we’re installing so you learn as you go - if you’re interested. If not, skip ahead to “Configuring Our Server’s Networking for Virtual Machines”

We are going to use docker to install a program called mailcow. Before getting started installing mailcow, I want to go over what docker is & how it works.

You do not need to be a genius linux sysadmin at creating your own docker containers & setups to use it, but you should have some clue what it is or what happens when you type docker compose up to run something! Docker massively changed how sysadmins run & deploy software. It’s the engine behind many modern self-hosted solutions like Mailcow, Immich, Bitwarden, Frigate, & OnlyOffice. It gets rid of one of the single largest pain points of releasing(or using, or installing) software on Linux: dependencies. Before getting into what Docker is, let’s go over dependency hell.



What Are Dependencies and Why Do They Cause Problems?

Understanding Dependencies
A dependency is software/libraries/frameworks that have to be installed for the program you are installing to work. Let’s say you’re installing a web application written in PHP; it might need a specific PHP module or a specific version of PHP.

If you don’t have that version of PHP installed, the application won’t work.
If you don’t have PHP installed, the application won’t work.
If you want to use an application that requires a different version of PHP on the same machine….
and so on & so forth.



The Dependency Hell of the 1990s
Before modern package managers like apt used by Debian(and 6+ years later, ubuntu) or emerge (Gentoo), installing software on GNU/Linux would require manually finding & installing specific dependencies. Here’s what this hell was like:

You downloaded a .tar.gz file that was the source code of the program you wanted to install, called rabbitholetohell.
You ran ./configure & it told you you’re missing libshit.
You foundlibshit, downloaded it, and discovered it required (libpiss).
You found libpiss but learned that libpiss needed version 1.2 of libpuke and your computer had version 1.3 of libpuke installed.
Downgrading from version 1.3 of libpuke to version 1.2 of libpuke breaks your entire system.
User throws keyboard at wall & switches back to windows and says forget GNU/Linux for life.
If the user is a sysadmin, they curse and figure out how to make it work because this is their job, wasting tons of time.
This was called dependency hell, where each dependency needed more dependencies. it’s what eli the computer guy would correctly call the rabbit hole to hell

Tools like apt came along in the late 90s. Instead of dependency hell, you typed apt install rabbitholetohell -y & it just installed rabbitholetohell. It installed all the dependencies, & their dependencies, and it installed the right ones. It was beautiful…

Yet, even with tools like apt to make installs simpler, problems came up if multiple applications needed different versions of the same dependency. For example:

PHP Example: Suppose you wanted to run two applications:
App 1 requires PHP 7.4.
App 2 requires PHP 8.1.
Your system can only have one version of PHP installed at a time, and switching between versions was a rabbit hole to hell


Why This Is a Nightmare for Software Maintenance
Dependencies can become a serious problem over time:

Conflicting Requirements: If program A needs libshit version 1.2 & program B needs libshit version 2.0, your system can break when one application upgrades.
Complex Upgrades: Updating dependencies for one application can & will cause another application to stop working. This is called dependency breakage and they are another common cause of chasing rabbits all the way to hell.
System Decay: Over time, manually managing dependencies can lead to a bloated, unstable system full of broken packages, outdated libraries, & leftover files.
Version pinning misery: apt lets you install specific versions of packages but managing version conflicts becomes timewasting, dangerous, & difficult when dependencies span dozens of packages with intricate relationships. As a newbie, you are likely going to break your system. As an experienced sysadmin… they still broke their systems….

How docker solves this mess
Docker containers solve these problems by isolating dependencies for each application. Here’s how it works:

Per-Application Environments: Each Docker container includes everything an application needs to run from the application code, runtime, & all dependencies. These are packaged together in the Docker image.
Example: If one application needs PHP 7.4 and another needs PHP 8.1, you can run both simultaneously in separate containers without conflict, on the same computer.
I am not talking about on separate virtual machines. I mean on the SAME HOST OPERATING SYSTEM. Two versions of PHP; or ten if you wanted. and no issues. no conflicts. No rabbit, & no hell :)
Immutable(unchangeable): Docker images are immutable snapshots. Once built, the dependencies in an image don’t change, so the application runs consistently every time. It’s not like an operating system update where package A may not be updated but package B is, and package A depends on a specific version of package B so everything breaks.
No System-Wide Conflicts: Docker containers don't mess with each other on the host system. The PHP version inside the container for nextclouddoesn’t affect the PHP version on the host, or in the container for magento.
Simple Upgrades: If you need to update an application you just type docker compose pull when it’s not running & it just updates… seamlessly. If it fails or the dev messed something up, you can go back to a previously installed image without messing up other applications.
Portable: Docker makes sure that the program & its dependencies work the same way on ANY system; whether it’s your personal server, a cloud provider, or your friend’s gaming PC.

Why docker has exploded in popularity for small open source projects

Developers get less complaints from users
The biggest complaint by far that many open source projects get is I tried to install abc program & get xyz error. It is the bane of open source software developer’s existance, until they stop caring about their users entirely. This is often the only way to stay sane in a world where “users”(NOT “customers”), who pay the developers $0, expect unlimited tech support & handholding as well as a one year lesson in GNU/Linux systems administration so they can install a photo gallery.

This sucks.

With Docker, for a developer to hand off a program running on their server to your server, the dev only has to provide you the following:

Docker image of your application
The associated Docker Compose docker-compose.yml file
Instructions or files to set up storage & networking.
If you want to copy the files over that the service was saving that are unique to you, the docker volume.
Tell you to edit xyz content in a docker-compose.yml file so the software is set to your specific need.
Tell you to type docker compose pull & docker compose up -d
Never hear complaints from you again.
The Docker image contains the program & its environment, which makes sure the software runs the same on their server as it does on yours.

AKA, the developers can provide me a COMPLETELY IDIOTPROOF copy of their software that is so easy to install even I can’t screw it up. Once they get it to install on THEIR system - they know it’ll install on mine.

The docker-compose.yml file explains to docker & your computer how to “deploy” the program & has details about Docker networks (e.g., how the containers communicate) & Docker volumes (for storing data that persists outside the container).


Docker makes what used to be miserable very easy
You can run Mailcow (which uses PHP 7.4 for its web interface) alongside OnlyOffice (which needs PHP 8.1) on the same server without issues.
When setting up something like Immich, you don’t need to worry about Node.js versions conflicting with other apps. The devs use Docker to bundle the correct version for you. You don’t have to RTFM to figure out the right version of libshit to install anymore - the developer does that once, and then it’s set for all of their users.
If a new version of Bitwarden requires updated dependencies, you update the Docker container, leaving the rest of your system untouched.
Docker turns what used to be a nightmare into a manageable, predictable process that isn’t miserable.


36. How Docker Works
Docker simplifies running software by packaging everything the software needs into one neat bundle. It does this using containers which are lightweight standalone environments that share the host system’s resources but remain isolated.

This is like a virtual machine, but without the baggage of needing its own operating system. Docker containers run on a shared kernel, making them much faster and lighter. If you ever enter a docker container, you will notice that almost no programs or commands are available besides the bare minimum necessary to do the job. See below:

louis@ultimatebauer:~$ docker exec -it frigate bash
root@174eb3845d50:/opt/frigate# nano file.log
bash: nano: command not found
root@174eb3845d50:/opt/frigate# vi file.log
bash: vi: command not found
root@174eb3845d50:/opt/frigate# vim file.log
bash: vim: command not found
root@174eb3845d50:/opt/frigate# emacs file.log
bash: emacs: command not found
root@174eb3845d50:/opt/frigate# ip addr show
bash: ip: command not found
root@174eb3845d50:/opt/frigate#  you really don't have shit in here besides exactly what you need to run the application, do you? run nano you prick!
root@174eb3845d50:/opt/frigate I’m afraid I can’t do that, dave


37. What Are Docker Images?
A Docker image is a blueprint on how to install the program. It has the instructions, files, & dependencies necessary to create a working environment for a piece of software. Think of it like a frozen dinner if they weren’t poisonous to your health. Everything you need is pre-packaged, & all you have to do is microwave it (or, in this case, “run” the image; please don’t try to microwave a GNU/Linux computer, as tempting as it might be when it doesn’t work) to get the app running.

Example: A Nextcloud Docker image includes the Nextcloud app, its web server, and everything else it needs to limp. I won’t use the word “run” to describe nextcloud…

38. What Are Docker Containers?
A Docker container is a running instance of a Docker image. Using the frozen dinner analogy, if the image is a boxed meal in a freezer, a container is a meal served hot & ready to eat. You can run many containers from the same image just like you could cook multiple identical dinners from the same recipe.

For instance, mailcow is not a mail “program” so much as it is an amalgamation of a bunch of programs necessary to run a mailserver.

On my mailserver, you can see a list of all the different containers that run for mailcow when I run docker ps -a


Example: mailcow container guide

Mail processing
postfix: The program that sends emails
dovecot: The program that receives emails & stores them & categorizes them by user, inbox, email address, folder, etc.
rspamd: anti-spam controls
clamd: scans attachments for viruses

Web & Interface
sogo: webmail dashboard for checking email/calendar/contacts in browser
phpfpm: for web interface

security & monitoring
watchdog: The health monitor
acme: Handles SSL certificates
netfilter: Blocks bad actors
unbound: helps route messages correctly

Helper Services
solr: Makes searching through your email faster
olefy
dockerapi:
Think of Docker containers like having separate tiny computers inside your main computer that are barebones and only include the minimum necessary for each function to work. They each work independent of each other to minimize the likelihood of something screwing up while also allowing you the ability to experiment without destroying your entire system.

Containers are not persistant. This means what happens in the containers stays in the container until you restart it. Once you restart the container, any changes to files you have made are GONE. PERSISTENT storage occurs in docker volumes.

Each container has its own:

Space to run programs
Network connection
File storage
Settings
Installed programs
Unlike full virtual machines (which are like having complete separate computers), containers share the main operating system’s foundation (the host’s operating system kernel), making them much lighter and faster to start up.

For example, in mailcow:

The postfix container only knows about sending/receiving mail
The rspamd container is only for filtering junk
The clamd container is only there to scan for viruses
They can’t interfere with each other, but they can communicate through specific “doorways” (network ports) when needed. If something goes wrong with one container, it doesn’t affect the others - just like one apartment’s plumbing problem doesn’t affect the other apartments (hopefully).

If you need to upgrade or fix something, you can work on one container without messing with everything else.

louis@mailserver:~$ docker ps -a
CONTAINER ID   IMAGE                    COMMAND                  CREATED       STATUS                  PORTS                                                                                                                                                                                                                               NAMES
aca88eab00b0   mailcow/watchdog:2.05    "/watchdog.sh"           11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-watchdog-mailcow-1
012debb1f557   mailcow/acme:1.90        "/sbin/tini -g -- /s…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-acme-mailcow-1
d33aa2bb976b   nginx:mainline-alpine    "/docker-entrypoint.…"   11 days ago   Up 24 hours             0.0.0.0:80->80/tcp, :::80->80/tcp, 0.0.0.0:443->443/tcp, :::443->443/tcp                                                                                                                                                            mailcowdockerized-nginx-mailcow-1
7bc85825c0b1   mailcow/rspamd:1.98      "/docker-entrypoint.…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-rspamd-mailcow-1
958d3ba45877   mcuadros/ofelia:latest   "/usr/bin/ofelia dae…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-ofelia-mailcow-1
a99f82d2b36a   mailcow/phpfpm:1.91.1    "/docker-entrypoint.…"   11 days ago   Up 24 hours             9000/tcp                                                                                                                                                                                                                            mailcowdockerized-php-fpm-mailcow-1
b8c6df6a7303   mailcow/dovecot:2.2      "/docker-entrypoint.…"   11 days ago   Up 24 hours             0.0.0.0:110->110/tcp, :::110->110/tcp, 0.0.0.0:143->143/tcp, :::143->143/tcp, 0.0.0.0:993->993/tcp, :::993->993/tcp, 0.0.0.0:995->995/tcp, :::995->995/tcp, 0.0.0.0:4190->4190/tcp, :::4190->4190/tcp, 127.0.0.1:19991->12345/tcp   mailcowdockerized-dovecot-mailcow-1
e3b09c799a7c   mailcow/postfix:1.77     "/docker-entrypoint.…"   11 days ago   Up 24 hours             0.0.0.0:25->25/tcp, :::25->25/tcp, 0.0.0.0:465->465/tcp, :::465->465/tcp, 0.0.0.0:587->587/tcp, :::587->587/tcp, 588/tcp                                                                                                            mailcowdockerized-postfix-mailcow-1
faece81357e3   mailcow/solr:1.8.3       "docker-entrypoint.s…"   11 days ago   Up 24 hours             127.0.0.1:18983->8983/tcp                                                                                                                                                                                                           mailcowdockerized-solr-mailcow-1
76c9f63fa50d   mariadb:10.5             "docker-entrypoint.s…"   11 days ago   Up 24 hours             127.0.0.1:13306->3306/tcp                                                                                                                                                                                                           mailcowdockerized-mysql-mailcow-1
930a7e0acff6   redis:7-alpine           "docker-entrypoint.s…"   11 days ago   Up 24 hours             127.0.0.1:7654->6379/tcp                                                                                                                                                                                                            mailcowdockerized-redis-mailcow-1
8bbcbe5ebefb   mailcow/clamd:1.66       "/sbin/tini -g -- /c…"   11 days ago   Up 24 hours (healthy)                                                                                                                                                                                                                                       mailcowdockerized-clamd-mailcow-1
9070a5ba3fb0   mailcow/olefy:1.13       "python3 -u /app/ole…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-olefy-mailcow-1
893f2ff1f952   mailcow/dockerapi:2.09   "/bin/sh /app/docker…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-dockerapi-mailcow-1
6781988f3409   mailcow/sogo:1.127.1     "/docker-entrypoint.…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-sogo-mailcow-1
464ca438b4c2   mailcow/unbound:1.23     "/docker-entrypoint.…"   11 days ago   Up 24 hours (healthy)   53/tcp, 53/udp                                                                                                                                                                                                                      mailcowdockerized-unbound-mailcow-1
373c1b7c5741   mailcow/netfilter:1.59   "/bin/sh -c /app/doc…"   11 days ago   Up 24 hours                                                                                                                                                                                                                                                 mailcowdockerized-netfilter-mailcow-1
6931fc976572   memcached:alpine         "docker-entrypoint.s…"   11 days ago   Up 24 hours             11211/tcp                                                                                                                                                                                                                           mailcowdockerized-memcached-mailcow-1
louis@mailserver:~$ 

39. What Are Docker Networks?
Docker allows containers to communicate with each other & the outside world using networks. By default, the containers can access the internet. Custom networks allow you to connect certain containers while keeping them separate from others.

For instance, in mailcow docker networks make sure the mail server can talk to the database container securely without exposing the database to the entire internet.


40. What Are Docker Volumes?
A Docker volume is where data generated by a container is stored. Think of a docker container like a computer booting up from a read only floppy disk. Whatever you ran in your programs is gone the second you reboot the computer. The docker volume is the second disk in the computer that you can write to so that you can save things. Containers are where programs run (postfix, dovecot), and volumes are where things are stored (emails, pictures, videos, etc.). Volumes make sure that important data persists even if the container is removed or restarted.


Volume examples with different programs:
The docker-compose.yml file is what tells docker how to set up everything. In frigate, we are not creating docker volumes. Rather, we tell docker to map a directory on the host computer inside the docker container. Look here:


docker program that does not use docker volumes
In this file, the container “frigate” specified on line 4 by container_name, we do not have any docker volumes specified. Under services we specify our containers. There are no docker volumes specified here. We have told the system that whatever is in /home/louis/Downloads/programs/frigate/config on the host system should show up inside the frigate container on the directory /config. Without this, the config.yml file within the /home/louis/Downloads/programs/frigate/config directory would not show up inside the container. Even if I logged into the container using docker exec -it frigate bash and created a config.yml file in /config, it would be gone when I restarted the container.

version: "3.9"
services:
  frigate:
    container_name: frigate
    privileged: true # this may not be necessary for all setups
    restart: unless-stopped
    image: ghcr.io/blakeblackshear/frigate:stable
    shm_size: "2048mb" # update for your cameras based on calculation above
    devices:
      - /dev/bus/usb:/dev/bus/usb # Passes the USB Coral, needs to be modified for other versions
      - /dev/apex_0:/dev/apex_0 # Passes a PCIe Coral, follow driver instructions here https://coral.ai/doc>
      - /dev/video11:/dev/video11 # For Raspberry Pi 4B
      - /dev/dri/renderD128:/dev/dri/renderD128 # For intel hwaccel, needs to be updated for your hardware
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /home/louis/Downloads/programs/frigate/config:/config
      - /drive1thru8/securitycam:/data/db
      - /drive1thru8/securitycam:/media/frigate
      - type: tmpfs # Optional: 1GB of memory, reduces SSD/SD Card wear
        target: /tmp/cache
        tmpfs:
          size: 1000000000
    ports:
      - "8971:8971"
      - "5000:5000" # Internal unauthenticated access. Expose carefully.
      - "8554:8554" # RTSP feeds
      - "8555:8555/tcp" # WebRTC over tcp
      - "8555:8555/udp" # WebRTC over udp
    environment:
      FRIGATE_RTSP_PASSWORD: "password"

docker program that DOES use docker volumes
Check out mailcow. This is not the full docker-compose.yml configuration file, just a part of it. Look at lines 25-28. For the container mysql-mailcow, we have two docker volumes. The docker volume mysql-vol-1 will show up inside the mysql-mailcow container (which is a tiny virtual computer that runs our programs, in this case, the mysql database. mysql databases usually contain data on users, configurations, product orders, etc). Whatever is in the mysql-vol-1 docker volume will show up inside the mysql-mailcow container at /var/lib/mysql.

It is using a docker volume instead of the main computer/operating system’s file system to store its files.

However, on line 28, we have - ./data/conf/mysql/:/etc/mysql/conf.d/:ro,Z which means that whatever is in the subfolder of our mailcow folder(where the docker-compose.yml file is that we used to install mailcow) under data/conf/mysql/ will show up inside the docker container at /etc/mysql/conf.d/

services:

    unbound-mailcow:
      image: mailcow/unbound:1.23
      environment:
        - TZ=${TZ}
        - SKIP_UNBOUND_HEALTHCHECK=${SKIP_UNBOUND_HEALTHCHECK:-n}
      volumes:
        - ./data/hooks/unbound:/hooks:Z
        - ./data/conf/unbound/unbound.conf:/etc/unbound/unbound.conf:ro,Z
      restart: always
      tty: true
      networks:
        mailcow-network:
          ipv4_address: ${IPV4_NETWORK:-172.22.1}.254
          aliases:
            - unbound

    mysql-mailcow:
      image: mariadb:10.5
      depends_on:
        - unbound-mailcow
        - netfilter-mailcow
      stop_grace_period: 45s
      volumes:
        - mysql-vol-1:/var/lib/mysql/
        - mysql-socket-vol-1:/var/run/mysqld/
        - ./data/conf/mysql/:/etc/mysql/conf.d/:ro,Z
      environment:
        - TZ=${TZ}
        - MYSQL_ROOT_PASSWORD=${DBROOT}
        - MYSQL_DATABASE=${DBNAME}
        - MYSQL_USER=${DBUSER}
        - MYSQL_PASSWORD=${DBPASS}
        - MYSQL_INITDB_SKIP_TZINFO=1
      restart: always
      ports:
        - "${SQL_PORT:-127.0.0.1:13306}:3306"
      networks:
        mailcow-network:
          aliases:
            - mysql

mailcow docker volume descriptions
Here are some docker volumes used for mailcow:

louis@mailserver:/opt/mailcow-dockerized$ docker volume ls
DRIVER    VOLUME NAME
local     mailcowdockerized_clamd-db-vol-1
local     mailcowdockerized_crypt-vol-1
local     mailcowdockerized_mysql-socket-vol-1
local     mailcowdockerized_mysql-vol-1
local     mailcowdockerized_postfix-vol-1
local     mailcowdockerized_redis-vol-1
local     mailcowdockerized_rspamd-vol-1
local     mailcowdockerized_sogo-userdata-backup-vol-1
local     mailcowdockerized_sogo-web-vol-1
local     mailcowdockerized_solr-vol-1
local     mailcowdockerized_vmail-index-vol-1
local     mailcowdockerized_vmail-vol-1

main data storage
vmail-vol-1: The emails & attachment files
mysql-vol-1: Database stuff like user accounts/settings
redis-vol-1: Temporary data for faster load times

email processing
postfix-vol-1: Mail server configuration & logs
rspamd-vol-1: spam filter rules & training data
clamd-db-vol-1: Virus scanning database

webmail & user data
sogo-userdata-backup-vol-1: Backups of user settings & data
sogo-web-vol-1: Web interface files
vmail-index-vol-1: Helps search through old email quickly

random technical volumes
crypt-vol-1: Encryption-related data
mysql-socket-vol-1: This assists database communication
solr-vol-1: Search engine data

This seems like a lot
If this is too much, realize this. 99% of installing programs that are packaged with docker means doing the following:

Downloading a docker-compose.yml file
Running the command docker compose pull to grab program
Running the command docker compose up -d to start program.
You’re done.
If an idiot like me can do it, then so can you.
YOU DO NOT NEED TO BECOME AN EXPERT SYSTEMS ADMINISTRATOR OVERNIGHT.

The best way to learn is to try and understand things one part at a time. You do it like this:

Set something up, have it work.
Have no idea what you did.
Mess around with it & enjoy it.
Use the kick of dopamine from it working & enjoying it to get motivated.
Read a piece of a config file just for the hell of it and see if it maps to anything in the program/what you’re doing.
If it makes no sense, don’t worry about it, keep enjoying the program & increasing your stock of dopamine & happiness & satisfaction.
Come back to it again later.
Read a little bit.
Read something on a forum/manual/guide that makes little sense to you, but maybe 1% more sense now than it did a week ago.
Pat yourself on the back for understanding it even though you think this is kindergarten level & you’re an idiot & everyone else knows way more than you.
Enjoy program more.
Don’t crap on yourself because you don’t get everything.
When bored sitting in a meeting you have no business wasting your time in, alt-tab over to your docker-compose.yml file.
Google random parts & see what they do.
Think about how that piece of software works. Google what the different words inside of the file do, what those programs are for, & how they relate to the program working as a whole.
See if you understand 1% more now than before.
Each percent you understand is not cumulative - it is exponential! Learning this stuff is a parabola. In the beginning, it is insanely slow. Once you get started & understand the foundation, learning increases at an exponential pace.
You need to overcome that period where you feel like an imposter & a total idiot in order to get better.
Realize that even complete experts know 0.0001% of what there is to know about all of this and usually specialize in one specific area, because to understand how everything works is damn near impossible.

Configuring Our Server’s Networking for Virtual Machines

What are virtual machines?
We are going to make use of virtual machines a lot. Virtual machines (VMs) are software-based computers running inside your physical server. This approach allows us to have separated, segmented computers running inside of our computer that are absolutely idiotproof to back up & restore. Key word there being idiotproof. Once I provide you with a working backup script, if you mess something up with any of the services (mailcow, freepbx, homeassistant syncthing, immich, nextcloud, etc.) all you have to do is:

Shut down the existing messed up virtual machines.
Restore a single .qcow2 file from backup.
Start up the virtual machine.
And everything works again. No confusing command line stuff, no editing config files. Depending on the host & network you move it to, you might have to edit the IP address configuration & ports forwarded in the firewall; besides that it will just work. This is beautiful, and so idiotproof even someone like me can do it. If I mess up my phone system, I can restore it in seconds without having to mess with any other part of my system. Did I mention it’s idiotproof? This is the most important quality of a system when I’m the one using it.

If the server’s hardware or OS drive fails, it’s easy to move the VMs to another device. Insanely easy. Take a backup of a single file & move it over easy.

nerd note: Yes, docker allows for containerized installs of everything. Yes, it’s faster, yes, it makes more sense in an enterprise environment… this is a beginner’s guide. Having a very easy backup script that allows copying & pasting a qcow2 file when you break something means you’ll actually use your backups rather than give up, which is important in the beginning. We will create segmented VMs for each of our purposes (identity/email, android/cloud services & sync, home automation, etc.) and they will have programs & services running in docker within them; often several. The backup solution will be backing up these VMs because it is dirt easy for a beginner vs. managing backing up all associated docker containers & volumes. If you want to manage this, go set up Kubernetes at a mid-sized company for someone & stop reading a newbie guide.

By running each set of services in its own VM, we isolate them from each other—so if one service has an issue, it won’t bring down the entire system.

One problem: I need these virtual machines to connect to the internet… and since they’re virtual, they have no network interface card… so I can’t plug them into my switch.

Since VMs don’t come with physical network interface cards (NICs) like a regular server, we need to create a virtual network interface that allows them to connect to the network and access the internet. This virtual interface acts as a bridge between the VMs and your server’s physical network connection.


Step 1: Disable Cloud-Init’s Network Configuration
Before changing the network configuration, you need to stop cloud-init from managing it.

Create the file to disable cloud-init’s network management by running the following command: sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg Add this to the file: network: {config: disabled} Save & close the file by typing Ctrl + X and hitting y to save it.


Step 2: Backup the Current Netplan Configuration
Make a backup of your current Netplan configuration.

Run the following command to back up the current 50-cloud-init.yaml file: sudo mv /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak

.bak makes sure that Netplan will not use it for creating a configuration. .bak also makes it easy to go “back” – you don’t have to remember the filename or the location of the original file. You just copy the backup file to the same filename in the same directory without the suffix .bak, there it is.


Step 3: Create a New Netplan Configuration
Since you disabled cloud-init, you can now modify the network configuration to create a bridge interface that your virtual machines can use.

Find the name of your ethernet interface (the one the CAT5 cable plugs into):
[louis@livingroombauer ~]$ ls /sys/class/net
   enp4s0  lo
In my personal computer, enp4s0 is my network interface, and lo is the loopback interface. loopback allows the machine to talk to itself - other computers cannot contact this computer through the loopback interface. This is useful if there is a service we would like to run that we do not want to be accessible to other machines on the network. enp4s0 is my ethernet port. On my server, eno1 is my interface that the ethernet port plugs into, so I will use that below. When you see me using eno1 as I set up my server, replace eno1 with the actual name of your network interface.

Create or edit the Netplan configuration file by running this command:

sudo nano /etc/netplan/01-netcfg.yaml
Replace the content with the following configuration. I’ve added a comment on each line so you know how many spaces there should be:

network: # 0 spaces
  version: 2 # 4 spaces
  renderer: networkd # 4 spaces
  ethernets: # 4 spaces
    eno1: # 8 spaces
      dhcp4: no # 12 spaces
  bridges: # 4 spaces
    br0: # 8 spaces
      dhcp4: no # 12 spaces
      addresses: # 12 spaces
        - 192.168.5.2/24 # 16 spaces
      nameservers: # 12 spaces
        addresses: # 16 spaces
          - 192.168.5.1 # 20 spaces
      routes: # 12 spaces
        - to: default # 16 spaces
          via: 192.168.5.1 # 18 spaces
      interfaces: # 12 spaces
        - eno1 # 16 spaces
Once done, remember to change the permissions of your netplan file so netplan does not yell at you:

sudo chmod 600 /etc/netplan/01-netcfg.yaml
Explanation of the Configuration: - eno1 will be part of the bridge (br0), but will no longer have an IP address directly. - br0 is the bridge interface that will be assigned the static IP 192.168.5.2. - The br0 interface will be configured with the same gateway and nameserver settings as before. The gateway is our pfSense router, which is what it connects to to get an IP address and connect to the internet (a “gateway” to the world), and the nameserver is also our router, which is what it connects to to translate things like google.com into 142.250.138.101. - br0 is a virtual interface WE are creating. eno1 is an interface already present on this machine. eno1 is the ethernet port on my computer, simply put. Your network interface card will most likely be called something else; this is ok! Use what your network interface is called as it will be different for all machines

NOTE: You are probably used to old school configuration files where: pasv_enable=YES is the same as pasv_enable=YES That is not how a YAML do. A single space is all that stands between you having a working setup & happiness, and total misery. YAML is sensitive to spaces; indentation errors matter, and can cause the config file to not work. Some text editors are helpful in editing yaml files so that it is easier to notice mistakes & errors. Some are not.


Step 4: Apply the New Configuration
Now that the configuration is ready, apply it.

Run the following command to apply the new Netplan configuration:

sudo netplan apply
NOTE: You may make an error because yaml files are evil; to make sure the configuration works, run netplan try before running netplan apply. While yoda had a point with the “do or not do there is no try”, he never dealt with linux documentation.

Verify that the bridge interface is up and has the correct configuration by running this command:

ip addr show br0
You should see that br0 has the IP address 192.168.5.2.

Check the routing table to make sure that the default route is correctly set by running:

ip route show
Verify that the default route points to 192.168.5.1.


Step 5: Test Network Configuration
Verify that your server can still access the network after the changes.

Ping your router by running:

ping 192.168.5.1
Ping an external IP to make sure connectivity by running. This is Google’s DNS server, which should be up all the time:

ping 8.8.8.8

Step 6: Add iptables rules for bridging
For the bridge to work correctly, you need to allow traffic forwarding on the br0 bridge interface. This requires creating iptables rules & making them persistent across reboots. This is a very important detail, often left out of guides on setting up bridge interfaces. Skipping this part will result in a setup that doesn’t work; you will be stuck in the hell of posting on GNU/Linux forums where people with IQs of 180+ will tell you to “RTFM”, a man page, that is 2000000+ pages long.

This is analogous to Derek Jeter telling you to “just keep your eye on the ball.” right.

You may wonder why that is the case. Setting up things with open source software is like MacBook board repair 12 years ago: it’s a club & you’re not in it. Most teachers know their subject matter. As a result, they forget what it was like to try something for the first time.

This is why I am building a machine from scratch as I do this. Telling you how I did it on my machine will never work. There will always be some small detail I subconsciously assume you will know; or perhaps a detail I forgot myself since some of these services I’m showing you were set up in my closet ten years ago!

By performing the tasks from what I have written, I am forced to provide you with instructions that actually work!

Run the following commands to add the iptables rules:
 sudo iptables -I FORWARD 1 -i br0 -j ACCEPT
 sudo iptables -I FORWARD 1 -o br0 -j ACCEPT
NOTE: These iptables rules let traffic go through the bridge interface so your virtual machines can work on your network. Without them, your virtual machines will not be able to connect to anything, and you won’t be able to connect to them. If you see that your virtual machine received an IP address in virtual machine manager, but it can’t connect to anything, you likely skipped this step. > >The order of rules in iptables matters. Inserting rules at the top (using the ‘-I’) puts them at the top. If traffic forwarding does not work as expected, check rules & the order which you can do by running ‘sudo iptables -L -v -n’.

Verify the iptables rules by running:

sudo iptables -L
You should see the rules for accepting traffic on br0.


Step 7: Make iptables Rules Persistent
To make sure the iptables rules are applied after a reboot, you need to save them and configure them to load automatically on startup.

Install the iptables-persistent package:

sudo apt install iptables-persistent
During installation, you’ll be asked if you want to save the current iptables rules. Choose Yes.

If you’re not prompted, you can manually save the rules by running:

sudo netfilter-persistent save
NOTE: Installing iptables-persistent is what allows your iptables rules to stick after a reboot. This is a server - you’re not going to turn this off very often. Nine months from now when you DO turn off this server, you’re not going to remember a single damn character from this guide; much less that iptables rule above! Nor will you remember that that rule not being present is why none of your virtual machines work.

Confirm the rules are saved by checking the file at /etc/iptables/rules.v4.

With these changes, your bridge interface will now correctly allow traffic to flow through the virtual machines. The iptables rules will persist across reboots, and your virtual machines will be able to grab IP addresses from the same network as your host machine.


Preparing Ubuntu Server for Virtual Machine Management
Next, let’s set up Ubuntu Server for use with virtual machines using Virtual Machine Manager (virt-manager). We’ll cover everything from preparing the ISO file to configuring the virtual machine with a static IP address, including the installation of a lightweight GUI for easier management.


Step 1: Prepare the Ubuntu Server ISO
Before creating the virtual machine, you need to place the Ubuntu Server ISO file in the correct directory and set the proper permissions.

Place the ISO file you used to create your installable Ubuntu USB onto your server. You can do this by attaching a disk to it, using SSH FTP and a program like filezilla to transfer it over. Or, if you’re an animal, you can download it again by going to ubuntu.com and downloading the LTS version of Ubuntu server again.

Move the ISO file to /var/lib/libvirt/images/, obviously changing the source location & filename to whatever yours is. As long as the file ends up in /var/lib/libvirt/images/ we’re good:

sudo mv ~/Downloads/ubuntu-server.iso /var/lib/libvirt/images/
Change the ownership and group of the ISO file:

sudo chown libvirt-qemu:libvirt /var/lib/libvirt/images/ubuntu-server.iso
Set the correct permissions:

sudo chmod 0640 /var/lib/libvirt/images/ubuntu-server.iso
To apply these settings to all ISO files in the directory:

sudo chown libvirt-qemu:libvirt /var/lib/libvirt/images/*.iso
sudo chmod 0640 /var/lib/libvirt/images/*.iso
Note: These settings make sure that the libvirt-qemu user, which runs the QEMU processes, can read and write the file, while members of the libvirt group can read it. Other users will have no access, so virsh & related tools can access the ISO files but others can’t.


Step 2: Update Your System
Make sure your system is up to date:

sudo apt update ; sudo apt upgrade -y
Note: Some GNU/Linux distributions update during installation, but it’s always good to check.


Step 3: Install Openbox and Virtual Machine Manager
We’ll install a lightweight desktop environment (Openbox) and Virtual Machine Manager:

sudo apt install --no-install-recommends xorg openbox xorg xinit virtualbox virtinst qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
The --no-install-recommends flag makes sure only the core components are installed without any additional unnecessary packages.


Step 4: Enable and Start Libvirt
Enable libvirt to start on boot and start it immediately:

sudo systemctl enable libvirtd
sudo systemctl start libvirtd

Step 5: Add Your User to Necessary Groups
To allow your user to configure virtual machines, add yourself to the required groups:

sudo usermod -aG libvirt,kvm $USER
NOTE: Adding your user to the libvirt & kvm groups is useful so you do not have to become superuser/sudo for virt-manager(virtual machine manager GUI) orvirsh to work right. Log out & log back in to make sure you’re in the user group after doing this.


Step 6: Start the GUI
To start the graphical interface, use the following command:

startx
Note: We will be using the GUI for Virtual Machine Manager. Any time you are NOT using this, exit the GUI (right click the desktop & log out), then type exit from the command line terminal so your machine is not logged in. Even if someone breaks into your house, they’ll have physical access to your computer; but that doesn’t mean they have easy access to your encrypted data.


6.1(OPTIONAL): Remote Desktop Access with x11vnc and TigerVNC
x11vnc is like teamviewer if teamviewer were open source and 50x slower. x11vnc allows you to connect to your server’s GUI for remote access, as if you were right in front of the computer, without having to be in the room with your computer. Up until now, we have been SSHing into the machine in order to enter terminal commands, but normal SSH won’t work if we want to use the graphical user interface, see a mouse cursor, etc.

Note: If you are ok with sitting in front of your server computer with a keyboard, mouse, & monitor plugged into it when using virtual machine manager, this step is unnecessary and you can feel free to skip it.

This will walk you through setting up remote desktop access to your Ubuntu Server using x11vnc and TigerVNC. I like using virtual machine manager GUI to install virtual machines on the main server. Since we keep going to the GUI to install virtual machines & use virtual machine manager via the GUI, we’re stuck sitting in front of the server, which sucks if it’s in a closet or garage. Here’s how you can connect to it to view what is on its screen from another computer.


6.2 Installing x11vnc on Ubuntu Server
To install x11vnc, run the following command in your terminal:

sudo apt update && sudo apt install x11vnc
This will install the x11vnc package and its dependencies on your server.


6.3 Set a Password for VNC Authentication
x11vnc uses a password for authentication, and you can set this password as follows:

x11vnc -storepasswd
You will be prompted to enter a password. This password will be saved in the default location ~/.vnc/passwd.


6.4 Set x11vnc to Listen on All Interfaces on Port 5920
Open a terminal and run the following:

x11vnc -rfbport 5920 -usepw -auth ~/.Xauthority -display :0 -forever -norc -noxdamage -shared
Here is why this helps clients like Remmina connect:

41. -rfbport 5920

This sets the port on which the VNC server will listen for connections. VNC defaults to port 5900, but I like to use a non-standard one because I am strange.

42. -usepw

This option enables password authentication for VNC clients. It requires you to set a password using x11vnc -storepasswd beforehand. Use this to set a VNC password.

Password authentication is standard for VNC clients like Remmina. Without this, some clients might reject the connection for security reasons. And it’s just good practice.
43. -auth ~/.Xauthority

The -auth option tells x11vnc which authentication file to use to access your X session. The file path /run/user/$(id -u)/gdm/Xauthority refers to authorization for the user running the current display session managed by GDM (your display manager). If you’re using LightDM or another manager, the path might differ.

Why it helps: Instead of relying on -auth guess (which might not always find the right file), specifying the correct Xauthority file guarantees that x11vnc can properly access the graphical session. If x11vnc can’t authenticate the display, no client can connect.
44. -display :0 This option specifies which X display to serve via VNC. The display :0 is typically the primary display for your desktop session (the one you see on your monitor). It makes sure x11vnc is connecting to the right graphics session. If it were set to the wrong display, you’d either get a black screen or your client wouldn’t connect at all.

45. -forever Normally, x11vnc stops running after the client disconnects. The -forever flag keeps it running indefinitely. If you disconnect & reconnect it would suck to have to log back in each time. Without this, x11vnc would stop after Remmina disconnects, and you’d have to restart it manually for every new connection. I like stopping x11vnc once I am done manually.

46. -norc This option tells x11vnc not to load a configuration file (which might contain unwanted settings), we are only using the settings in this command line.

47. -noxdamage The Xdamage extension tracks changes to the screen, but sometimes it can cause display corruption or update issues in VNC clients. The -noxdamage flag disables this extension to avoid those problems. Some VNC clients who shall not be named sometimes fk up refreshing the screen when properly when Xdamage is enabled. Disabling it keeps artifacts/stuck screen issues.

48. -shared This option allows multiple clients to connect simultaneously to the VNC server. If this option isn’t set, only one client can connect at a time, and additional connection attempts (such as from Remmina) would fail. Enabling -shared makes sure that you can connect with multiple devices or clients without being disconnected when another connects.


6.5 Installing TigerVNC Viewer on the Client
To connect to the VNC server from a client machine, you need a VNC viewer. The following steps will install TigerVNC Viewer (also known as vncviewer) on the client (your GNU/Linux computer you are reading this on):

Update the package list and install TigerVNC Viewer:

sudo apt update && sudo apt install tigervnc-viewer -y
Once installed, you can use vncviewer to connect to the server.

If you use Windows or a Mac, you’re on your own, my friend. Find a VNC client that doesn’t suck.


6.6 Connecting to the VNC Server
Now that everything is set up, you can connect to your server.

On your local machine, use the following command:

vncviewer 192.168.5.2:5920 -SecurityTypes VncAuth
Note: Replace 192.168.5.2 with your server’s actual IP address. In our case, we can also use the domain happycloud.home.arpa since we set up a static mapping earlier for our server in pfSense.

When prompted, enter the VNC password you set earlier.

You should now have a remote desktop connection to your Ubuntu Server. Remember to start x11vnc after you have logged in & typed startx to start Openbox so it works.


Step 7: Using Openbox

Once you’ve installed Openbox and typed startx, Openbox starts:

Right-click on the desktop to open the application menu.
Navigate to System > Virtual Machine Manager; This is what we are going to be using to create virtual machines.
At this point, we have our dependencies set up for virtual machine management, and bridge networking configured so that our virtual machines can go online. We’re ready to set up our first virtual machine!


Creating a Virtual Machine
Our first virtual machine will be for mailcow and bitwarden. These provide the following:

Mailcow: - Self managed email server for sending & receiving mail - Integrated spam management & web interface - Calendar & contacts syncing with mobile devices - A lovely, “just works” mashup of - Postfix for sending mail - Dovecot for receiving mail - rspamd for killing spam - SoGo for webmail/calendar/contacts

Bitwarden: - Password management across devices, browsers, phones, computers, etc. - Alerts when your passwords have been found in a breach

Note: These instructions will carry over into many other virtual machine installs we will be doing. I will ask you to refer back to this section. Often, the only thing you will be doing is changing the RAM amount and CPU cores allotted to the VM, and the IP address you choose as you install.


Options for Virtual Machine Creation
When you start creating a new virtual machine, you’ll see several options. We’re going to use “local install media” because we’re working with the ISO image of the Ubuntu server we downloaded. But before getting into that, let me explain the “import existing disk image” option, which is pretty cool :)


Import Existing Disk Image
Imagine you’ve got a bunch of old laptops lying around, each running different servers. Maybe you’ve got a Dell Latitude D620 from 2006 or a piece of junk Lenovo with a dying northbridge running your entire business phone system; not that I ever did that.

But if you did, you could use a tool like ddrescue to make a disk image of each server. Then, you can import them into your virtual machine setup and keep them running without separate installations. It’s a useful method of consolidating everything onto one machine until you have time to set things up properly!


Local Install Media
This option expects us to choose a disk image (whether for a CD-ROM or a USB stick) that we will use to make a fresh installation onto our computer. This option is for when we want to create our own virtual machine from scratch, and is what we are going to be using.



Step 1: Setting up Virtual Machine Manager (virsh)


1.0 Create new virtual machine
In Virtual Machine Manager, click “Create a new virtual machine” (usually the first icon on the toolbar or select File > New Virtual Machine from the menu).


 

 


1.1 Choose Installation Media
Select “Local install media (ISO image or CDROM)” and click Forward.
Click Browse to select your Ubuntu Server ISO.
Choose the ISO file you prepared earlier (e.g., /var/lib/libvirt/images/ubuntu-server.iso) and click Forward.

1.2 Choose Operating System Version
Virtual Machine Manager may automatically detect the OS. If not, search for ubuntu and choose what is closest to your version. When in total doubt, linux generic 2022 works. Click Forward.

1.3 Configure Memory and CPU
Allocate the resources for your VM:
Set RAM: (e.g., 4096 MB).
Set vCPUs: (e.g., 2 CPUs max for what we are doing here).
Click Forward.


1.4 Configure Storage
Select “Create a disk image for the virtual machine”.
Allocate an initial disk size that is whatever you think the maximum amount of storage you will need for email, contacts, and calendar is (e.g., 25 GB). You’ll be able to resize this disk later, so make sure it’s large enough for your initial installation but leave room for growth.
Make sure the disk image format is QCOW2. This format supports resizing, and other cool features.
Click Forward.
NOTE: QCOW2 format has a lot of useful features. It supports snapshots, which we aren’t using for our virtual machine backups, but it’s nice to have if you choose to use that. More importantly, qcow2 supports “sparse file allocation.” aka, it only uses physical disk space as it needs. Just because you say a virtual machine has access to 300 gigabytes, doesn’t mean it creates an image that actually takes up 300 gigabytes.



1.5 Set Up Networking with the Bridge Interface
Choose “Bridge device” under “Network Selection”.
In the Device Name field, type br0 (or whatever name you have given your bridge interface).
This will allow the VM to grab a static IP from the same network as your host machine, making sure it acts like an independent hardware device.
Click “Finish”.
NOTE: Choosing “bridge device” allows the virtual machine to appear like a unique hardware device on your network. That’s the idea, for each of our virtual machines to seem like Pinnocchio; a real machine :)



1.6 Finish & Customize Before Installing
Name your virtual machine (e.g., “mailserver”), whatever you think makes sense for a contacts/calendar/mail machine.
Click “Finish”.


Step 2: Install Ubuntu Server as a Virtual Machine
Note: I will be blazing through the installing of Ubuntu here, since we already installed Ubuntu server once onto this physical server.

Keep in mind the following:

We are NOT using LUKS encryption here. There is no need since the image is going to be stored on an encrypted partition.

We are NOT using RAID – this is a disk image that is being stored on a RAID array, so we are not doing that.

We are configuring networking the same as we did before, but we will be using a different IP address!

NOTE: Setting a unique static IP address to each virtual machine is necessary. It’s like having 5 businesses in the same building and expecting the postman to deliver laptops to the right address.. that’s never a problem that plagued me in new york city.

If something else is using that IP address, you cannot use it again. You don’t want your packets ending up in Berwick Maine.


2.1 Start the installation process in the virtual machine
Choose your language and select “Try or install Ubuntu Server”.

Follow the installation prompts.



2.2 Configure Static IP Address
When you reach the Network configuration screen, select the network interface that corresponds to your network interface.
Choose the option “Configure network manually”.
Enter the following details:
IP Address: 192.168.5.3
Subnet: 192.168.5.0/24
Gateway: 192.168.5.1
Nameserver: 192.168.5.1
Make sure you enter all the details correctly to provide the virtual machine has the correct static IP configuration.



 

 

 

 

 


2.3 Partition the virtual “drive”
When you reach the Filesystem setup section, select “Use an entire disk” and then choose the disk you want to install Ubuntu Server on.
Choose the option “Set up this disk as an LVM group”.
Important: At this stage, edit the partition sizes as Ubuntu’s installer usually allocates 2 GB for boot which is ridiculous and even worse it only uses half the available space for your LVM & root. The Ubuntu auto partitioner is horrible.
Reduce the boot partition to 512 MB.
Delete the old LVM & root partition.
Create a new LVM taking up the entire disk.
Create a logical volume for the root filesystem, using all available space.
Do not encrypt the volume (it’s unnecessary since the host drive is already encrypted, and it is not my intention for you to have these VMs running on other people’s servers).

 

 


2.4 Finalize installation & do not install docker
Set up your username and password.
Choose to install OpenSSH server.
NOTE: DO NOT CHOOSE TO INSTALL PACKAGES THROUGH THE PROMPTS AFTER THIS. THEY INSTALL VIA SNAP. DOCKER INSTALLED VIA SNAP IS CANCER. USING THE SNAP VERSION OF DOCKER WILL PROVIDE YOU WITH MANY AGGRAVATING HEADACHES. DON’T DO IT. IGNORE ME NOW? SUFFER LATER!

After configuring the partition sizes, proceed with the installation process as usual, following the prompts to set up any additional software you want to install.
Once the installation is complete, the system will automatically apply your network and partitioning settings.
When prompted, remove the installation media (ISO) from the virtual machine settings.
Restart the virtual machine.

Step 3: Post-Installation Tasks

 

 


3.1 Remove the CDROM
Go to View —> details in virtual machine manager
Go to SATA CDROM on the left side.
Confirm that the source path is the Ubuntu ISO we downloaded for installing Ubuntu server on this virtual machine
Click Remove in the lower right corner.
UNCHECK Delete associated storage files – we will use this image again later!
Click delete.
You may have to turn off the VM to do this.

 

 

 


3.2 Set Up Static IP Mapping in pfSense:
Log into your pfSense router.
Go to Status > Diagnostics > ARP Table.
Find the MAC address associated with your server’s IP (e.g., 192.168.5.3), copy it.
Go to Services > DHCP Server.
Scroll to the bottom and click “Add static mapping”.
Enter the MAC address and IP address of your server.
Give it a descriptive name (e.g., “mailserver static IP”).
Set the hostname to mailserver
Save and apply changes.
Note: This makes sure that this IP address is reserved for this computer to connect to, so that no other device can take it (unless they are spoofing MAC addresses, but if someone does, that’s a different story).


3.3 Set up this virtual machine to start at boot:
virsh autostart mailserver
Check that this is set up properly by typing virsh dominfo mailserver and seeing if the autostart line is set to enable.
If you don’t do this, you will realize once it is too late & you’ve left your house after you have rebooted your server (for whatever reason) that none of your services are working. This will suck.
This command makes it so that the virtual machine starts each time we boot the computer.

Calendar & Contacts using SoGo within Mailcow
No more saving your contacts & calendar to your Gmail account or iCloud – keep it all on your OWN server!

This guide will walk you through the process of installing and configuring mailcow on Ubuntu Server. Mailcow is an excellent solution for managing email, contacts, and calendars. It simplifies the setup of multiple mail-related services like dovecot, rspamd, SpamAssassin, postfix, SoGo web interface, CalDAV, making it easier (I will never use the word “easy” to describe self-managed email) to maintain a secure, working mail server with calendar & contacts sync. Mailcow’s ease of use and strong community support make it perfect for self-hosting these services.

You will come to appreciate mailcow’s simplicity when we set up postfix manually for FreePBX & ZFS filesystem alerts in later sections.


Prerequisites:

For self-hosted calendar & contacts:
mailcow on your server
DAVx⁵ on your phone
A calendar app that works with DAVx⁵ such as Fossify Calendar

For self-hosted email:
A domain name pointed to your server’s IP address that allows you to add TXT records, A records, etc.
An SMTP relay provider such as postmark
More patience than Rachel Cox waiting to leave Wind Cave or John McCain waiting to be rescued from prison in Vietnam
These instructions are going to serve as a base for each of our installations of a virtual machine that uses Ubuntu Server. I will ask you to refer back to these later.


Step 1: Prepare Ubuntu Server
You can either work through virtual machine manager since virtual machine manager provides you a console view of your virtual machine, or ssh in from another computer.


1.1 Update and upgrade your system
sudo apt update && sudo apt upgrade -y
sudo apt install curl git wget -y

1.2 Check for other Docker installations:
Run docker --version and see what is installed. Nothing should be installed yet since this is a fresh system. If something is installed, remove it.

# Just in case you accidentally installed snap version of docker:

sudo snap remove docker

For other versions of docker: 

sudo apt remove docker docker-engine docker.io containerd runc

1.3 Install Docker using official Docker script:
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
Note: It’s very important to use the official Docker installation and not the Snap version. The Snap version can cause issues due to its sandboxed nature, making it a mess for mailcow’s requirements. Docker snap makes me sad, and it’ll make you sad too if you try to make things work with it.

Editor's Note: Louis uses the convenience script provided by Docker here. This method is Only recommended for testing and development environments. and may not update your dependencies correctly. For installation methods meant for a production environment see the official Docker manual.


1.4 Install Docker Compose:
Ubuntu’s docker-compose-plugin is safe to use, it is not snap cancer.

sudo apt install docker-compose-plugin -y
sudo systemctl enable --now docker

1.5 Verify the install
Run docker compose version and make sure the version is 2.0 or higher. Run docker --version and make sure version is 24.0.0 or higher


1.6 Set proper permissions:
Docker needs to be run as root for some operations, but you can add your user to the docker group to avoid using sudo all the time. To be clear, mailcow’s own documentation and community suggest starting with root or sudo, and you should trust them more than me. To quote mailcow developers, “Controlling the Docker daemon as non-root user does not give you additional security. The unprivileged user will spawn the containers as root likewise. The behaviour of the stack is identical.” Run this command to add your user:

sudo usermod -aG docker $USER
Log out and log back in, or run: newgrp docker


Step 2: Install mailcow

2.1 Clone the mailcow repository
cd /opt
sudo git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized

2.2 Set the correct permissions
Run umask 0022


2.3 Generate the configuration file
Run sudo ./generate_config.sh

When prompted, enter your Fully Qualified Domain Name (FQDN), such as mail.yourdomain.com.


2.4 Start mailcow services
sudo docker compose pull
sudo docker compose up -d
The -d option runs mailcow in detached mode so it continues running in the background.

Verify the installation: Run sudo docker ps You should see a list of containers associated with mailcow running.

Step 3: Access and Configure mailcow
Firstly, my screenshots from this guide were missing the top bar – my apologies. Refer to this below to see what was cut off, and hopefully where my mouse is clicking in both the rest of the screenshots & the video will make sense:


 


3.1 Access the web interface
Open a browser and navigate to https://mailserver.home.arpa, replacing your-mailcow-domain with the hostname you set up when installing Ubuntu and making a static mapping. For example, with pfSense’s default domain home.arpa, if the hostname is mailserver, you can access it at https://mailserver.home.arpa. If unsure, use the IP address. If the IP is 192.168.5.3, it would be https://192.168.5.3/. Ignore the warning about self-signed certificates since this is a new installation.


3.2 Log in with default credentials
Username: admin
Password: moohoo

 

 


3.3 Change the administrative password
Click on System → Configuration in the top menu.
Click on Access → Administrators.
Find the admin account and click the edit (pencil) icon.
Enter a new, strong password.
Click “Save changes”.

 


3.4 Add a domain
Go to Email → Configuration on the top menu.
In the Domains tab, click Add domain.
Enter your domain name (e.g., yourdomain.com).
Set any desired options (quota, aliases, etc.).
Click Add domain (for example, louishomeserver.chickenkiller.com).

 

 

 


3.5 Add an email account
Go to Email → Configuration → Mailboxes.
In the Mailboxes tab, click Add mailbox.
Enter the username (the part before @ in the email address).
Choose the domain name (e.g., louis@yourdomain.com).
Set a password for the mailbox.
Make sure to check Grant direct login access to SOGo
This is what we use for webmail, calendar & contacts
Click Add to add your mailbox.

 

 


Step 4: Accessing Calendar/Contacts Services
Go to https://mailserver.home.arpa, or in this case, https://192.168.5.3/ - this was the IP address & hostname I suggested utilizing for this machine.
Log in with your credentials.
Click on “Apps” in the top right corner.
Select SOGo to access webmail, calendar, and contacts.
Alternatively, go directly to webmail by visiting https://192.168.5.3/SoGo. This can be faster, but the standard login section offers important spam control options so I suggest browsing around there first. SoGo is the web interface similar to gmail.com
Note: When logging in, make sure to use your full email address. This is necessary because mailcow supports multiple domains, so the full email address is required to identify the correct account.

You can also set up your email client or mobile device using the configuration details provided in the mailcow interface.

You’ve now successfully set up mailcow on your Ubuntu Server. This is the base of a great self-hosted solution for email, calendars, and contacts.

Right now, we are not setting up email but focusing on calendar and contacts. For mobile access and syncing, we’re going to set up DAVx⁵ on an Android device and configuring OpenVPN for secure remote access to your server. This will let you automatically sync calendar & contacts from anywhere, for multiple calendars and multiple devices!


Step 5: Sync Android with mailcow using DAVx⁵

5.1 Installing DAVx⁵ on an Android Phone
Open the F-Droid store on your Android phone. If not installed, download it from https://f-droid.org/.
In F-Droid, search for “DAVx⁵”.
Locate DAVx⁵ in the results and tap on it.
Tap the “Install” button to download and install .
Once installed, open DAVx⁵.
Grant all requested permissions when prompted. These typically include:
Access to contacts
Access to calendars
Access to storage
You may see a donation request screen. While appreciated by developers, you can skip this for now. But they’re nice people, so think about giving them some money.

5.2. Installing Fossify’s Calendar App on Android Using F-Droid Store
Open the F-Droid store on your Android phone.
In the search bar, type “Calendar” and find the one made by fossify. You have to click the app sometimes to figure out who made it. It’s worth it. Their app is the only one that works properly.
Press the “Install” button to download and install the app.
Note: Fossify Calendar is a fork of Simple Mobile Tools’ calendar app, maintained by developers who prioritize privacy and open-source principles. Simple mobile tools’ app was bought by a cancerous spyware company. IF YOU WERE USING OLD SIMPLE MOBILE TOOLS APPS – UNINSTALL THEM OR DO NOT ALLOW THEM TO AUTO UPDATE AGAIN, EVER.


5.3. Make Sure Android Phone’s OpenVPN Connection is Still Connected
Locate the OpenVPN Connect app on your Android phone.
Open the app and check the connection status.
If not connected, tap on the profile you created earlier (e.g., “Home VPN”).
Tap the “Connect” button.
Wait for the connection to establish. You should see a “Connected” status.
Important: Make sure you’re connected to your home network via OpenVPN before attempting to sync your contacts and calendar. If you’re not, it won’t find your server, since we haven’t forwarded any ports, and you are using local IP/hostnames to connect to it. Your router knows who mailserver.home.arpa is, your router knows who 192.168.5.3 is. To the outside world, this means nothing… and further, you’re not open to the outside world anyway.

Think of it like the difference between saying “I want to find Sabrina Carpenter” to a hotel bellhop, vs. “I want to find my girlfriend.” Girlfriend only means something in reference to you. Mailserver.home.arpa only means something to you. The rest of the world has no idea who the fk that is.



 



 

 

 

 

 

 

 
File:Vlcsnap-2024-11-06-16h02m40s141.png
 

 

 

 


5.4 Adding Mailcow acct to your phone in DAVx⁵
Open the DAVx⁵ app on your Android phone.

Tap on Add account to set up a new connection. ⊕

Choose “Login with URL and username”.

In the Base URL field, enter one of the following:

Your server’s local IP address (e.g., https://192.168.5.3) or hostname (https://mailserver.home.arpa)
Note: Use https:// at the beginning of the URL for a secure connection. If it bitches at you, use http:// - we’re connecting to this via OpenVPN which provides incredibly secure encryption anyway.

Enter your login credentials:

Username: Your full email address (e.g., user@yourdomain.com)
Password: Your mailcow account password
Tap Login or Next to proceed.

If you see a certificate warning (due to a self-signed certificate), hit ACCEPT , this is your server. If you misfollowed something here so bad that you even have the ability to connect to someone else’s server right now, you amaze me more than the assistant engineer on the set of Gaucho.

NOTE: Self-signed certificates are common & normal when setting up a home self managed server. They are not normal on the regular internet.

The entire point of a certificate is that a trusted certificate authority has deemed them to be them. When you go to amazon.com, someone authoritative is vouching that they are actually amazon, so some scammer can’t pretend to be amazon.com tomorrow.

For that authority to be able to vouch for amazon, they have to be able to ACCESS amazon.

We aren’t letting anyone access our server; and that’s the point. It’s only open via VPN - therefore, we can’t get a real certificate. You could open the port temporarily, and then close it right after you get the certificate, but that just feels dirty.

It’s fine to accept this warning for your OWN server; but don’t let this fly when you’re putting your credit card details or bank password into someone else’s website.

When prompted for an account name, use your email address.

On the next screen, you’ll see options for syncing different data types:

For Contacts: Enable “CardDAV” sync
For Calendar: Enable “CalDAV” sync
For Tasks (optional): Enable if you plan to use this feature, I don’t though.
Tap “Create account” or “Finish” to complete the setup.




5.5 Adjusting Sync Settings
After setting up your account, adjust the sync settings so you actually enjoy using this over Google/iCloud. The default sync interval is every 4 hours, which is horrible.

In the DAVx⁵ app, find and tap on the account you just created.
Look for sync settings, which will be in the settings, that you get to by clicking on the gear icon at the top of the application.
Set up the sync intervals:
For server changes: Set to every 15 minutes (this is usually the minimum allowed interval)
For local changes: Set to immediate.
Tap on each sync type (e.g., “Contacts” or “CardDAV”).
Look for sync interval settings within each category.
Set server sync to 15 minutes and local changes to immediate for each.
Important Notes:

The exact menu layouts and option names may vary slightly depending on your DAVx⁵ version.
Remember that for the 15-minute sync interval to work, make sure that DAVx⁵ is exempted from battery optimization settings on your Android device. Android batteries are glued into the phone and most phones don’t let you limit charging to 80-90%, meaning the phone you’re using right now’s battery probably sucks and dies all the time anyway, might as well have up-to-date syncing on your contacts & calendar.














Step 6: Managing Contacts with Mailcow & Android

6.1 Finding Your New Mailcow Contacts Account in Android
Open the Contacts app on your Android phone.
Tap on the menu icon (usually three lines or dots) to open settings.
Go to Settings.
Go to Accounts.
Tap Add Account.
Tap DAVx5 address book.
Enter DAVx5 app as it opens automatically, click checkbox.
Once in the app, make sure your accounts are all selected & checked.
Return to the Android contacts app.
Go to Settings —> Accounts again.
Do you see the green DAVx⁵ icon & your account from Mailcow there? If so, great!
Go back to Settings in the contacts app.
Set up the default account for new contacts and the contacts to display so that your phone stores your contacts on your new Mailcow server to the account you created, and shows you contacts from your new server.
Make sure this account is checked or toggled on to display its contacts.
MAKE SURE YOU KNOW WHAT CONTACTS YOU ARE VIEWING & WHERE THEY ARE BEING SAVED EARLY ON SO YOU DO NOT SCREW YOURSELF LATER! ON MY SETUP I EXPORT ALL OF MY CONTACTS TO A FILE, IMPORT THEM TO MAILCOW, AND AVOID USING THE PHONE FOR CONTACTS EVER. MORE PLACES YOU STORE CONTACTS = MORE CHANCES YOU SAVE TO THE WRONG PLACE & SCREW YOURSELF LATER!


 

 

 

 





6.2 Adding a Contact in Mailcow and Verifying on Android
In the Mailcow SoGo web interface located at https://192.168.5.3/SOGo/, after logging in, find the option to add a new contact.
Create a test contact with a unique name (e.g., “Test Mailcow Sync”).
Save the new contact.
On your Android phone, open the DAVx⁵ app and hit refresh.
This will sync with Mailcow every 15 minutes, but if waiting 15 minutes.
Yeah, I know, I know, Google & iCloud have push… This is open source. We make sacrifices.
When you add a contact on your PHONE, it will show up on the mailcow server in SOGo immediately. But the other way around takes 15 minutes.
Open your Android Contacts app.
Browse to the address book we just added. Or, do what I suggested above and stop using your device contacts list to begin with!
Search for the unique name you gave the test contact.
The contact should appear in your list, confirming that syncing from Mailcow to Android is working.
Make sure this works both ways. Do not trust it until you test it. The worst thing in the world is losing a contact you thought you added. Ruby Lewis from Cirque Du Soleil could decide she wants to go out with you tomorrow—do you really want to lose her number because you messed up configuring DAVx⁵? I didn’t think so. It’s too easy to mess up this section not to double-check.
Trivia: I quit Avatar Studios in 2008, after working there for a year as an intern, then junior technician in the tech room. I made $7.50/hr. Had I stayed there another 8 years, I wouldn’t have started a business, a YouTube channel, or made more than $15/hr; the other technician who had a master’s degree & was 13 years my senior made $15. However, I would’ve gotten to say “hi” to Ruby Lewis in person. Would it have been worth it to not quit to meet my celebrity crush? Absolutely.

Important Notes:

Make sure your OpenVPN connection is active if you’re not on your home network or this will not work. We intentionally set this server up to have no contact with the outside world with regards to contacts & calendar syncing, so your phone must be connected to your home network via VPN for this to work.
DAVx⁵ typically syncs every 15 minutes, but you can force an immediate sync in the DAVx⁵ app.
If contacts don’t appear immediately, wait a few minutes or try forcing a sync in both DAVx⁵ and your Contacts app.
Remember to choose to save contacts in your Mailcow-linked address book to make sure they sync properly.





6.3 Exporting Contacts from Your Old Address Book
In your Android Contacts app, go to Settings.
Look for an option “Export”. Contacts app may be different from phone to phone, old version to new version, etc.
Choose the account you want to export from (likely your old Google account or phone storage).
Select Export to .vcf file.
Choose a location to save the file, such as your phone’s Downloads folder.













6.4 Importing Contacts into Your New Mailcow Address Book
In the contacts app, click the three horizontal bars at the top you usually click before going to settings.
Tap on your Mailcow account.
Confirm that it only has the one contact that we added.
Go back to the three-bar menu we were at before tapping the Mailcow account and tap settings.
Find the option to “Import contacts”, usually called import.
Select the .vcf file you exported earlier.
Choose “DAVx⁵ personal address book” or your Mailcow-linked address book as the destination.
Confirm the import. This process may take a few minutes depending on the number of contacts.
Once it is done, customize your view by clicking “contacts to display” in your settings. Turn off EVERYTHING besides the DAVx⁵ Mailcow address book.
Go back to the three-bar menu.
Click onto your DAVx⁵ Mailcow address book. Do you see your contacts? It worked. :)


6.5 Verifying Contacts in Mailcow Web Interface
On your computer, open a web browser and navigate to your Mailcow server’s address.
Log in with your Mailcow credentials. Go to the webmail app, the SOGo thing.
Look for the “Contacts” or “Address Book” section.
You should see the contacts you just imported listed here. :D

Step 7: Setting Up and Using Your Mailcow Calendar







7.1. Configuring Fossify Calendar App with DAVx⁵-synced Mailcow Calendar
Open the Fossify Calendar app on your Android phone.
Tap the menu icon (usually three lines or dots) and select Settings.
Check the box next to caldav sync.
Tap Manage synced calendars.
You should see a list of available calendars. Find the one associated with your Mailcow account and look for something with a familiar name to what you set up before.
Make sure this calendar is checked or toggled on to display its events.
If you don’t see your Mailcow calendar, go back to the DAVx⁵ app, find your account, and make sure calendar sync is enabled.






7.2 Adding Events in Android Calendar App and Verifying in Mailcow
In the Fossify Calendar app, tap the “+” or Add event button.
Enter event details:
Title: Give it a unique name (e.g., “Test Android to Mailcow Sync”)
Date and time
Any other details you want to add
Important: Make sure you select your Mailcow calendar as the destination calendar (not “Store locally only”). THIS IS VERY EASY TO MESS UP. PAY ATTENTION.

Save the event.

Open a web browser and log into your Mailcow web interface.

Navigate to the calendar section.

You should see the event you just created appear in your Mailcow calendar. If it does not, you probably forgot to configure DAVx⁵ properly so that it syncs on local changes immediately. Or you’re not on the VPN. Or you just messed up the configuration; do not pass go & do not collect $200.


 

 





7.3 Adding Events in Mailcow and Verifying on Android
In your Mailcow web interface, navigate to the Calendar section.
Find the option to add a new event (usually a “+” or New Event button).
Create an event with a unique name (e.g., “Test Mailcow to Android Sync”).
Set the date, time, and any other details.
Save the event.
On your Android phone, open the Fossify Calendar app.
Swipe down or tap refresh.
The new event should appear in your calendar view.
PSYCH!!!!

7.4 Refreshing Calendar Data

Refresh button in Calendar app is not real
Refreshing directly in the Fossify Calendar app DOES NOT immediately show new events added on the server. For immediate updates:

Open the DAVx⁵ app on your Android phone.
Tap the Refresh, and then the Synchronize Now button.
Tap this to force an immediate sync with your Mailcow server.
After the sync completes in DAVx⁵, open the Fossify Calendar app.
Your calendar should now show the most up-to-date information.
You may wonder why this is, given that the calendar app literally has an option that says, “Refresh CalDAV Calendars.” that does not refresh your calendar. Welcome to the beautiful world of open-source software! :) I hope you’ll stay awhile. What we lack in functional UI, we make up for in not selling your data to bail bondsmen & bounty hunters. It’s kinda worth it…. kinda.


Why does it work this way?
When you tap “Refresh CalDAV Calendars”, what you’re actually doing is asking the calendar app to check if anything has changed in CalDAV. You’re not telling CalDAV to contact your server to fetch new entries.

Here’s how it works:

Mailcow server → CalDAV (Mailcow sends updates every 15 minutes)
CalDAV → Calendar app (The calendar app pulls from CalDAV)
The calendar app will not immediately refresh unless you manually ask it to. And even when you do, it’s just checking DAVx⁵ for updates. It doesn’t ask DAVx⁵ to go and poll your Mailcow server.

Remember that automatic syncs occur every 15 minutes by default.
Always make sure you’re adding events to the correct calendar (your Mailcow calendar, not a local one).
If you’re away from your home network, make sure your OpenVPN connection is active for the sync to work.
If you experience any sync issues, check your internet connection and OpenVPN status, then try a manual refresh in DAVx⁵, NOT the calendar or contacts app first.
To force an immediate sync from the server at any time, you can tap refresh/sync now within the DAVx⁵ app or use a “Sync now” option if available.

THIS IS IMPORTANT: REFRESHING IN THE FOSSIFY CALENDAR APP WE INSTALL WILL NOT REFRESH INSTANTLY.

DAVx⁵ grabs data from our home server. Calendar & contacts apps grab the data from DAVx⁵. When you tap “refresh” in your calendar app, what you’re actually doing is grabbing the latest data from DAVx⁵ on your phone. If DAVx⁵ does not have new data, it doesn’t matter if you just added a calendar event on your server & you tap refresh furiously in the calendar app 50 times. The fossify calendar will still not see a new event on your server until DAVx⁵ refreshes. Fossify does not have a way to trigger DAVx⁵ to refresh when you tap refresh in the fossify calendar app.

IF YOU WANT TO REFRESH TO SEE UPDATES IMMEDIATELY IN THE CALENDAR APP, YOU NEED TO HIT REFRESH/SYNC IN THE DAVx⁵ APP, THEN IN THE CALENDAR.

I call this an “OPEN SOURCISM” - these are the byproducts of 20+ years of people thinking it’s wrong for developers to get paid for their work. It’s why Google & Apple win; for all their flaws, they understand that developers want to be able to pay their rent & feed their family in exchange for working 10 hours a day to produce software people use. There is only so much a small band of enthusiasts can do in their spare time, given that they need to make money to live indoors & pay for food like the rest of us.
If you want this to get better, show that you are willing to pay for software so people put time & effort into fixing all of this.
By following these steps, you’ve now set up DAVx⁵ to securely connect to your mailcow server and configured it to sync your data efficiently. As efficiently as it’ll let you; welcome to the world of self-managed open source servers! :D


Self Managed Email with Mailcow & Postmark
Up to this point, we have only set up mailcow for contacts & calendar syncing. This is as far as you should go. Self managed email is not for the faint of heart. If you are a beginner, do not pass go, do not collect $200, and skip on to the next section.

Choosing to do self managed email is like most of my relationship decisions:

Just because you can doesn’t mean you should
It’s messy, complicated, high maintenance.
You’ll regret it later.
That being said, if you wish to continue…


Why do I need SMTP relay?
You need an SMTP relay server if you want people to actually see your email. No man is an island, and none of your mail is going to go anywhere without an SMTP relay. Gmail, etc., everyone will “lol” at you if they see you sending email from your home email server.

As a society, we have chosen being spam-free over email sovereignty. You’re welcome to try running an email server on your residential internet account, but your mail is not going to get anywhere.

I’m not suggesting your email will end up in spam. It will be rejected by the server before its spam filter even sees it.

99% of the time that a major email server receives mail from a server on a residential internet connection, it’s from someone who got hacked & is now unknowingly spamming half of the internet. We traded freedom to be rid of spam.

Whether or not you think this is fair is irrelevant; it’s how the world is. If you want your email to make it to most of your intended recipients, you need an SMTP relay.

SMTP relay sends your mail through postmark’s trusted server. Using postmark, icloud/gmail will let your mail through, rather than assume some schmuck running windows xp service pack 1 with his banking password post-it-noted to his monitor is part of a spam botnet.

Think of it like doing business in NYC. You are paying a troll toll for the ability to send email. But Postmark are nice people, so you’ll enjoy it. I hope they don’t cancel my services on account of me comparing them to New York City government. I’m sorry, postmark; that was uncalled for. :’(


Step 1: Setting Up Postmark as an SMTP Relay

1.1 Create a Postmark Account
Go to: postmarkapp.com
Sign up: Click on the Start free trial button at the top right-hand corner of the page.
This is a paid service and you are going to pay, one way or another. If you don’t want to deal with forgetting you signed up for a trial, you can use privacy.com to create a temporary credit card that is authorized for $50, then delete it the second you put it into Postmark. But if you choose to go the self-hosted email route, you will be paying; keep that in mind.
Complete the registration: Enter the required details (email, password, etc.) and confirm your account through email verification.
Talk to Postmark; they need to know you are not a spammer.

Postmark isn’t going to let you send email using their servers without taking them to dinner first. You need to get to know them & they need to get to know you. They don’t let just ANYONE use their servers.
This will take a day, or a few days, for them to verify that you are not a known spammer/scammer. This might require gentle nudging customer service if they do not get back to you quickly, but they usually do because Postmark is staffed by awesome people.
They may ask for info about you. This is normal; no reputable SMTP relay wants to be responsible for helping deliver spam!
This may seem inconvenient, but it’s for the greater good of a spam free internet. If you don’t like that this is a thing, make sure to berate (verbally, of course) the next spammer you encounter. These people never refer to themselves by their proper name; they’re not “spammers,” they’re “email marketers.”

If you check two of these three boxes, you are very likely a spammer, and have contributed to the amount of annoyance, aggravation, & irritation that good people experience:

Are you responsible for sending me email that:

utilizes templates
includes in-line images
has an “UNSUBSCRIBE” button
If you are, gargle my balls.


 


1.2 Create a New Server
Navigate to the Servers page:
After logging in, go to https://account.postmarkapp.com/servers or find the “Servers” tab in the top navigation bar.
Create a new server:
Click on the Create Server button on the “Servers” page.
Name your server: Enter a name for your pretty new SMTP relay server.
Click Save to create the server.


1.3 Configure Message Streams
Navigate to the server you just set up by clicking on its name.
Choose Default transaction stream from the three message streams it shows you.
Note: Transactional is for messages that are low volume but meant to be sent fast to an individual user, broadcast are for messages sent out to lots of users (aka spam) that are not time sensitive.



1.4. Get SMTP Relay Credentials
Navigate to the Setup Instructions page after clicking onto your message stream.
If you forgot how to do this, you click Servers → Default Transactional stream → Setup Instructions.
After configuring the outbound stream, go to the Setup Instructions page for the Transactional Outbound Stream.
You will be overwhelmed with options under Pick the library or integration – no need to fear, we are picking SMTP.
SMTP details:

Server: smtp.postmarkapp.com

Ports: 25, 2525, or 587. We will be using 587 with STARTTLS. You do not need to pick anything or configure anything here; this is just a page showing you your credentials you will put into Mailcow later. Save them securely. Pretend this is your bank password & treat it accordingly.

Authentication: Postmark supports Plain Text, CRAM-MD5, or TLS.

Username: This is your Postmark server token. It will look like a long string of characters (e.g., 1788dd83-9917-46e1-b90a-3b9a89c10bd7).

Password: The same value as the username (Postmark uses the server token as both the username and password).

Note: As I go throughout this video, I will be using MY credentials as an example. THESE WILL NOT BE THE SAME AS YOURS. USE YOUR OWN CREDENTIALS.


 

 


Step 2: Configuring Mailcow to use Postmark as SMTP relay

2.1. Access Mailcow Admin Interface
Login to Mailcow:
Navigate to your Mailcow instance by going to the admin interface URL (e.g., https://192.168.5.3/admin) or https://mailserver.home.arpa/admin.
Use your administrator credentials to log in.

2.2. Find SMTP relay section
From the main Mailcow admin dashboard, click System at the top and then click Configuration.
Click onto the routing tab.
Note the “add sender-dependent transport” section. This is where we will be placing our Postmark credentials.

 

 

 

 


2.3 Enter Postmark SMTP Details
Use the credentials provided by Postmark in the prior step, which have a screenshot included.
SMTP Server: Set the SMTP server to Postmark’s SMTP, which at the time of writing for me was smtp.postmarkapp.com:587.
Ports: If Postmark is still using port 587 for TLS and offering it at the time of this writing, use port 587.
Username & Password: Enter your Postmark server token (the token provided by Postmark when you created your server). This token serves as both the username and password. This is what you see on the servers —> default transactional stream —> setup instructions —> SMTP page under “Authenticate with a server token and specify stream with a header”
Example:
Username: 1788dd83-9917-46e1-b90a-3b9a89c10bd7 (replace with your actual token).
Password: Same as the username (server token).
Click Add.

 

 


Step 3: Adding a Domain Name & Mailbox to Mailcow

3.1. Add a Domain
Go to Email → Configuration on the top menu.
Go to the Domains tab.
In the Domains tab, click Add domain
Enter your domain name (in my case, stevesavers.com).
Set any desired options (quota, aliases, etc.).
Make sure DKIM key length is at least 2048.
Click Add domain and restart SOGo.

 

 

 

 


3.2 Set Postmark as the Relay
IF YOU DO NOT DO THIS, NONE OF YOUR EMAIL WILL SEND!

Click Edit on the domain name you just created.
Now you will see a NEW option: sender-dependent transports.
In the domain settings, find the option labeled sender-dependent transports and select the newly created Postmark relay (e.g., smtp:postmarkapp.com). Set this to the Postmark SMTP relay server you set up in the prior step. Sometimes this is already checked for you, but it is safe to inspect what you expect so you don’t get screwed!

 

 

 

 


3.3. Add an Email Account
Go toEmail → Configuration → Mailboxes.
In the Mailboxes tab, click Add mailbox.
Enter the username (the part before @ in the email address).
Choose the domain name (e.g., louis@yourdomain.com).
Set a password for the mailbox.
Configure any additional options as you want.
Click Add mailbox.

3.4 Save Changes and Apply
After choosing the smtp.postmarkapp.com:587 SMTP relay, click Save Changes to apply the settings.

3.5 Accessing SoGo Webmail/calendar/contacts
Go to https://mailserver.home.arpa, or in this case, https://192.168.5.3/SoGo.
Log in with your credentials.
Click on Apps in the top right corner.
Note: When logging in, make sure to use your full email address. This is necessary because Mailcow supports multiple domains, so the full email address is required to identify the correct account.

You can also set up your email client or mobile device using the configuration details provided in the Mailcow interface.


Step 4: Setting up DNS Records in your domain registrar

Introduction to domain registrars

What is a domain registrar?
This is who you buy your website name from. If you don’t know what this is… for the love of god skip the self-hosted email section.


Namecheap.com as an example
Namecheap is a cheap & easy way to register a domain name. I will use them as an example. Their interface for DNS configuration is similar to 99% of the available providers out there.

If you have any trouble setting up these records, contact the support staff of your domain name provider who will happily provide you tech support commensurate with the fifteen dollars per year you pay them. No really, you’re on your own here… do you really want to do this??

I would love to show you how to do this on every provider, but at this time this manual is 605 pages, the video is 12+ hours, and I would like to return to my life. You will be able to find similar settings, menus, and fields in your DNS registrar if your provider isn’t horrible.


Configuring DNS records in Namecheap



4.1. Find the DKIM thing for your domain
Go to Email → Configuration on the top menu.
Go to the Domains tab.
In the Domains tab, click edit on the domain you created (in my case, stevesavers.com).
Scroll down to the DKIM section. Keep this tab open for now; we will come back to it later.
We’re not changing anything here, so there’s no need to save changes or make any changes. We just want that DKIM thing.


4.2 Configure DNS records in Namecheap
Log into your Namecheap.com account.
Go to Domain List and click Manage next to your domain.
Navigate to the Advanced DNS tab.
Here are the DNS records I added: you will fill them according to your specific setup.


CNAME Record
Host: pm-bounces (Keep this exactly the same)
Value: pm.mtasv.net. (Keep this exactly the same)
TTL: Automatic (Keep this the same unless your DNS provider requires a different TTL setting)
This CNAME record is used by Postmark for handling email bounces. When an email bounces, it will be sent to pm-bounces.[yourdomain], which forwards the bounce to Postmark’s servers. No changes are needed unless you are using a different bounce-handling service.



DMARC Record (TXT)
Host: _dmarc (Keep this exactly the same)
Value: v=DMARC1; p=none; rua=mailto:dmarc@stevesavers.com (Change only the email address after rua=mailto: to your own)
Here’s what stays the same and what changes:

v=DMARC1: (Keep this exactly the same)
p=none: (Keep this exactly the same for monitoring; change to p=quarantine or p=reject once you’re ready to enforce DMARC)
rua=mailto: dmarc@stevesavers.com: Change stevesavers.com to your own domain and use an email where you want to receive DMARC reports.
This DMARC record helps protect your domain from email spoofing. For now, it’s in monitoring mode, so keep p=none if you want to monitor. If you’re ready to enforce policy, change p=none to p=quarantine or p=reject.


 

 

 

 

 

 

 


Postmark DKIM Record (TXT)
This you are going to get by doing as follows:

Go to postmark.com and log in
Go to your domain interface, go to Sender Signatures, click Add Domain or Signature, then Add Sender Signature.
Once you’re done it’ll present you with a DKIM record and a return path. I’ll show you what we’re doing with these below & in the attached pictures:
Note: When adding your domain, choose to send from any email address on the domain, not just a single one.

Host: 20241012215824pm._domainkey (Postmark generates this value, so keep it exactly as provided by Postmark)
Value: k=rsa; p=MIGfMA0GCSq... (You will replace the long key string p= with the public key provided by Postmark)
IMPORTANT: The Host (20241012215824pm._domainkey) and k=rsa are specific to Postmark and should stay the same. You need to copy and paste this key exactly as Postmark provides it FROM POSTMARK, NOT FROM THIS GUIDE!


 

 

 

 

 

 


DKIM Record for Your Domain (TXT)
Log into mailcow’s administration interface.
Go to Email → Configuration on the top menu.
Go to the Domains tab.
In the Domains tab, click edit on the domain you created (in my case, stevesavers.com).
Scroll down to the DKIM section.
Insert the record as follows:
Host: dkim._domainkey (Keep this exactly the same unless mailcow email provider tells you to use a different prefix)
Value: v=DKIM1; k=rsa; t=s; s=email; p=MIIBIjANB... (Replace this with the figure)
The Host should be dkim._domainkey unless your email provider asks for a different format. For the Value, keep v=DKIM1; k=rsa; t=s; s=email exactly the same. The part you need to change is the long public key string after p=, which will be provided by your email provider or mail server (like Mailcow). Copy and paste it carefully.


SPF Record (TXT)
Host: @ (Keep this exactly the same)
Value: v=spf1 mx a include:spf.mtasv.net ~all (Enter this as it is: change the include value if using a different SMTP service than postmark or if postmark changes this in the future)
Here’s what stays the same and what you need to change:

Host: Always use @ for your main domain.
Value:
v=spf1 mx a: Keep this exactly the same; it tells servers to check your MX and A records.
include:spf.mtasv.net: You will need to change this if you’re using a different mail service than Postmark. Replace spf.mtasv.net with the SPF record provided by your SMTP service (e.g., if using a different relay like SendGrid or Amazon SES, they will give you a different include value).
~all: Keep this the same unless you want stricter enforcement. You can replace ~all with -all for stricter failure rules.

Mail CNAME Record
Host: mail (Keep this exactly the same)
Value: louishomeserver.chickenkiller.com. (Change this to the domain or subdomain that hosts your mail server, this is what you set when you created a dynamic DNS domain at freedns!)
The Host mail stays the same. What you will change is the value after Value:, which should point to the domain or subdomain that hosts your mail server. Replace louishomeserver.chickenkiller.com with your actual mail server’s domain or subdomain.


Email Client Configuration CNAME Records
Host: autoconfig (Keep this exactly the same)
Value: mail.stevesavers.com. (Change this to the domain of your mail server)
Host: autodiscover (Keep this exactly the same)
Value: mail.stevesavers.com. (Change this to the domain of your mail server)
Both Host fields (autoconfig and autodiscover) stay the same, as they are used for automatic email client configuration. You will change the Value to point to your mail server’s domain or subdomain (in this case, mail.stevesavers.com). Replace this with your own mail server domain.


MX Record
Host: @ (Keep this exactly the same)
Value: mail.stevesavers.com. (Change this to the domain of your mail server)
TTL: Automatic (Keep this the same unless your DNS provider requires a specific TTL)
The Host @ stays the same to apply to your root domain. What you need to change is the value after Value:, which should point to the domain that handles incoming mail for your domain. Replace mail.stevesavers.com with your own mail server domain.

These DNS records set up email services for your domain. For the third time, here’s what stays the same and what needs changing:

SPF, DKIM, and DMARC: Most parts of these records remain the same, but you’ll need to customize the DKIM public keys and the domain-specific parts (like email addresses for DMARC reports or SPF includes).
MX and CNAME records: The basic structure stays the same, but you’ll need to update the domain values to point to your own mail server.
By carefully adjusting the fields noted for customization, you can provide the DNS setup matches your unique mail and web infrastructure.


 

 

 


4.3 Go back to Postmark & verify your DNS records.
Go to postmark.com and log in.
Go to your domain interface, go to Sender Signatures.
Click onto the ones you just created.
Click VERIFY next to both DKIM and Return Path.
If it doesn’t work yet, no big deal, DNS changes can take time to propagate.

Step 5: pfSense firewall introduction
So you have a basic idea on how to use pfSense as a basic router, but we haven’t dealt with port forwarding or messing with the firewall yet. Let’s get into that.

Before we move on to making the necessary firewall rules to allow us to receive email, let’s discuss aliases.

What makes firewall rules easy to manage are aliases.


Lesson 1: Aliases in pfSense

What are Aliases in pfSense?
Aliases in pfSense are placeholders that can represent:

IP addresses
Networks
Ports
URLs
For example, instead of having to make a separate NAT & firewall rule to open port 993 for 8.8.8.8, 9.9.9.9, 10.10.10.10, etc., I can make ONE firewall rule and enter the “alias” I created into the field where I would usually put an IP. I’d create an alias for those three IPs.

The cool part about this is if I ever want to add or remove one of those IPs, I don’t have to change firewall rules or delete/add firewall rules. I just change my alias.


Practical example:

If you’re using a service like Freshdesk (CRM system):
Freshdesk needs to connect to your mail server
You don’t want to give Freshdesk VPN access
Freshdesk doesn’t have VPN access anyway
Here’s how you can handle this situation:
Add their IPs to your alias
Only those IPs will see your mail server
Everyone else gets blocked before even seeing the service
Using aliases this way means:
Your mail server is invisible to random internet traffic
Only trusted IPs can even attempt connection
Much more secure than opening ports to everyone
IMPORTANT: While port 25 needs to be open to the world for receiving email, other mail-related ports (587, 993, etc.) should only be open to trusted IPs or VPN users.Let’s say I am making firewall rules to allow Freshdesk customer service software to access my email system. Can you imagine making a firewall rule for EACH of these individually

Can you imagine having to add all of those IPs as its own separate rule, or having to update them all each time freshdesk’s IPs changed? That would be a nightmare!

Aliases allow us to add all of these IP addresses to a single thing called “freshdesk IP addresses” – then, all we have to do is make a firewall rule with “freshdesk IP addresses” as the source or destination, rather than a bunch of rules for each individual IP.


Benefits of Using Aliases
Simplification: Instead of entering “192.168.5.3” into a firewall rule, if I make an alias, I can just enter “mailserver”, once I have set up a “mailserver” alias that directs to the mailserver.
I can add to it! Let’s say I have 1 smart television in my house. I want to block it from going onto the internet to anything besides a single Netflix IP address, so I add a firewall rule to block it from going online to anything besides the Netflix IP address. Let’s say my family buys 3 more smart TVs… I don’t want to set up a new set of firewall rules each time. Aliases allow me to add multiple IP addresses to a single alias! Instead of having to make 5 new sets of rules, I can keep my existing firewall rules as they are, and simply add the new IP addresses to the alias.
Maintainability: When you need to update multiple firewall rules, you can just update the alias instead of each individual rule.
Readability: Aliases make firewall rules more understandable by using descriptive names instead of raw IP addresses or port numbers.

WTF? OpenVPN was set up so we DON’T open ports; why are we talking about opening ports?
If you are accessing your mailserver using OpenVPN (AS YOU SHOULD), this doesn’t matter. You will be opening port 25 to the world so you can receive email, but for the rest of the ports, these are ONLY NECESSARY IF YOU WANT CLIENTS WHO ARE NOT CONNECTING TO YOUR VPN TO BE ABLE TO LOG INTO AN EMAIL ACCOUNT AND READ THEIR MAIL AND SEND MAIL ON YOUR MAILSERVER!!!

Plus, the self-hosted phone system is going to require we allow some external IPs belonging to our SIP trunking provider (the thing that lets you receive & send calls to other phones outside your house) to access our server anyway, so you might as well learn about aliases now.


How to Set Up Aliases in pfSense

5.1.1 Accessing the Aliases Page
Log into the pfSense web interface.
Navigate to Firewall > Aliases.
Click Add

5.1.2 Creating an Alias
In the Name field, enter a descriptive name for your alias (e.g., “WebServers” or “BlockedIPs”).
Select the Type of alias you want to create:
Host: For single IP addresses
Network: For subnets
Port: For port numbers
URL: For lists of IPs or networks from a URL
In the Description field, enter a brief explanation of the alias’s purpose. Here, I would enter mailserver.
In the Content box, enter the values for your alias:
For IP aliases: Enter IP addresses, one per line, such as our mailserver at 192.168.5.2.

5.1.3 Using Aliases in Firewall Rules
Go to Firewall > NAT.
Add a new rule or edit an existing one.
In the source or destination fields, you can now select your alias from the drop-down menu.
For port fields, you can select port aliases.
Example rule using aliases:

Action: Pass
Interface: WAN
Source: Any
Destination: WebServers (alias)
Destination Port: WebPorts (alias)
This rule allows incoming traffic to the IP addresses defined in the WebServers alias on the ports defined in the WebPorts alias.


Using Aliases for Secure Access
If you want external access to your mail server without requiring VPN, you’ll need to set up aliases for trusted IPs; or open your server to the entire world, which is a poor idea.


Lesson 2: Setting Up pfSense Firewall Rules for a Mail Server

Understanding NAT vs. Firewall Rules
Let’s understand the two types of rules you need to set up in pfSense:


NAT (Network Address Translation)
NAT determines where traffic goes. Here’s why it matters:

Your network has one public IP that the world sees
But you might have 200+ computers internally
When someone sends you an email, NAT tells the router “traffic on port 25 goes to the mail server, port 80 goes to the web server” etc.
Think of NAT like a restaurant host - they decide which table gets which customers.


Firewall Rules
Firewall rules determine if traffic is allowed to pass. After NAT directs traffic to a computer, firewall rules decide if it gets through.

Think of firewall rules like the bouncer - they decide if you get in at all.


Practical Application
NAT port forward is when the router sees an email coming in on port 25 to my spectrum internet address, and sends that email to our mail server on port 25.

Once NAT has sent that email to my mailserver on port 25, the firewall rule is what allows that traffic to access port 25 on our mailserver.


 

 

 

 

 


Setting Up Mail Server Port Forwarding so you Receive emails:
A “mail client” is a program you use to read & send your email from the mail server (the mailcow machine we are setting up). Examples are k9 mail, Microsoft Outlook, Mozilla Thunderbird, etc., or just using the web interface.

If you are going to use the mail server while connected to the VPN, THIS IS THE ONLY RULE YOU NEED TO ADD! This is for receiving email. This port must be opened to the public.


Create NAT Rule
Access pfSense at https://192.168.5.1
Go to Firewall → NAT
Under the Port Forward tab, click Add
Configure the following:
Interface: WAN (incoming traffic)
Protocol: TCP
Source: Any (you can’t predict which mail servers will email you)
Destination: WAN address
Destination Port Range: 25
Redirect Target IP: Your mail server IP (here in our example it’s 192.168.5.3)
Redirect Target Port: 25
Description: “Receive Emails”
Important: Check “Add associated filter rule”
Click Save
Click Apply Changes
Critical Note: Port 25 MUST be open or you’ll never receive email. This is non-negotiable for a mail server.

NOTE: When setting up port forwarding for a mail server, make sure that your ISP isn’t blocking it to stop spam. Yours might. It’s not unheard of with residential internet providers. You are paying for a residential connection, not a business one, and they’ll remind you of it way they can(actually, they’ll do that even when you pay $409.99/mo for the business one).


Step 6: Add pfSense Firewall Rules (for real)
You don’t need to add ALL these rules below. If you are okay with being connected to your VPN, or on your local network, to receive & send email, the only rule you need to add is rule #1 so you can receive mail which you just did.

If you want to allow IP addresses that are NOT connecting to your server via VPN into your mail server, you would create an alias with those IPs using the steps in Lesson 1 above, and then use that alias (called mailserver_trusted_clients in this case) for everything.

One instance would be if you use a service like Freshdesk for customer service & opt to use your own mail server. In this case, you would have to allow their IP addresses to access your server so that Freshdesk can read your customer service inbox, and send emails as your customer service email.


 

 

 

 

 


Rule 1: Forwarding SMTP (Port 25) – the ONLY rule you need if you are using OpenVPN to connect to your mailserver!
Protocol: IPv4 TCP
Source: Any
Destination: 192.168.5.3
Port: 25 (SMTP)
Description: NAT Forward Postfix SMTP to Mailcow
What this rule does:

This rule forwards unsecured SMTP traffic on port 25 to the Mailcow server at 192.168.5.3.
SMTP on port 25 is traditionally used for sending emails between email servers. However, it’s not encrypted by default, meaning the data can be sent in plain text.
Why this is ALWAYS needed: Although not as secure as SMTPS, port 25 is required for email delivery between servers on the internet. When your Mailcow server sends or receives emails from other email servers, it typically uses SMTP on port 25. This rule makes sure that your Mailcow server can communicate with other email servers to handle incoming and outgoing email traffic. Keeping port 25 closed means saying goodbye to receiving email. If you’re like me, this might be step 1 to solving a lot of life’s problems…

Rule 2: Forwarding SMTPS (Port 465)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 465 (SMTP/S)
Description: NAT Forward Postfix SMTPS to Mailcow
What this rule does: - This rule allows secure SMTP (SMTPS) traffic on port 465 from the clients defined in the mailserver_trusted_clients alias to be forwarded to the Mailcow server running on 192.168.5.3. For instance, if you are integrating self-hosted-email with a service like freshdesk, you would want to open this port so their app can send emails using your server. However, you would not want to open it to the entire world, just for the clients you want. In the case of freshdesk, you might make a mailserver_trusted_clients alias with all of freshdesk’s IP addresses so they make it through on port 465, but nobody else does. - SMTP (Simple Mail Transfer Protocol) is the protocol used for sending emails. The S at the end of SMTPS indicates that this is a secure version of SMTP, meaning the communication is encrypted using SSL/TLS. - When this is needed: This rule allows email clients that are NOT connected to your server via VPN to send emails using encryption. If this port is closed, they will not be able to connect to your mail server to send mail. - When this NOT needed: This rule is unnecessary if you are sending mail by connecting to your mailserver via VPN, or locally on your home network. It is unnecessary if you do not have external services such as freshdesk that you integrate with your mailserver.


Rule 3: Forwarding Submission (Port 587)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 587 (SUBMISSION)
Description: NAT Forward Postfix Submission to Mailcow
What this rule does: - This rule forwards traffic on port 587 to your Mailcow server at 192.168.5.3.

Port 587 is used for email submission by clients (i.e., when you’re sending an email through an email client like Outlook or Thunderbird). This port requires authentication and typically uses STARTTLS to secure the connection.
Why this is needed: Unlike port 25 (which is often used for server-to-server email transmission), port 587 is specifically used for sending emails from a client to the server. When you configure an email client to send messages, you often use port 587 with authentication. This rule makes sure that clients (in this case, the trusted clients defined in mailserver_trusted_clients) can securely submit their emails for sending through Mailcow.
When this NOT needed: This rule is unnecessary if you are sending mail by connecting to your mailserver via VPN, or locally on your home network. It is unnecessary if you do not have external services such as freshdesk that you integrate with your mailserver

Rule 4: Forwarding IMAP (Port 143)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 143 (IMAP)
Description: NAT Forward Dovecot IMAP to Mailcow

What this rule does:
This rule forwards IMAP traffic on port 143 to the Mailcow server at 192.168.5.3.
IMAP (Internet Message Access Protocol) is used by email clients to retrieve emails from the mail server. IMAP allows users to keep their emails on the server and access them from multiple devices.
Why this is needed: This rule allows clients to access their emails using the non-encrypted version of IMAP on port 143. It allows clients to view and manage their emails stored on the server without downloading them to their devices.
When this NOT needed: This rule is unnecessary if you are receiving mail by connecting to your mailserver via VPN, or locally on your home network. It is unnecessary if you do not have external services such as freshdesk that you integrate with your mailserver

Rule 5: Forwarding IMAPS (Port 993)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 993 (IMAP/S)
Description: NAT Forward Dovecot IMAPS to Mailcow

What this rule does:
This rule forwards secure IMAP traffic (IMAPS) on port 993 to the Mailcow server.
IMAPS is the encrypted version of IMAP. It uses SSL/TLS to secure communication between the email client and the server.
Why this is needed: This rule allows users to securely access their emails stored on the server using IMAP. This is the preferred method for most modern email clients, as it encrypts the communication, making sure that sensitive information like email contents and credentials are protected while being retrieved by the client.
When this NOT needed: This rule is unnecessary if you are receiving mail by connecting to your mailserver via VPN, or locally on your home network. It is unnecessary if you do not have external services such as freshdesk that you integrate with your mailserver

Rule 6: Forwarding POP3 (Port 110)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 110 (POP3)
Description: NAT Forward Dovecot POP3 to Mailcow

What this rule does:
This rule forwards POP3 traffic on port 110 to the Mailcow server.
POP3 (Post Office Protocol version 3) is another protocol used to retrieve emails from the server. Unlike IMAP, POP3 typically downloads emails to the local device and removes them from the server.
Why this is needed: This rule allows clients to retrieve emails using POP3. Some users or legacy email clients may prefer to use POP3 if they want to download and store emails locally rather than keeping them on the server.
When this NOT needed: This rule is unnecessary if you are receiving mail by connecting to your mailserver via VPN, or locally on your home network. Also, why are you even thinking of using POP3? Don’t do this.

Rule 7: Forwarding POP3S (Port 995)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 995 (POP3/S)
Description: NAT Forward Dovecot POP3S to Mailcow

What this rule does:
This rule forwards secure POP3 (POP3S) traffic on port 995 to the Mailcow server.
POP3S is the encrypted version of POP3, using SSL/TLS for secure communication.
Why this is needed: This rule enables users to securely retrieve their emails using POP3S. This is preferred over regular POP3 because it makes sure that the email contents and credentials are transmitted securely.
When this NOT needed: This rule is unnecessary if you are receiving mail by connecting to your mailserver via VPN, or locally on your home network. Also why are you even thinking of using POP3? Don’t do this. Use IMAP, POP3 in 2024 is pure insanity.

Rule 8: Forwarding ManageSieve (Port 4190)
Protocol: IPv4 TCP
Source: mailserver_trusted_clients
Destination: 192.168.5.3
Port: 4190
Description: NAT Forward Dovecot ManageSieve to Mailcow

What this rule does:
This rule forwards ManageSieve traffic on port 4190 to the Mailcow server.
ManageSieve is a protocol used to manage server-side email filtering rules (such as automated sorting of emails into folders, marking emails as spam, etc.). This is done on the server side rather than through a client-side rule.
Why this is needed: This rule allows trusted clients to create and manage email filtering rules on the server. For example, users can create rules to automatically move incoming emails from a certain sender into a specific folder. It’s useful for managing email organization and automating tasks at the server level. I don’t bother with this, but you can if you want to.

TL;DR of self-hosted email firewall rules:

Using OpenVPN to connect to your mailserver?
Port 25 is all you have to open to the public so you receive mail from other servers.


Need clients outside LAN that don’t have VPN access to connect to your mailserver?
Then you gotta make an alias with their IPs & make all of the rules I provided above.

Let’s say you want ANY IP from ANYWHERE IN THE WORLD to connect to your mailserver; which is a horrible idea; instead of an alias, you’d specify “any” in the “source” section.

This is a bad idea, IMO, on par with the bad idea of being a newbie & doing self-hosted mail.

What you should do: Just stick to using a VPN to access your inbox, install OpenVPN & K9 Mail on your Android phone and be done with it. Connecting to your VPN on a laptop as well is very easy, it’s one click or one command in the terminal & you should be doing that so you can access all of your other services anyway.**


Port 25 (SMTP)
Why it is open to everyone: Port 25 is used for server-to-server email transmission, which means email servers from around the world need to be able to reach your Mailcow server to deliver incoming mail. Since this is a very important function for your mail server, it makes sense to allow traffic on port 25 from any source.
Security concerns: Since port 25 is open to the world, it can be targeted by spammers or malicious actors trying to exploit the service. However, this is mitigated by using tools such as fail2ban, rspamd, and strong SMTP authentication policies to detect and block abuse.

 

 

 

 

 

 

 

 

 

 


Step 7: Verify SMTP Relay Setup
Test Email Delivery:
Once the configuration is saved, send a test email to ensure Mailcow is using Postmark to relay emails successfully. I would suggest sending your test email to four addresses:
Email to yourself (same email in Mailcow you are sending from).
Email to another mailbox on Mailcow.
Email to a “friendly” server, i.e., something not hosted by the main mega providers (another person who hosts their own email).
A Gmail/iCloud/Microsoft email address.
Each one tests a portion of the chain.

If 1 doesn’t work, you’re hopelessly screwed.
If 2 works but not 3, perhaps a network problem.
If 1, 2, & 3 work but not 4, you’ve likely screwed up something in the SMTP relay or DNS records process, but the networking configuration and Mailcow setup in general is mostly working. It’s also possible that you did everything right, but Google/Apple/Microsoft still hate you. It’s ok. You can’t hate them back though. As my first studio employer told me, “Louis, you hate nothing, you intensely dislike it!”
If all 4 work, great! If you get something like this in your email when sending, you made a stupid typo when setting up SMTP relay. Can you find mine?

 > This is the mail system at host mail.louishomeserver.chickenkiller.com.
  > I'm sorry to have to inform you that your message could not be delivered to one or more recipients. It's attached below. For further assistance, please send mail to postmaster. If you do so, please include this problem report. You can delete your own text from the attached returned message.
  > The mail system
  > <rossmanngroup@gmail.com>: Host or domain name not found. Name service error for name=smtp.postmark.com type=A: Host not found
  > <louis@rossmanngroup.com>: Host or domain name not found. Name service error for name=smtp.postmark.com type=A: Host not found
This concludes the guide on setting up Postmark as an SMTP relay for your Mailcow server, configuring DNS records, and setting up firewall rules. Remember to double-check all your configurations and test thoroughly to provide everything is working as expected. Or, don’t & give up. The latter is recommended.


Step 8 – Spam controls

 

 

 


Accessing the Rspamd Interface
To access the Rspamd web interface, you need to be logged in as an administrator on Mailcow. Here’s how you do it:

Go to http://your-mailcow-address/admin
Enter your admin password
Navigate to System > Configuration > Actions > Rspamd
Set your password for Rspamd
Once you’re in, you can train the system manually and upload things for it to learn from.


 

 


Accessing YOUR inbox’s spam controls
Log into the Mailcow interface with your EMAIL USERNAME & PASSWORD, NOT AS ADMIN
Go to Email → Spam Filter
Slide the slidy thingy & have fun :)
To set the spam controls for your specific account, log in as your USER to the web interface, not an admin.


pfBlockerNG for spam prevention
Remember when we set up pfBlockerNG in our pfSense router?

pfBlockerNG has IPv4 blocklists like Lashback that are great for reducing spam from known bad actors, such as people who explicitly send email to addresses that they know are on “unsubscribe” lists. If you use pfBlockerNG with these lists, when servers with IPs on these blocklists try to send you mail on port 25, they will be blocked at the router level before these known bad actors even make their way to your mailcow server or spam filter.

Take a look at these lists. They are incredibly useful!


Don’t do this
Warning: Self-hosting email is a high-maintenance, complicated task. Just because you can do it doesn’t mean you should. It’s a decision you might regret later.


Home Assistant to control your air conditioners & full smarthome control

 

 

 


What is Home Assistant?
Home Assistant allows you to control everything from your lights to your air conditioner to your car’s remote start, all within an open-source system that YOU control! It is a system that works with plugins developed by open-source devs around the world who are just as frustrated as you are that the smart home future we were promised is chock full of spyware, subscriptions, and enshittification. We’re going to be using this to adjust an air conditioner’s temperature, so if we’re going to be home early, we can tell it to turn on remotely a little earlier without allowing the A/C to connect to the internet, and also for getting alerts when someone walks by one of our security cameras.


Step 1: Installing Home Assistant

1.1 Download the Home Assistant KVM Image and Prepare it for Use
Go to the official Home Assistant website.

Find the KVM Image:

Scroll down to the section titled “KVM(virt-manager)”.

Click the link to download the latest KVM .qcow2.xz image from the official Home Assistant GitHub releases. Alternatively, you can download directly from the GitHub link provided here.

(Note: This file version will change over time, so make sure you are downloading the latest release.)

MAKE SURE YOU GRAB THE ONE FOR KVM VIRSH VIRTUAL MACHINE MANAGER IN LINUX, NOT THE VIRTUALBOX ONE!

Download and Unzip the Image:

Once the download is complete, you’ll need to unzip the .qcow2.xz file. Run the following command to decompress the file:

xz -d haos_ova-13.1.qcow2.xz
(Make sure the filename reflects the version you downloaded, as it may vary.)

Move the Unzipped Image to the Correct Directory:

Move the decompressed .qcow2 file to your virtual machine images directory, typically /var/lib/libvirt/images/. Use the following command to move it:

sudo mv ~/Downloads/haos_ova-13.1.qcow2 /var/lib/libvirt/images/
Set the Correct Ownership and Permissions:

Change the ownership of the image file so that it is owned by the libvirt-qemu user and group:

sudo chown libvirt-qemu:libvirt /var/lib/libvirt/images/haos_ova-13.1.qcow2
Set the right permissions to make sure it is readable and writable by the owner, but not everyone else:

sudo chmod 0640 /var/lib/libvirt/images/haos_ova-13.1.qcow2

 

 

 

 

 

 

 


1.2 Install the Home Assistant Virtual Machine on Ubuntu Server Linux
Before, we chose “local install media” when installing Ubuntu Server to our virtual machine for mailcow, but Home Assistant is a little different. It’s an operating system that is all ready to go – it’s installed, configured, etc. We are going to be choosing the “import existing disk image” option to boot it up.

Open Virtual Machine Manager:
Right-click on the desktop of your Ubuntu Server.
Navigate to Applications > System > Virtual Machine Manager.
Create a New Virtual Machine:
Once Virtual Machine Manager is open, click on Create a new virtual machine.
In the wizard that appears, choose the option Import existing disk image.
Unlike the past virtual machine where we were installing an operating system from scratch, this is an image of an operating system that has already been “installed” and configured elsewhere; therefore, all we need to do is import it.
Select the Home Assistant Image:
When prompted to choose an installation source, browse to /var/lib/libvirt/images/ and select the Home Assistant .qcow2 image you moved in the previous step.
Choose Operating System Type:
Select Generic Linux 2022 as the operating system type. The official Home Assistant instructions suggest using a “generic” Linux option.
Set Memory and CPU Allocation:
Set the RAM to 2048 MB (2 GB).
Assign 2 CPUs to the virtual machine.
It is recommended to use 2 CPUs, even though this might feel like overkill for a thermostat-related function. And it does.
Name the Virtual Machine:
In the same setup window, name the virtual machine homeassistant.
Customize Configuration Before Installation:
Before clicking Finish, make sure you check the box that says Customize configuration before install.
Set Firmware to UEFI: you want UEFI x86-64: /usr/share/OVMF/OVMF_CODE_4M.ms.fd – DO NOT CHOOSE THE ONE THAT SAYS “SECBOOT”
Set up this virtual machine to start every time the host computer, happycloud, boots by typing this into a terminal:

virsh autostart homeassistant
Check that this is set up properly by typing virsh dominfo homeassistant and seeing if the autostart line is set to enable.
If you don’t do this, you will realize once it is too late & you’ve left your house after you have rebooted your server (for whatever reason) that none of your services are working. This will suck.

 

 

 

 

 

 

 

 


Step 2: Start and Configure Home Assistant

2.1 Start the Virtual Machine
In Virtual Machine Manager, locate your Home Assistant virtual machine and start the VM.
Wait for the machine to boot up fully.

2.2 Identify the IP Address
Once the virtual machine has finished booting, check the console within Virtual Machine Manager. You will see an IP address displayed (e.g., 192.168.5.16).
We did not “install” this operating system like with the previous mailcow mailserver installation; we imported someone else’s installation. This means we do not have its IP address, nor were we given an opportunity to set up Home Assistant with a static IP yet. It is good to pay attention here so you see its IP address and know where to find it.
When it says the URL is http://homeassistant.local:8123, this is wrong. It is assuming that our “domain” is .local. By default, pfSense sets this to home.arpa.
If no IP address is displayed on the console, you can also check your DHCP server or router (like pfSense) to find the IP assigned to the Home Assistant VM.

2.3 Access Home Assistant Web Interface
Open a web browser on your local machine.
In the address bar, type the following to access the Home Assistant web interface: http://homeassistant.home.arpa:8123 (For example: http://192.168.5.16:8123).
At the time of writing this guide, Home Assistant will only load on http:// by default when first started, not https://, if you use their fully-fledged HaOS virtual machine image. Don’t worry, you didn’t break anything.

2.4 Follow On-Screen Setup Instructions
It will tell you to wait up to 20 minutes to load.
You will be greeted by the Home Assistant setup wizard. Follow the on-screen instructions to complete the setup.
Create a Home Assistant Account: Enter a username, password, and any additional information required.
Configure Location & Units: Choose your location and preferred units (imperial or metric).
Add Devices and Services: Home Assistant will begin searching for devices on your network. Depending on your network configuration, devices may automatically be discovered. This is pretty cool. I like this.
You don’t have to “trust” them, it’s open source so you can see what it is doing while probing. This is not probing to mess with or spy on you, it’s doing this to try to make your life easier… The thing technology was supposed to do for you.

2.5 Complete Setup
Once you’ve created your account and finished the basic configuration, Home Assistant will finalize the installation and setup. You are now ready to take back your air conditioner from the proprietary cloud.

Step 3: Configure Home Assistant with a Static IP

Home Assistant Network Configuration:




3.1 Access Home Assistant’s Network Settings
Open the Home Assistant web interface by navigating to http://[your_homeassistant_ip]:8123.
Once logged in, go to Settings (found at the bottom left of the sidebar).
From the Settings page, click on System and then select Network.

3.2 Modify Network Interface
In the Network section, find the network interface (e.g., eth0) that Home Assistant is using.
Click Configure next to the interface to edit its settings.

3.3 Switch to a Static IP Configuration
Change the network type from DHCP to Static to manually configure the IP address.
Set the following details:
IP Address: Enter the desired static IP address (e.g., 192.168.5.4).
Gateway: Enter the gateway IP address, the IP of your pfSense router (e.g., 192.168.5.1).
DNS Server: Enter the IP address of the DNS server (your pfSense router’s IP, e.g., 192.168.5.1).

3.4 Save the Configuration
Once you’ve set the static IP, gateway, and DNS, click Save to apply the changes.
Home Assistant will now be reachable at the static IP address you configured.

3.5 Save the Configuration
Once you’ve set the static IP, gateway, and DNS, click Save to apply the changes.
Home Assistant will now be reachable at the static IP address you configured.

![(images/lu55028jxdtp_tmp_5504653d.png)


 

 


Add a Static IP mapping in pfSense

3.6 Log in to pfSense
Open your web browser and navigate to the pfSense web interface (e.g., https://192.168.5.1 or https://pfSense.home.arpa).
Log in using your admin credentials.

3.7 Navigate to DHCP Server Settings
Once inside pfSense, go to Services > DHCP Server.
In the DHCP Server settings, go to the LAN tab, as this is where you’ll configure the static mapping for devices on your local network.

3.8 Add a Static IP Mapping
Scroll down to the DHCP Static Mappings section and click on Add Static Mapping.

3.9 Enter the Information
MAC Address: Find the MAC address of your Home Assistant virtual machine. To do this:
In pfSense, navigate to Diagnostics > ARP Table.
Look for the MAC address associated with the Home Assistant VM’s current IP (this can also be found within the Virtual Machine Manager or via the Home Assistant network settings).
IP Address: Enter the static IP address you configured earlier in Home Assistant (e.g., 192.168.5.4).
Description: Enter a description for easy identification (e.g., homeassistant).
Hostname: Enter homeassistant

3.92 Save and Apply Changes
Click Save to add the static mapping.
After saving, click Apply Changes to make sure the static IP reservation is applied on your network.

3.94. Make Sure This Actually Works
After configuring the static IP and DHCP mapping:
Make sure Home Assistant is reachable at the assigned IP (e.g., http://192.168.5.4:8123).
In pfSense, you can check the Status > DHCP Leases section to confirm that Home Assistant is using the correct IP address and that the static mapping is working.

 

 

 

 

 

 

 

 


Step 4: Set Up the Venstar Thermostat so Home Assistant can see it

4.1. Connect the Venstar Thermostat to Wi-Fi
On the thermostat, go to Wi-Fi Setup. The thermostat will display a list of available networks.
Select your desired Wi-Fi network and enter the password if necessary.
Once connected, make sure that the thermostat remains on the same network that your Home Assistant instance is on, or another network that can communicate with Home Assistant.
NOTE: Make sure you tap the right network; this garbage touchscreen makes it very easy to tap the wrong network & not notice it. Whoever chose this touchscreen should be in the same prison with the engineers of the A1237/A1304 model MacBook Air from 2008.


4.2 Configure the Local API on the Thermostat
On the thermostat, navigate to the Local API Options.
Turn on Local API access, which is necessary for Home Assistant to communicate with the thermostat.
Set a username (e.g., second floor), and configure a Basic Auth password. You’ll need this information when adding the thermostat in Home Assistant.

4.3 Assign a Static IP to the Thermostat
On the thermostat, navigate to Manual Setup > Network Settings.
Assign a static IP to the thermostat. This ensures that the IP address does not change, which is very important or you will find yourself freezing to death when you can’t turn off the A/C.
NOTE: Home assistant needs to know where to find the thermostat; at the same place, every single time. Anytime you attach an IoT device to your network, it is a good practice to give it a static IP. You will find out later in the “syncthing” section why expecting “auto locate” features to work proprerly is a bad idea. Summers are 117 degrees fahrenheit in Texas; I’m not trusting that to DHCP.

IP Address: 192.168.5.18 (or another appropriate IP in your network range)
Gateway: 192.168.5.1 (typically your pfSense router’s IP)
DNS Server: 192.168.5.1
Subnet Mask: 255.255.255.0

4.4 Confirm the Settings
After entering the network configuration, make sure that the thermostat is connected and reachable on your network.

 

 

 

 

 

 

 

 

 

 

 

 

 


Step 5: Add the Venstar Integration in Home Assistant

5.1 Access Home Assistant
Open the Home Assistant web interface by navigating to http://[your_homeassistant_ip]:8123.
Log in with your Home Assistant credentials.

5.2 Navigate to the Integrations Section
In Home Assistant, click on Settings from the sidebar.
Under Settings, go to Devices & Services.
Click on Add Integration.

5.3 Search for the Venstar Integration
In the search bar, type Venstar to find the Venstar integration.

5.4 Enter Thermostat Details
When prompted, enter the following information:
Host: Enter the static IP address you assigned to the thermostat (e.g., 192.168.5.18).
Username: Enter the username you set up on the thermostat (e.g., second floor).
PIN Code: If required by your thermostat model, enter the PIN code (optional). THIS THERMOSTAT DOES NOT REQUIRE PIN
SSL Certificate: yes by default for my thermostat, may be different for yours. For mine, it is yes.

5.5 Submit the Integration
Click Submit. Home Assistant will now attempt to connect to your Venstar thermostat using the provided details.
If successful, the Venstar thermostat will be added as a device in Home Assistant.

Step 6: Configure the Thermostat in Home Assistant

6.1 Assign the Thermostat to an Area
After adding the integration, you can assign the thermostat to an area, such as Living Room. This part confuses me, there are so many labels & subcategories. It is easy to get lost in them all.

6.2 Add Thermostat Controls to Your Dashboard
Go to Overview in Home Assistant.
Click the diagonal line that is supposed to look like a pencil in the upper right hand corner.
Now you are in the edit dashboard menu, that does absolutely nothing.
Click the three dots in the upper right corner, then click take control so you can actually edit your dashboard.
Click start with an empty dashboard
Click on Edit Dashboard, then click Add Card.
Select Thermostat as the card type, and choose your Venstar thermostat from the list.
Give the thermostat a cool name, like Second Floor Thermostat, and click Done.

6.3 Customize the Dashboard
If you want to adjust or hide certain things, you need to click “Take Control” in what is some of the most confusing UI of all time.
NOTE: You have to hit Take Control in order to do anything with the interface. This is not obvious or intuitive. I set up my dashboard on android when I set up my own system, so I never saw the dashboard in the web interface. I tried the web interface dashboard for the first time when I did this guide. It owned me good.


6.4. Use the Venstar Thermostat in Home Assistant
Control the Thermostat
From the dashboard, you can now adjust the temperature, set heating or cooling modes, and control the fan (e.g., always on or only when the compressor is active).
View Historical Data
Home Assistant provides historical graphs showing temperature changes and thermostat actions (e.g., target temperature vs. actual temperature) over time, which you can view directly in the thermostat card on your dashboard.

 

 

 

 

 

 


Step 7: Install Home Assistant Application on Your Phone to Adjust POS Thermostat So You Never Have to Touch Its Touchscreen Again

7.1 Install the Home Assistant App on Android
Open the Google Play Store
On your Android device, open the Google Play Store app.
Search for Home Assistant
In the search bar, type Home Assistant.
Install the App
Once you find the Home Assistant app (from Nabu Casa), tap Install to download and install it on your phone.
Open the App
After installation is complete, tap Open to start the Home Assistant app.

7.2 Make Sure OpenVPN Connect is Connected
Open the OpenVPN Connect app and connect to the VPN profile you set up for accessing your home network.
It’s important that you are connected to your VPN when accessing Home Assistant from outside your local network! None of this is set up with open ports to the outside world. Without VPN, no air conditioning for you.


7.3. Log In to Home Assistant on Android
Launch the Home Assistant App
Open the Home Assistant app you installed earlier.
Connect to Home Assistant
The app may automatically search for your Home Assistant instance. If it doesn’t find it, you can manually enter the IP address. Since you are connected via VPN, you’ll enter your Home Assistant server’s local IP, aka http://192.168.5.4:8123.
You can’t add 192.168.5.4.
You can’t add 192.168.5.4:8123.
IT MUST BE http://192.168.5.4:8123.
You have to have the http:// and the port.
Log In
Enable Location Tracking (Optional)
You’ll be prompted to enable location tracking. You can choose to allow or deny this depending on your preferences. They’re not spying on you though; they’re nice people, not like the evil bastards that sold you your car.

7.4. Adjust the Thermostat Using the Home Assistant App
Access the Thermostat in the App
After logging in, you’ll see the Home Assistant dashboard.
FInd your Venstar Thermostat (e.g., Second Floor Thermostat) on the dashboard.
Control the Thermostat
Tap on the thermostat card to open the controls.
From here, you can:
Adjust the Temperature: Use the sliders or buttons to set the temperature.
Set Mode: Change the thermostat to Heat, Cool, or Auto.
Fan Control: Choose whether the fan should run Continuously or only when the heat/AC is on.
Monitor Historical Data on when you Had it on
The app will display historical data showing the target temperature and current room temperature over time, so you can see when it was on, etc.
Historical data will not show how many times you have punched the thermostat’s touchscreen, cursed at Venstar, or threatened the lives of the people who engineered it. But it should.


Home surveillance camera system with alerts:
Next up, I’m going to show you how to set up a home surveillance system. This system will send alerts to your phone whenever someone passes by the cameras around your house. These security cameras use standard protocols like RTSP and ONVIF – they are STANDARDS, and as a result, they cannot be taken away from you later. When you buy these cameras, YOU own the cameras, YOU own the video, and YOU own the alerts system. No cloud subscriptions, nobody having the ability to change the terms of the sale. No bullshit. :)


Step 1: Choosing cameras
For this tutorial, I am using a Hikvision camera as an example.


Why Choose Hikvision Cameras?
I’m settling with Hikvision for the same reason your parents settled on each other; not because they’re the best, but because they’re good enough & available. These cameras are everywhere, especially in small businesses in New York City. When businesses close and liquidate, you can find these cameras as cheap as $150 for a lot of eight, that do 2 megapixel video in good enough quality to see license plates and make out fine facial features.

You can find these cameras on eBay for as low as $30 or $40 each, and sometimes even cheaper in bulk at liquidation sales. Because they’re so popular, & cheap for the quality you can get, I’m using them as an example.


Alternatives for the Best Quality
If you’re looking for the best of the best, I suggest cameras from a company called Axis. They make really high-quality stuff, but you’re not finding a lot of 8 for $150 in a liquidation sale.

If you want the best, there’s nothing like AXIS.

If you are concerned about Chinese equipment phoning home & sending Xi Jinping photos of you pissing in your backyard at 1 AM, I’ll show you how to create a second network in pfSense at the end of this guide. Once that’s done, you can make it way more difficult for Xi to get a good view.


Step 2: Setting up the Hikvision Camera from Scratch

2.1 Introduction to Hikvision IP issues
When you get a good camera, it usually uses DHCP to connect to your network. This means when you hook it up, you’ll be able to see it in the ARP table on your pfSense router. It’ll grab an IP address that your router provides, and boom, it’s on the network.

…I said a GOOD camera. These are (likely grey market) Hikvisions set up into god knows what configuration being sold by a business liquidator.

Cheaper cameras might not do this. They often come with some weird static IP like 192.0.0.64, and you have no idea what it’s trying to connect to. Hikvision cameras can be like this sometimes.


 

 


2.2 Download the SADP Tool
To fix this IP issue, Hikvision offers a tool called SADP. Unfortunately, this tool requires Windows. So, I’m booting up a sandboxed Windows computer here. It’s a burner computer I use for college math classes because, apparently, you can’t learn math on GNU/Linux, so I keep it around for the cancer that is Pearson Vue.

Download and Install SADP: Grab it from Hikvision’s website.

Sometimes, these cameras come with passwords that even the seller doesn’t know. You might have to reset it by hitting a button inside the camera to get it back to default settings.

Preparing the camera for login

Once SADP finds your camera, you can log in and configure it. Often, you’ll need to look up the default password online or in the manual.


 

 

 


2.3 Running SADP to prepare camera for login
Once installed, run SADP and have it find your camera. Once it finds your camera, click on that camera, set it to DHCP, and apply the configuration. You have to enter the password to do this.

The reason we are using DHCP at first rather than static IP is because this is insanely janky & I want to confirm that it even works & lets you log in at all before going further.

If you know the password, you’re done with 99% of the setup. If it doesn’t work, google the default password for that specific model of hikvision camera.

If that doesn’t work, you can either:

Message the seller and ask them, but 99% of the time they know less than you about whatever they’re liquidating
Open the camera physically & find a button you can hit to reset it. At that point, the default user/pass you find on google should now work.

 

 


2.4 Logging into your newfound camera
After this, sign into your pfSense router and go to Status —> DHCP Leases to find your camera. I used Diagnostics —> ARP Table since I’m used to it. Once you know its IP, put it into your web browser and log right in. :)


 


2.5 Configuring a Static IP
First things first, you want to give your camera a static IP address. For instance, if you choose 192.168.5.19, you set it so you always know where to find it. This is necessary; imagine your system goes offline for a few minutes and something steals your camera’s IP address, and now your security camera recorder is trying to get a video feed from your refrigerator? Sadly, by the time this is published, your fridge might actually have a video feed…

Configure network settings with a static IP:
Click Configuration
Click Network on the left side
Uncheck DHCP
Set an IPv4 Address on your subnet, anything from 192.168.5.5-192.168.5.254 will do here.
Set the IPv4 Default Gateway to be your pfSense router.
Click Test to make sure you didn’t screw something up before you save this configuration & can no longer log into your camera.
Set Preferred DNS server and Alternate DNS server to the IP address of your pfSense router, which in our case is 192.168.5.1.
User management: Set a username and password for security.

2.6 Configure a Static Mapping in pfSense
Follow the same instructions from our prior static mappings to set up a static mapping for our camera so that other devices do not steal its IP address.


 

 


2.7 Create a REAL Password for the camera
No, we’re not keeping the username and password to “admin/password”

Once inside the camera’s configuration interface, go to Configuration at the top.
Go to System on the left side.
Go to User Management.
Click Modify on the admin user.
Don’t use the word “password” or “12345” as your password.
Put this in a password manager when you’re done. Not a post-it on your monitor.
Don’t write the password on the camera. I will come through this screen like Samara from The Ring and drag you so deep down a well you’ll end up on a cave diving YouTube channel.


2.8 Change Video Codec to H.264
When it comes to video encoding, I’d use H.264 over H.265. Frigate & web browsers can be fussy playing back H.265, and the quality bump is not something I notice enough to be worth the aggravation. Given this is a beginner’s guide, the safe choice is to use the codec that is less likely to cause aggravation.

Frigate is going to have two streams – one that detects when something is going on (a dog, a cat, a car, a human, etc.), and another that does the recording. If we have a high-quality stream doing all of the detection work, our system is going to be killing itself all the time unnecessarily. We don’t need 12k Blackmagic Ursa quality video to tell whether we’re looking at a car’s license plate or a plastic bag in the wind. We do need good quality to record, though.

We’re going to set up one high-quality stream for recording, and another lower-quality stream for monitoring what’s going on. This way, we get high-quality video for playback, without unnecessarily blowing up the resource consumption on our computer.

While logged into the camera interface, click Configuration.
Click Video/Audio on the left side, and select Stream Type as Main Stream (Normal). This is the feed we will be recording.
For Main Stream (Normal), set Video Encoding to H.264.
Set Video Quality to Highest.
Resolution and Frame Rate are up to you – I like the highest resolution that gets me at least 20 frames per second. Lower than this and it starts to turn into a slideshow.
Now, select Stream Type and click onto the 2nd stream listed.
Set a very low Resolution, something in the 600x300-ish range.
Set the Video Quality to medium.

2.9 Finding the URL where we access the camera’s stream
Before setting up your NVR software, make sure you can view the stream using a program like VLC. Here’s how you do it:

Find the stream address: Use NMap to discover all streams on port 554 (RTSP port).

nmap -d --script rtsp-url-brute -p 554 192.168.5.19
Identify streams: Look for streams ending in .sdp, typically stream1 for high quality and stream2 for lower quality.

Modify the URL: Adjust the RTSP URL with your username and password.

rtsp://username:password@<camera_ip>/stream1.sdp
Hint: You will see the high quality & the low quality stream in this list. You’ll have to mess around a bit to figure out which one is which; it should be obvious when you are viewing the high quality stream & when you are viewing the low quality stream, based on the video quality.



2.99 Testing Streams in VLC
Once you’ve got the URLs, test them in VLC to ensure they work. You can click Media—> Open Network Stream and then enter the URL. If you don’t have VLC… Get VLC. It is the best multi-format video player there is.

Once you have a working & properly set up camera, let’s install our NVR – that stands for Network Video Recorder. This is what will monitor the video feeds coming from our cameras & record it to disk for us.


Step 3: Installing Docker and Setting Up Frigate with Specific Version 0.13.2
Frigate is a lovely network video recorder.

Next, we’re going to clone the Frigate repository. I’m going to download Frigate, but I’m using the old version of Frigate rather than the new version. I’ll show you why once I’m done installing. The new version, in my opinion, took a well thought through user interface and destroyed it. I don’t mean minor changes; think Amber Heard doing plastic surgery on Johnny Depp. It’s that bad.

Johnny Depp would still look better after that than Frigate looked from 0.13 —> 0.14. That’s what happened to Frigate from version 0.13 to 0.14. They destroyed it. You can’t even view events for more than one day at a time. It’s horrifically bad.

I’m downloading an old version, and I’ll show you the differences so you can decide for yourself. The setup routines are IDENTICAL with regards to configuring alerts in Home Assistant, etc.

This project still deserves donations, purchases, & funding for how good Frigate 0.13 is, as well as thanks & praise for keeping it open source so we even HAVE the option to use older versions.


3.1 Install Docker
Verify Existing Docker Installation:

Run the command to check if Docker is installed: docker --version. Make sure the version is 24.0.0 or later. If it’s an older version, remove it by using:

sudo apt remove docker docker-engine docker.io containerd runc
Install the Latest Version of Docker:

Download and install Docker using the official installation script. Run:

curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
Note: Use the official Docker installation, not the Snap version. The Snap version is horrible & causes tons of issues. If you got tricked into installing Docker at the end of the Ubuntu server installation prompts, I am sorry, but you have to remove that, it’s garbage. Run sudo snap remove docker and never look back.

Install Docker Compose:

sudo apt install docker-compose-plugin -y
Verify Docker Compose Installation:

Make sure Docker Compose version is 2.0 or higher by running:

docker compose version
Set Proper Permissions for Docker:

Docker typically requires root permissions, but you can add your user to the Docker group to avoid using sudo. Run:

sudo usermod -aG docker $USER
Log out and log back in, or run:

newgrp docker

3.2 Install Frigate
Create a Directory for Frigate:

Run the following command to create a directory to store Frigate files:

mkdir -p /home/$USER/Downloads/programs
cd ~/Downloads/programs
Clone the Frigate Repository:

Clone the Frigate GitHub repository by running:

git clone https://github.com/blakeblackshear/frigate.git
cd frigate
Set Up Docker Compose for Frigate:

Create and edit the docker-compose.yml file. Make sure it specifies Frigate version 0.13.2. New versions use a horrible user interface that is rage inducing. My example file below specifies version 0.13.2 for you. You’ll need to set the container name, restart policy, image version, shared memory size, devices (e.g., USB Coral, PCIe Coral, video device for Raspberry Pi), and volumes for storing local time, config files, media, and cache. Be sure to open necessary ports (e.g., 5000, 8971, 8554, 8555).

*If any of what I said in the last bulletpoint after the “rage inducing” part confuses the hell out of you, don’t worry: you have the easiest path there is; JUST COPY AND PASTE BELOW WITHOUT MESSING WITH IT!

version: "3.9"
services:
  frigate:
    container_name: frigate
    privileged: true # This may not be necessary for all setups
    restart: unless-stopped
    image: ghcr.io/blakeblackshear/frigate:0.13.2 # Last good version
    shm_size: "64mb" # Update for your cameras based on requirements
    devices:
      - /dev/bus/usb:/dev/bus/usb # USB Coral, modify for other hardware
      - /dev/apex_0:/dev/apex_0 # PCIe Coral, modify based on your setup
      - /dev/video11:/dev/video11 # For Raspberry Pi 4B
      - /dev/dri/renderD128:/dev/dri/renderD128 # Intel hwaccel, update for your hardware
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ./config:/config
      - ./storage:/media/frigate
      - ./database:/data/db
      - type: tmpfs # Optional: Reduces SSD wear
        target: /tmp/cache
        tmpfs:
          size: 1000000000
    ports:
      - "8971:8971"
      - "5000:5000" # Internal unauthenticated access. Be careful with exposure.
      - "8554:8554" # RTSP feeds
      - "8555:8555/tcp" # WebRTC over TCP
      - "8555:8555/udp" # WebRTC over UDP
    environment:
      FRIGATE_RTSP_PASSWORD: "password"
IMPORTANT NOTE: This is going to record to your solid state drive for your main drive by default, which is very bad practice. The only reason it is configured this way is because we have not gotten to the zfs pool creation part of the guide, where we will create a redundant, encrypted, self-healing array of drives as a zfs pool. We want to record camera footage to large hard drives, not tiny solid state drives.

Later on in the guide, you will want to change this once ZFS is set up. The two lines of interest will be:

      - ./storage:/media/frigate
      - ./database:/data/db
This is still set to record everything to main drive: we will come back to edit this later once we have set up a ZFS pool at the end. > DOCKER CHEAT SHEET: breaking down the docker-compose.yml File for Frigate
> Every line of this docker-compose.yml is there for a reason. You likely have no clue what this is all for if you are reading this, so let’s go through it. > > 1. version: "3.9" > This is the version of Docker Compose file format. Version 3.9 is compatible with new Docker setups > > 2. services: > This section defines the “services” you want to run, which are containers. Here, we only have one container: frigate. > > 3. frigate: > This is the name of the service(container). It helps you identify the container in logs or commands like docker ps. You can name it anything you like, but frigate makes sense since that’s the application we’re running. > > 4. container_name: frigate > Custom name for the frigate container so it is easy to find when you type docker ps -a . Sometimes while debugging things that are not working you may want to enter the environment of the virtual container(this is like sshing into your server, but into the virtual server that runs frigate), which you can do by typing docker exec -it frigate bash - but to do that you need to know which container is which! This is where using sensible names comes into play. > > 5. privileged: true > Running the container in “privileged mode” allows it to access hardware devices like USB or PCIe directly. This is done because frigate can use devices you plug in(like a coral) to improve the performance of the machine learning for detecting items on camera(car, human, bird, etc) > > Warning: This gives the container elevated permissions, so only use it if absolutely needed (like here). > > 6. restart: unless-stopped > This tells Docker to restart the container unless you stop it. If the computer reboots or the container crashes, it will turn back on automatically > > 7. image: ghcr.io/blakeblackshear/frigate:0.13.2 > This tells it what Docker image to use. Here, we’re pulling version 0.13.2 of Frigate from github container registry (ghcr.io) instead of the newest one because the user interface was tortured & butchered to death with new releases. They destroyed it. It makes me sad how bad new versions are. > > 8. shm_size: "64mb" > This sets the size of shared memory available to the container. frigate uses shared memory for hardware acceleration and video processing. frigate documentation tells you how to increase this based on how many cameras you have running. > > 9. devices: > This part of the docker-compose file maps hardware devices from your host system(the physical computer you are installing this program onto) into the container. Frigate needs access to specific hardware for video processing. Let’s explain each line: > > - /dev/bus/usb:/dev/bus/usb: Maps USB devices for hardware like a USB Coral accelerator which can improve/speed up object detection & take the load off of the host computer. > - /dev/apex_0:/dev/apex_0: Maps a pci express coral thing for faster object detection. > - /dev/video11:/dev/video11: Maps a video input device, like a camera, for systems like Raspberry Pi. > - /dev/dri/renderD128:/dev/dri/renderD128: Maps Intel hardware acceleration for video encoding/decoding. > > 10. volumes: > This section maps directories or volumes between the host and the container. Volumes are where we save configuration, media, and data outside the container so they continue existing even if the container is restarted/deleted/shut off. > > - /etc/localtime:/etc/localtime:ro: This maps the time of the host computer to the time of the container(“computer”) running frigate. The :ro means “read-only,” so the container can’t cause the host machine to time travel. Time travel is cool though. If you agree, watch the movie Primer - you won’t be disappointed. Triangle is a close second. The ending messes me up every time. > - ./config:/config: Maps the config directory on the host to /config in the container, where Frigate expects its configuration file. > - ./storage:/media/frigate: Maps the storage directory on the host to /media/frigate in the container, where Frigate saves camera recordings. > - ./database:/data/db: Maps the database directory on the host to /data/db in the container, where Frigate stores metadata and video analytics. > - type: tmpfs: Creates a temporary file system in memory. This reduces wear on SSDs by storing cache data in RAM. > - target: /tmp/cache: Specifies the location of the cache inside the container. > - tmpfs.size: 1000000000: Limits the cache size to 1 GB. > > 11. ports: > This section maps network ports on the host to ports in the container. It allows you to access Frigate’s web interface and services. > - "8971:8971": Exposes Frigate’s main web interface on port 8971. > - "5000:5000": Exposes an internal port for access without username/password authentication. We will fix this later using nginx & an authentication setup. > - "8554:8554": Exposes Real-Time Streaming Protocol (RTSP) feeds for viewing video streams. > - "8555:8555/tcp" and "8555:8555/udp": Expose WebRTC services over TCP and UDP, allowing low-latency streaming. > > 12. environment: > This section defines environment variables, which are key-value pairs that configure the container. > > - FRIGATE_RTSP_PASSWORD: "password": Sets the password for accessing RTSP streams in Frigate. > 13. Important Warning About Default Storage > By default, this configuration saves camera footage (./storage:/media/frigate) and metadata (./database:/data/db) to your main drive. This is fine for testing, but long-term use will fill up and wear out your SSD. Later in the guide, you’ll learn to change these paths to a ZFS pool for redundant, self-healing storage that provides us with way more space than our operating system’d SSD.


3.3 Create Frigate Configuration File
Create and Edit the config.yml File:
Create a config/config.yml file to define your cameras & MQTT setup.

I have provided a template below. Creating yml files is painful and very easy to mess up. So I provided a known-working file for you to start with.

YOU WILL HAVE TO EDIT THE IP ADDRESSES, USERNAMES, AND PASSWORDS IN EACH PATH LINE TO THE URL OF YOUR ACTUAL CAMERA. YOUR CAMERAS WILL ALSO HAVE DIFFERENT URLS THAN MINE. I DID MOST OF THE WORK FOR YOU, BUT DON’T BE SO LAZY THAT YOU DON’T EVEN CHANGE THE CAMERA IPs & USERNAMES & PASSWORDS TO YOURS!

To find the RTSP URLs of your camera, you can install nmap on Ubuntu with:

sudo apt install nmap -y
Then you go to your terminal and type the following, replacing the IP address of 192.168.3.120 with the IP address of your camera:

sudo nmap --script rtsp-url-brute -p 554 192.168.5.19
sudo nmap --script rtsp-url-brute -p 8554 192.168.5.19
You will receive a list of stream URLs. Let’s say one of them is "rtsp://192.168.5.19/Streaming/Channels/101".

You need to add your username & password here. So rtsp://192.168.5.19/Streaming/Channels/101 will become rtsp://username:password@192.168.5.19/Streaming/Channels/101.
Test that this works in a video player like VLC. In VLC, go Media → Open Network Stream → Network URL → enter the URL → click Play.
If it works, it can be entered into the path line and replace my URLs in the config file below.
The first four lines are going to be for MQTT, which sends messages to Home Assistant so that Home Assistant can send alerts to your phone when someone tries to steal your catalytic converter.
mqtt:
  host: homeassistant.home.arpa  
  port: 1883
  user: louis
  password: passwordman

cameras:
  front_door_closeup:
    ffmpeg:
      inputs:
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.101:554/Streaming/Channels/101
          roles:
            - record
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.101:554/Streaming/Channels/102
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
        - car
        - motorcycle
        - bird
        - cat
        - dog
        - horse
        - sheep
        - cow
        - bear
        - zebra
        - giraffe
        - elephant
        - mouse
      filters:
        person:
          mask: 570,299,545,0
        cat:
          min_score: 0.01
          threshold: 0.02
        dog:
          min_score: 0.01
          threshold: 0.02
        bird:
          min_score: 0.01
          threshold: 0.02
    motion:
      mask:
        - 473,0,21,156,53,317,140,312
    record:
      enabled: true
      events:
        pre_capture: 5
        post_capture: 5
        objects:
          - person
          - car
          - motorcycle
          - bird
          - cat
          - dog
          - horse
          - sheep
          - cow
          - bear
          - zebra
          - giraffe
          - elephant
          - mouse

  driveway:
    ffmpeg:
      inputs:
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.102:554/Streaming/Channels/101
          roles:
            - record
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.102:554/Streaming/Channels/102
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
        - car
        - motorcycle
        - bird
        - cat
        - dog
        - horse
        - sheep
        - cow
        - bear
        - zebra
        - giraffe
        - elephant
        - mouse
      filters:
        car:
          min_score: 0.01
          threshold: 0.03
        cat:
          min_score: 0.01
          threshold: 0.02
        dog:
          min_score: 0.01
          threshold: 0.02
        bird:
          min_score: 0.01
          threshold: 0.02
    record:
      enabled: true
      events:
        pre_capture: 5
        post_capture: 5
        objects:
          - person
          - car
          - motorcycle
          - bird
          - cat
          - dog
          - horse
          - sheep
          - cow
          - bear
          - zebra
          - giraffe
          - elephant
          - mouse

  side_door_closeup:
    ffmpeg:
      inputs:
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.104:554/Streaming/Channels/101
          roles:
            - record
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.104:554/Streaming/Channels/102
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
        - bird
        - cat
        - dog
        - horse
        - sheep
        - cow
        - bear
        - zebra
        - giraffe
        - elephant
        - mouse
      filters:
        car:
          min_score: 0.01
          threshold: 0.03
        cat:
          min_score: 0.01
          threshold: 0.02
        dog:
          min_score: 0.01
          threshold: 0.02
        bird:
          min_score: 0.70
          threshold: 0.75
    record:
      enabled: true
      events:
        pre_capture: 5
        post_capture: 5
        objects:
          - person
          - car
          - bird
          - cat
          - dog
          - horse
          - sheep
          - cow
          - bear
          - zebra
          - giraffe
          - elephant
          - mouse

  back_door_closeup:
    ffmpeg:
      inputs:
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.103:554/Streaming/Channels/101
          roles:
            - record
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.103:554/Streaming/Channels/102
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
        - car
        - bird
        - cat
        - dog
        - horse
        - sheep
        - cow
        - bear
        - zebra
        - giraffe
        - elephant
        - mouse
      filters:
        car:
          min_score: 0.75
          threshold: 0.75
        cat:
          min_score: 0.01
          threshold: 0.02
        dog:
          min_score: 0.01
          threshold: 0.02
        bird:
          min_score: 0.01
          threshold: 0.02
    record:
      enabled: true
      events:
        pre_capture: 5
        post_capture: 5
        objects:
          - person
          - car
          - bird
          - cat
          - dog
          - horse
          - sheep
          - cow
          - bear
          - zebra
          - giraffe
          - elephant
          - mouse

  front_porch_wide_angle:
    ffmpeg:
      inputs:
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.106:554/Streaming/Channels/101
          roles:
            - record
        - path: rtsp://CAMERAUSERNAMEGOESHERE:CAMERAPASSWORDGOESHERE@192.168.3.106:554/Streaming/Channels/102
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
        - car
        - motorcycle
        - bird
        - cat
        - dog
        - horse
        - sheep
        - cow
        - bear
        - zebra
        - giraffe
        - elephant
        - mouse
      filters:
        person:
          min_score: 0.8
          threshold: 0.8
        car:
          min_score: 0.6
          threshold: 0.7
        cat:
          min_score: 0.01
          threshold: 0.02
        dog:
          min_score: 0.01
          threshold: 0.02
        bird:
          min_score: 0.6
          threshold: 0.65
    record:
      enabled: true
      events:
        pre_capture: 5
        post_capture: 5
        objects:
          - person
          - car
          - motorcycle
          - bird
          - cat
          - dog
          - horse
          - sheep
          - cow
          - bear
          - zebra
          - giraffe
          - elephant
          - mouse

  fishcam:
    ffmpeg:
      inputs:
        - path: rtsp://louis:passwordroflcopter@192.168.3.120:554/stream1
          roles:
            - record
        - path: rtsp://louis:passwordroflcopter@192.168.3.120:554/stream1
          roles:
            - detect
      output_args:
        record: -f segment -segment_time 60 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c copy
    detect:
      width: 640
      height: 360
      fps: 20
    objects:
      track:
        - person
      filters:
        person:
          min_score: 0.3
          threshold: 0.3
    record:
      enabled: true
      events:
        pre_capture: 15
        post_capture: 15
        objects:
          - fish

database:
  path: /data/db/frigate.db
#version: 0.14
Note: For each camera, configure the RTSP inputs for recording and detection streams. Define output arguments, detection settings (e.g., width, height, fps), and tracked objects (e.g., person, car, bird, dog). You can set filters for specific objects, mask areas for motion detection, and enable event recording with pre-capture and post-capture times. Repeat for additional cameras as needed.


3.4 Running Frigate
Start Frigate:
Start Frigate by running: docker compose up -d.
Access the Frigate Web Interface:
Open your web browser and navigate to http://192.168.5.2:5000.
Configure Additional Settings:
Edit the config.yml file as needed to add or modify cameras, object tracking settings, or motion detection masks.
Note on Storage:
It’s recommended to use a separate storage device for Frigate’s media to avoid unnecessary wear on your primary SSD. We’ll go into detail about setting up ZFS pools & external storage later.


3.5 Enjoy Frigate!
You have the best NVR software there is, and no cancerous hideous modern UI. Enjoy!


Step 4: Make sure it all works.
There’s nothing worse than someone kidnapping your kid or killing your dog & not being able to see who did it because you set your threshold too low in a yaml file. Extensively test everything. Assume it won’t work later, because often with camera systems, it doesn’t.


Step 5: Get Instant Camera Alerts On Your Phone
Now you have a camera you can see when you log into it, but don’t you want to get an alert if some weirdo is walking through your backyard? Home Assistant and Frigate can talk to each other to make this happen.

Home Assistant needs two things:

To receive communication from Frigate
A client and a broker that understand that communication.
We are going to go over how to set all of this up – and use a handy extension that allows us to avoid miserable YAML files for setting this all up, that is simple, point, and click.


5.1 Switch gears & go back to Home Assistant
Open web browser
Go to http://192.168.1.7:8123 or http://homeassistant.home.arpa:8123

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


5.2 Download and Install HACS
Download HACS (Home Assistant Community Store):
Go to HACS → Download on their website.
Click onto the OS/supervised version, as that’s the version of Home Assistant we have installed.
Open the HACS Add-on Repository:
Click the link provided to add the HACS repository to your Home Assistant instance. It’ll ask you to Add missing.
Enter Home Assistant URL:
It will ask for your Home Assistant link.
By default, Home Assistant may attempt to use homeassistant.local:8123, which will fail.
If you are following this guide’s setup, use one of the following URLs:
Local Domain: http://homeassistant.home.arpa:8123
Direct IP: http://192.168.5.4:8123
Replace these with your actual Home Assistant domain or IP address if different.
Install HACS:
Follow the prompts to install HACS in Home Assistant.
BE PATIENT! Click on the LOGS tab and wait for it to be DONE!!! before you try to start adding things, or nothing will work.
Restart Home Assistant:
After installation, restart your Home Assistant instance for the changes to take effect.
Go to settings → system → power button icon in the upper right-hand corner, click the power button, and click “restart home assistant.” DO NOT DO THIS UNTIL THE LOGS TAB FOR HACS SAYS EVERYTHING IS DONE
Clear your browser cache, cookies, etc.
Log back into Home Assistant.
Go to Settings → Devices & Services → Add Integration & Search for HACS
If it doesn’t show up, do not pass go, do not collect $200 – re-follow the instructions here and here. Clear your browser cache/cookies, choose the option to reboot Home Assistant rather than restart Home Assistant when you go to settings → system → power button icon in the upper right-hand corner, clear cache/cookies in the browser, go to settings → addons → get HACS → CLICK START.
Go to logs
Wait! Don’t be impatient! Wait for it to be done. You will see the following at the end of the log when it is done:

INFO: Installation complete.
INFO: Remember to restart Home Assistant before you configure it.
s6-rc: info: service legacy-services: stopping
s6-rc: info: service legacy-services successfully stopped
s6-rc: info: service legacy-cont-init: stopping
s6-rc: info: service legacy-cont-init successfully stopped
s6-rc: info: service fix-attrs: stopping
s6-rc: info: service fix-attrs successfully stopped
s6-rc: info: service s6rc-oneshot-runner: stopping
s6-rc: info: service s6rc-oneshot-runner successfully stopped
Add Integration Properly:

Go to Settings –> Devices → Devices & Integrations → Add Integration & search for HACS.

Check the boxes.

Click submit.

It will ask you to open a link to log into GitHub, and insert a code. Click it.

Go to GitHub. If you lack an account, make one. If you have a GitHub account, log in.

Enter code.

Authorize HACS.

Add HACS to an “area.”

Click finish.

Next step!


 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


5.3 Add Frigate Add-ons to Home Assistant
Visit Frigate Home Assistant Add-ons page
Log back into Home Assistant when it prompts you to.
Add Frigate Repository:
Click the bright blue “Add-on repository to my Home Assistant” button.
Download and Install Frigate:
You’ll see two buttons. One is a blue button that says “Open with Home Assistant Store,” and the other is for downloading the add-on.
Important: The blue button in the middle refreshes the page without installing anything.
To download and install Frigate, make sure to click the Download button at the bottom.
Access Home Assistant Again:
You’ll be prompted again to enter your Home Assistant domain with :8123.
Remember, the default URL homeassistant.local:8123 won’t work. HomeAssistant assumes you’re using a standard router where the domain is .local - but with pfsense, it is .home.arpa Use one of the following:
Local Domain: http://homeassistant.home.arpa:8123
Direct IP: http://192.168.5.4:8123
Click “Download” in the lower left corner.
Continue with installing, wait for it to install — it should be quick.
Go to Home Assistant Settings in the lower left corner.
It will say “1 repair, restart required” with the little Frigate logo at the top, or just restart required at the top.
Click this, follow prompts, and restart Home Assistant.

5.4 Add Frigate Integration
Add Frigate integration to Home Assistant

Go to Settings in the Home Assistant menu.

Navigate to Devices & Integrations.

Click Add Integration, and search for Frigate in the list. Follow the prompts to add it.

Enter Frigate URL:

The URL will be the IP address you chose for the server you installed Frigate on, or its hostname: in my case http://192.168.5.2:5000, OR http://happycloud.home.arpa:5000 with the examples I have provided.
Once Frigate is integrated, you’ll be asked to assign cameras to specific areas within Home Assistant. Select the appropriate areas for your cameras.


 

 

 

 

 

 

 

 

 

 

 


5.5: Configure Mosquito Broker & MQTT (in that order)
Check if MQTT Broker (Mosquitto) is Installed: Go to Settings > Add-ons and find the blue add-on Store button at the bottom right.
Look for Mosquitto Broker.
Click Install.
Once installed, start the add-on and make sure Start on Boot is enabled, and hit start.
Configure MQTT Broker in Home Assistant:
Go to Settings > Devices & Services > Add Integration.
Search for MQTT and select it. Go into MQTT by clicking it and add it.
Autoconfigure Prompt:
It should prompt you to autoconfigure it with the mosquito broker you just installed.
Remember the order – install mosquito broker from addons FIRST, THEN install MQTT from Settings > Devices & Services > Add Integration, or MQTT may not auto-configure itself the same way.
Broker: core-mosquitto (since Mosquitto is running on Home Assistant OS). This will auto configure by default.
Don’t worry if the MQTT thing has no working configure buttons, those are as optional as the JTAG connector on a MacBook motherboard.
Port: 1883 (default MQTT port). This will auto configure by default.
Username and Password: Mosquitto broker allows Home Assistant users to log in so you don’t have to worry about this. When we enter this information into Frigate, we will be using the username & password we use to log into home assistant.

 

 

 

 

 


5.6 Set Up Frigate Mobile App Notifications
Download Notification Blueprint:
Go to the Frigate Mobile App Notifications 2.0 page.
Follow the instructions on this page to download the notification blueprint into your Home Assistant.
You need this unless you want to be in hell writing YAML files yourself. You don’t want to do that, right? I thought so.

 

 

 

 

 

 

 

 

 

 

 

 

 

 


5.7 Configure Automations for Camera and Notifications
Access Automation Editor:

Go to your automation editor at: http://192.168.5.4:8123/config/automation/dashboard
Use Frigate Notifications Blueprint:

Click “Blueprints” at the top right.
Click “Frigate Notifications” which is what you want.
Configure Automation:

Here you scroll down to choose your camera, and your mobile device, the name of the automation, etc.

Most important thing to get right is the name of the camera & the mobile device, everything else you can customize and it’s not for me to tell you how to.

NOTE: If your mobile device does not show up, log into Home Assistant on your phone and add it as a device to Home Assistant. It will prompt you to do this by default when you first set up the app. Then go back here and redo this step (you will have to close out of the window you just opened after clicking Blueprints → Frigate Notifications & reclick it so the dialog box for your phone will show your phone)

Make sure MQTT is set up in the frigate config.yml file:

Make sure in Frigate’s Config menu, in the config.yml file, MQTT is set up as follows, with the username & password matching your homeassistant login, and your host matching the IP address of the home assistant server:
mqtt:
  host: homeassistant.home.arpa
  port: 1883
  user: louis
  password: passwordman
Enjoy Your New Frigate Integration with Home Assistant!

Step 6: Making Frigate Secure
NOTE: (if the complexities of docker networking confuse you, skip ahead to “steps”)

Newer frigate has username/password authentication, but it is so useless you will not want to ever log into it. That isn’t helpful.

Older frigate has no authentication, so anyone who goes to http://192.168.5.2:5000 on your local network has admin access to everything. They can stop recording, delete recordings, have your setup record goatse, etc. VERY BAD.

Further complicating things, our Frigate plugin on Home Assistant, at 192.168.5.4, needs to communicate with 192.168.5.2 in order to grab Frigate’s camera setup, on port 5000 – WITHOUT authentication. The communication to grab the camera setup is separate from the mqtt traffic. :( This makes it difficult to secure versions of Frigate that have a functioning UI.

We can set up nginx as a reverse proxy – this directs all traffic that is received on port 80 & 443 to https:// traffic that directs to Frigate on port 5000. We can add username/password authentication using nginx here, so that people need a password to view it. Then, we can block port 5000 by binding Frigate to only work on localhost.

But this means that Home Assistant won’t be able to connect to it – since it’s running on another machine. F&^!

Plan to set up username/password authentication for Frigate:
Use iptables to allow all traffic to port 5000 from 127.0.0.1 (localhost, the computer running Frigate), so that nginx can connect to Frigate.
Allow all traffic from 192.168.5.4, our Home Assistant virtual machine, to connect to port 5000 Frigate.
Block EVERYTHING ELSE on port 5000.
Set up nginx as a webserver on port 443 with https & ssl.
Tell nginx anyone accessing the nginx webserver they need to submit a username & password to get in.
Tell nginx to show anyone who enters that user/pass when showing up on port 443 to be able to see Frigate on port 5000.
TL;DR

We’re telling everyone who wants to view the cameras they have to enter a username & password.
This allows you to view your cameras just fine.
This tells anyone who tries to get into your system without a password to gargle your balls.
This allows homeassistant to connect without being blocked.
We have to do this on the machine itself, since people on our LAN are not going to have to talk to the router in order to log into Frigate, since they are on the same network. These rules will be added on 192.168.5.2, aka happycloud.home.arpa, our machine that is running Frigate.


6.1 Making iptables rules
Allow established connections (makes https more stable, fitter, happier, more productive. Not eating too much)

sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
Allow localhost access to port 5000:

sudo iptables -A INPUT -i lo -p tcp --dport 5000 -j ACCEPT
Allow Home Assistant access to port 5000

sudo iptables -A INPUT -s 192.168.5.4 -p tcp --dport 5000 -j ACCEPT
Block all other access to port 5000

sudo iptables -A INPUT -p tcp --dport 5000 -j DROP
Make sure Docker respects these rules

sudo iptables -I DOCKER-USER -j RETURN
Install the iptables-persistent package:

sudo apt install iptables-persistent
During installation, you’ll be asked if you want to save the current iptables rules. Choose Yes.
If you’re not prompted, you can manually save the rules by running: sudo netfilter-persistent save
YOU NEED TO INSTALL IPTABLES-PERSISTENT AND TELL IT TO SAVE YOUR RULES OR ELSE YOU HAVE TO RUN THIS EVERY TIME YOU BOOT!

6.2 Installing nginx
Next up, it’s time to install nginx & everything necessary for us to have it ask for a username and a password to log in.

Install Nginx:

sudo apt install nginx
Run the following commands:

sudo apt update
sudo apt install nginx -y
Create a Self-Signed SSL Certificate Generate the certificate:

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt
Note: For the Common Name (CN), use your local domain (e.g., happycloud.home.arpa).

Create Strong Diffie-Hellman Group, makes security and https better, because we totally need more security on a LAN connection nobody else will be able to connect to besides your kid who’s trying to troll you with

sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
Create Password File for Basic Auth Install apache2-utils and create the password file:

sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd your_username
Replace your_username with your desired username.


6.3 Configure Nginx
Create a new Nginx configuration file:

sudo nano /etc/nginx/sites-available/frigate
If this directory does not exist, you might be using a newer version of nginx, which places configuration files in /etc/nginx/conf.d instead. Running nginx -v will tell you whether you are using an older version that defaults to /etc/nginx/sites-available and /etc/nginx/sites-enabled or a newer version that uses /etc/nginx/conf.d/ in that case:

sudo nano /etc/nginx/sites-available/frigate
Add the following configuration: remember to replace “happycloud.home.arpa” as well as “192.168.5.2” with the hostname & IP address of YOUR server!

server {
    listen 80;
    server_name happycloud.home.arpa 192.168.5.2;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl;
    server_name happycloud.home.arpa 192.168.5.2;
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
    ssl_session_timeout 10m;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    location /ws {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
NOTE: Many open source projects suggest using nginx as a reverse proxy. They are kind & cordial enough to provide their own configuration files for you so you don’t have to write everything above & configure it yourself.

While well meaning, many of them set the cipher(security thingie) manually, a throwback tot he days when nginx used to default to insecure ciphers. So you may see old docs by developers that MEANT WELL to provide you a helping hand with stuff like this in their nginx configuration files:

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384;
This is bad. Remove things like this as long as you are using a modern version of nginx. These change often and if you are manually setting it, that is not a great thing to be doing. Also consider politely(POLITELY) mentioning to the devs who had that in there that this isn’t necessary anymore since nginx no longer defaults to insecure ciphers.


6.4 Enable the Nginx Configuration
Enable the configuration and reload Nginx. The commands below do the following:

sudo ln -s /etc/nginx/sites-available/frigate /etc/nginx/sites-enabled/ This takes our configuration file out of the “chamber” (sites-available) and into the breech (sites-enabled). Your configuration file you place in sites-available will not work unless it is in sites-enabled. ln -s creates a symlink, similar to how a shortcut works in Windows. nginx -t checks our configuration file for errors. sudo systemctl reload nginx allows nginx to load a new configuration file without shutting down.

sudo ln -s /etc/nginx/sites-available/frigate /etc/nginx/sites-enabled/ 
sudo nginx -t # This checks if config is bad & tells us what we did wrong
sudo systemctl reload nginx

6.5 Test Frigate; does it require user/pass?
Log into http://192.168.5.2:5000 from other computers on your LAN. If it doesn’t work, you did good.
Your nephew can no longer replace your cameras with goatse.

6.6 Make sure Home Assistant still connects to Frigate.
Go over to Home Assistant at http://192.168.5.4:8123 or http://homeassistant.home.arpa
Go to Settings → Devices & Integrations → Frigate
Click “ADD DEVICE” blue button on bottom right
Enter the IP or hostname, along with port, of the machine running Frigate on port 5000 like such: http://192.168.5.2:5000 or http://happycloud.home.arpa:5000
Click SUBMIT.
If Home Assistant’s Frigate plugin can find your cameras by connecting to Frigate on port 5000, but no other computer on your LAN can, YOU DID GOOD.
Go to http://192.168.5.2 – it should auto-redirect you to SSL https://192.168.5.2 & then ask for username & password.
Enter your username & password.
If you are now in Frigate, you done good.

Replacing Google Drive, Photos, Docs, Sheets, & Keep
Next up, we’ll be setting up a complete app suite so those of you used to iCloud for photos, Google Docs for online office, backup, etc., don’t feel like you’re making big sacrifices. The programs we’ll be installing are as follows:

Immich, to replace Google Photos/iCloud Photos
Onlyoffice, to replace Google Docs & Google Sheets
Syncthing, to replace iCloud & Google Drive
Samba, to allow easy access in any file explorer in any operating system to users connected via VPN
Nextcloud Notes for a Google Keep-like notes system.

Step 1: Making a new virtual machine
We are going to create a second Ubuntu server virtual machine for our next task – setting up Immich, Onlyoffice, and Syncthing. These instructions are virtually identical to the instructions for installing a virtual machine for Mailcow.


What makes this virtual machine installation different from Mailcow’s VM installation?
We want more RAM & CPU power for this instance because:

Immich is going to transcode videos we upload to video proxies
Immich is going to run machine learning tasks on your photos (LOCALLY)
Immich is going to create thumbnails of our photos
Note: What is a video proxy? Video proxies & photo thumbnails are smaller, more compressed versions of the original video or picture that allow you to load them quickly even when your internet connection is slow.



Step 1: Setting up Virtual Machine Manager (virsh)

In Virtual Machine Manager, click File > New Virtual Machine from the menu.

 

 


1.1 Choose Installation Media
Select “Local install media (ISO image or CDROM)” and click “Forward”.
Click “Browse” to select your Ubuntu Server ISO.
Choose the ISO file you prepared earlier (e.g., /var/lib/libvirt/images/ubuntu-server.iso) and click “Forward”.

1.2 Choose Operating System Version:
Virtual Machine Manager may automatically detect the OS. If not, search for ubuntu and choose what is closest to your version. When in total doubt, linux generic 2022 works.
Click“Forward”.


1.3 Configure Memory and CPU:
Allocate the resources for your VM:
Set RAM: I would use at LEAST 75% of your machine’s RAM.
Set vCPUs: I would set this to at least 75% of your CPU’s cores.
Click “Forward”.


1.4 Configure Storage:
Select Create a disk image for the virtual machine.
I would make this as large as you imagine your entire smartphone backup to be, plus extra for padding.
What is the size of ALL of your photos, videos, and files on your phone? That’s the size to choose here.
When I say videos, I do not mean things you want to watch at home/on your TV – we will have another setup for that. I mean your personal photo albums/videos recorded on your phone.
Make sure the disk image format is QCOW2. This format supports resizing, and other cool features.
Click “Forward”.


1.5 Set Up Networking with the Bridge Interface
Choose “Specify shared device name” under “Network Selection”.
In the Device Name field, type br0 (or whatever name you have given your bridge interface).
This will allow the VM to grab a static IP from the same network as your host machine, making sure it acts like an independent hardware device.
Click “Forward”.


1.6 Finish & Customize Before Installing
Name your virtual machine (e.g., “androidstuff”), something suitable for what this machine will do.
Before clicking “Finish”, check the box that says “Customize configuration before install”.
Click “Finish”.


Step 2: Install Ubuntu Server as a Virtual Machine
I will be blazing through this since we did this already once - refer to Installing Ubuntu Server with RAID 1, LVM, and LUKS Encryption above.

Keep in mind the following:

We are NOT using LUKS encryption here. There is no need since the image is going to be stored on an encrypted partition.

We are NOT using RAID – this is a disk image that is being stored on a RAID array, so we are not doing that.

We are configuring networking the same as we did before, but we will be using a different IP address!


2.1 Start the installation process in the virtual machine
Choose your language and select “Try or install Ubuntu Server”.

Follow the installation prompts.




2.2 Configure Static IP Address
When you reach the Network configuration screen, select the network interface that corresponds to your network interface.
Choose the option “Configure network manually”.
Enter the following details:
IP Address: 192.168.5.5
Subnet: 192.168.5.0/24
Gateway: 192.168.5.1
Nameserver: 192.168.5.1
Make sure you enter all the details correctly to provide the virtual machine has the correct static IP configuration.

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


2.3 Partition the virtual “drive”
When you reach the Filesystem setup section, select “Use an entire disk” and then choose the disk you want to install Ubuntu Server on.
Choose the option “Set up this disk as an LVM group”.
Important: At this stage, edit the partition sizes as Ubuntu’s installer usually allocates 2 GB for boot which is ridiculous and even worse it only uses half the available space for your LVM & root. The Ubuntu auto partitioner is horrible.
Reduce the boot partition to 512 MB.
Delete the old LVM & root partition.
Create a new LVM taking up the entire disk.
Create a logical volume for the root filesystem, using all available space.
Do not encrypt the volume (it’s unnecessary since the host drive is already encrypted, and it is not my intention for you to have these VMs running on other people’s servers).

 


2.4 Finalize installation & do not install docker
Set up your username and password.
Choose to install OpenSSH server.
WARNING: DO NOT CHOOSE TO INSTALL DOCKER USING THE PROMPT AFTER THIS!

After configuring the partition sizes, proceed with the installation process as usual, following the prompts to set up any additional software you want to install.
Once the installation is complete, the system will automatically apply your network & partitioning settings.
When prompted, remove the installation media (ISO) disk image from the virtual machine settings.
Restart the virtual machine.

 

 


2.5 Remove the CDROM
Go to View —> Details in Virtual Machine Manager
Go to “SATA CDROM” on the left side.
Confirm that the “source path” is the ubuntu iso we downloaded for installing Ubuntu server on this virtual machine
Click “remove” in the lower right corner.
UNCHECK “delete associated storage files” – we will use this image again later!
Click delete.
You may have to turn off the VM to do this.

 

 

 

 

 

 


2.6 Set Up Static IP Mapping in pfSense:
Log into your pfSense router.
Go to Status > Diagnostics > ARP Table.
Find the MAC address associated with your server’s IP (in our case this is, 192.168.5.5), copy it.
Go to Services > DHCP Server.
Scroll to the bottom and click “Add Static Mapping”.
Enter the MAC address and IP address of your server.
Give it a descriptive name (such as “androidstuff static IP”).
Set the hostname to androidstuff.
Save and apply changes.
Note: This makes sure that this IP address is reserved for this computer to connect to, so that no other device can take it (unless they are spoofing MAC addresses, but if someone does, that’s a different story).


2.7 Set up this virtual machine to start at boot:
Type the follodwing into the terminal at happycloud, which is our main server that we are creating all of these virtual machines on at 192.168.5.2:

virsh autostart androidstuff
Check that this is set up properly by typing virsh dominfo androidstuff and seeing if the autostart line is set to enable.
If you don’t do this, you will realize once it is too late & you’ve left your house after you have rebooted your server (for whatever reason) that none of your services are working. This will suck.
This command makes it so that the virtual machine starts each time we boot the computer.
You’ve now successfully set up an Ubuntu Server virtual machine using Virtual Machine Manager, configured with a static IP address and LVM partitioning. We have a virtual machine that we just created that we can use to set up our second server for android backups, image search using machine learning & face detection with local models that don’t connect to the internet. EXCITED??? I AM! :D :D :D


Step 2: Setting up Syncthing for android backups

Step 1: Install syncthing

1.1 Add the Syncthing Repository
First, we need to add the Syncthing repository and its PGP key for package verification.

Create a directory for the keyring:

sudo mkdir -p /etc/apt/keyrings
Download the Syncthing release PGP key:

sudo curl -L -o /etc/apt/keyrings/syncthing-archive-keyring.gpg https://syncthing.net/release-key.gpg
Add the Syncthing stable repository to your APT sources:

echo "deb [signed-by=/etc/apt/keyrings/syncthing-archive-keyring.gpg] https://apt.syncthing.net/ syncthing stable" | sudo tee /etc/apt/sources.list.d/syncthing.list

1.2 Make Sure Syncthing Repository Takes Priority
To make sure the system packages don’t take preference over the ones in the Syncthing repository:

Create a preferences file for APT:

sudo nano /etc/apt/preferences.d/syncthing
Add the following content to the file:

Package: *
Pin: origin apt.syncthing.net
Pin-Priority: 990
Save & exit the editor (in nano, press Ctrl+X, then Y, then Enter).


1.3 Install Syncthing
Now that we’ve added the repository and made sure its priority, let’s install Syncthing:

Update the package lists and make sure your system is up to date:

sudo apt-get update
sudo apt-get upgrade -y
Install Syncthing:

sudo apt-get install syncthing -y

Step 2: Setting Up Syncthing as a System Service
To have Syncthing start automatically on system boot, even without user login, we’ll set it up as a systemd service that runs as our user, even if we haven’t logged in yet.


2.1 Create a Systemd Service File
Create a new service file:

sudo nano /etc/systemd/system/syncthing@$USER.service
Add the following content to the file:

[Unit]
Description=Syncthing
Documentation=man:syncthing
After=network.target

[Service]
User=%i
ExecStart=/usr/bin/syncthing -no-browser -gui-address=0.0.0.0:8384
Restart=on-failure
RestartSec=5
SuccessExitStatus=3 4
RestartForceExitStatus=3 4
# Harder
ProtectSystem=full
PrivateTmp=true
SystemCallArchitectures=native
MemoryDenyWriteExecute=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
Save and exit the editor, hit Ctrl+X then Y to save.


2.2 Configure the Service
Enable the service:

sudo systemctl enable syncthing@$USER.service
Start the service:

sudo systemctl start syncthing@$USER.service

Step 3: Securing Syncthing’s Web Interface
By default, Syncthing’s web interface is accessible from any device that can reach your server. This makes it very important to secure the interface with a strong password.


 

 

 

 


3.1 Access the Web Interface
Open a web browser and navigate to http://192.168.5.5:8384 or http://androidstuff.home.arpa.
You should see the Syncthing web interface.

3.2 Add a GUI Password
In the web interface, click on the “Actions” button (gear icon) in the top right corner.
Select “Settings” from the dropdown menu.
In the Settings page, scroll down to the “GUI” section.
Find the “GUI Authentication User” field and enter a username.
In the “GUI Authentication Password” field, enter a strong password.
Check “Use HTTPS for GUI” so we can visit the server using https://androidstuff.home.arpa:8384 instead. It’s a good habit. :)
Note: Choose a complex password so some random perosn who attaches to your home wifi if you forget to set up a guest network that has no LAN access can’t mess with your Syncthing configuration.

Click “Save” at the bottom of the page.
Syncthing will prompt you to confirm the changes. Click “Yes” to apply the new settings.
You’ll be logged out and prompted to log in with your new credentials.
Attempt to access the interface again. You should be prompted for the username and password you set. If not, you messed something up. Do not pass go, do not collect $200, until this asks you for a password to log in.

Step 4: Configuring Syncthing Discovery Settings

4.1 Understanding Discovery Methods & why we DON’T USE THEM.
Discovery methods are how the syncthing app on your phone will “find” the server you set up as your backup server.

NOTE: Our server has a static IP: 192.168.5.5. We went through the trouble to make sure it always lives at 192.168.5.5 via static mappings in pfSense and configuring a static IP in the server’s networking setting sOur server will always be present at 192.168.5.5 or androidstuff.home.arpa while we are connected via VPN. All Syncthing “discovery” is doing is trying to find our machine, but why use a find feature when we already know where it is? This adds another point of failure for no good reason! Think of it like making your iPhone invisible & then enabling “find my iPhone.”

This setup we are installing syncthing onto has the following:

A static IP configured, so that it is always 192.168.5.5
A static IP mapping configured in our router, so that no other device on our network can ever steal 192.168.5.5 from the computer running syncthing.
A static hostname of androidstuff that does not change.
Dynamic DNS for our main internet connection, so when we are outside our network our pfSense router & FreeDNS will make sure that louishomeserver.chickenkiller.com always points to our home network IP address.
I will showcase local discovery failing on video. It “works” when I initially connect to my server via QR code & visiting it in the browser, but fails when I try to connect again. This is because my VPN is on network 192.168.6.0/24 and my Syncthing is on 192.168.5.0/24. I was hoping local discovery would be “smart” enough to remember the last IP address my server was on since it had not changed, but it did not.

NEVER RELY ON SOMETHING ELSE TO BE “SMART” IN SOLVING A PROBLEM THAT DOES NOT HAVE TO EXIST IN THE FIRST PLACE!


4.2 Local Discovery – DO NOT TRUST!
Local discovery allows Syncthing to find other devices on your local network automatically. Key word, local – meaning your subnet of 192.168.5.0/24. What if you connect via your VPN, which is on 192.168.6.0/24?

When we first add the QR code of our Syncthing instance to our Android phone Syncthing app, Syncthing will connect to our desktop server running Syncthing. HOWEVER: our Android application will NOT find the Syncthing server the NEXT time we connect. THIS IS BAD!!

This is even worse than it not working at all, as it will give the false impression that it works. This is how people who have set up “backup solutions” end up as customers of Rossmann Repair Group paying $2000 to recover a hard drive that fell off a balcony.


Connecting Reliably to Syncthing without Discovery Hassles
This situation is actually worse than if Syncthing had no Local Discovery feature at all. If it didn’t work from the start, you’d know you couldn’t rely on it and would just hardcode the IP of your Syncthing server right into your Android app, using the server’s local IP to connect directly.

What’s dangerous is that Syncthing’s Android app connects the first time by scanning the QR code on the server, making it seem like it’s actually discovering your computer. But it’s not. Next time you try to connect—especially if you’re on a different subnet via VPN—it’ll fail to find the server.

Syncthing doesn’t even remember the last IP address it used, so it ends up trying to rediscover it, failing again.

I get it. If it can’t find the server on a different subnet when you’re using a VPN, fine, but it’s dangerous that Syncthing doesn’t try the last known IP to see if it still works.

TL;DR – to avoid becoming a data recovery customer, don’t trust local or global discovery. Just use the IP address of the server, which in our case is 192.168.5.5, and check that it works three separate times under three separate conditions before ever assuming that it is working, as you should with ANY backup solution!


4.3 Global Discovery
Global discovery helps Syncthing find your devices over the internet. It works by periodically announcing your device’s presence to global discovery servers.

Privacy Implications: Higher risk, as it involves sharing your device’s information with external servers. This could potentially expose:
Your IP address
The fact that you’re using Syncthing
When your device is online
The bigger issue with this is not privacy, it’s that it is unnecessary and adds another point of failure over entering the hostname manually.


4.2 Configuring Discovery Settings
Access Syncthing Settings
Open the Syncthing web interface (typically https://192.168.5.5 or https://androidstuff.home.arpa:8384).
Click on the “Actions” button (gear icon) in the top right corner.
Select “Settings” from the dropdown menu.
Adjust Discovery Settings
In the Settings page, scroll to the “Connections” section.
Find the following options:
Enable Local Discovery: Keep this checked.
Enable Global Discovery: Uncheck this box.
Click “Save” at the bottom of the page.
Syncthing will prompt you to confirm the changes. Click “Yes” to apply the new settings.

Step 5: Connecting server syncthing to android syncthing

 

 

 

 

 

 

 

 


5.0 – Connect to your VPN.
Your android phone must be connected to your VPN for you to connect to your server if your phone is not on the same wifi network as the virtual machine running the syncthing server.


5.1 Install syncthing from the f-droid store.
Go to the F-Droid Store to install syncthing-fork
Upon starting syncthing, provide it permissions for notifications.
Permissions for location are not necessary.

5.2 Avoid becoming a data recovery customer
Delete the Camera Folder: Not from the device, just from the sync list, within syncthing. Tap on the camera folder & hit the trash bin in the upper right.

There’s a good reason for that. You might think, “Why? I WANT to sync and back up my photos and videos!!” Here’s the thing: sometimes, camera apps switch folders without you knowing. I’ve seen cases where photos were saved in a different folder INSIDE the DCIM folder, and the gallery app only showed one specific folder.

I’m not a predatory technician that bills people $3000 for a bad iPhone screen or charge port. But they are out there, and someone was close to paying $500 to a different scam artist data recovery company because their gallery app wasn’t checking a 2nd folder inside of the DCIM folder where another program was saving photos to.

We are not going to back up the camera folder within the DCIM folder. We are going to back up the entire DCIM folder.

For those who don’t know, on 99% of Android devices, DCIM is a folder in the root directory of the “visible” filesystem within which the subfolders storing your recorded videos & pictures reside.

Next, I am going to do something different. I wanted to show you what happens when you use local discovery/dynamic rather than inserting your actual server IP address into the server field. This meant including screenshots from a LATER step, after I had already added folders that we are going to sync, to show you how syncthing fails with local discovery. It’s important to me that you understand how this fails with images for yourself, so you don’t create a setup that makes you a data recovery customer.


 

 

 

 

 

 

hEREEEEEEEEEEEEEE


 

 

 

 

 

Here is what will happen if you set this up with dynamic, disconnect, and then reconnect. Note how it shows up as “idle” for syncing and “disconnected” on the android phone; it is transferring NOTHING, even though the desktop syncthing server GUI shows that we are out of sync.


 


5.3 Add a device to syncthing android app
On the top, you’ll see Folders and Devices.
Tap Devices.
Tap the plus in the upper right corner to add a device.
Tap the QR code next to Device ID in the upper right.
Go back to the Ubuntu Server Syncthing Web Interface.
Open a web browser and navigate to http://192.168.5.5:8384 or http://androidstuff.home.arpa:8384.
Obtain Device ID and QR Code
In the web interface, click on the blue gobbledygook of numbers & letters next to “Identification” under “This Device” (gear icon) in the top right.
Select “Show ID”.
You’ll see a QR code and the device ID. SCAN YOURS. DO NOT SCAN MINE. I SHOWED A PICTURE OF MINE SO YOU CAN SEE WHAT IT LOOKS LIKE.
Configure Device Settings on Android
Device Name: Enter a recognizable name (e.g., “Ubuntu Server”).
Addresses: DO NOT CHOOSE DYNAMIC. USING DYNAMIC WILL CAUSE IT TO NOT SYNC WHEN YOU DISCONNECT & RECONNECT FROM YOUR NETWORK. IT WILL WORK THE FIRST TIME, AND THEN NEVER SYNC AGAIN, AND YOU WILL BE PAYING DATA RECOVERY DOUCHEBAGS TO RECOVER YOUR PHONE.
How dynamic failed: I used “dynamic” as an example of why it doesn’t make sense to use autodiscovery when you KNOW where your server is. I chose dynamic, and it connected & worked. When I disconnected from my network & reconnected, the Devices tab in the Syncthing Android app showed me to be disconnected and the Folders tab showed the folders to be idle even though the web GUI for Syncthing said that my folder was Out of sync and Remote Devices showed my phone as Disconnected.

FILL IN “Address” when adding a device as follows, if you used the setup I was using within this guide to Syncthing.

tcp://192.168.5.5:22000
OR

tcp://androidstuff.home.arpa:22000
The format is tcp://, then your IP address, then :22000 for the port.

No need to check “Introduce new devices”.

Did you include the tcp:// at the beginning, and the :22000 at the end for the port? You’d better have!

Save and continue.

Approve the Connection on Ubuntu Server

Return to the Ubuntu Server web interface.

You should see a prompt to add a new device.

Verify the Device ID matches your Android device.

Click “Add Device”.

Set a name for the Android device (e.g., “Android Phone”).

Click “Save”.

Check the Connection

On both devices, check that the other device appears as connected. The connection might take a few moments to establish.
Note: Make sure that port 22000 (or your configured Syncthing port) is open in your Ubuntu Server’s firewall for incoming connections from your local network. By default ufw is not running and blocking things when you first boot Ubuntu Server but that may change at a later date, same way they snuck in the suggestion of pre-installing a snap version of Docker.

Now you’ve added your Ubuntu Server Syncthing instance to your phone; no open ports, will sync whenever you are on wifi with your VPN on, and continuously back up your phone. Beautiful. :)

REMEMBER – DO NOT SET “ADDRESSES” TO “DYNAMIC” – TAP “DYNAMIC” AND REPLACE IT WITH tcp://youripaddress:22000 REPLACING “youripaddress” WITH THE IP ADDRESS OF THE VIRTUAL MACHINE THAT IS RUNNING SYNCTHING.


 

 

 

 

 


Step 6: Configuring Syncthing for Organized Android Backups

6.1 Configure Android Syncthing App
Open Syncthing on your Android device.
For each folder you want to sync:
Tap the plus icon in the upper right in the folders part of the app.
Tap folder label and label it.
Tap the directory and choose your directory you want to sync (it’ll let you choose everything besides the download folder on android).
MAKE SURE TO TOGGLE THE SERVER SWITCH UNDER WHERE YOU TAPPED TO CHOOSE THE DIRECTORY YOU WANTED TO SYNC SO THAT IT ACTUALLY BACKS UP.
Choose send & receive if you want two-way folder sync.
Choose send if you want it to only send files to your server.
Choose receive if you only want it to receive files from your server
A good rule of thumb: For smaller folders and stuff you transfer to your phone to read on a trip, audiobooks, etc., I choose SEND & RECEIVE so I can transfer both ways. For stuff like videos I record and photos I take (the DCIM folder), I choose SEND ONLY. I have a 256 GB phone, and over 1.3 terabytes of videos I have recorded… I can’t sync all of that to my phone or it will fill up. But I have less than 1 GB of audiobooks, books, and max 20 GB of movies I am watching at any given time on my phone.

Tap checkbox in upper right corner when done.

6.2 Syncing on wifi only – yes or no?
Your Android device can connect to Syncthing, and you can configure Syncthing while you’re on the go. But by default, your Android device must be on wifi in order for file transfer and backup to occur. Even if you are connected to your VPN, your Android device is not going to transfer files if you are not on wifi.

The way you change this is by editing the folder settings in the Syncthing Android app, and disabling the “sync on wifi only” option. I would suggest doing this for folders with SMALL files like documents, audiobooks, and not for folders with LARGE files like the DCIM folder with your recorded videos and camera pictures.

Unlimited plans have data caps; try using 200 GB in 10 days on any “unlimited” wireless data plan in the United States and watch your “unlimited 5G” turn into a 56k modem. The only reason they can market using this wankery is because consumer protection law in the United States is a joke.


 

 

 

 

 

 

 

 


6.3 Accept Folders on Ubuntu Server
On the Syncthing web interface of your Ubuntu server, you’ll see notifications for new folders.
For each folder: Click “Add”.
CHANGE THE BASE DIRECTORY FROM ~/(foldernamehere) to ~/androidbackup/(foldernamehere) so you don’t clog up your base directory. This makes it easy to see in one click what everything we’re backing up from the android phone is.
Click Save.

6.4 Creating New Folders on Ubuntu Server
It does it for you. What a beautiful program, right? :)

Step 7: Verify and Test – INSPECT WHAT YOU EXPECT!
Don’t become a data recovery customer. Syncthing is used for backing up your phone - arguably the most important part of this entire process.

99% of the people who show up for data recovery at a data recovery business thought their data was backing up.
It was not.
Use common sense, look through the folders on your server, look at the web interface, make sure things open.
You now have working Android backups!

All folders from your Android device will be organized within the ~/androidbackup directory.
Each Android folder will have its own subdirectory for better organization.

Step 3: Installing ONLYOFFICE Workspace and WsgiDAV to replace Google Docs
So we have Syncthing, but how do we edit documents we have on our backup server? SSH in? vi? nano?

No.

We are going to use the same virtual machine for this that we used for Syncthing and install something called ONLYOFFICE.


Nextcloud?
The first thing many people are going to suggest is Nextcloud. Nextcloud is that all-in-one cloud suite that will change your contacts from read-write to read-only so that your contacts get deleted when you update (without telling you, of course), that can’t tell time. Might it surprise you if I told you that it is miserably slow, and that it gave errors unless you clicked a separate submenu to open a document?


Moving to OnlyOffice
OnlyOffice is fast, and it is used by people who actually pay them. This means that their software has to work, and it does!


Step 0: Install docker properly.

Never use Ubuntu’s snap version of docker
Ubuntu installs docker by default using the cancerous snap. We do not want to use snap. Ubuntu installer will ask if you want to install Docker, and you should always say No. 


Doesn’t onlyoffice’s install script install docker for me?
Onlyoffice’s installation script DOES install docker for you. I am still going to have you do it manually.

If you choose to not install onlyoffice, and wish to install Immich, I want you to know how to install docker on this virtual machine yourself.
I don’t want to rely on onlyoffice’s script. It won’t install docker for us if it detects Docker already, so we’re not going to do a double install. What if onlyoffice’s installation script stops installing docker the same way in a new version, or stops installing docker at all within its script?
It’s little work to install Docker the right way for our purposes manually, and it’s good to have it documented so that you can use docker for immich even if you elect not to install Onlyoffice.


0.1 Update and upgrade your system
sudo apt update && sudo apt upgrade -y
sudo apt install curl git wget -y

0.2 Check for other Docker installations:
Run docker --version and see what is installed. Nothing should be installed yet since this is a fresh system. If something is installed, remove it.

# Just in case you accidentally installed snap version of docker:

sudo snap remove docker

For other versions of docker: 

sudo apt remove docker docker-engine docker.io containerd runc

0.3 Install Docker using official Docker script:
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
Note: It’s very important to use the official Docker installation and not the Snap version. The Snap version can cause issues due to its sandboxed nature, making it a mess for mailcow’s requirements. Docker snap makes me sad, and it’ll make you sad too if you try to make things work with it.


0.4 Install Docker Compose:
Ubuntu’s docker-compose-plugin is safe to use, it is not snap cancer.

sudo apt install docker-compose-plugin -y
sudo systemctl enable --now docker

0.5 Verify the install
Run docker compose version and make sure the version is 2.0 or higher. Run docker --version and make sure version is 24.0.0 or higher


0.6 Set proper permissions:
Docker needs to be run as root for some operations, but you can add your user to the docker group to avoid using sudo all the time. To be clear, mailcow’s own documentation and community suggest starting with root or sudo, and you should trust them more than me. To quote mailcow developers, “Controlling the Docker daemon as non-root user does not give you additional security. The unprivileged user will spawn the containers as root likewise. The behaviour of the stack is identical.” Run this command to add your user:

sudo usermod -aG docker $USER
Log out and log back in, or run: newgrp docker


Step 1: Install ONLYOFFICE Workspace Community Edition
It is very important that you follow the right steps. OnlyOffice’s website is a minefield of documentation that will lead to broken installations like this, even if you follow their instructions:


OR


 

 

 

You’re going to avoid the open-source hellscape above, by installing like this:

SSH into the androidstuff virtual machine we created at 192.168.5.5

ssh username@192.168.5.5
Download the ONLYOFFICE Workspace installation script:

wget https://download.onlyoffice.com/install/workspace-install.sh
Make the script executable:

chmod +x workspace-install.sh
This changes the file permissions to allow execution.

Run the installation script:

sudo bash workspace-install.sh -it WORKSPACE -md fakedomainname.com
Replace “fakedomainname” with your actual domain name from the mailcow section. You can also leave out -md and not install it.

CAUTION: Instructions within documentation on OnlyOffice website will lead to a broken installation. Use the command line above so it actually works.

Once this is done, log in by going to http://192.168.5.5

It will prompt you to make a username and a password. Go for it.

Once logged in, make an HTTPS SSL certificate so we can log in via HTTPS:

Go to Control Panel, the big icon on the main home screen.

Go to HTTPS on the top of the left menu.
Click Generate and apply.
Be happy.

 

 

 

 

 

 

 

 

 

 


Step 2: Local file access
Once you’re in, you’ll set up everything. Enter a password, agree to the terms of the license, and you’re good to go. I suggest entering administration settings and setting up HTTPS - it will make a self-signed certificate for you!


2.1 Diving into “open sourcey” software
You can open a sample document. But what if I want this workspace server to be able to access files stored on the server?? I want to open a document that’s on this computer; here’s where the fun begins. :)


2.2 The Rabbit Hole to hell for Local File Access
So, where do I go? There’s “Shared with me,” “Favorites,” “Reasons,” “Private room,” “Common in projects,” and “Invite users to Portal.” Maybe the settings? Let’s try that. Administrator profile settings, control panel… and oh, look, “Storage” - maybe I can add a local directory!!! … no, it’s all a mirage

Open Sourcism: You can’t just open a document from your server. It’s not a feature. You need to pass the direct URL to the document using a WebDAV server. Can you believe this? Welcome to the world of open source software!


2.3 Mounting volumes in Docker failed me
I went down the rabbit hole to figure this out when I tried weening myself off nextcloud a few years ago.

When you choose to install with Docker, there’s a script that gets downloaded. I explored the directory where this is installed—onlyoffice—and found the document server, control panel, community server, MySQL setup, and mail server.

In the document server, there’s a data directory. So, I thought, “Surely, I can mount it as a volume using Docker.” I searched for :rw to find where they’re specifying all the Docker volumes. It looks like a typical Docker Compose YAML file. I tried adding an argument for my directory, like home/louis/Documents, and mounted it in almost every possible location.

Important Note: The problem isn’t that the volume isn’t mounted. The issue is that this feature was never implemented in the software. They never thought a document server would need to access files on it. This is, again, the most open sourcey thing I’ve seen in a long time.


2.4 Fighting open source & winning
There’s a way to get files into this, but it won’t be immediately obvious. Going back to settings, there’s a menu called “Connected clouds”; we will use this to connect a WebDAV server to serve ourselves files.

We have to set up a webdav server, on our server, to serve files to the same virtual machine.

The whole idea of cloud server software is that you should be able to edit your documents in the cloud. No matter what computer you’re on, your files should be right there. But… my cloud server software can’t even read the files from my cloud server computer. Even if I mount those directories within the Docker volume, it still won’t work. The software wasn’t designed to see items in its own document data directory. But wait, it gets better.


2.5 The “Solution”
There’s a workaround for this. You can connect a new cloud. That you create, within your cloud. schrodinger’s cloud.

Go through the settings and head to the control panel.
You’ll see something called storage. You might think, “Oh, that’s where I can change things, right?” Wrong. There’s nothing there for connecting to local storage.
Go back and find the connect button. It’s on the home screen under documents.
Click “Connect” and we’re going to connect another cloud to our cloud.
We’re going to create a WebDAV server on our computer to feed files over to OnlyOffice. It’ll look like your directories are available, like it’s reading them off your computer, but we’re actually using WebDAV.


2.6 Setting Up WebDAV
We’re setting up a separate server to feed files to our server, on our server. There’s this small Python program called wsgidav. It’s a lightweight WebDAV server, not like setting up Apache or Nginx.


2.7 The Directory Problem
Let’s say I want two directories: a documents directory and an Android backup directory. I can’t map both to WebDAV like you can in a Docker container. You can only log into one at a time.

Imagine having five different directories in one Docker volume but only being able to use one at a time. You’d have to log in differently each time.

You might think, “Louis, just create a new directory and symlink all the directories you want into it. What’s the problem?” Well, here’s where the open source rabbit hole goes deeper… the documentation for the software has an option called follow symlinks. You can set it to true, but it doesn’t work. Not unless you install a different version of the software because the version you get on PIP doesn’t work.

Warning: This will gaslight you to tears. You’ll pull your hair out wondering if you set up your symlinks right. It’s like a mirage—everything looks like it should work, but it doesn’t. I’m here to remind you that you are not insane.

As Ralph Kramden would say, it doesn’t mean to be mean; it was just born that way.

I promise, this is all worth it to never have to use Nextcloud again. This is still better than Nextcloud, which tells you how bad Nextcloud is.


Step 3: Setting Up a WebDAV Server on GNU/Linux

3.1 Install and Configure WsgiDAV
WsgiDAV is a WebDAV server implementation written in Python.

Install WsgiDAV and its dependencies:

sudo apt install python3-pip python3-dev libssl-dev libpam0g-dev -y
sudo pip3 install cheroot six python-pam
sudo pip install git+https://github.com/mar10/wsgidav.git
CAUTION: Do not install pip version of WsgiDAV as it will not work with the follow symlink option! These commands will install Python development files, SSL development files, WsgiDAV from github, and Cheroot (a WSGI server).

Create WsgiDAV configuration directory:

sudo mkdir -p /etc/wsgidav
Generate an SSL certificate for WsgiDAV:

 sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/wsgidav.key -out /etc/ssl/certs/wsgidav.crt
This creates a self-signed SSL certificate. In a production environment, use a certificate from a trusted Certificate Authority. When having localhost connect to localhost in your closet… this will do.

Create and edit the WsgiDAV configuration file:
sudo nano /etc/wsgidav/wsgidav.yaml
Add the following content to the configuration file, editing /home/louis/webdavroot with the directory you will use for documents:
  host: 0.0.0.0
  port: 8080
  ssl_certificate: /etc/ssl/certs/wsgidav.crt
  ssl_private_key: /etc/ssl/private/wsgidav.key
  enable_https: true
  
  
  fs_dav_provider:
      follow_symlinks: true
  
  `provider_mapping:
      '/webdav': '/home/louis/webdavroot'
  
  
  http_authenticator:
    domain_controller: wsgidav.dc.pam_dc.PAMDomainController
    accept_basic: true
    accept_digest: false
    default_to_digest: false
  
  pam_dc:
    service: "login"
    allow_users: "all"
  
  verbose: 3
  
  property_manager: true
  lock_storage: true
  
  middleware_stack:
    - wsgidav.error_printer.ErrorPrinter
    - wsgidav.http_authenticator.HTTPAuthenticator
    - wsgidav.dir_browser.WsgiDavDirBrowser
    - wsgidav.request_resolver.RequestResolver
  
  dir_browser:
    enable: true
    icon: true
    response_trailer: true
This configuration sets up SSL, defines shared directories, and configures authentication.

Add the following content to the service file:

[Unit]
Description=WsgiDAV WebDAV Server
After=network.target

[Service]
ExecStart=/usr/local/bin/wsgidav --config=/etc/wsgidav/wsgidav.yaml
Restart=always

[Install]
WantedBy=multi-user.target
This creates a systemd service for automatically starting WsgiDAV.

Set correct permissions for the configuration file:

sudo chown root:root /etc/wsgidav/wsgidav.yaml
sudo chmod 644 /etc/wsgidav/wsgidav.yaml
This make sures only root can modify the configuration file.

Enable and start the WsgiDAV service:

sudo systemctl enable wsgidav.service
sudo systemctl start wsgidav.service
This enables the service to start on boot and starts it immediately.

Now, it’s time to go back to the onlyoffice window we were at before to enter the WebDAV server information. See how mine is /webdav? That’s because



3.2 Understanding file locations
These lines in the WsgiDAV configuration file are responsible for setting the directory that onlyoffice will see on our system. Obviously, if your name is not louis, yours will be different. Edit it accordingly.

provider_mapping: '/webdav': '/home/louis/webdavroot'

Remember, WsgiDAV will only let me have one directory that I can get into when I start it up. The way I got around this was as follows, so that my Documents directory and my androidbackup directories would both be visible by onlyoffice:

ln -s /home/louis/Documents /home/louis/webdavroot
ln -s /home/louis/androidstuff /home/louis/webdavroot
Now, my Documents folder in my home directory as well as my androidstuff syncthing backup directory with all of my phone’s files will be viewable by onlyoffice!


3.3 Configure Firewall (UFW)
UFW (Uncomplicated Firewall) provides a user-friendly interface for managing iptables. There is no need for anything besides onlyoffice to ever contact our WebDAV server, so we are going to make sure only localhost can contact our WebDAV server.

If you think this is ridiculous, it is. Onlyoffice needs to let me access files on my local server that are already there.

Allow all outgoing traffic:

sudo ufw default allow outgoing
Allow incoming traffic on port 8080 from specific sources:

sudo ufw allow from 192.168.5.5 to any port 8080 proto tcp
sudo ufw allow from 127.0.0.1 to any port 8080 proto tcp
sudo ufw allow from 172.17.0.0/16 to any port 8080 proto tcp
sudo ufw allow from 172.18.0.0/16 to any port 8080 proto tcp
This allows HTTPS traffic to WsgiDAV only from specific IP ranges.

Enable the firewall:

sudo ufw enable
This activates the firewall with the configured rules.


Step 4: Make sure this works
Open onlyoffice, and try to open files










Step 5 (optional): set up email in onlyoffice

Viewing email right in the web browser
If you set up onlyoffice as an email client for your mailcow server, you can view your email within onlyoffice. This means you can open documents directly within onlyoffice within the browser tab where you have your email loaded. Very nice!


FreePBX and UniTel SIP Trunking Setup

Introduction
Just like with self managed mail; this will be high maintenance, low reward, and is a very bad idea - like anything worth doing. This guide provides detailed instructions on setting up a FreePBX system with UniTel SIP Trunking.


Why Customize Your Phone System?


CallerID hacks to make calls go faster
One of the fun things you can do with this setup is integrate it with your customer relationship management software like I did with repairshopr. So, instead of the usual caller ID, you can have the status of a customer’s ticket show up. Back when I was the only one doing repairs at my store, this was a lifesaver. Most calls were simple status checks, and I could handle them while soldering, thanks to a Bluetooth headset.

Caller ID Customization: Instead of just a name, I saw ticket status in the caller ID too!
Efficiency: I could handle calls without stopping my work!
Customer Satisfaction: Instant info made customers feel like you know them better than they know themselves.

Automatically send mean customers to an extension where Allison Smith tells them to go fuck themselves :D
Rossmann Repair has never made use of this feature.


Make telemarketers miserable by installing a program that messes with them: Lenny
The customization possibilities are endless, and that’s what makes this so much fun. Now, let’s get into how to build your own system.


Step 1: Preparing a FreePBX installation

Step 1: Set up a FreePBX virtual machine


1.1 Download Debian 12 ISO
You used to download FreePBX as its own distro, which was based on CentOS. They switched to Debian after some recent CentOS/Red Hat controversy.

Open a terminal window or use a web browser within your happycloud server that is running Virtual Machine Manager to host all of your virtual machines. In our case, that’s 192.168.5.2.

Download and install Debian 12 on the machine designated for FreePBX.

wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.0.0-amd64-netinst.iso -P ~/Downloads
Make sure the download completes successfully.


1.2 Move the Debian ISO to the Correct Directory
Move the downloaded ISO to /var/lib/libvirt/images:

sudo mv ~/Downloads/debian-12.0.0-amd64-netinst.iso /var/lib/libvirt/images/
Set the correct permissions and ownership for the ISO:

sudo chmod 644 /var/lib/libvirt/images/debian-12.0.0-amd64-netinst.iso
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/debian-12.0.0-amd64-netinst.iso


1.3: Launch Virtual Machine Manager
Open Virtual Machine Manager from the Openbox menu by right-clicking the desktop, going to system, and then running virtual machine manager. Or run:

virt-manager


1.4 Create a New Virtual Machine
Click Create a new virtual machine.
Select Local install media (ISO image or CDROM) and click Forward.
Click Browse… and navigate to /var/lib/libvirt/images/ to select debian-12.0.0-amd64-netinst.iso.
Choose Detect automatically for the OS type or manually set it as Debian 12.
Click Forward.

 


1.5: Configure VM Resources
Memory & CPU:
Assign 4096 MB of RAM (or more, but the idea of giving more than 4 gigs to a phone system hurts me).
Assign 2 CPUs (adjust based on available resources).
Storage:
Select Create a disk image for the virtual machine.
Allocate at least 20 GB for storage. Choose more if you expect larger usage.
Click Forward.


1.6 Set Up Networking
Make sure the network selection is set to Bridge and matches your LAN network (e.g., br0). This will allow your VM to get a static IP from your existing network. Under Network settings, make sure it’s set to Bridge mode for proper network integration.

1.7 Set up FreePBX to start on boot
virsh autostart freepbx
Check that this is set up properly by typing virsh dominfo freepbx and seeing if the autostart line is set to enable.
If you don’t do this, you will realize once it is too late and you’ve left your house after you have rebooted your server (for whatever reason) that your phone system is dead. Don’t do that.

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


1.8 Debian 12 Installation Setup
Follow the Debian installer prompts:
Language: Choose your preferred language.
Location: Set your country.
Keyboard: Select your preferred layout.
Hostname: Set the hostname as freepbx.
Domain Name:
You can leave this blank.
Set the Root Password:
Choose a secure password and confirm it.
Create a New User:
Add a user. I added a user named louis for myself.
Partitioning:
Choose “Guided - use entire disk and set up LVM”.
DO NOT USE ENCRYPTION - REMEMBER, THE HOST SYSTEM THIS IMAGE IS ON IS ALREADY AN ENCRYPTED DISK!!
Select the disk and proceed.
Confirm changes to write the partitions.
The disk device will most likely be something like /dev/vda.

1.9 Post-Installation Configuration Test
After rebooting, log in as root or your user.

Make sure network connectivity works:

ping 8.8.8.8
hostnamectl

Step 2: Preparing Debian 12 for FreePBX Installation
This guide provides instructions on performing basic maintenance on a fresh Debian 12 installation and then downloading and running the FreePBX installation script. Follow the steps carefully to ensure a smooth setup.


2.1 Configure Network Settings
Log in with your username and password on the virt-manager screen on your host computer (the one hosting all the virtual machines).
Type ip addr show and find which interface shows your IP address.
Remember its name for later.
It should be something like enp1s0.
Become root:
su
Make a network configuration file like this:

Use the name of your network interface in place of enp1s0.

nano -w /etc/systemd/network/enp1s0.network
[Match]
Name=enp1s0 #put name of your network interface in place of enp1s0

[Network]
Address=192.168.5.6/24
Gateway=192.168.5.1
DNS=192.168.5.1
Hit ctrl-x, then y to save.
systemctl restart systemd-networkd
Make sure your IP address has changed to a static IP by typing ip addr show and checking.

Static IP: Set the IP address to 192.168.5.6.

Gateway: Use 192.168.5.1.

DNS Server: Set to 192.168.5.1.


2.2 Do Basic Maintenance on Debian 12
Update Package Lists

Refresh the package lists to make sure you get the latest versions

Upgrade packages

Remove junk, all with the following line:

sudo apt update ; sudo apt upgrade -y ; sudo apt autoremove -y

2.3 Download & run FreePBX install script
ssh to the Debian system as louis

Check FreePBX page for the latest script since the URL will change over time.

Download the file using wget:

su
wget https://github.com/FreePBX/sng_freepbx_debian_install/raw/master/sng_freepbx_debian_install.sh -O /tmp/sng_freepbx_debian_install.sh
Make the script executable

   su # become root user
   chmod +x /tmp/sng_freepbx_debian_install.sh
Run the FreePBX Installation Script

bash /tmp/sng_freepbx_debian_install.sh
The script will handle the setup of Asterisk, Apache, MySQL, Postfix, etc., all necessary FreePBX modules.

Step 3: Visit FreePBX Web Interface
Open a Web Browser
Use a browser on a device connected to the same network, or a device that is connected via OpenVPN. Remember, none of this is open to the public!
Navigate to the FreePBX IP
Access FreePBX by entering the following URL: http://192.168.5.6/admin
If you used a different IP configuration than I did, enter that IP.
Answer prompts for user/password
Follow the setup wizard to configure your admin user, language settings, & other preferences. But don’t get started messing around with anything serious just yet.

Step 3: Configuring UniTel as Phone Service Provider
Now that we have a working FreePBX installation, we’re ready to set things up with an SIP trunk provider, aka “the phone company”. I use UniTel for this at the UniTel Customer Portal at unitelcustomer.com.


Setting up SIP trunking
A SIP trunk account is like your phone’s connection to the outside world. Think of it as paying for internet but for your phone calls. Without it, your PBX system is just an intercom for internal calls. You need a SIP trunk to make and receive calls from the outside world.


Choosing an SIP Trunk Provider
I recommend Unitel for SIP trunking. They’re solid, reliable, and unlike some other providers, they don’t just resell AWS in the cheapest way possible. I used to use VoicePulse, but they were terrible and went out of business a few years ago. They had no redundancy, so if some single AWS instance went down, you were out of luck.


John Grossbard: Studio Landlord & Seinfeld Character
There was an episode of Seinfeld where he said “I GOT GROSSBAR’D!” Supposedly this was a reference to a minor argument between him and Larry David.

John Grossbard was the owner of Planet to Planet Studios when I rented a space from him for my screen wholesaling company in the basement of 251 W. 30th St in NYC, back when this was called the “Music Building,” before it was remodeled to appeal to hipster-0%-interest-rate-funded-fad-yuppie-startups.

I was here because I had no credit and he didn’t ask for a security deposit. When a friend of mine brought up an issue of bedbugs, he looked at us and said “If I made this place any nicer, you couldn’t afford it.”

He wasn’t wrong. This stuck with me my entire adult life.

Unitel has two websites. One is their main website, and one is a website that looks like some 1997 Slashdot site. The website with the 1997 Slashdot look is what we want. It’s not too nice – that means we can “afford” it.


The Benefits of Your Own PBX; Revisited
In all seriousness, one of the benefits of hosting our own PBX is that we DON’T pay by the user. We DON’T pay by the feature. All we pay for is SIP trunking—any features & functionality are added by US, to OUR PBX, that we control.

We don’t need them to make it any nicer. If they did, you couldn’t afford it.


 

 

 

HINT: Avoid the fancy, infinite-scrolly websites like UnitelPhone.com. Instead, go for the classic UnitelCustomer.com. If it looks like it’s from 1997, you’re in the right place! It’s straightforward and gets the job done.

Having your own PBX means no more paying per user. You pay based on trunk usage, not the number of users. Some providers nickel and dime you on the number of extensions you have, visual voicemail, call recording, etc. With SIP trunking, they have no idea what is going on, so they can’t bill you by-the-extension or by-the-feature. It’s like a VPN for your calls—they don’t know how many extensions you have or if you’re recording calls. All they know is the call came in or went out. No extra charges for features like visual voicemail, lenny, call recording, or the voice of Allison Smith telling callers to go fuck themselves; which is the reason I set this up to begin with 14 years ago. :D


3.1 Register for a Unitel Account
Open a web browser and navigate to: https://signup.unitelgroup.com/sip-trunking-plans
Create an account with the nice SIP trunking people

 

 


3.2 Set Up an Endpoint (This is Where Inbound Calls Get Sent To)
Endpoints are where your call is sent when a call comes in on a number you have in Unitel. When you create a phone number in Unitel, it will ask where you want to send calls that come into that number. We’re going to set up the endpoint first so when we create a number, we’ll already have an endpoint to send it to.

Navigate to the “Endpoints” Section

From the main dashboard, go to “Settings”.
Click on “Endpoints”.
Create a New Endpoint
Click on “Add Endpoint”.
Fill in the following details:
Endpoint Description: Enter a name that describes the endpoint (e.g., closet pbx).
Endpoint Destination: Insert the dynamic DNS entry (e.g.louishomeserver.chickenkiller.com) that you set up back in the FreeDNS Dynamic DNS section of this guide. This should resolve to your PBX’s external IP address. When a call comes in on a specific number, it is going to send the call to your PBX at this IP.
Click “Add Endpoint” to complete the setup.

 

 

 

 


3.3 Get & Configure Phone Numbers
Navigate to the “Numbers” Section
From the main dashboard, after clicking on “Numbers”, click on “Add Number”.
Buy a number.
Assign the Purchased Number to the Endpoint
After purchasing, go to “Manage Numbers”.
Find the purchased number and click the dropdown under “Actions” and click “Number Mode”.
Select “Forward to Endpoint”: Select the endpoint you created earlier (e.g., closet pbx).
Click Update.

 

 


3.4 Add a Trunk in Unitel
Purpose of an SIP trunk:

An SIP trunk is what attaches you to the world, similar to how your cable modem & spectrum or verizon connects you to the rest of the internet. A trunk is a connection between your phone system (PBX) and the external phone network. It allows your system to make and receive calls to/from the outside world. Setting up a trunk in Unitel is necessary.

The purpose of the trunk is to provide a pathway for your PBX to route calls to and from the public telephone network. Without a properly configured trunk, your system won’t be able to communicate with external phone numbers. Which is what I have been doing for three weeks while writing this guide.

Log in to the Unitel Admin Interface
Open your web browser and go to the Unitel admin interface.
Log in using your credentials.
Step 2: Add a New Trunk
Navigate to Manage SIP Trunks.
Click on Add Trunk.
Step 3: Configure Trunk Details
Trunk Description: Enter a descriptive name for your trunk (e.g., Main Trunk).
Trunk Type: Select General use/Conversational.
Click Add Trunk to save the new trunk.
Click Apply Config to activate the trunk.
NOTE YOUR CREDENTIALS!
During the trunk setup, you will be provided with a username and password. Be sure to note your username & password in a password manager of some sort as it will be needed later when configuring the trunk in your PBX system.

Step 4: Setting up FreePBX with Unitel phone service
Now that your phone service provider is set up, we can configure freepbx to connect to it & receive & send phone calls. We’ll be using UniTel credentials to sign into our trunk.


 

 

 

 

 

 

 

 

 

 

Get into FreePBX interface:

Open a web browser and navigate to:

http://freepbx.home.arpa/ or http://192.168.5.5/

Log in


4.1 Add a New SIP Trunk
Navigate to the Trunk Configuration
Go to Connectivity > Trunks.
Click Add Trunk and choose Add SIP (chan_pjsip) Trunk.
Configure the General Settings
Trunk Name: Enter a happy name, like UniTel_SIP.
Hide CallerID: Set to No.
Outbound CallerID: Enter your UniTel DID (your phone number) in e.164 format (e.g., 13475522258 for rossmann repair group).
CID Options: Choose Allow Any CID.
Dial Number Manipulation Rules
Outbound Dial Prefix: Make sure all outgoing calls use the 11-digit e.164 format (e.g., 1NXXNXXXXXX).
Add a rule if needed to prepend 1 for local or long-distance numbers:
Match Pattern: NXXNXXXXXX
Prepend: 1

 

 

 

 

 

 


4.2 PJSIP Settings Configuration in trunk configuration
Go to the “PJSIP Settings” Tab
Username: Enter the SIP username provided by UniTel.
Secret: Enter the SIP password from UniTel.
SIP Server (SIP Host): Set to sip.unitelgroup.com, this may change over time. Make sure you check Unitel’s instructions that they offer on unitelcustomer.com after you log in. They’re nice people & provide all this for you in plain English.
Authentication: Set to Outbound, should be checked by default.
Registration: Choose Send, should be checked by default.
Advanced Options
From Domain: Enter sip.unitelgroup.com.
Context: Use from-pstn-toheader (This allows FreePBX to correctly handle incoming SIP headers from UniTel). This should be set by default.
Go to “Codecs” tab
Check the codecs that Unitel allows.

G723
G729
G711
G711 is actually ulaw and alaw in the list.
This may change over time, check Unitel’s page for details.
Unitel are nice people & want you to be successful in setting up your PBX. They provide you with all of this information.
Submit and Apply
Click Submit.
Click Apply Config on the top-right to save changes and reload the configuration.

Step 5: Internal Call Handling and Call Routing Setup
Now we start the process of setting up internal call handling by creating extensions and ring groups, as well as defining call routing to manage inbound and outbound calls using the UniTel SIP trunk in FreePBX 17. Having a trunk is useless if we don’t have any phones set up.


 

 

 

 

 


5.1 Create an Extension

Extensions are individual phones. Alice has an extension for a phone on her desk, Mark has an extension for a phone on his desk, and so on and so forth. Each extension has a number for internal calls. Your desk phone could be 101 - this means people inside FreePBX connected directly to your PBX can call 101. This needs to be done first.

Log in to the FreePBX Admin Interface
Navigate to Extensions
Go to Connectivity > Extensions.
Click Add Extension.
Choose Add SIP (chan_pjsip) Extension.
Configure the Extension
User Extension: Enter a unique extension number (e.g., 101).
Display Name: Enter the name for this extension (e.g., Office Phone).
Secret: Enter a strong password for the extension or let FreePBX generate one automatically. It’s a good idea to add this to your password manager like Bitwarden so you have it later. Don’t put this on a post-it note.
Voicemail: Enable if you want voicemail for this extension.
Set email address to the email you want voicemail sent to.
Set Voicemail password to the password you want to have to dial to access voicemail (we will never use this archaic method, we will get voicemails emailed to us).
In Advanced you can set up call recording.
Submit and Apply Changes

 

 

5.2 Configure Ring Groups

When someone calls 3475522258 for my business, I don’t want one phone to ring. I want all of them to ring. This is what ring groups are for. We create one number that rings a bunch of different phones.

Go to Applications > Ring Groups.
Click “Add Ring Group”.
Ring Group Number: Enter a unique number for the ring group (e.g., 600).
Group Description: Enter a name for this ring group (e.g., Office Ring Group).
Ring Strategy: Choose how calls should be distributed (e.g., Ringall to ring all devices simultaneously). Ringall is what you want 99% of the time. Use ringall if you are confused.
Extension List: Add the extensions you want to include in this ring group (e.g., 101). Everyone here will have their phone ring when this ring group is called. In an office with one phone number, you would want to put every extension here of the people you want to pick up the phone when a customer calls.
Customize settings like Ring Time, Destination if No Answer, and Call Recording. I usually set this to the voicemail of a particular extension.
Click “Submit”.
Click “Apply Config” to activate the ring group.
REMEMBER, YOU NEED TO SET A DESTINATION IF NO ANSWER SO THAT PEOPLE CAN LEAVE VOICEMAILS.
Mitt Romney famously said “ring groups are people, my friend.”
They are not! People have voicemails – ring groups do not.

Step 6: Define Call Routing
Inbound routes define what we do when someone calls a particular phone number.


 

 


6.1 Set Up Call Flow Control
Call flow control allows you to change where calls go by dialing a number on your phone.

For instance, let’s say your business hours are 11 AM to 7 PM. You can set it up so that when you close, you dial *2886 on your phone to send the calls directly to voicemail. Then, when you open the next day, you dial *2886 again and your calls switch back to going to all of your business phones rather than go to voicemail.

I like this more than I like call scheduling because I set it manually. If I come to work early, I may want to answer the phone early. If I stay late, I may want to answer the phone late.

Rather than set up my phone number to go straight to my ring group, I set it up to go to call flow control. Then, I set up call flow control to go to my ring group, and my ring group to go to my extensions.

Navigate to Inbound Routes
Go to “Applications” > “Call Flow Control”.
Click “+ Add”.
Configure the Call Flow Control
Call Flow Toggle Feature Code Index: This just means what number you enter into your phone to change it. Whatever you add here will be in front of a 28. So, if you enter 86, that means dialing *2886 on your phone will toggle where your calls go.
On older phones like the Cisco SPA525G, this doesn’t work since they seem to only support two digits in front of a * rather than four. :(
Description: Describe what the point of this is so you know for later.
Current Mode: This sets how calls are going when you initially finish setting this up.
Normal Flow: This sets where calls go before you toggle call flow control. Put the default here. For me, that’s ringing all of my office phones at the Ring Group I set up earlier. Enter Ring Groups and then put the Ring Group you created here.
Override Flow: This is where calls will go when you dial *2886 and toggle this feature on. Set this to Voicemail and then the voicemail of the extension we created.
CallerID Number: Same as the DID number.
Description: Provide a description for this route (e.g., Rossmann repair business number).
Set Destination: Choose “Ring Groups” and select the ring group number you created earlier (e.g., 600 - Office Ring Group).
Submit and Apply Changes

 

 


6.2 Set Up an Inbound Route
Navigate to Inbound Routes
Go to “Connectivity” > “Inbound Routes”.
Click “+ Add Inbound Route”.
Configure the Inbound Route
DID Number: Enter your UniTel DID in e.164 format (e.g., 13475522258). Put a 1 in front of your number in the US!
CallerID Number: Same as the DID number.
Description: Provide a description for this route (e.g., rossmann repair business number).
Set Destination: Choose “Ring Groups” and select the ring group number you created earlier (e.g., 600 - Office Ring Group).
Submit and Apply Changes

 

 


6.3 Set Up CallerID
Navigate to CID Superfecta
Go to “Admin” > “CID Superfecta”.
Click Yes on the callerID sources you think would be useful.
Navigate to Inbound Routes
Go to Connectivity > Inbound Routes.
Go to the Other tab.
Choose CID Lookup Source as CID Superfecta.
Submit and Apply Changes

 

 

 

 

 

 


6.4 Configure Outbound Route for Making Calls
Navigate to Outbound Routes
Go to Connectivity > Outbound Routes.
Click + Add Outbound Route.
Set Up the Outbound Route
Route Name: Enter UniTel_Outbound.
Route CID: Enter your UniTel DID (in e.164 format, e.g., 13475522258).
Assign Trunk to Route
Trunk Sequence for Matched Routes: Select UniTel_SIP (the trunk created earlier). We don’t have multiple trunks.
Navigate to Dial Patterns
Click Dial patterns wizards.
Click the dial plans that make sense for your locale.
This is a conversation for you to have with your SIP trunking provider based on your region. Open a ticket with them and make sure you choose the right options here!
Submit and Apply
Click Submit.
Click Apply Config to save and activate the outbound route.

 

 

 

 

 


Step 7: Configure IP subnets in FreePBX
FreePBX configures it to work automatically with the LAN subnet. For instance, if you chose 192.168.5.0/24 for your local network, it will configure FreePBX to work properly with your LAN subnet.

However, it doesn’t know you have a VPN. Remember that I suggest you not open ports. If you want this to work on your Android phone or iPhone when you connect to your home network, you have to add your VPN subnet manually. To do so, follow these instructions:


Add VPN subnet to local networks in FreePBX
Navigate to SIP Settings
Go to “Settings” > “Advanced SIP Settings”.
Make sure you are on the “General” tab.
Find the Local Networks section.
Log into the pfSense firewall in a new browser tab.
Go to “VPN” —> “OpenVPN” at the top menu.
Find the Tunnel Network for your VPN, which will be in the list of OpenVPN servers.
Return to the FreePBX browser tab and click Add Local Network Field.
Add the Tunnel Network of your VPN.
Submit and Apply Changes
Click “Submit”.
Click “Apply Config” to activate the outbound route.

 

 


Step 8: Setting up a softphone
A softphone is a software phone. I’ll show you how to use this; the instructions are about the same as configuring a hardware phone. It also allows me to create instructions that allow anyone watching this to confirm their system works without having to provide generalized instructions that aren’t precise to every single smartphone.


8.1 Download Zoiper
Go to Zoiper.
Download Zoiper here.
Install Zoiper.
Run Zoiper.

8.2 Get credentials for your extension.
Log in to the FreePBX Admin Interface
Navigate to Extensions
Go to Connectivity > Extensions.
Click your extension.
Get your extension number, which is your username, and your secret, which is your password.

 

 

 

 

8.3 Configure Zoiper

Open Zoiper and select Create New Account.
Enter the following details:
Username: Your extension number (e.g., 401).
Password: Your secret (password).
Domain: Your server’s IP address or hostname (for us, 192.168.5.6:5060).
The format will be username@ip:port with the password in its own field.
In my setup with my example, it would be 401@192.168.5.6:5060 or 401@freepbx.home.arpa:5060.
Skip Outbound Proxy.
Select Transport Protocol SIP UDP.
Choose SIP UDP as most setups use UDP by default.
Test Configuration:
If you see a green checkmark, you did good.

8.4 Test Audio Settings
Go to options.
Select Input and Output Devices.
Set Input Device to your microphone.
Set Output Device to your speakers or headphones.
Test Audio: Speak into the microphone to check input levels. For output, press play to confirm audio works.

Step 9: Configuring Voicemail and Email Notifications in FreePBX 17
This guide provides step-by-step instructions to configure voicemail for an extension and ring group in FreePBX 17, making sure that voicemail messages are sent via email with audio file attachments. We will also set up your custom mail server for sending these email notification; we’re not calling into a voicemail system in 2024.


9.1 Enable Voicemail for the Extension
Log in to the FreePBX Admin Interface
http://192.168.5.5/admin
Log in with your admin credentials.
Navigate to Extensions
Go to “Applications” > “Extensions”.
Find and select the extension (e.g., 401) that you want to set up.
Enable Voicemail for the Extension
Scroll down to the Voicemail section.
Enable Voicemail: Set to Yes.
Voicemail Password: Enter a numerical for accessing voicemail which we will never use.
Email Address: Enter the email address where voicemail notifications should be sent (e.g., user@example.com).
Attach Voicemail: Set to Yes (this will attach the audio file of the voicemail to the email notification).
Delete Voicemail: Set to No (keeps a copy of the voicemail on the system even after sending the email). Until we know if our system works, keep this to no. Once it is emailing us our voicemails as a wav file, then we can change this to yes.
Submit and Apply Changes
Click “Submit”.
Click “Apply Config” to save the voicemail settings for the extension.

9.2 Configure Voicemail for the Ring Group
Navigate to Ring Groups
Go to “Applications” > “Ring Groups”.
Select the ring group you configured earlier (e.g., 600 - Office Ring Group).
Set Ring Group to Go to Voicemail
Destination if No Answer: Choose “Voicemail”, and select the extension’s voicemail (e.g., 101).
Submit and Apply Changes
Click “Submit”.

Step 9.3: Configure FreePBX to Send Email Notifications via Custom Mail Server
Navigate to System Admin Module
Go to “Admin” > “System Admin”.
Click on “Email Setup”…. GOTCHA!! This is GNU/Linux, nothing is easy. I had you for a moment there, didn’t I? :D
This is actually going to be a fun journey of configuring postfix manually. That is a long way away, at the end.

Step 10: Setting Up pfSense Firewall Rules for FreePBX with UniTel SIP Services
To make sure your FreePBX system (located at 192.168.5.6) is able to connect to UniTel’s SIP service and receive calls with two-way audio that actually work, we need to create NAT rules & corresponding firewall rules that only allow traffic from UniTel’s approved IPs. Next we’ll walk you through setting up aliases for UniTel’s IPs, creating NAT rules, & making sure SIP and RTP traffic flows correctly.


 

Create aliases for UniTel’s IPs


Step 10.1: Log in to Your pfSense Web Interface
Open a web browser and navigate to: https://pfsense.home.arpa or https://192.168.5.1
Enter your pfSense admin credentials.

Step 10.2: Add an Alias for UniTel’s SIP Signaling IPs
Go to Firewall > Aliases.
Click Add (+) to create a new alias.
Configure the alias as follows:
Name: Unitel_SIP_IPs
Description: SIP Signaling IPs from UniTel
Type: Host(s)
IP Addresses:
Add each of the following SIP IP addresses: THIS MAY CHANGE, CHECK UNITEL GETTING STARTED PAGE TO MAKE SURE THESE ARE THE RIGHT ONES!

199.180.220.89
199.180.220.91
208.89.104.3
Click Save, then Apply Changes.

Step 10.3: Add an Alias for UniTel’s Media IPs
In the Aliases section, click Add again to create another alias.
Configure the alias as follows:
Name: Unitel_Media_IPs
Description: Media IPs for UniTel SIP Services
Type: Host(s)
IP Addresses: Add each of the following media IP addresses: THIS MAY CHANGE, CHECK UNITEL GETTING STARTED PAGE TO MAKE SURE THESE ARE THE RIGHT ONES!
199.180.223.109
45.55.33.77
157.230.238.197
45.33.70.196
45.33.71.83
159.65.107.252
45.33.14.21
159.89.122.218
167.71.237.189
172.104.226.108
139.162.250.71
Click Save, then Apply Changes.

Setting up NAT port forward & firewall rules





10.4 Configure NAT port forwards for FreePBX signalling
Navigate to Firewall > NAT.
Under the Port Forward tab, click Add to create a new NAT rule.
Configure the rule as follows:
Interface: WAN
Protocol: UDP
Destination: WAN address
Destination Port Range:
From: 5060
To: 5065 (for SIP signaling)
Redirect Target IP: Enter your PBX IP: 192.168.5.6
Redirect Target Port:
From: 5060
To: 5065
Source: Select Single host or alias and choose Unitel_SIP_IPs.
Description: Forward SIP Traffic from UniTel to FreePBX
Click Save, then Apply Changes.


10.5 Set Up NAT port forwards for RTP (Media) Traffic
In the Port Forward tab, click Add to create another NAT rule.
Configure the rule as follows:
Interface: WAN
Protocol: UDP
Destination: WAN address
Destination Port Range:
From: 10000
To: 20000 (for RTP media traffic)
Redirect Target IP: Enter your PBX IP: 192.168.5.6
Redirect Target Port:
From: 10000
To: 20000
Source: Select Single host or alias and choose Unitel_Media_IPs.
Description: Forward RTP Traffic from UniTel to FreePBX
Click Save, then Apply Changes.

10.6 Verify Automatic Firewall Rules
After creating the NAT rules, go to Firewall > Rules.
In the WAN tab, confirm that the firewall rules were automatically created for:
SIP Traffic (ports 5060-5065) pointing to 192.168.5.6 and restricted to Unitel_SIP_IPs.
RTP Traffic (ports 10000-20000) pointing to 192.168.5.6 and restricted to Unitel_Media_IPs.

10.7 Test the Configuration
Make sure that your FreePBX system can register with UniTel’s SIP servers.
Make a test call to make sure both SIP signaling and media (audio) traffic are functioning correctly.
Make sure that when you end a phone call, both the caller & recipient notice that it has ended immediately.
Make sure you have two-way audio.
Leave a call on for fifteen minutes and make sure it doesn’t hang up by itself.

Step 11: Troubleshooting when it doesn’t work. It’s open source, so….

Introduction to Network Rules
We set up two sets of rules: