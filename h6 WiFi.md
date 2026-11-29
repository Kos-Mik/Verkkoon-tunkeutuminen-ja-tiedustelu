# h5 WiFi

### Ympäristö

- **Isäntäkäyttöjärjestelmä:** Windows 11
- **Virtualisointialusta:** Oracle VirtualBox 7.2.16
- **Hyökkäys- ja analyysityöasema:** Kali Linux 2026.3
- **Verkon emulointialusta:** WiFiChallenge Lab v2.5.1
- **WiFiChallenge Lab v2.5.1 käyttöjärjestelmä:** Debian (64-bit)
- **Selain:** Firefox 153.4.0esr (64-bit)

## a) Tehtävät

### -------------------------------------- Introduction --------------------------------------

Aloitetaan lineaarisesti WiFiChallenge Labin **Introduction**-osion lämmittelykierroksella:

#### 00. What is the content of the file /root/flag.txt on the VM?

Tarkastetaan, että kyseinen tiedosto on oikeasti olemassa:
```bash
ls -ld /root/flag.txt
```
Katsotaan tiedoston sisältö:
```bash
cat /root/flag.txt
```

**flag{2162ae75cdefc5f731dfed4efa8b92743d1fb556}**

<p align="center">
<img width="738" height="111" alt="image" src="https://github.com/user-attachments/assets/a8b0da61-8cbd-4d99-abd6-7deb36c1486f" />
  <br>
  <em>Lippu</em>
</p>


Seuraavaksi voidaan jatkaa **Recon**-osion tehtäviä.

### -------------------------------------- Recon --------------------------------------

#### 01. What is the channel that the wifi-global Access Point is currently using?

Aluksi katsotaan käytettävissä olevat verkkorajapinnat:
```bash
iw dev
```

<p align="center">
<img width="728" height="167" alt="image" src="https://github.com/user-attachments/assets/c2e2e332-7b2a-47d2-ba1d-aff3b3d3aeda" />
  <br>
  <em>Ainoa verkkorajapinta, jossa oli toimintaa</em>
</p>

64 ei kuitenkaan ole oikea vastaus,  tehtävässä kysyttiin tukiaseman eikä monitori-rajapinnan kanavaa. 

Käytetään siis **airodump**-työkalua kuuntelemaan langatonta liikennettä ja listaamaan ympäristön tukiasemat ja niiden ominaisuudet:

```bash
airodump-ng wlan70
```


<p align="center">
<img width="886" height="531" alt="image" src="https://github.com/user-attachments/assets/ac003268-d081-46ba-a8b3-2a8b41105a62" />
  <br>
  <em>Kanava</em>
</p>

Oikea kanava oli siis **44**.



#### 02. What is the MAC of the wifi-IT client?

Edellisessä tehtävässä näkyvä **F0:9F:C2:1A:CA:25** ei ollut oikea vastaus,  airodump-ng jakaa näkymän kahteen osaan: **yläosa** on tukiasemat ja **alaosa** asiakaslaite (clients/stations).
Samaa komentoa käyttäen kuin aiemmassakin tehtävässä, annoin airodumpin pyöriä tällä kertaa kauemmin:


<p align="center">
<img width="822" height="559" alt="image" src="https://github.com/user-attachments/assets/44474db1-329f-4511-9036-06c6d6cb7ac5" />
  <br>
  <em>MAC</em>
</p>

Oikea MAC oli siis **10:F9:6F:AC:53:52**


#### 03. What is the probe of 78:C1:A7:BF:72:46?

Tässä tehtävässä annoin taas airodumpin pyöriä pidempään. Airodump-ng pitää muistissaan vain viime aikoina havaittuja asemia, joten jotkut vilahtivat taulukossa melko nopeasti ja katosivat sen jälkeen. Onnekkaan sattuman kautta löysin 78:C1:A7:BF:72:46 lähettämän probe-pyynnön ensimmäisellä kerralla:



