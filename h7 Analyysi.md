# h7 Analyysi

### Ympäristö

- **Isäntäkäyttöjärjestelmä:** Windows 11
- **Virtualisointialusta:** Oracle VirtualBox 7.2.16
- **Hyökkäys- ja analyysityöasema:** Kali Linux 2026.3
- **Verkon emulointialusta:** WiFiChallenge Lab v2.5.1, Mininet 2.3.0
- **Selain:** Firefox 153.4.0esr (64-bit)

## x) Luntti

Tässä tulee olemaan ns. cheatsheet kaikista tehdyistä asioista. Tämä on vain nopeaa silmäilyä ajatellen tehty, sillä seikkaperäisemmät ohjeet ja vaiheet ovat tarpeen vaatiessa omissa tehtävissään.

## 1. Korva netissä (H1)

### Radioaallot, taajuus ja aallonpituus

Radioliikenteen ymmärtäminen on pohja monille myöhemmille kurssin aiheille, kuten SDR-signaalien analysoinnille, WLAN-verkoille sekä RFID- ja NFC-teknologioille.

Aallonpituus voidaan laskea:

```text
λ = c / f
```

missä

```text
c = valonnopeus (300 000 000 m/s)
f = taajuus (Hz)
```

Esimerkiksi 1190 kHz taajuuden aallonpituus on noin:

```text
252 metriä
```

Yleissääntö:

```text
Matala taajuus
→ pidempi kantama
→ parempi läpäisykyky

Korkea taajuus
→ suurempi siirtokapasiteetti
→ lyhyempi kantama
```

Kurssilla vastaan tulleita taajuuksia:

```text
FM-radio      87.5–108 MHz
ADS-B         1090 MHz
Bluetooth     2.4 GHz
WiFi          2.4 / 5 / 6 GHz
```

### ADS-B ja lentokoneiden seuranta

ADS-B (Automatic Dependent Surveillance-Broadcast) on järjestelmä, jossa lentokone lähettää jatkuvasti tietoa ympäristöönsä radioteitse.

Lähetyksistä voidaan nähdä esimerkiksi:

- lentotunnus
- sijainti
- nopeus
- korkeus
- lentosuunta

Palveluita:

```text
Flightradar24
ADS-B Exchange
```

Harjoituksen tärkein havainto oli, että merkittävä määrä tiedustelutietoa voidaan kerätä täysin passiivisesti ilman mitään yhteyttä kohteeseen.

### Huom!


- Radioaaltoja voidaan tiedustella ilman yhteyttä kohteeseen.

- ADS-B-lähetykset eivät yleensä ole salattuja.

- Taajuus vaikuttaa kantamaan, läpäisykykyyn ja siirtokapasiteettiin.


---

## 2. Nuuh (H2)

### Verkkoyhteyden perustarkastukset

Ennen liikenteen analysointia täytyy selvittää mitä verkkoliitäntöjä käytössä on sekä miten liikenne reitittyy.

Verkkoliitännät:

```bash
ip a
```

Reititystaulu:

```bash
ip route
```

Yhteyden testaus:

```bash
ping 8.8.8.8 (Googlen DNS)
```

DNS-kyselyn tarkastelu:

```bash
nslookup yle.fi
```

```bash
dig yle.fi
```

### DNS, TCP ja TLS käytännössä

Verkkoliikenteen tutkimisessa tärkeä havainto oli yhteyden muodostumisen ketju:

```text
DNS → TCP → TLS → HTTPS
```

DNS selvittää palvelimen osoitteen.

TCP muodostaa yhteyden:

```text
SYN
SYN/ACK
ACK
```

TLS suojaa varsinaisen liikenteen.

Wiresharkissa havaittiin myös, että DNS-kyselyihin vastasi paikallinen OPNsense-palomuuri, joka välitti kyselyt edelleen Quad9-palvelulle.

### Wireshark

Vaikka paketteja voidaan tutkia yksitellen, yleensä kannattaa aloittaa kokonaiskuvan muodostamisesta.

Hyödyllisiä suodattimia:

```text
dns
tcp
udp
tls
icmp
arp
```

Tärkeimmät näkymät:

```text
Statistics → Protocol Hierarchy

Statistics → Endpoints

Statistics → Conversations
```

Yhteyden tarkempi tutkiminen:

```text
Follow TCP Stream
```

Paketti kannattaa käydä läpi kerros kerrokselta:

```text
Ethernet
IPv4
TCP/UDP
DNS/HTTP/TLS
```

