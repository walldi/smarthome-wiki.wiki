# [Dokumentation eibd](https://www.auto.tuwien.ac.at/~mkoegler/eib/sdkdoc-0.0.5.pdf) 

> `Copyright`
>
> `BCU SDK Documentation`
>
> `Copyright (C) 2005-2008 Martin Kogler <mkoegler@auto.tuwien.ac.at>`
>
> `You can redistribute and/or modify this document under the terms of the GNU General`
> `Public License as published by the Free Software Foundation; either version 2 of`
> `the License, or (at your option) any later version.`
> `This document is distributed in the hope that it will be useful, but WITHOUT ANY`
> `WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS`
> `FOR A PARTICULAR PURPOSE. See the GNU General Public License for`
> `more details.`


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

## Backend specific hacks

These options are only valid for specic backends to work around some bugs or to enable a special behaviour:

`--no-tunnel-client-queuing` _do not assume KNXnet/IP Tunneling bus interface can handle parallel cEMI requests (ipt backend)_

`--tpuarts-ack-all-Group` tpuarts backend should generate L2 acks for all group telegrams

`--tpuarts-ack-all-individual` tpuarts backend should generate L2 acks for all individual telegrams

`--tpuarts-disch-reset` tpuarts backend should should use a full interface reset (for Disch TPUART interfaces)

**YOU SHOULD NOT RUN EIBD AS ROOT**

The only special privileges, which eibd needs, are access to the bus interface. For the BCU 1, you only need to grant read and write access on the device node (/dev/eibX ) to the user running eibd. For all other eibd backends based on the serial driver, you need to grant only read and write access on /dev/ttySx. The EIBnet/IP backends require no privilege. The USB backend requires read and write access to the le representing the device in usbfs (normaly mounted at /proc/bus/usb).

## 10.2.2. EIBnet/IP Tunneling via NAT

EIBnet/IP has no security features, so it's easy to spoof trac. If you are transmitting EIBnet/IP trace through an untrusted network like the Internet, anyone in this Network can access your EIB installation, even in the case of IP address lters. The only secure way to access a remote EIB installation via EIBnet/IP is to setup a VPN, e.g. with
OpenVPN.

EIBD supports connecting to a EIBnet/IP Tunneling server via some NAT devices. The following section covers a setup with NAT devices in front of the server and client. If your setup is missing one, remove it from the picture and assume the internal IP address (and port) are the same as the external IP address (and port) (see Figure 10.1).
On site A, you have an EIBnet/IP Tunneling server [EIBnet/IP interface, EIBnet/IP server of EIBD] with IP address IA, which is behind a NAT device NA with the public IP address EA. You assign PA as the port on the public interface (default: 3671).

On site B, you have EIBD running as EIBnet/IP Tunneling client on a computer with IP address IB, which is behind a NAT device NB with the public IP address EB. You assign PB as the port on the public interface (default: 3672).
NA must be congured to forward UDP trac from IA:3671 to EA:PA and back.
NB must be congured to forward UDP trac from IB:PB to EB:PB and back.
As url for EIBD, you use: ipt:EA:PA:PB:EB:PA
If you want to use the NAT support described in the KNXnet/IP specication (the same as implemented in the ETS), use iptn:interface IP.

## 10.2.3. USB backend

USB devices have no xed name. The command ndknxusb lists the addresses and
endpoints of all USB devices connected which match the interface properties of a KNX
USB interface (HID device class with 64 byte interrupt endpoints for input and output).
If the access rights for the current user are correct, the manufacturer and product name
are printed, else Unreadable. If the name can not be displayed, it does not make sense
to run eibd on this interface, as communication with the device is not possible for the
current user.

Its output is one or more lines like the following:

`device 4:17:1:0 (<Unreadable>:<Unreadable>)`

The first part is the bus number, the second the device number. Beware that this list
may contain devices which are not KNX interfaces. Please use the product name to
verify that the correct device is used by eibd. If eibd interacts with another USB device,
it could harm the device.
The address of an USB device consists of four parts separated by colons. This address
is passed with the prex usb: as URL to eibd. The last parts can be omitted if only one
device matches the specied rst parts. Otherwise, eibd will randomly select one of the
matching devices. If only one device is found at all, the address can be left empty.

##10.2.4. Group Cache