<p align="center">
<img width="885" height="145" alt="image" src="https://github.com/user-attachments/assets/b99d9b69-73d9-48e7-9952-90af923a0b58" />
  <br>
  <em>Probe</em>
</p>


Oikea vastaus: **wifi-offices**

Tarvittaessa osoitetta oltaisiin voitu myös etsiä tallentamalla ensin kaappauksen tiedostoon: 

```bash
sudo airodump-ng --write capture wlan70
```

Tämä luo erilaisia capture-nimisiä tiedostoja, kuten esim. **capture-01.csv**, **capture-01.cap** yms.
Näistä voi etsiä MAC-osoitteen, jos olisi sattunut menemään liveseurannassa ohi:

```bash
grep "78:C1:A7:BF:72:46" capture-01.csv
```

<p align="center">
<img width="1052" height="44" alt="image" src="https://github.com/user-attachments/assets/5c27f3ee-3c54-4dd6-8843-24e7b6cf3f96" />
  <br>
  <em>Probe löytyy näinkin</em>
</p>


#### 04. What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88:26)?

Tällä kertaa tulikin hieman hankalampi tapaus, joten oli pakko käyttää vihjeitä: 

<details>
<summary><b>Katso vihjeet</b></summary>

<br>

```bash
There are no clients. Brute force!
```
```bash
Bruteforce the ESSID using rockyou.txt with some modification
```
```bash
mdk4
```
</details>

Aiempien tehtävien airodumpista näkee, että kyseisen MAC-osoitteen omaava ESSID on 9 merkin pituinen.

<p align="center">
<img width="812" height="322" alt="image" src="https://github.com/user-attachments/assets/1647ead8-d939-4619-8470-d1d09f570046" />
  <br>
  <em>9 merkin pituinen ESSID</em>
</p>

Vihjeen perusteella ladataan siis **rockyou.txt**-tiedosto:

```bash
wget https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt
```

Huomasin myös, että iso osa ESSID:stä alkaa wifi-alkuisesti. Muutin siis rockyou.txt-tiedostoa niin, että jokaisen sanan eteen tulee wifi-alkuliite. Koska  rockyoussa on yhteensä tällä hetkellä **14344391** sanaa, on järkevää trimmata sanojen määrää alkuliitemuunnoksen jälkeen vielä niin, että merkkejä on yhteensä 9 (eli **wifi-** + **4** merkkiä).

```bash
sed 's/^/wifi-/' rockyou.txt > wifi-rockyou.txt
```
```bash
awk 'length($0)==4 {print "wifi-"$0}' rockyou.txt > wifi4.txt
```

Nyt saatiin sanojen määrää karsittua 17899 kappaleeseen.

Tämän jälkeen käytetään **mdk4**-työkalua yhdessä uuden wifi4.txt-sanalistan kanssa:

```bash
sudo mdk4 wlan70 p \
  -t F0:9F:C2:6A:88:26 \
  -f wifi4.txt
```

- **p** valitsee ns. SSID Probing and Bruteforcing -tilan, jossa ei pyritä murtamaan salasanaa vaan selvittämään piilotetun tukiaseman nimi.
- **-t** lähettää probe-pyynnöt halutulle tukiasemalle (eli tässä tapauksessa tukiasemalle jonka MAC on F0:9F:C2:6A:88:26).
- **-f** lukee sanalistat tiedostosta (Arch Linux, s.a)

<p align="center">
<img width="574" height="234" alt="image" src="https://github.com/user-attachments/assets/72f90938-6bab-4250-9520-6a5df994e66c" />
  <br>
  <em>Ei ole wifi-love eikä wifi-butt, mutta...</em>
</p>

Oikea vastaus on siis **wifi-free**. Sinänsä melko johdonmukaista, kun kyseessä oli myös avoin verkko. Tosin **wifi-butt** on sellainen SSID, jonka voisin ottaa itselleni talteen tulevaisuutta varten...

### -------------------------------------- OPN --------------------------------------

#### 05. What is the flag in the hidden AP router behind default credentials?

