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

## [Dokumentation eibd](https://www.auto.tuwien.ac.at/~mkoegler/eib/sdkdoc-0.0.5.pdf) 

## 10.2.1. Command line interface

The usage of eibd is:

`eibd [OPTION...] URL`

### Possible URLs are:

`ft12:/dev/ttySx` connects to a BCU 2 over a serial line

`bcu1:/dev/eib` connects to a BCU 1 via the BCU1 kernel driver

`tpuart24:/dev/tpuartX` connects to a TPUART using the kernel driver on a Linux 2.4 kernel

`tpuart:/dev/tpuartX` connects to a TPUART using the kernel driver on a Linux 2.6 kernel

`ip:[multicast addr[:port]]` connects via an EIBnet/IP router using the EIBnet/IP Routing protocol (its routing tables must be set up correctly)

`ipt:router-ip[:dest-port[:src-port[:nat-ip[:data-port]]]]` connects via an EIBnet/IP router using the EIBnet/IP Tunneling protocol (the router must be set up correctly)

`iptn:router-ip[:dest-port[:src-port]]` connects with the EIBnet/IP Tunneling protocol over an EIBnet/IP gateway using the NAT mode (the router must be set up correctly)

`bcu1s:/dev/ttySx` connects to a BCU 1 over the experimental user mode driver. For more details, see 7.3.2.

`tpuarts:/dev/ttySx` connects to a TPUART using the user mode driver.

`usb:[bus[:device[:cong[:interface]]]]` connects over a KNX USB interface


### The options are:
`-d, --daemon[=FILE]` Start the program as daemon. The output will be written to FILE, if the argument is present.

`-e, --eibaddr=EIBADDR` Set our own EIB-address to EIBADDR (default 0.0.1) for drivers which need such an address.

`-i, --listen-tcp[=PORT]` Listen at TCP port PORT (default 6720).

`-p, --pid-file=FILE` Write the PID of the process to FILE.

`-t, --trace=LEVEL` Set the trace level.

`-u, --listen-local[=FILE]` Listen at Unix domain socket FILE (default /tmp/eib). The TPUART and EIBnet/IP Routing back ends need an EIB address, which must be specied by the -e option. For better security, only pass the -u option and avoid
using -i. If you are using eibd with the ft12 back end using /dev/ttyS0, run the following in a terminal:
`eibd -u ft12:/dev/ttyS0`

If you experience any problems, pass -t1023 as option, which will print all Debugging information. The program can be ended by pressing Ctrl+C.

## Backend specic hacks

These options are only valid for specic backends to work around some bugs or to enable a special behaviour:

`--no-tunnel-client-queuing` _do not assume KNXnet/IP Tunneling bus interface can handle parallel cEMI requests (ipt backend)_

`--tpuarts-ack-all-Group` tpuarts backend should generate L2 acks for all group telegrams

`--tpuarts-ack-all-individual` tpuarts backend should generate L2 acks for all individual telegrams

`--tpuarts-disch-reset` tpuarts backend should should use a full interface reset (for Disch TPUART interfaces)

**YOU SHOULD NOT RUN EIBD AS ROOT**

The only special privileges, which eibd needs, are access to the bus interface. For the BCU 1, you only need to grant read and write access on the device node (/dev/eibX ) to the user running eibd. For all other eibd backends based on the serial driver, you need to grant only read and write access on /dev/ttySx. The EIBnet/IP backends require no privilege. The USB backend requires read and write access to the le representing the device in usbfs (normaly mounted at /proc/bus/usb).

### 10.2.2. EIBnet/IP Tunneling via NAT

EIBnet/IP has no security features, so it's easy to spoof trac. If you are transmitting EIBnet/IP trace through an untrusted network like the Internet, anyone in this Network can access your EIB installation, even in the case of IP address lters. The only secure way to access a remote EIB installation via EIBnet/IP is to setup a VPN, e.g. with
OpenVPN.
EIBD supports connecting to a EIBnet/IP Tunneling server via some NAT devices. The following section covers a setup with NAT devices in front of the server and client. If your setup is missing one, remove it from the picture and assume the internal IP address (and port) are the same as the external IP address (and port) (see Figure 10.1).
On site A, you have an EIBnet/IP Tunneling server [EIBnet/IP interface, EIBnet/IP server of EIBD] with IP address IA, which is behind a NAT device NA with the public IP address EA. You assign PA as the port on the public interface (default: 3671).
On site B, you have EIBD running as EIBnet/IP Tunneling client on a computer with IP address IB, which is behind a NAT device NB with the public IP address EB. You assign PB as the port on the public interface (default: 3672).
NA must be congured to forward UDP trac from IA:3671 to EA:PA and back.
NB must be congured to forward UDP trac from IB:PB to EB:PB and back.
As url for EIBD, you use: ipt:EA:PA:PB:EB:PA
If you want to use the NAT support described in the KNXnet/IP specication (the same as implemented in the ETS), use iptn:interface IP.

### 10.2.3. USB backend
USB devices have no xed name. The command ndknxusb lists the addresses and
endpoints of all USB devices connected which match the interface properties of a KNX
USB interface (HID device class with 64 byte interrupt endpoints for input and output).
If the access rights for the current user are correct, the manufacturer and product name
are printed, else Unreadable. If the name can not be displayed, it does not make sense
161
10. Usage/Examples
to run eibd on this interface, as communication with the device is not possible for the
current user6.
Its output is one or more lines like the following:
device 4:17:1:0 (<Unreadable>:<Unreadable>)
The rst part is the bus number, the second the device number. Beware that this list
may contain devices which are not KNX interfaces. Please use the product name to
verify that the correct device is used by eibd. If eibd interacts with another USB device,
it could harm the device.
The address of an USB device consists of four parts separated by colons. This address
is passed with the prex usb: as URL to eibd. The last parts can be omitted if only one
device matches the specied rst parts. Otherwise, eibd will randomly select one of the
matching devices. If only one device is found at all, the address can be left empty.
10.2.4. Group Cache
Eibd has an optional module to cache the last value sent to a group address. Enabling
this function disables bus monitor mode (standard bus monitor only, vbusmonitor is not
aected). Only A GroupValue Response or A GroupValue Write telegrams are cached,
others are ignored. It it the responsibility of the application to ensure that caching is
used only for group communication which is for this purpose (i.e., telegrams representing
application states rather than commands).
It has one option:
-c, {GroupCache enable caching of group communication network state
To use it, eibd must be compiled with the {enable-groupcache option. Then, the group
cache can be enabled either with the -c option or over the eibd network protocol.
The group cache has the following functions (eibd client library function, eibd example
program name):
EIB Cache Enable, groupcacheenable Enable the group cache, if not already enabled.
This operations fails if a busmonitor is currently active.
EIB Cache Disable, groupcachedisable Disable and clear the group cache.
EIB Cache Clear, groupcacheclear Clear all cached data
EIB Cache Remove, groupcacheremove Clear cached data for a specic group address
EIB Cache Read, groupcacheread Return the last telegram for a specic group address
