**Introduction:**
Are you tired of remebering commnads in Kali Linux? Yeah, me too so i created this wiki to save every single command that is useful for Ethical Hacking.

WARNING: I will add new commands as my knowledge about hacking go higher and higher.

**General Commands:**

`ifconfig` - allows you to see things such as: ip address (`inet`) or mac adrress (`ether`)

`apt get` - allows you to install useful tools

**Macchanger:**

You can change `eth0` to what you want, example: `wlan0`

`sudo apt install macchanger` - install Macchanger, useful when you want to update it

`macchanger -s eth0` - see ethernet MAC address

`sudo ifconfig eth0 down` - Turn off ethernet interface, it will also disconnect you from internet

`sudo ifconfig eth0 up` - Turn on ethernet interface, it will allow you to connect with internet

`sudo macchanger -r eth0` - Get random ip address, you need to use `sudo ifconfig eth0 down` before using that command