Eli jatketaan pidemmälle vielä mitä edellisessä tehtävässä oltiin jo löydetty. Tarkistetaan alkuun WLAN-rajapinnat komennolla ```iw dev```:

```bash
phy#70
	Interface wlan70
		ifindex 77
		wdev 0x4600000001
		addr 02:00:00:00:46:00
		type monitor
		channel 64 (5320 MHz), width: 20 MHz (no HT), center1: 5320 MHz
		txpower 20.00 dBm
phy#5
	Interface wlan5
		ifindex 12
		wdev 0x500000001
		addr 02:00:00:00:05:00
		type managed
		txpower 0.00 dBm
phy#4
	Interface wlan4
		ifindex 11
		wdev 0x400000001
		addr 02:00:00:00:04:00
		type managed
		txpower 0.00 dBm
phy#3
	Interface wlan3
		ifindex 10
		wdev 0x300000001
		addr 02:00:00:00:03:00
		type managed
		txpower 0.00 dBm
phy#2
	Interface wlan2
		ifindex 9
		wdev 0x200000001
		addr 02:00:00:00:02:00
		type managed
		txpower 0.00 dBm
phy#1
	Interface wlan1
		ifindex 8
		wdev 0x100000001
		addr 02:00:00:00:01:00
		type managed
		txpower 0.00 dBm
phy#0
	Interface wlan0
		ifindex 7
		wdev 0x1
		addr 02:00:00:00:00:00
		type managed
		txpower 0.00 dBm
```

Koska wlan70 on **monitor**-tilainen rajapinta, on löydettävä verkkoon liittymiseen tarvittava **managed**-tilainen rajapinta. Kaikki managed-rajapinnat näyttivät samanlaisilta, joten päätin aloittaa lineaarisessa järjestyksessä eli ensin **wlan0**-rajapinnasta, sillä se on tavallisesti ensisijainen WLAN-rajapinta Linux-järjestelmissä. Otetaan verkkokortti käyttöön, jotta sillä voidaan skannata ja muodostaa yhteyksiä:

```bash
sudo ip link set wlan0 up
```

Meillä on edellisestä tehtävästä tiedossa halutun tukiaseman MAC-osoite, joten suoritetaan WLAN-skannaus, josta etsitään BSSID F0:9F:C2:6A:88:26 ja näytetään kyseisen tukiaseman tiedot sekä niitä ympäröivät rivit tarkempaa analysointia varten:

```bash
sudo iw dev wlan0 scan | grep -i -A30 -B10 "f0:9f:c2:6a:88:26"
```

<p align="center">
<img width="612" height="190" alt="image" src="https://github.com/user-attachments/assets/93951e2a-1b14-4eac-8572-45fba84d2dbb" />
  <br>
  <em>Tuttu MAC</em>
</p>

Eli skannaus vahvisti, että kyseessä oli sama piilotettu tukiasema kuin aiemmin. Koska edellisessä tehtävässä oltiin selvitetty ESSID (wifi-free), muodostetaan yhteys, haetaan IP-osoite DHCP:llä ja tarkistetaan, että osoite on saatu:

```bash
sudo iw dev wlan0 connect wifi-free
```

```bash
sudo dhclient wlan0
```

```bash
ip addr show wlan0
```

<p align="center">
<img width="883" height="150" alt="image" src="https://github.com/user-attachments/assets/4cf94209-af2a-4531-a987-c3a2dc3b8915" />
  <br>
  <em>Yhteys muodostettu!</em>
</p>

DHCP-palvelin oli myöntänyt osoitteen ja verkkoyhteys oli muodostunut onnistuneesti. Tarkistetaan vielä reititystiedot komennolla ```ip route``` ja tulosteesta näkyi, että WLAN-rajapinta on nyt liitetty verkkoon (**192.168.16.0/24 dev wlan0 proto kernel scope link src 192.168.16.61**) eli myös tukiasema on samassa aliverkossa. Kokeilin pingata default gateway -osoitteeseen, joka tässä tapauksessa oli 192.168.16.1 (default gateway käyttää usein aliverkon ensimmäistä osoitetta (.1), joten kyseinen osoite oli siksi luonnollinen tarkistuskohde). Kaikki pingaukset saivat vastauksen. 

