# Home-Laboratory
I had an extra laptop... so figured why not make a home lab and learn off of it!

I had a work laptop which was unused and just lying around wasting space. I couldn't sell it as I was constantly getting lowballed so I thought why not learn and do something useful with it? So I decided to make my own personal cloud storage for a start and utilize that juicy 400+gb of storage.

## What it does

- Works like my own Google Drive: files, photos and sharing, on hardware I own
- Reachable from my laptop and phone from anywhere
- Separate accounts for me and my family
- No ports open to the internet. Access only works through a private network (Tailscale)

## What I'm running it on

- **Hardware:** An HP ProBook business laptop, 16 GB RAM, 512 GB SSD, connected over Wi-Fi
- **OS:** Ubuntu Server
- **Apps:** Nextcloud, PostgreSQL and Redis, run with Docker Compose
- **Access:** Tailscale

A somewhat accurate representation of what it looks like:

<img width="4618" height="1512" alt="homelab1" src="https://github.com/user-attachments/assets/693e4fc3-2194-4cc6-a69e-136948a67316" />

## Here is what I did to achieve my intial goal

1. Wiped the laptop and installed Ubuntu Server on it
2. Got it onto my home network and set it to keep running with the lid closed
3. Set up Tailscale so I can reach it from anywhere without opening anything to the internet
4. Installed Docker and ran Nextcloud, with its database and cache
5. Locked it down: an admin account with two-step login, separate everyday accounts for the family, and no public access
6. Installed the apps on my phone and laptop, then tested it
Simple enough, no ?

## I did face some minor roadblocks

- **My laptop couldn't reach the server over SSH.** My first guess was Wi-Fi power saving, so I tested it, and it wasn't that. The server's connection was healthy when I measured it. Before Tailscale was set up, I had to be on the same network to SSH into the server. Now the problem with this was that my laptop was actually on the 2.4GHz band whereas the server was on the 5GHz band and on my router, devices on different bands couldn't reach each other. These were assigned based on received signal strength (bands weren't split). So I simply had to ensure that they both existed on the same network and band!
- **My phone couldn't find the server by name.** A DNS-filtering profile on my phone (a very popular ad-blocking DNS service) was overriding the private names Tailscale uses. Setting it back to automatic fixed it. Well, I guess you can't have both of these going separate at the same time.


