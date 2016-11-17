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