Kartoitetaan vielä varmuuden vuoksi tukiaseman palvelut porttiskannauksella:

```bash
nmap -sV 192.168.16.1
```
<p align="center">
<img width="675" height="214" alt="image" src="https://github.com/user-attachments/assets/fe50c19e-bb69-4411-9ce7-b4453037988c" />
  <br>
  <em>Porttiskannauksen tulos</em>
</p>

HTTP- ja HTTPS-palveluiden perusteella voitiin päätellä, että tukiasemassa on selainpohjainen hallintaliittymä, joten kokeillaan selaimella mennä osoitteeseen https://192.168.16.1

<p align="center">
<img width="721" height="758" alt="image" src="https://github.com/user-attachments/assets/e0b17041-5b5d-412e-a92f-553446217cf7" />
  <br>
  <em>Hallintaliittymä - löydetty'd!</em>
</p>

Yritin alkuun muutamaa ilmiselvää käyttäjänimi + salasana -yhdistelmää, kuten **username** + **password**, mutta nämä eivät olleet oikeita. Lopulta ihan perus **admin** + **admin** päästi sisälle ja lippu löytyi.

<p align="center">
<img width="557" height="405" alt="image" src="https://github.com/user-attachments/assets/75bf42d3-c2f4-47c8-b1fd-84c5fc5e9693" />
  <br>
  <em>Lippu - löydetty'd!</em>
</p>


### -------------------------------------- Legacy --------------------------------------

#### 07. What is the flag on the wifi-old AP website?

Aloitetaan tehtävä taas käyttämällä airodumpia wlan70-rajapinnassa:

```bash
sudo airodump-ng wlan70
```

<p align="center">
<img width="877" height="488" alt="image" src="https://github.com/user-attachments/assets/b604998d-ea32-4a44-97d7-f39eb738feca" />
  <br>
  <em>WEP, heh.</em>
</p>

Tehdään tässä samalla tavalla kuin Larin luentomateriaalissa eli generoidaan **besside-ng**-työkalulla alkuun liikennettä ja annetaan tämän pyöriä hetken aikaa:

```bash
sudo besside-ng -c 3 -b F0:9F:C2:71:22:11 wlan70 -v
```
**-c 3**, koska wifi-old käyttää 3-kanavaa, kuten airodumpin tulosteessa näkyi.

Käynnistetään tämän jälkeen **aircrack-ng**-työkalu, joka analysoi kaapatut WEP-paketit ja niissä esiintyvät IV-arvot (Initialization Vectors).

```bash
sudo aircrack-ng wep.cap
```

<p align="center">
<img width="724" height="327" alt="image" src="https://github.com/user-attachments/assets/91a2d6de-6718-4fc8-ad6d-15a9f24fc648" />
  <br>
  <em>Avain - löydetty'd</em>
</p>

Aircrack-ng palautti WEP-avaimen muodossa 11:BB:33:CD:55. Yhteyttä muodostettaessa iw-komennon virheilmoituksesta havaittiin, että avain tulee syöttää 10-merkkisenä heksadesimaalijonona muodossa **d:index:data**. Tämän perusteella kaksoispisteet poistettiin, jolloin avaimesta muodostui **11BB33CD55** ja avaimen lopullinen muoto oli **d:0:11BB33CD55**. Koska aircrack-ng ei ilmoittanut käytössä olevaa avainindeksiä, käytettiin yleisintä WEP-verkkojen oletusindeksiä 0, mikä osoittautui toimivaksi ratkaisuksi. Muussa tapauksessa oltaisiin jouduttu kokeilemaan indeksejä 1, 2 tai 3, jos 0 ei olisi ollut oikea. 

