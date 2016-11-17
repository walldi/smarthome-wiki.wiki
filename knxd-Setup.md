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