### Huom!


- HTTPS salaa sisällön, DNS ei välttämättä.

- DNS-kyselyistä voidaan päätellä käytetty palvelu.

- TCP-yhteys muodostuu SYN → SYN/ACK → ACK.


---

## 3. Aaltoja harjaamassa (H3)

### Signaalien automaattinen tunnistus rtl_433:lla

rtl_433 tunnistaa automaattisesti suuren määrän 433 MHz alueella toimivia laitteita, kuten sääasemia, antureita ja kaukosäätimiä.

Näytetiedoston lataaminen:

```bash
wget https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/samples/Converted_433.92M_2000k.cs8
```

Analysointi:

```bash
rtl_433 -r Converted_433.92M_2000k.cs8
```

Harjoituksessa tunnistui esimerkiksi:

```text
KlikAanKlikUit
Proove
Nexa
```

Tärkeä havainto oli, että ohjelma pystyi tunnistamaan laitteen sekä tulkitsemaan lähetetyn komennon automaattisesti.

### Tuntemattoman signaalin analysointi

Toisessa tehtävässä analysoitiin tuntematonta signaalia.

Näyte ladattiin:

```bash
wget https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/samples/Recorded-HackRF-20250411_183354-433_92MHz-2MSps-2MHz.complex16s
```

Tämän jälkeen tiedosto nimettiin uudelleen rtl_433:n ymmärtämään muotoon:

```bash
mv Recorded-HackRF-20250411_183354-433_92MHz-2MSps-2MHz.complex16s tehtavaD_433.92M_2000k.cs8
```

ja analysoitiin:

```bash
rtl_433 -r tehtavaD_433.92M_2000k.cs8
```

Harjoituksessa havaittiin, että sama OFF-komento toistui useita kertoja peräkkäin. Lisäksi SHA256-tarkistus osoitti joidenkin näytteiden olevan identtisiä.

### Universal Radio Hacker

Kun automaattinen tunnistus ei riitä, signaalia voidaan purkaa käsin.

Koska työkalu on jo asennettu käynnistys tapahtuu suoraan terminaalin kautta:

```bash
urh
```

Työnkulku:

1. Avaa tallenne
2. Etsi lähetyspurske
3. Valitse modulaatio
4. Mittaa bittiaika
5. Tutki bittivirtaa

Kurssilla vastaan tulleita modulaatioita:

```text
ASK (Amplitude Shift Keying)
```

Tieto välitetään muuttamalla signaalin voimakkuutta.

```text
OOK (On-Off Keying)
```

ASK:n yksinkertainen muoto, jossa signaali on joko päällä tai pois.

```text
FSK (Frequency Shift Keying)
```

Tieto välitetään vaihtamalla taajuutta.

```text
PSK (Phase Shift Keying)
```

Tieto koodataan muuttamalla radioaallon vaihetta.

Omassa analyysissä ASK/OOK vaikutti oikealta vaihtoehdolta, koska signaalin rakenne oli selkein ja bittijonot muodostuivat järkevään muotoon.

### Huom!


- rtl_433 = automaattinen tunnistus

- URH = manuaalinen analyysi

- ASK/OOK on yleinen 433 MHz laitteissa

- Sama viesti lähetetään usein useita kertoja peräkkäin virheiden vähentämiseksi


---

## 4. NFC ja RFID (H4)

### RFID-tuotteet käytännössä

RFID- ja NFC-teknologiaa löytyy yllättävän monesta arjen laitteesta.

Esimerkkejä:

- lähimaksukortit
- kulkulätkät
- NFC-puhelimet
- HSL-kortit
- passit
- iLOQ-avaimet

Harjoituksen perusteella eri tuotteiden suojaustaso vaihtelee merkittävästi.

Työpaikan kulkulätkä oli helposti luettavissa NFC Toolsilla ja vastaavan tunnisteen kloonaaminen onnistui Flipper Zerolla. Sen sijaan iLOQ-avaimesta ei saatu käyttökelpoista tietoa tavallisilla työkaluilla.

### APDU-komennot

APDU (Application Protocol Data Unit) määrittelee kuinka älykortti ja lukija keskustelevat keskenään.

Yleinen rakenne:

```text
CLA
INS
P1
P2
Lc
Data
Le
```

Kortin vastaus sisältää yleensä:

```text
SW1
SW2
```

Yleinen onnistumiskoodi:

```text
90 00
```

APDU:ita käytetään mm.