Tässä kohtaa huomasin, että wlan0 on edelleen edellisen tehtävän jäljiltä yhteydessä wifi-free -verkkoon, joten katkaistaan yhteys ja tarkistetaan sen tila:

```bash
sudo iw dev wlan0 disconnect
```

```bash
iw dev wlan0 link
```

**Not connected**. Vapautetaan vielä vanha DHCP lease:

```bash
sudo dhclient -r wlan0
```

**Killed old client process**. Kokeillaan tämän jälkeen WEP-verkkoa ja tarkistetaan, että yhdistäminen on onnistunut:

```bash
sudo iw dev wlan0 connect wifi-old key d:0:11BB33CD55
```

```bash
iw dev wlan0 link
```

<p align="center">
<img width="403" height="252" alt="image" src="https://github.com/user-attachments/assets/49cd406f-9dfd-4dc3-b24d-dbdc6726f2ab" />
  <br>
  <em>I'm in!</em>
</p>

Haetaan IP-osoite DHCP:llä ja tarkistetaan, että osoite on saatu:

```bash
sudo dhclient wlan0
```

```bash
ip addr show wlan0
```

<p align="center">
<img width="728" height="123" alt="image" src="https://github.com/user-attachments/assets/ba4aa472-127e-44fd-be5f-4811d26b9dee" />
  <br>
  <em>Yhteys muodostettu!</em>
</p>

DHCP-palvelin oli myöntänyt osoitteen ja verkkoyhteys oli muodostunut onnistuneesti. Tarkistetaan vielä reititystiedot komennolla ```ip route``` ja tulosteesta näkyi, että WLAN-rajapinta on nyt liitetty verkkoon (**192.168.1.0/24 dev wlan0 proto kernel scope link src 192.168.1.61**) eli myös tukiasema on samassa aliverkossa. Tuntuu, että olisin tehnyt tämän joskus aiemminkin. Pingattu jälleen oletettuun default gatewayhyn (192.168.1.1) ja se vastasi. Tehdään vielä samaan syssyyn porttiskannaus:

```bash
nmap -sV 192.168.1.1
```

<p align="center">
<img width="708" height="211" alt="image" src="https://github.com/user-attachments/assets/a3bebce2-de60-497e-afe6-5c6e98764164" />
  <br>
  <em>Hyvältä näyttää.</em>
</p>

Eli HTTP- ja HTTPS -palvelut ovat tässäkin olemassa. Mennään siis selaimella default gateway -osoitteeseen, ja lippu löytyikin jo ennen autentikointia.

<p align="center">
<img width="670" height="824" alt="image" src="https://github.com/user-attachments/assets/c3656953-cc59-4cdd-9df6-bc8837901b2f" />
  <br>
  <em>Lippu - löydetty'd</em>
</p>


### -------------------------------------- PSK --------------------------------------

#### 08. What is the wifi-mobile AP password?

Aloitetaan tämäkin tehtävä jälleen käyttämällä airodumpia wlan70-rajapinnassa, mutta otetaan tällä kertaa kaappaustoiminto mukaan:

```bash
sudo airodump-ng --write capture wlan70
```

<p align="center">
<img width="998" height="590" alt="image" src="https://github.com/user-attachments/assets/97c9fd1d-303c-4e2d-88a8-241bd7a5e4b4" />
  <br>
  <em>Kaappaus tallennettu</em>
</p>

Tutkitaan aircrackilla tallennettua kaappausta:

```bash
sudo aircrack-ng capture-01.cap
```

<p align="center">
<img width="717" height="581" alt="image" src="https://github.com/user-attachments/assets/7a32372a-3387-442e-943e-a8c5dac1f7cc" />
  <br>
  <em>Ei kättelyä</em>
</p>

<br>

