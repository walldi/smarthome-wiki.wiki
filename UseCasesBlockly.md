# Use-Cases für Blockly-Logics-Editor aus Beiträgen und Fragen aus dem KNX-User-Forum:


## kamikaze2508 15.09.2016: [Frage zu Mail Plugin](https://knx-user-forum.de/forum/supportforen/smarthome-py/988417-frage-zu-mail-plugin#post988417) 

Bei Änderung auf einem KNX Item eine eMail senden:

![mail_on_item_change](https://github.com/walldi/smarthome-wiki/raw/master/images/mail_on_item_change.PNG)

    nachricht = None
    wert = None
     
     
    #?#trigger_id:watchitem = i2bool
    """
    über das Mail-Plugin eine eMail an einen Empfänger versenden, wenn eine bestimmte KNX-Gruppenandresse eine 1 erhält.
    """
    if (logic.name == 'blockly_runner_trigger_id') and True:
      wert = sh.return_item("i2bool")()
      if wert == 1:
        nachricht = str('Mein Item I2Bool hat sich geändert :') + str(wert)
        if sh.mail: sh.mail("mail@smarthome.py", "Nachricht von SmartHome", nachricht)

---
## Max2612 14.09.2016: [Verständnisproblem bei sunset/sunrise](https://knx-user-forum.de/forum/supportforen/smarthome-py/988158-verständnisproblem-bei-sunset-sunrise#post988158)

ich möchte in einer Logik 3 Zeiten unterscheiden. 
 1. Sonnenaufgang
 2. Sonnenuntergang
 3. Sonnenaufgang - 6min

![on_sunrise_sunset](https://github.com/walldi/smarthome-wiki/raw/master/images/on_sunrise_sunset.PNG)

    w = None
     
    """Describe this function...
    """
    def beiSonnenaufgang():
      global w
      logger.info('die Sonne geht auf')
     
    """Describe this function...
    """
    def beiSonnenuntergang():
      global w
      logger.info('die Sonne geht unter')
     
    """Describe this function...
    """
    def vor_Sonnenaufgang():
      global w
      logger.info('der tag bricht an....')
      
     
    #?#trigger_id2:crontab = sunrise-0 = trigger_id2
    if (logic.name == 'blockly_runner_trigger_id2') and True:
      beiSonnenaufgang()
     
    #?#trigger_id3:crontab = sunset-0 = trigger_id3
    if (logic.name == 'blockly_runner_trigger_id3') and True:
      beiSonnenuntergang()
     
    #?#trigger_id4:crontab = sunrise-6 = trigger_id4
    if (logic.name == 'blockly_runner_trigger_id4') and True:
      vor_Sonnenaufgang()

---
## pino 25.08.2016: [Items ad wandler mcp3008](https://knx-user-forum.de/forum/supportforen/smarthome-py/980833-items-ad-wandler-mcp3008#post980833)

... möchte aus dem mcp3008 Sensor Daten direkt einen item angeben, so das man von dort aus eine logic oder was anderes damit machen kann...

---
## 07.09.2016 : [Technische Alternative UVR16x2 mit CMI Temperaturen zum Bus übertragen](https://knx-user-forum.de/forum/supportforen/smarthome-py/985686-technische-alternative-uvr16x2-mit-cmi-temperaturen-zum-bus-übertragen#post985686)

von URL http://user:password@cmi/schematic_files/3.cgi Daten erhalten:

    <div id="pos1">Speicher unten 26.0 °C</div>
    <div id="pos1">Speicher mitte unten 33.9 °C</div>
    <div id="pos2">Speicher mitte oben 43.9 °C</div>
    <div id="pos3">Speicher oben 48.2 °C</div>
    <div id="pos4">Brauchwasser 42.9 °C</div>
    <div id="pos5">Vorlauf 26.1 °C</div>
    <div id="pos6">Ruecklauf 24.6 °C</div>
    <div id="pos7">aussen 21.1 °C</div>
    <div id="pos8">Kaminofen 23.3 °C</div>
    <div id="pos9">Kollektor 9999.9 °C</div>

---
## psilo 09.09.2016 : [odlinfo Plugin für Daten radioaktiver Strahlenbelastung in Deutschland](https://knx-user-forum.de/forum/supportforen/smarthome-py/986480-odlinfo-plugin-für-daten-radioaktiver-strahlenbelastung-in-deutschland#post986480)

ich schreibe gerade ein Mini-Plugin für die Strahlungsdaten von https://odlinfo.bfs.de

---
## 20.08.2016 Jue: [Suche Plugin für SolarWorld eManager](https://knx-user-forum.de/forum/supportforen/smarthome-py/978478-suche-plugin-für-solarworld-emanager#post978478)

ich suche ein Plugin für den eManager von Solarworld. Ich dachte das sich vielleicht ja schon mal jemand damit befasst hat und frag mal nach.

 Alternativ würd ich mich auch um ein paar Tips oder Unterstützung beim erstellen einens solchen Plugins freuen. 

**Aufgabe:** JSON Daten von der URL http://emanager/rest/solarworld/lpvm/powerAndBatteryData holen und auswerten.

für json: mit der Requests Bibliothek bspw. so:

    json_obj = response.json()
    value=json_obj['StatesOfCharge']['ModeConverter'] 

---
## 09.09.2016 ide71 [Frage zu Crontab in item.conf](https://knx-user-forum.de/forum/supportforen/smarthome-py/986579-frage-zu-crontab-in-item-conf#post986579)

... warum einfach, wenn es auch in Blockly geht ;-)

---

## 07.09.2016 himself: [Hilfe bei erstellung eines Plugins](https://knx-user-forum.de/forum/supportforen/smarthome-py/985873-hilfe-bei-erstellung-eines-plugins#post985873)

Einen Staubsauger mit Hilfe einer Web-Schnittstelle steuern und den Status auslesen:

---

## 31.08.2016 ide71: [Frage zu crontab in Verbindung mit eval](https://knx-user-forum.de/forum/supportforen/smarthome-py/983543-frage-zu-crontab-in-verbindung-mit-eval#post983543)

... Morgens soll ab 6:30 Uhr der Rolladen hochgehen, wenn jemand das Bad betritt, spätestens aber um 9 Uhr. Die KO 9/0/4 steuert die Beschattung der Wetterstation. Ab 16 Uhr soll die Beschattung deaktiviert werden (mit Sonneruntergang geht dann der Rolladen runter). ...

Geht sicher mit crontab in der item.conf. Aber als Blockly-Logik evtl. einfacher zu durchschauen?

    [zeit]
    [[morgen_kinderbad]]
        type = bool
        knx_dpt = 1
        knx_send = 9/0/4
        crontab = 0 16 * * = 0 | 0 9 * *  = 1
        eval = True if sh.zeit.morgen_kinderbad.standby() == True and sh.og.kinderbad.bwm() == True else None
        eval_trigger = zeit.morgen_kinderbad.standby | og.kinderbad.bwm
        [[[standby]]]
            type = bool
            crontab = 30 6 * * = 1 | 0 16 * * = 0


---

## 21.01.2014 Shai: [SmartVISU PageCache löschen per Logic ](https://knx-user-forum.de/forum/supportforen/smarthome-py/33366-smartvisu-pagecache-löschen-per-logic#post33366)

Ist vielleicht nicht mehr ganz der typische Anwendungsfall einer Logik, die jemandem Einfällt, der wenig Python-Kenntnisse hat. Aber als Grenzfall der Anwendbarkeit sollte man es probieren:

**Aufgabe**: einen externen Prozess Prozess starten und auswerten:
 
    process = subprocess.Popen( "/usr/bin/git pull" , cwd = os.path.dirname( '/var/www/pages/bernau/' ), 
                        shell = True, stdout = subprocess.PIPE, stderr = subprocess.PIPE )
    (out, error) = process.communicate()
    logger.error(str(error)) 
    logger.info(str(out))


---

## 27.08.2016 Pimpi: [smarthome.py setzt ssh-Befehl ab](https://knx-user-forum.de/forum/supportforen/smarthome-py/981409-smarthome-py-setzt-ssh-befehl-ab#post981409)

... ist ein ähnlicher Fall, bei dem ein Shell-Kommando beim Betätigen eines Schalters ausgeführt werden soll:
Außerdem möchte der Anwender per eMail informiert werden.

    subprocess.call(`/usr/bin/ssh 192.168.178.87 -p 22 -l root '/sbin/init 0' >> /tmp/test.log`)

    if trigger['value'] == False:        
        sh.mail(email_to, 'SCENE TV_ON_OFF DEACTIVATED', 'ALARMELDUNG EG WINDOW OPEN ' + itemname) 


---

## ..: [https://knx-user-forum.de/forum/supportforen/smarthome-py/30928-√-sqlite-db-aus-logic-auslesen?p=980968#post980968](SQLite db aus Logic auslesen)

Verbrauchsstände aus Aufzeichnungen in der sqlite berechnen ist ein typischer Fall, den man abbilden können sollte:


---


 