Eibd has an optional module to cache the last value sent to a group address. Enabling
this function disables bus monitor mode (standard bus monitor only, vbusmonitor is not
aected). Only A GroupValue Response or A GroupValue Write telegrams are cached,
others are ignored. It it the responsibility of the application to ensure that caching is
used only for group communication which is for this purpose (i.e., telegrams representing
application states rather than commands).
It has one option:

`-c, --GroupCache` enable caching of group communication network state To use it, eibd must be compiled with the {enable-groupcache option. Then, the group cache can be enabled either with the -c option or over the eibd network protocol.
The group cache has the following functions (eibd client library function, eibd example program name):

* EIB Cache Enable, groupcacheenable Enable the group cache, if not already enabled.
This operations fails if a busmonitor is currently active.

* EIB Cache Disable, groupcachedisable Disable and clear the group cache.

* EIB Cache Clear, groupcacheclear Clear all cached data

* EIB Cache Remove, groupcacheremove Clear cached data for a specic group address

* EIB Cache Read, groupcacheread Return the last telegram for a specific group address

* EIB Cache Read Sync, groupcachereadsync Return the last telegram for a specific
group address. If it is not found in the cache, a A GroupValue Read telegram is
sent. If an answer is received within one second, it is cached and returned. If not,
no further A GroupValue Read requests will be sent if this function is called again,
until the cache is cleared for this address. This is done to prevent the application
from being blocked unnecessarily.

If your device is not sending updates correctly, you pass a non zero age parameter.
If the cached value is older than age seconds, eibd will proceed for this request, as
if no cache entry exists.

### Example usage:

`groupcacheenable local:/tmp/eib # or use -c command line option for eibd`

`groupcachereadsync local:/tmp/eib 0/2/1 # Non existent group address Read failed: No such file or directory`

`groupcachereadsync local:/tmp/eib 0/2/2 # Group address w/ 1 byte object Write from 3.2.3: C1`


## 10.2.5. EIBnet/IP server

Eibd can also act as a simple EIBnet/IP server, which provides access to the specified
back end.

> 7 This function is enabled with the -S switch. If no multicast address is given,
> the default value is used. Note that any character following the -S is interpreted as
> IP address (or DNS name). The supported service protocols are enabled using other
> options (e.g. pass the parameter -TRDS to eibd to enable all functions).

The options are:

`-D, --Discovery` enable the EIBnet/IP server to answer discovery and description requests(
SEARCH, DESCRIPTION).

`-R, --Routing` enable EIBnet/IP Routing in the EIBnet/IP server

`-S, --Server[=ip[:port]]` starts the EIBnet/IP server part

`-T, --Tunnelling` enable EIBnet/IP Tunneling in the EIBnet/IP server

Enabling this server prohibits the normal bus monitor mode (vBusmonitor is still
working). All other eibd functions are not affected. Eibd does not provide the ability to
use filter tables for routing. This means that telegram loops can easily occur when it is
used in parallel with another EIBnet/IP router on the same line.
The EIBnet/IP server front end of eibd performs a kind of network address translation
on individual addresses. In outgoing frames, 0.0.0 is replaced with the individual address
of the bus access device. Likewise, incoming frames with the individual address of the bus access device as destination have this destination address replaced with 0.0.0.

> 8 Also, 0.0.0 is returned as the KNX individual address assigned to the Tunnelling connection
> in the connection response data block.
> Source addresses other than 0.0.0 can be used for outgoing frames, but incoming
> frames addressed to individual addresses other than that of the bus access device are
> suppressed.

> 9 Therefore, 0.0.0 should be used as the local individual address by eibd-
> EIBnet/IP client applications. Tunneling clients which use the address returned in the
> connection response will do so automatically.

### 10.2.6. Example programs

If eibd is started as described above, use local: `/tmp/eib` as URL.

The following useful example programs are installed:

* `busmonitor1 `Decoding bus monitor
* `busmonitor2` Raw bus monitor
* `vbusmonitor1 `Decoding vBusmonitor10
* `vbusmonitor2 `Raw vBusmonitor
* `progmodeon` Turn programming mode of a device on
* `progmodeo `Turn programming mode of a device off
* `progmodestatus `Return the state of the programming mode flag
* `progmodetoggle `Toggle programming mode of a device
* `readindividual `List all devices in programming mode
* `writeaddress `Write an individual address to a device in programming mode
* `groupwrite` Send a group write telegram to a group address (for values with more than 6 bit width)
* **`groupswrite `**Send a group write telegram to a group address (for values with less than 6 bit width)
* `groupresponse `Send a GroupValue Response response message to a group address (for values with more than 6 bit width)
* `groupsresponse `Send a GroupValue Response response message to a group address (for values with less than 6 bit width)
* `groupread `Send a group read telegram to a group address. The result is not captured by this tool. It has to be monitored by a bus monitor. Can be used to refresh group cache.
* `groupreadresponses `Send a group read telegram to a group address and display all response messages received within one second.
* `grouplisten `Displays all received frames with a particular (destination) group address.
* `groupsocketlisten `Displays all received frames for all (destination) group address.
* `mmaskver `Read the mask version of a device
* `mpropscan` Return a list of all properties of a device
* `mpropdesc` Return information about a property
* `mpeitype` Return the current PEI type of a device
* `madcread` Read an ADC channel
* `mread` Read program memory of a device
* `mwrite` Write program memory of a device
* `mpropwrite` Write a property of a device
* `mpropread` Read a property of a device
* `msetkey` Set key for an access level
* `mprogmodeon` Turn programming mode of a device on
* `mprogmodeoff` Turn programming mode of a device off
* `mprogmodestatus` Return the state of the programming mode flag
* `mprogmodetoggle` Toggle programming mode of a device

All connection oriented management programs (i.e. programs with a m as prefix in the name) accept a optional key which will be used for authentication before the respective management procedure is executed. This key is passed as `-k KEY` before the URL of the eibd connection.

### 10.2.7. Usage examples

* turn the programming mode on on 1.3.1

`progmodeon local:/tmp/eib 1.3.1`

* get the mask version of of 1.3.1

`mmaskver local:/tmp/eib 1.3.1`

* write the address 1.3.1 to the device in programming mode

`writeaddress local:/tmp/eib 1.3.1`

* run a bus Monitor

`busmonitor1 local:/tmp/eib`

* run a vBusmonitor

`vbusmonitor1 local:/tmp/eib`

* send a group write telegram with value 1 to 0/1/1

`groupswrite local:/tmp/eib 0/1/1 1`

* send group write for values > 6 bits, here 0x01 0x02

`groupwrite local:/tmp/eib 0/1/1 1 2`

* read memory 0x100 (16 bytes) on 1.3.1

`mread local:/tmp/eib 1.3.1 100 16`

* write 0x11 0x12 to 0x105 on 1.3.1

`mwrite local:/tmp/eib 1.3.1 105 11 12`


### 10.2.8. eibd utilities

The following helper programs are distributed with eibd:


* `eibnetsearch` 

discovers all EIBnet/IP server listening on a particular multicast address. For the default address, pass only -- as parameter. A list of all EIBnet/IP servers that answered the search request, together with their IP addresses and ports will be returned.
If an EIBnet/IP server supports service type 4, it supports the EIBnet/IP Tunneling mode of eibd. If an EIBnet/IP server supports service type 5, it supports the EIBnet/IP Routing mode of eibd. The returned multicast address can be used
to construct a EIBnet/IP Routing URL, the returned individual IP address to construct a EIBnet/IP Tunneling URL.


* `eibnetdescribe` 

expects the IP address of a IP router and returns its capabilities (similar to eibnetsearch, but only for a specific device).


* `findknxusb` 

lists the addresses of the available KNX USB interfaces.


* `bcuaddrtab` 

expects a URL of a BCU back end (FT1.2, USB or BCU 1) and Displays the address table size of the interface BCU. Using the `--w` parameter, it can bechanged to an other value.
If a BCU is used as EIB bus interface, this value should be changed to 0 to allow all incoming group telegrams to be received by eibd. While this setting is changed, the application program will not work. The original value must be restored to make it work again.


* `bcuread` 

expects the URL of a BCU back end (similar to bcuaddrtab, FT1.2, USB or BCU 1), a starting memory address (in hexadecimal notation) and a length value between 1 and 8 (bytes). It displays the content of the specified memory region of the local BCU.


***

8For outgoing frames, this translation is consistent with [KNX] AN033, 2.5.3.3 (cEMI L Data.req).
Applying this concept to incoming frames is an extension to the KNX specication.
9Note that this restriction, which is due to the limitations of the bus access devices and/or drivers
used, signicantly limits the use of the Routing protocol with eibd.
10for receving in programs, you should normally use groupsocketlisten