Ei varsinaisesti muuta uutta tietoa kuin se, että kättelyitä ei ole vielä tehty. WPA2-verkkoon liittymisen yhteydessä asiakas ja tukiasema suorittavat ns. 4-way handshaken, jonka tarkoituksena on muodostaa yhteiset istuntokohtaiset salausavaimet ilman, että salasanaa lähetetään verkon yli. Kättely sisältää kuitenkin riittävästi tietoa salasanaehdokkaiden tarkistamiseen offline-tilassa, minkä vuoksi sen kaappaaminen on WPA2-sanalistahyökkäyksen edellytys (Wi-Fi Professionals, 2019).

Käynnistetään siis kohdennettu kaappaus ainoastaan wifi-mobile -tukiasemasta ja tallennetaan kaikki havaittu liikenne tiedostoon mahdollista WPA-kättelyn talteenottoa varten:

```bash
sudo airodump-ng -c 6 --bssid F0:9F:C2:71:22:12 -w mobile wlan70
```

- **-c 6** lukitsee kuuntelun kanavalle 6, jolla wifi-mobile toimii.
- **--bssid F0:9F:C2:71:22:12** rajaa kaappauksen vain kyseiseen tukiasemaan ja sen asiakkaisiin.
- **-w mobile** tallentaa kaapatut paketit mobile-nimisiin tiedostoihin.

Kohdeverkosta löytyi kaksi aktiivista asiakasta, mutta pakettikaappauksen aikana ei havaittu yhtään uutta WPA2-kättelyä. Tämä viittasi siihen, että asiakkaat olivat jo valmiiksi yhteydessä verkkoon eikä uusia liittymistapahtumia tapahtunut kaappauksen aikana. Alkuperäinen kaappaus ei sisältänyt WPA2-kättelyä, mutta sen avulla saatiin kuitenkin tunnistettua asiakkaiden MAC-osoitteet. Tämän vuoksi liikenne rajattiin kohdistetusti wifi-mobile -verkkoon.

Kesti jonkin aikaa selvittää, miten WPA2-autentikointiprosessissa syntyvä PMKID saatiin tallennettua, sillä kaappaus ei aluksi tuottanut tuloksia. Lopulta laboratorioympäristö käynnistettiin uudelleen ja kohdennettu pakettikaappaus aloitettiin heti tämän jälkeen. Asiakkaiden uudelleenyhdistymisen yhteydessä kaappaukseen tallentui sekä PMKID että WPA2-kättely, joita voitiin hyödyntää myöhemmin wifi-mobile -verkon salasanan murtamisessa aircrackilla.

<p align="center">
<img width="894" height="242" alt="image" src="https://github.com/user-attachments/assets/03ac9a16-f186-4a81-830b-dbdf85c35fa9" />
  <br>
  <em>PMKID löytyi</em>
</p>

Kättelyn hankkimiseksi kokeiltiin myös deauthentication-kehyksiä (**aireplay-ng --deauth**), mutta niiden ei havaittu tuottavan käyttökelpoista tulosta ainakaan tässä harjoitusympäristössä, koska monitorirajapinnan kanava vaihtui ajoittain automaattisesti, mikä vaikeutti liikenteen kaappaamista. Voi tosiaan olla, että tämä tehtävä ei tue deauthia.

Nyt näillä tiedoilla voimme käynnistää aircrackin:

```bash
sudo aircrack-ng -w /root/rockyou-top100000.txt -b F0:9F:C2:71:22:12 mobile-01.cap
```

- **-w /root/rockyou-top100000.txt** = käytettävä sanalista (tässä kohtaa olin katsonut tehtävän vihjeitä, jotta tiesin tämän tiedoston olemassaolosta).
- **-b F0:9F:C2:71:22:12** = wifi-mobile-verkon BSSID
- **mobile-01.cap** = kaappaamani tiedosto, jossa on WPA2-kättely ja PMKID

<p align="center">
<img width="727" height="547" alt="image" src="https://github.com/user-attachments/assets/b3cc9809-2cce-4bde-8f8e-32e233763f84" />
  <br>
  <em>Salasana löytyi</em>
</p>

