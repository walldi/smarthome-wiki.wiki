# Konfigurationen, die funktionieren:

### eibd(war bcusdk) Fork -> knxd 
[25.11.2014, 19:12; makki](https://knx-user-forum.de/forum/öffentlicher-bereich/knx-eib-forum/39972-eibd-war-bcusdk-fork-knxd#post39972)

auf github: ...


***

[KNXD mit Weinzierl IP Interface 730](https://knx-user-forum.de/forum/supportforen/smarthome-py/1012461-knxd-mit-weinzierl-ip-interface-730#post1012461) 
15.11.2016, 17:36; **Max2612**

>/etc/knxd.conf

` KNXD_OPTS="-e 0.0.0 -c --no-tunnel-client-queuing -b ipt:192.168.1.12 -D -R -T -S" `


***
[ADUM 1201 und die BCU von Siemens](https://knx-user-forum.de/forum/supportforen/openhab/944881-raspberry-pi3-und-die-serielle-schnittstelle?p=949221#post949221)

Anleitung siehe [hier](http://www.bauwas.eu/?p=928).

 Eintrag in der /etc/knxd.conf :

`KNXD_OPTS="-e 1.1.251 -t 65535 -D -T -R -S -c tpuarts:/dev/ttyAMA0"`



***


***


## Debugging:

Port 6720 ein zweites mal gebunden?

`E00000013: OpenInetSocket 6720: bind: Address already in use...`

`lsof -i tcp:6720`

`kill -9 <PID>`


***
***

# Configuration file, when using knxd.service via systemd

> /etc/knxd.conf
> This file is ignored when NOT using systemd: edit /etc/default/knxd instead 

`XKNXD_OPTS="-u /tmp/eib -b ip:"`

The default options are `-u /tmp/eib -b ip:` which tell knxd to route between all of 
* `/tmp/eib` (legacy socket (`-u`)) 
* multicast client (`-b ip:`). 

The `knxd.socket` file also tells knxd to listen to 
* `/run/eib` (socket activation via systemd) 
* TCP port 6720 (socket activation via systemd)


**DO NOT** use `"-u" / "-u /run/knx" or "-i" / "-i 6720"` here. Systemd already does that on behalf of knxd, via 'knx.socket' .

If you have KNX hardware on a serial port or USB, add the appropriate 
`-b TYPE:…` option. 
In this case, you probably want to set up a multicast server, not a client (i.e. use 
`-D -T -R -S", not "-b ip:` ). 
**DO NOT** use both.

If your KNX hardware is a KNX/IP gateway that doesn't do multicast, use 
`-b ipt:192.168.1.2`
 (or its DNS name) to talk to it.

**KNX MUST NOT** have more than one path between any two devices. Thus, you need to make sure that the KNX/IP gateway does not route multicast before you use both `-S` and `-b ipt:` .

The default bus address of knxd is `0.0.1` . If that's in use in your KNX network (or if you run more than one knxd on your network), set a different address, for example `-e 7.0.99` .

You should have a block of free addresses on your KNX bus which knxd can assign to clients: 
`-E 7.0.100:28` will use `7.0.100` through `7.0.127`. If no such range is given, or if it's full, knxd uses its own address. That works, except when multiple clients talk to the same device.


Run `knxd --help` to get a complete list of available options and drivers.

**DO NOT** use the following options:

` -i`           -- /lib/systemd/system/knxd.socket does this for us

` -u /run/knx`  -- likewise

` -d`           -- /lib/systemd/system/knxd.service expects knxd to run in the foreground



### udev rule file for KNX USB hid devices 
(https://github.com/knxd/knxd/blob/master/contrib/udev/knxd.rules)

This is a rule file to be put into `/etc/udev/rules.d`. Depending on your 
distribution you can choose a numeric prefix to control the priority of the 
already available rules in the directory (e.g. `90-knxd.rules`). USB devices for 
KNX access will have access rights for user *knxd* which give the KNXd process 
(if started as user knxd) read and write access to the devices and therefore has 
not to be run as root. This is compatible with systemd files and the debian 
packages.