- maksukorteissa
- SIM-korteissa
- kulunvalvonnassa
- FIDO2-laitteissa

### RFID-järjestelmien heikkoudet

Mielenkiintoinen havainto oli RFID-kortteihin löydetty takaovi, jonka avulla kortteja voitiin kloonata ilman varsinaisen suojauksen murtamista.

Tärkeä oppi:

```text
Turvallisuus ei riipu vain käyttäjästä.

Valmistajan ratkaisu voi tehdä muuten turvallisesta järjestelmästä haavoittuvan.
```

### Huom!


- RFID ≠ automaattisesti turvallinen

- NFC toimii 13,56 MHz taajuudella

- APDU määrittelee lukijan ja kortin välisen viestinnän

- Kaikki RFID-toteutukset eivät ole yhtä turvallisia

### FIDO2-avaimen tutkiminen

FIDO2-avaimet mahdollistavat vahvan tunnistautumisen ilman perinteisiä salasanoja. Linkistä https://github.com/vicondoa/d2b/blob/main/docs/how-to/use-usb-security-key.md sai hyvää lisätietoa asiasta.

Työkalujen asennus:

```bash
sudo apt install fido2-tools
```

Tarkista versionumero ja käytettävissä olevat valitsimet:

```bash
fido2-token -V
fido2-token -h
```

Liitä FIDO2-avain virtuaalikoneeseen USB passthrough -toiminnolla ja listaa havaitut laitteet:

```bash
fido2-token -L
```

Komento palauttaa laitteen polun, esimerkiksi:

```text
/dev/hidraw0
```

Avaimen tarkempien tietojen lukeminen:

```bash
fido2-token -I /dev/hidraw0
```

Tulosteesta voidaan nähdä esimerkiksi:

- avaimen tukemat algoritmit
- käytettävät yhteystyypit (USB, NFC jne.)
- valmistajan yksilöllinen AAGUID-tunniste
- protokollaversiot


# 5. Labratakki (H5)

### Kali ja Mininet

Harjoituksissa käytettiin Kali Linuxia hyökkääjän työasemana sekä Mininetiä verkkoympäristön simulointiin.

Mininetiin muodostettiin yhteys:

```bash
ssh -X mininet@192.168.56.101
```

X11-välitys mahdollisti Mininetin xterm-ikkunoiden avaamisen Kalin työpöydälle.

Verkkotopologian käynnistys:

```bash
ryu-manager ryu.app.simple_switch_13
```

```bash
sudo mn --topo single,3 --mac --switch ovsk --controller remote
```

Yhteyksien tarkistus:

```bash
pingall
```

ARP-taulun tarkistus:

```bash
arp -n
```

### ARP Spoofing

ARP:n tehtävä on selvittää mikä MAC-osoite kuuluu IP-osoitteelle.

ARP:n ongelma on se, ettei se varmista vastausten aitoutta. Tämän vuoksi hyökkääjä voi lähettää väärennettyjä ARP-vastauksia ja saada liikenteen kulkemaan oman koneensa kautta.

IP-forwardointi:

```bash
sysctl -w net.ipv4.ip_forward=1
```

Liikenteen tallennus:

```bash
tcpdump -i h3-eth0 -w arp-p.pcap
```

ARP-myrkytys:

```bash
python3 arp_poison.py
```

Keskeinen havainto oli, että ARP Spoofing itsessään onnistui hyvin, mutta SSH havaitsi muuttuneen host keyn ja varoitti mahdollisesta välimieshyökkäyksestä.

Tunnetun avaimen poisto:

```bash
ssh-keygen -R h2
```

### ICMP Spoofing

Topologia:

```bash
sudo python hub_topo.py
```

Kuuntelu:

```bash
python sniff_icmp.py
```

Ping:

```bash
ping 10.0.0.1
```

Väärennös:

```bash
python spoof_icmp.py
```

Hyökkäyksen jälkeen liikenteessä näkyi ylimääräisiä ICMP Echo Reply -paketteja. Käyttäjän näkökulmasta ping näytti kuitenkin normaalilta.

Keskeinen oppi:

```text
ICMP ei varmista paketin alkuperää.
```

### TCP Session Hijacking

Palvelin:

```bash
python tcp_server.py
```

Asiakas:

```bash
python tcp_client.py
```

Kuuntelu:

```bash
python sniff_tcp_session.py
```

Hyökkäys:

```bash
python tcp_hijack.py
```