Aircrack onnistui murtamaan verkon salasanan hyödyntämällä kaapattua WPA2-kättelyä ja PMKID:tä yhdessä sanalistan kanssa. Salasana **starwars1** löytyi nopeasti, koska se sisältyi käytettyyn sanalistaan. Tulos havainnollistaa, ettei WPA2:n turvallisuus riipu pelkästään käytetystä salausprotokollasta, vaan myös salasanan vahvuudesta ja ennustettavuudesta.


## b) Oma oppiminen

Harjoitus oli mielestäni erittäin mielenkiintoinen, koska pääsin ensimmäistä kertaa käytännössä kokeilemaan langattomiin verkkoihin kohdistuvia hyökkäyksiä sen sijaan, että olisin ainoastaan lukenut niistä teoriassa. Erityisesti pidin siitä, että tehtävät etenivät loogisesti ja eri suojausmenetelmiä pääsi tutkimaan käytännön kautta. Ehdottomasti yksi tämän kurssin mielenkiintoisimmista osioista! 

Tiesin kyllä, että piilotettu SSID on lähinnä muodon vuoksi tehty suojaus, jolla on tarkoitus pitää lainkuuliaiset kansalaiset tietämättöminä sellaisen olemassaolosta, mutta harjoituksessa verkon nimi oli mahdollista selvittää melko suoraviivaisesti oikeilla työkaluilla. Eli roistoilta ja muuten vain uteliaita nuuskijoilta se ei suojaa mitenkään.

WEP-tehtävä oli ehkä koko harjoituksen yllättävin osuus. Vaikka tunneilla käytiinkin läpi sitä, että WEP on vanhentunut suojausmenetelmä, ja Lari taisikin näyttää pikaisesti sen murtamisen, niin nyt pääsi itsekin suoraan kokeilemaan, miten helposti avain voidaan lopulta palauttaa riittävän liikennemäärän avulla. Oli myös mielenkiintoista huomata, että ratkaisevaa ei ollut pelkästään käytetty työkalu, vaan se kuinka paljon liikennettä saatiin kerättyä.

WPA2-tehtävä puolestaan auttoi ymmärtämään paremmin, mitä 4-way-kättely ja PMKID käytännössä tarkoittavat. Oli myös yllättävää huomata, kuinka paljon aikaa kului itse ongelman selvittämiseen ja siihen, miksi kättelyä tai PMKID:tä ei aluksi löytynyt. Lopulta ratkaisu löytyi melko yksinkertaisesta asiasta eli laboratorioympäristön uudelleenkäynnistyksestä. Sinänsä harmillista, että tehdyssä tehtävässä en päässyt kokeilemaan deauthentication-kehyksiä. Voi olla, että muissa tehtävissä tämä olisi tullut eteen, mutta itselläni loppui työkiireiden vuoksi aika kesken, etten voinut enää uusia tehtäviä tehdä.

Ehkä kaikkein eniten yllätyin siitä, ettei WPA2:n murtaminen tarkoittanut salauksen varsinaista murtamista. Vaikka verkosta saatiin talteen kättely ja PMKID, hyökkäys onnistui lopulta vain siksi, että salasana oli heikko ja löytyi valmiista sanalistasta. Tämä havainnollisti hyvin sen, että vahvakin suojaus voi menettää merkityksensä, jos käyttäjä valitsee liian helposti arvattavan salasanan.

Harjoitus osoitti myös, että tietoturvatyö on usein paljon muutakin kuin työkalujen suorittamista. Useamman kerran jouduin pysähtymään selvittämään, miksi jokin ei toiminut odotetulla tavalla, tutkimaan virheilmoituksia ja tarkistamaan omia oletuksiani. Juuri nämä tilanteet olivat lopulta niitä, joista opin ehkä kaikkein eniten.

