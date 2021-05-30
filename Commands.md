**Introduction:**
Are you tired of remebering commnads in Kali Linux? Yeah, me too so i created this wiki to save every single command that is useful for Ethical Hacking.

WARNING: I will add new commands as my knowledge about hacking go higher and higher.

**General Commands:**

`sudo apt-get update` - update Kali Linux

`ifconfig` - allows you to see things such as: ip address (`inet`) or mac adrress (`ether`)

`sudo apt-get install [tool name]` - allows you to install tools

`service [service name] start` - Start any service

`service [service name] status` - See service status

`cd [folder name]` - Go to any folder, terminal only

ONLY FOR TOR: `proxychains firefox [site link]` - allows you to change ip for that site

`ls` - See files in folder

**Macchanger:**

You can change `eth0` to what you want, example: `wlan0`

`sudo apt install macchanger` - install Macchanger, useful when you want to update it

`macchanger -s eth0` - see ethernet MAC address

`sudo ifconfig eth0 down` - Turn off ethernet interface, it will also disconnect you from internet

`sudo ifconfig eth0 up` - Turn on ethernet interface, it will allow you to connect with internet

`sudo macchanger -r eth0` - Get dynamic (random) mac address, you need to use `sudo ifconfig eth0 down` before using that command

`sudo ifconfig eth0 hw ether XX:XX:XX:XX:XX:XX` - Get static (specific) mac address, you need to use `sudo ifconfig eth0 down` before using that command. If you want to test that command, use [Random Mac Address Generator.](https://www.browserling.com/tools/random-mac)

**CEWL:**

`cewl [site here] -w [file name].txt` - Generate dictionary (get all words from site, logins and passwords are possible)

**KickThemOut:**

`sudo apt-get install nmap` - install nmap, required

`git clone https://github.com/k4m4/kickthemout.git` - clone kickthemout.git, required to start using kickthemout

`sudo -H pip3 install -r requirements.txt` - install requirements.txt, required to start using kickthemout

`sudo python3 kickthemout.py` - Activate KickThemOut

**Driftnet:**

`sudo apt-get install libpcap-dev libjpeg-dev libpng12-dev giflib-tools` - install libraries needed to start using driftnet

`utoreconf -fi` - install autotools, required to start using driftnet

`./configure; make; make install` - Compile Driftnet, required to start using driftnet

`sudo apt install driftnet` - Install driftnet

`sudo driftnet -i eth0` - Open driftnet GUI. You must also run ettercap and choose target to start watching IP

**Ettercap:**

`sudo ettercap -G` - Open Ettercap GUI