Hyökkäys osoittautui huomattavasti vaikeammaksi kuin ICMP-spoofaus, koska ensin täytyi kerätä tietoa aktiivisesta yhteydestä.

Wiresharkissa hyökkäyksen jälkeen näkyi:

```text
RST, ACK
```

mikä viittasi siihen, että yhteys häiriintyi hyökkäyksen seurauksena.

### TCP SYN Flood

Topologia:

```bash
sudo python tree_topology.py
```

Normaali TCP-kättely:

```text
SYN
SYN/ACK
ACK
```

SYN Floodissa hyökkääjä jättää viimeisen ACK:n lähettämättä. Palvelin jää odottamaan yhteyden valmistumista ja kuluttaa resurssejaan turhaan.

### Huom!


- ARP Spoofing = välimieshyökkäys

- SSH host key suojaa MITM-hyökkäyksiltä

- ICMP-paketteja voidaan väärentää

- TCP Session Hijacking vaatii yhteyden seuraamista

- SYN Flood kuluttaa kohteen resursseja ilman varsinaista murtoa


---

# 6. WiFiChallenge Lab (H6)

### WLAN-tiedustelu

Verkkorajapinnat:

```bash
iw dev
```

Tukiasemien skannaus:

```bash
airodump-ng wlan70
```

Skannauksella saatiin selville:

- BSSID
- kanava
- ESSID
- asiakaslaitteet

Pitkäaikainen kuuntelu paljasti myös asiakkaiden lähettämiä probe-pyyntöjä.

### Piilotettu verkko ei oikeasti ole piilossa

Kaappauksen tallennus:

```bash
sudo airodump-ng --write capture wlan70
```

Asiakkaan hakeman verkon etsiminen:

```bash
grep "78:C1:A7:BF:72:46" capture-01.csv
```

Piilotetun verkon ESSID selvitettiin rakentamalla oma sanalista:

```bash
awk 'length($0)==4 {print "wifi-"$0}' rockyou.txt > wifi4.txt
```

Bruteforce:

```bash
sudo mdk4 wlan70 p \
-t F0:9F:C2:6A:88:26 \
-f wifi4.txt
```

Verkon nimeksi paljastui:

```text
wifi-free
```

Keskeinen oppi:

```text
Piilotettu SSID ei ole tietoturvaominaisuus.
```

### Verkkoon liittyminen ja tiedustelu

Verkkoon liittyminen:

```bash
sudo iw dev wlan0 connect wifi-free
```

IP-osoite:

```bash
sudo dhclient wlan0
```

Reitit:

```bash
ip route
```

Palveluiden kartoitus:

```bash
nmap -sV 192.168.16.1
```

Hallintasivu löytyi selaimella ja oletustunnukset:

```text
admin / admin
```

toimivat edelleen.

### WEP-verkon murtaminen

Liikenteen kerääminen:

```bash
sudo besside-ng -c 3 -b F0:9F:C2:71:22:11 wlan70 -v
```

WEP-avaimen palautus:

```bash
sudo aircrack-ng wep.cap
```

Tuloksena saatiin:

```text
11:BB:33:CD:55
```

Muutettuna muotoon:

```text
d:0:11BB33CD55
```

Verkkoon liittyminen:

```bash
sudo iw dev wlan0 connect wifi-old key d:0:11BB33CD55
```

Keskeinen havainto oli, että vanha WEP on käytännössä murrettu teknologia.

### WPA2, PMKID ja handshake

Kohdennettu kaappaus:

```bash
sudo airodump-ng -c 6 \
--bssid F0:9F:C2:71:22:12 \
-w mobile wlan70
```

Sanalistahyökkäys:

```bash
sudo aircrack-ng \
-w /root/rockyou-top100000.txt \
-b F0:9F:C2:71:22:12 \
mobile-01.cap
```

Harjoituksessa löydettiin:

```text
PMKID
WPA2 Handshake
```

ja lopulta salasana:

```text
starwars1
```

Tärkein havainto:

```text
WPA2 ei varsinaisesti murtunut.

Heikko salasana löytyi sanalistasta.
```

### Huom!

- Monitor mode mahdollistaa passiivisen tiedustelun.

- Piilotettu SSID ei suojaa verkkoa.

- WPA2:n turvallisuus riippuu paljon salasanasta.

- PMKID ja handshake mahdollistavat offline-hyökkäykset.

### Monitorointitila ja WLAN-verkkojen tiedustelu