Yleisvaikutelma WiFiChallenge Labeista oli siis erittäin positiivinen. Se tarjosi hyvän yhdistelmän teoriaa ja käytäntöä, ja samalla se konkretisoi hyvin sen, kuinka tärkeää on käyttää ajantasaisia suojausmenetelmiä sekä riittävän vahvoja salasanoja langattomissa verkoissa. Eniten harmittaa se, että töissä on nyt valtava projekti käynnissä ja olen tehnyt pitkiä päiviä, jonka vuoksi aika ei vain riittänyt kaikkien tehtävien tekoon, vaikka kiinnostusta olisikin ollut. Tosin eihän kaikkia tehtäviä ollut edes tarkoituskaan tehtävänannon mukaan tehdä. Aion kuitenkin myöhemmin paremmalla ajalla tehdä lisää tehtäviä ja päivittää tätä sivua myöhemmin, koska todennäköisesti tämä tulee olemaan iso osa CTF-koetta - eli dokumentaation pitää olla kunnossa, koska en mitenkään voi ulkoa muistaa tätä kaikkea.

## c) Muuttuiko suhtautumiseni WLAN-verkkoihin tämän myötä?

Harjoitusten jälkeen suhtautumiseni WLAN-verkkojen turvallisuuteen on muuttunut hieman aiempaa realistisemmaksi. Vaikka tiesin, että WiFissä on omat puutteensa esimerkiksi langalliseen verkkoon verrattuna, pidin kuitenkin langattomia verkkoja suhteellisen turvallisina, kunhan käytössä oli WPA2 tai uudempi suojaus. Näiden harjoitusten jälkeen ymmärrän kuitenkin paremmin, että verkon turvallisuus ei riipu pelkästään käytetystä suojausprotokollasta, vaan myös sen toteutuksesta ja käyttäjien valinnoista.

Suurin muutos omassa ajattelussani liittyy siihen, kuinka paljon tietoa langattomasta verkosta voidaan kerätä ilman, että verkkoon tarvitsee edes liittyä. En ollut aikaisemmin tullut ajatelleeksi, kuinka paljon tietoa pelkästään verkkoliikennettä tarkkailemalla voidaan saada selville. Tietyllä tavalla jopa pelottavaa, miten helppoa se oli.

Harjoitukset myös vahvistivat käsitystäni siitä, että ihmisten tekemät valinnat ovat usein suurempi tietoturvariski kuin itse teknologia. Vaikka käytössä olisi moderni suojausmenetelmä, heikko salasana voi tehdä siitä käytännössä hyödyttömän. Tästä syystä pidän nykyään vahvojen salasanojen merkitystä entistä tärkeämpänä myös langattomissa verkoissa.

Suhtautumiseni ei siis muuttunut siten, että pitäisin WLAN-verkkoja lähtökohtaisesti turvattomina, mutta ymmärrän nyt paremmin niiden vahvuudet, heikkoudet ja sen, kuinka paljon turvallisuus riippuu oikeista asetuksista ja käyttäjien toiminnasta. Pyrin vasta äskettäin hankkiutumaan eroon ylimääräisestä piuhasotkusta kotonani, koska olen asentanut vanhaan Sophos AP55C -tukiasemaan avoimen lähdekoodin OpenWrt-käyttiksen, joka tukee WPA3-salausta. Vaikka olenkin valinnut siihen salasanan, jota ei ole helppo murtaa, enkä muutenkaan mielestäni tee ainakaan kovin typeriä tai ilmiselviä valintoja, niin ehkä näiden tietojen valossa palaan takaisin langalliseen verkkoon - foliohattu kun luonteeltani olen. 

Kokonaisuudessaan tämä kurssin osio oli äärimmäisen mielenkiintoinen ja opettavainen, ja harmittaakin, ettei töiltä jäänyt enemmän aikaa. Tästä on kuitenkin hyvä jatkaa. 

## Lähteet

- Arch Linux s.a. MDK4(2) System Calls Manual. Luettavissa: https://man.archlinux.org/man/extra/mdk4/mdk4.8.en. Luettu: 26.11.2026.
- Wi-Fi Professionals 2019. 4-Way Handshake. Luettavissa: https://www.wifi-professionals.com/2019/01/4-way-handshake. Luettu: 29.11.2026.
- Microsoft Copilot