WLAN-verkon tutkiminen alkaa yleensä monitorointitilan käyttöönotolla. Monitor mode eroaa normaalista verkkoyhteydestä siten, että verkkokortti ei liity mihinkään verkkoon, vaan kuuntelee kaikkea radioliikennettä valitulla kanavalla. Tämä mahdollistaa tukiasemien, asiakaslaitteiden ja hallintakehysten tarkastelun ilman yhteyttä verkkoon.

Monitorointitilan aktivointi:

```bash
sudo airmon-ng start wlan0
```

Komento luo kuuntelua varten uuden rajapinnan:

```text
wlan0mon
```

#### Passiivinen tiedustelu

Ensimmäinen vaihe on ympäristön kartoitus. Tavoitteena on selvittää lähialueen tukiasemat, käytetyt kanavat, salausmenetelmät sekä laitevalmistajat.

2,4 GHz verkkojen skannaus:

```bash
airodump-ng wlan0mon -w scan --manufacturer
```

Kaikkia verkkoja ei välttämättä löydy oletusskannauksella. Osa verkoista toimii 5 GHz taajuusalueella.

5 GHz verkkojen etsintä:

```bash
airodump-ng --band a wlan0mon
```

#### Kohdennettu kaappaus

Kun kiinnostava tukiasema on tunnistettu, kuuntelu voidaan rajata yhteen verkkoon. Tämä vähentää ylimääräistä liikennettä ja helpottaa myöhempää analysointia.

Esimerkki yhden tukiaseman liikenteen tallentamisesta:

```bash
airodump-ng -c 4 --bssid AA:BB:CC:DD:EE:FF -w capture wlan0mon
```

Missä:

```text
-c 4       = kuunneltava kanava
--bssid    = kohdetukiaseman MAC-osoite
-w capture = kaappaustiedoston nimi
```

Kaappauksesta voidaan tunnistaa esimerkiksi:

- BSSID (tukiaseman MAC-osoite)
- ESSID (verkon nimi)
- asiakkaat (Stations)
- Probe Request -pyynnöt
- WPA Handshake
- PMKID-tiedot

Tärkein havainto oli, että passiivinen kuuntelu paljastaa huomattavan paljon tietoa langattomasta verkosta ilman että hyökkääjän tarvitsee liittyä verkkoon lainkaan.

## a) Analyysi - MQTT-liikenteen analysointi Wiresharkilla

Tässä tehtävässä analysoitiin MQTT-protokollan liikennettä Wiresharkilla. Testiliikenne tuotettiin Mosquitto MQTT -brokerin avulla käyttämällä **mosquitto_pub**- ja **mosquitto_sub** -ohjelmia.

Pub:

```bash
mosquitto_pub -h test.mosquitto.org -t testi -m "heipparallaa"
```

Sub:

```bash
mosquitto_sub -h test.mosquitto.org -t testi
```

Wiresharkissa havaittiin ensin DNS-kysely brokerille test.mosquitto.org, jonka jälkeen muodostettiin TCP-yhteys porttiin **1883**.

Yhteyden muodostamisen jälkeen MQTT-protokollassa näkyivät viestit:

```text
CONNECT
CONNACK
PUBLISH
```

Viesti lähetettiin **testi**-topiciin.

Pakettien tarkastelu osoitti, että viestin sisältö kulki selväkielisenä MQTT-yhteydessä. Viesti näkyi paketissa suoraan heksadesimaalisena datana ilman minkäänlaisia salauksia:

```text
68656970706172616c6c6161
```

mikä vastaa ASCII-muodossa merkkijonoa:

```text
heipparallaa
```

<p align="center">
<img width="1127" height="56" alt="image" src="https://github.com/user-attachments/assets/46e2df55-ca40-4430-9e63-5870bcbf0ca4" />
<img width="1329" height="709" alt="image" src="https://github.com/user-attachments/assets/01adafa9-4053-476a-912f-60718e4b1e59" />
  <br>
  <em>Komento ja kaappaus</em>
</p>

Tämä analyysi osoitti, että ilman TLS-salausta MQTT-liikennettä voidaan tarkastella helposti verkkokaappauksesta. Tämä on erityisen tärkeää IoT-järjestelmissä, joissa MQTT on yleisesti käytetty viestinvälitysprotokolla (HiveMQ, s.a)

## Lähteet

- HiveMQ s.a. MQTT essentials. Luettavissa: https://www.hivemq.com/mqtt/. Luettu: 6.12.2026.
