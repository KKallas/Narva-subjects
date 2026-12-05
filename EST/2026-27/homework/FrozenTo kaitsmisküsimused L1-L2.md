# FrozenTo meeskond ("Failed Cube"): kaitsmisküsimused, Labor 1 ja 2

**Meeskond:** Daniel Neustus, Toomas Nikolajev, Ella Hiedel, Sergei Varankin (nii on Nutilahenduste L1 README-s). Git autorid: FrozenTo, emizkit-svg, den1k0, AetElla, Sergei Varankin.
**Kaitsmine:** kokku leppimata. L1 ja L2 kõigis kolmes aines korraga.
**Repo:** [RoboticsLesson](FrozenTo/RoboticsLesson/) tag `smart-solutions-lab2` = `1a37c0a`

Kõik kuus tagi on sama commiti peal ja tehtud 04.12.26 kell 19:02. See commit täidab ainult README-de "Git repo ja tag" rea. Pärast tage on veel üks commit (`9e9d8af`, MG400 veebilehe v1.9.4), see ei loe.

**Üldpilt:**
- Labori README-d on peaaegu kõik töölehe koopiad. "KAARDISTA ISE" osad on tühjad. Päris sisu on mujal: `Data-Aq/lab2/`, `Nutilahendused/lab1/sketch_sep12a/`, `MG400 python apps/`.
- Mitu faili on mall, mille tulemuse veerud on tühjad: `refit_test.csv`, `pick_test.csv`, 3D `bom.md`, `pump_control.md`.
- Checklistides on linnukesi asjade eest, mida repos ei ole.
- **Põhiprobleem: tulemusi ei ole kontrollitud.** Mitu numbrit ei klapi omavahel või päris asjaga, ja keegi ei ole seda märganud:
  - klaasihoidik on 30 mm klaasi jaoks, klaas on 24 mm;
  - op-ampi võimendus on 1,34, mitte 1,37;
  - README rõhud ei klapi lahutades;
  - sild vastab "done", kuigi robot ei joonistanud midagi.
- `3d-printing/lab1/PAINDLIKT.md` painde numbrid (5 / 10 / 30 mm) on näited, mitte mõõtmised, ja soovitatud tala (2 mm) ei ole see, mis prinditi (1,5 mm).
- Arenduspäevikud on enamasti puudu või ilma mõõtmisteta. Päevikust peaks näha olema, mida oodati, mida saadi ja kas see klapib.
- Harus `smart-lab2-postoffice` on 14.11 tehtud teine server (`app.py`). Seda ei ole põhiharuga liidetud, ja see ei sobi esitatud püsivaraga.
- Küsi kaitsmisel iga numbri kohta: kuidas te teate, et see on õige? Millega te seda võrdlesite?

Iga küsimuse all on "Mida kuulata": mis on hea vastuse tuum. Küsimused on tehtud nende endi numbrite ja koodi pealt.

---

## 3D printimine L1: kuup, paindlik tükk, pastakahoidik

**Repos on:**
- Kuubid: STL-id, millel silinder ja ava on sama raadiusega (lõtk 0 mm). `cubefinalfinalmaybev3GAP1.3mf` on silinder r 19,9 ava r 20,0 sees (0,1 mm külje kohta). README järgi: "lõtk 0.1mm (parem oleks kui vähemalt 0.2)".
- Paindlik tükk: tala 10 × 1,5 mm, umbes 47 mm pikk. STL, 3MF, f3d.
- Pastakahoidik kahes versioonis: `pastakahoidja2` 108 mm, `pastakahoidja3` 82 mm, õlg 2 mm paks.
- README mõõdud: ava 8,6 / 8,8 mm, kruviavad r 1,5 mm.

**Puudu:**
- 0,2 mm kuupi ei ole prinditud. "Vähemalt 0.2" on oletus.
- Paindliku tüki numbrid: kuni kuhu tuleb tagasi, kust jääb kõveraks, kus murdub.
- Arenduspäevik ja versioonide ajalugu (mis muutus v2 → v3 ja miks).
- Tõend, et hoidik oli robotil ja joonistas tähe. Nutilahenduste L1 CHECKLIST-is on "Paigalda pastakahoidik" märkimata.
- Fotod. `cubes/readme.md` on tühi fail.

**1. 0,1 mm lõtkuga kuup sulas kinni. Kust tuleb number 0,2, kui seda kuupi ei prinditud? Kas teie 0,1 on külje kohta või läbimõõdu kohta?**
Mida kuulata: piir leitakse kahe prindiga: üks sulab kinni, teine pöörleb. Ühe kinni sulanud kuubiga teab ainult, et 0,1 on liiga vähe. Ava tuleb väiksem kui joonisel, sest esimene kiht surutakse laiemaks ja perimeeter on 0,45 mm lai. Sellel numbril seisab terve L2: `layout.md` pesad on 0,2 mm külje kohta ja veebikaamera toru ava Ø16,2 on ainult 0,1 mm.

**2. Hoidik lühenes 108 mm pealt 82 mm peale, õlg jäi 2 mm paksuks. Mitu korda jäigemaks see läks? Mitu mm pastakas üles annab, enne kui MG400 kokkupõrke vea annab?**
Mida kuulata: tala jäikus käib kuubis paksusega ja pöördvõrdeliselt pikkuse kuubiga. Lühem õlg on palju jäigem ja annab vähem järele. Käik peab olema suurem kui Z viga. Liiga jäik hoidik surub lauda ja robot lööb kokkupõrke välja. Õla ots pöörleb, nii et pastakas läheb viltu. Lühikeses 6 mm avas hakkab ta loksuma.

**3. `PAINDLIKT.md` ütleb "5 mm tuli tagasi … 30 mm murdus" ja soovitab 70 × 12 × 2 mm tala, aga te printisite 1,5 mm tala. Kas need numbrid kehtivad teie talale? Kuidas jõudsite reeglini "vähemalt 1 mm, vähem läheb katki"?**
Mida kuulata: kas nad märkasid, et soovitus ja prinditud tala on erinevad, ja kas nad painutasid oma tala ise. Kui mõõtmata, peab seda ütlema. Hea vastus: kus tala murdus (juure juures, sest seal on suurim moment ja nurk), mis suunas oli prinditud (tasapinnas, kiud piki tala) ja mis juhtub PLA-ga pärast sadat tähte (roomab ja väsib).

---

## 3D printimine L2: Gridfinity hoidikud, refit test, kaks kaamerat

**Repos on:**
- `docs/layout.md`: ruutude plaan ja raadiused. Raadiused ja B-2 keskpunkt on õigesti arvutatud.
- Klaasi sisendhoidik: neli pesa **30,6 mm**, 1,5 mm sügavad, sõrmesooned. Fusionis on `glass_width = 30 mm`, `part_clearance = 0,3 mm`. Labori klaas on 24 × 24 mm.
- Kalibreerimiskast 41,2 × 41,2 × 20 mm.
- Veebikaamera talad v2 (118 g, 2 h 28 min) ja v3 (128 g, 3 h 51 min), Ø16,2 ava toru jaoks, `L_front_pos`, C920 hoidiku proov.
- `print_todo.md`: kõik `[ ]`.

**Puudu:**
- `refit_test.csv` on tühi mall.
- `bom.md` on mall.
- Kalibreerimise tabel on tühi: nihe, kauge ruudu viga, Z.
- Nihikuga mõõdud. `layout.md` "mõõdetud" veerg on tühi.
- Atomi, aku, tööjaama, väljundi ja praagi hoidikud. f3z-is on disain "2x2 aku ja atom", aga prinditud faili ei ole.
- XIAO kaamera kinnitus tööriista otsas, selle toide ja tööriista kaal enne ja pärast.
- Kaamera kõrgus ja värisemine.
- README on vana töölehe koopia (kaitsmine 27.10).

**1. `layout.md` ütleb klaas 24 mm ja pesa 24,4 mm. Teie Fusioni mudelis on `glass_width = 30 mm` ja pesa 30,6 mm. Kumb on õige? Kui 24 mm klaas on 30,6 mm pesas, kus on tema keskpunkt, ja mida see teeb iminapa haardega?**
Mida kuulata: klaas loksub pesas 3,3 mm külje kohta, nii et keskpunkt võib olla 3,3 mm igas suunas mööda. Iminapp haarab serva lähedalt, võib lekkida, ja klaas läheb järgmisse pessa viltu. Lõtke on kaks järjest, jalg ruudustikus ja klaas pesas, ja need liituvad. Kaldserv peab olema laiem kui paigutusviga. Tööleht lubas sisendpesale 1–2 mm, mitte 6,6. Mudel on parameetritega tehtud, nii et parandus on üks number. Põhiküsimus: kuidas te kontrollisite, et hoidik sobib? Kas keegi pani klaasi pessa? Number tuleb refit testist, ja see on tühi.

**2. Kalibreerimiskastil ei ole keskpunkti märki ja tabel on tühi. Aga teie veebilehe `config.json`-is on rida 1 X = 401,19, kui valem annab 391,5. Kust see number tuli? Ja miks on teie tarkvaras kasutusel kauged ruudud, kui `layout.md` paneb tööjaama B-2 peale?**
Mida kuulata: nihe = mõõdetud − arvutatud, ja see mõõdetakse ristiga ruudu peal. Kui kauge ruudu viga on üle 1 mm, on telje suund vale, mitte ainult nihe. Robot on täpsem lähemal, 300 mm sees. Dokument ja see, mida robot päriselt teeb, peavad olema samad. Lisaküsimus: miks kast on 41,2 mm, mitte 41,5?

**3. Kaamera tala v3 on sama kujuga, aga 10 g raskem ja 1 h 23 min kauem. Mis muutus? Ava Ø16,2 (Fusionis `socketClearance = 0,2 mm` läbimõõdule) on 16 mm torul 0,1 mm lõtk külje kohta, sama, mis teie kuubis kinni sulas. Kas tala istub torul loksumata ja tuleb pärast äravõtmist samasse kohta tagasi? Mitu pikslit pilt väriseb?**
Mida kuulata: jäikus tuleb kujust (ribid, lai alus), mitte täitest. Kihi suund painde suhtes loeb. Samasse kohta tagasi tulek tuleb kujust, mis lubab ainult ühte asendit, mitte hõõrdumisest. Lisaküsimus: kus on XIAO kinnitus, kust ta toite saab ja mitu grammi tööriist juurde sai?

---

## Andmehõive L1: andur, ja kompressor, mis ise seisma jääb

**Repos on:**
- Püsivara `Nutilahendused/lab1/sketch_sep12a/src/main.cpp`: MPX5700AP, GPIO5, toide koodis 5,06 V, atmosfäär 40 lugemist käivitusel. Üks rida = 12 lugemist × 20 ms keskmiseks + 500 ms ootamist.
- Logid (`Data-Aq/lab2/data/lab1_raw_*`): 983 rida 727 s jooksul, ehk umbes 1,35 Hz. Puhumisel kuni +217 kPa, vaakum kuni −76 kPa.
- Pumba juhtimine `tools/suck_until_pressure.py` arvutis: siht −20 kPa, riba 2 kPa, ajapiir 20 s.
- `.docx` komponendid fotodega.

**Puudu:**
- 100 Hz logija, nõutud CSV veerud, 10 s / 1000 rida. Praegu on logi umbes 70 korda harvem.
- Multimeeter vs ADC võrdlus, müra LSB-des pump sees ja väljas, spekter (notebookis ei ole ühtki väljundit), Falstadi andur → ADC mudel.
- Tehase targa kasti logi ja selle viis numbrit.
- `sensor_choice.md`, `bom.md`, L1 `pump_control.md` (riba, väljas olemise aeg, käivitusi minutis), 10 haaret, USB tõmbamise katse.
- `Data-Aq/lab1/` kaustad on tühjad (ainult `.gitkeep`).
- README rõhud ei klapi: 315 abs − 96 = 219, mitte 230; 29 abs − 96 = −67, mitte −74.

**1. Teie 983 rida võtsid 727 s. Kust teie koodis tuleb 740 ms rea kohta? Mis on kõrgeim sagedus, mida sellest logist näha saab, ja kuhu jääb 19 Hz pump ja 50 Hz võrk?**
Mida kuulata: 12 × 20 ms + 500 ms = 740 ms, ehk 1,35 Hz. Nyquisti piir on umbes 0,67 Hz. Pump ja võrk voldivad alla (aliasing) ja on aeglase triivina, mida ei saa eristada. 12 lugemise keskmine on 240 ms filter. Toores müra 12 mV, keskmistatud 0,57 kPa: suhe on umbes √12, ehk müra on juhuslik. Lisaks: prinditud `ADC=` ja `Voltage=` on eraldi üksikud lugemid, mitte see, mis keskmistati.

**2. Koodis on toide 5,06 V, multimeeter näitab 5,01 V. Teie logis on ADC lugemi ja mV suhe umbes 0,88 mV lugemi kohta, mitte 3,3 / 4096 = 0,806. Millised teie rõhu numbrid sellest muutuvad ja kui palju?**
Mida kuulata: MPX5700AP väljund on toitega võrdeline. 1 % vale toide on 1 % vale rõhk, absoluutses rõhus umbes 1,3 kPa. Atmosfääri järgi nullimine võtab nihke ära, aga mitte võimenduse viga. `analogReadMilliVolts` on tehases kalibreeritud, toores ADC lugem 11 dB juures ei ole 3,3 / 4096. Päris samm on umbes 135 Pa, mitte 124.

**3. Pump imeb. Mis juhtub DO2-ga, kui Pythoni protsess tapetakse? Kui Atom hangub? Kui USB tõmmatakse välja? Ja kas 2 kPa riba on teie müra ja 0,74 s uuenduse juures turvaline?**
Mida kuulata: kui Atom hangub, tuleb `readline` tühjana tagasi, tsükkel jätkab ja pump töötab 20 s ajapiirini. Kui Python tapetakse, jääb DO üles ja pump töötab lõputult. Ainult kontrollitud väljumine jõuab `finally`-sse. Ajapiir peab olema seal, kes DO-d hoiab. Riba peab olema mitu korda müra (2 kPa on umbes 4σ, hakkab lõksuma), ja vaja on väljas olemise miinimumaega. 0,74 s viide annab ületuse.

---

## Andmehõive L2: op-amp, lihtne aga keeruline

**Repos on:**
- Mõõdetud anduri vahemik 0,345…2,30 V, toide 5,01 V, LM358P.
- Variant 1: Rf 61k, Rg 100k, võimendus 1,61, Uref 0,590 V. Mõõdetud: vaakum 0,200, atmosfäär 0,960, puhumine 3,124 V.
- Variant 2: Rf 37k, võimendus 1,37, Uref 0,467 V B100K potentsiomeetrist. Mõõdetud 0,300 / 0,963 / 2,800 V.
- Falstadi pildid ja `falstad-corrected-circuit.txt`.
- Skoobi kuus fotot (14.11), `oscilloscope_2026-11-14.md`.
- 100 Hz püsivara `config` veeruga. Proovitud ainult nii, et andur oli lahti.
- `signal_analysis.md` ütleb ise ausalt, et mõõdetud SNR-i ei ole. 125 → 91 Pa/samm on ainult arvutus.

**Puudu:**
- 30 + 30 sama pulsi `raw` / `opamp` logi, spektrid kõrvuti, SNR dB-des enne ja pärast.
- Arvutatud väärtus iga mõõdetud punkti kõrval. Anduri ja väljundi pinge ei ole mõõdetud samal hetkel.
- Selgitus, miks Falstad ja päris skeem erinevad, ja lause "kuidas te edaspidi sihtvahemikku valite".
- Pooliku haarde katse ja eristusaeg.
- `pump_control.md` tulemused: igas lahtris "puudub".
- `bom.md` ütleb ise, et tellimuse ridu ei leitud.

**1. Uref 0,467 V tuleb B100K potentsiomeetrist 5 V ja maa vahel. Mis on selle liuguri väljundtakistus? Mis on teie skeemi päris võimendus? Miks tõusis esimeses skeemis Uref ühendamisel 0,311 pealt 0,50 V peale?**
Mida kuulata: potentsiomeeter on jagur. Liuguri väljundtakistus on umbes 100k × 0,093 × 0,907 ≈ 8,5 kΩ, ja see läheb 100k-ga jadamisi. Päris võimendus on 1 + 37 / 108,5 ≈ 1,34, mitte 1,37. Kontroll nende endi numbritega: 2,208 V sisse annab 1,34 järgi 2,80 V (mõõdeti 2,800), aga 1,37 järgi 2,85 V. Op-ampi sisend tõmbab jaguri pinget, sellest tuli 0,311 → 0,50. Parandus: LM358 teine op-amp puhvriks, või Rg vähemalt 10 korda suurem kui jaguri väljundtakistus. 100 Hz püsivara arvutab tagasi 1,37-ga, nii et see tuleb ka parandada.

**2. Variant 1 andis puhumisel 3,124 V, alla 3,3 V sihi, ja te vähendasite võimendust. Kas see oli küllastus või lihtsalt väiksem rõhk? Mis teeb teie L1 logi 2,394 V puhumine variant 1-ga? Mida peaks skoop näitama, kui on küllastus?**
Mida kuulata: tagasi arvutades on 3,124 V anduri juures umbes 2,2 V, nii et küllastust ei olnud. Aga 2,394 V annaks variant 1-ga umbes 3,49 V: üle ADC piiri ja LM358 lae juures (umbes toide − 1,5 V). Küllastus on skoobil lame tipp, kuigi sisend veel tõuseb. Vaakum täpselt 0,200 ja 0,300 V näitab, et potentsiomeeter keerati sihi peale, ja see peidab alumise otsa vea. Sihtvahemik valitakse mõõdetud suurima sisendi, LM358 lae ja ADC lineaarse ala järgi, varuga.

**3. Atmosfääri müra on teil 10–15 LSB. Samm läks 124 pealt 90 Pa peale. Kas SNR paranes? Kas mõni teine võimendus aitaks pooliku haarde küsimust rohkem?**
Mida kuulata: ADC sammu viga on umbes 0,23 mV, mõõdetud müra 7–12 mV. Op-amp võimendab anduri ja toite müra sama palju kui signaali, nii et SNR peaaegu ei muutu. Võimendus on väike, sest vahemik on tehtud +217 kPa puhumise jaoks. Kui võtta ainult imemise ala (0,345…0,83 V), saaks võimenduse 5–6. Eristusaeg ≈ müra / (rõhu muutumise kiiruste vahe). Siin aitab keskmistamine ja filter rohkem kui 1,37 korda võimendust.

---

## Nutikad Lahendused L1: robot, ekraan ja täht

**Repos on:**
- Roboti aadress 192.168.1.6, arvuti 192.168.1.1, DO-1 lükkab, DO-2 imeb.
- `data/positions.json`: neli asendit.
- Atomi püsivara: lühike vajutus A → Z, topeltklõps 0–9, pikk vajutus 700 ms saadab `PRINT=<täht>` USB serialiga (COM4, 115200).
- Tähtede joonistaja `MG400 python apps/mg400_svg_drawer.py`: 5 × 7 ruudustik, A–Z ja 0–9, tähed 20 mm, paber Z −198, pastakas üleval −188.
- draw.io skeem.
- Arenduspäevik 03.10: K ja M joonistatud Atomi nupu pealt.

**Puudu:**
- Captive portal: repos ei ole ühtki rida (DNSServer, `generate_204` jne). L1 püsivaral ei ole WiFi-d, veebilehte ega pildi üleslaadimist.
- `latency.csv`, ehk latentsust ei ole mõõdetud.
- `docs/pick_test.csv`: 10 rida, asendid kopeeritud, `picked_up` ja `placed_correctly` tühjad.
- `letters.md`, `letter_channel.md`, `atom_page.md`, `bom.md`, fotod.
- README on töölehe koopia.
- draw.io näitab "WiFi AP" ja HTTP-d, kood kasutab USB serialit.
- Arvuti IP on README-s .1, CHECKLIST-is .50.
- Päevik ütleb "28 tests passed", aga teste repos ei ole.

**1. Teie draw.io näitab, et täht läheb Atomist jaama WiFi kaudu, aga kood saadab USB serialiga COM4 peale. Miks nii? Mis juhtub, kui serial monitor on lahti? Kuidas jõuaks täht jaama, kui Atom on laua teises otsas?**
Mida kuulata: COM porti saab korraga avada ainult üks programm. L1 kuulaja ja L2 sild tahavad mõlemad COM4-t. Serial on lihtne ja kiire, aga seob Atomi kaabliga. WiFi puhul on kaks valikut: Atom saadab ise POST-i jaamale, või jaam küsib Atomilt. Skeem peab näitama seda, mis päriselt töötab.

**2. Captive portalit repos ei ole. Seletage, kuidas see töötaks. Mis aadressi küsib Android ja mis iPhone, mida peab Atom vastama, ja miks HTTPS aadressi ümber suunata ei saa?**
Mida kuulata: DNSServer vastab igale nimele Atomi aadressiga. Android küsib `generate_204` ja ootab tühja 204 vastust, iPhone küsib `hotspot-detect.html` ja ootab "Success". Kui vastus on midagi muud, avab telefon lehe ise. HTTPS-i ei saa ümber suunata, sest Atomil ei ole teiste nimede sertifikaati.

**3. Pastakas on üleval Z −188 ja paberil −198, vahe 10 mm. Tööleht palus esimeseks korraks 20 mm. Kuidas te paberi Z leidsite ja mis juhtub, kui laud on 3 mm kõrgem? Ja kuidas mõõdaksite aega: Atom saatis → jaam sai → robot sai esimese käsu?**
Mida kuulata: Z leitakse pastakaga ja hoidik annab järele, nii et Z viga peab olema väiksem kui hoidiku käik. Liiga lähedal üleval asend kraabib paberit, kui laud on kõrgem. Latentsuse jaoks ei saa kahe seadme kellasid otse lahutada. Lahendused: edasi-tagasi aeg ühel kellal, kellade sünkroonimine või video, kus on nupp ja robot koos. Iga hüppe keskmine ja maksimum. See on number, millega L2 võrdleb.

---

## Nutikad Lahendused L2: server internetis ja kaks kaamerat

**Repos on:**
- `server/server.py` (Flask + SQLite):
  - Kasutaja poolel parool (Basic Auth). Atomi poolel `X-Atom-Key` võti.
  - Lubatud tööd: `letter` (üks täht A–Z), `preset` (`pick_place`, `demo`, `home`), `image` (PNG/JPG/BMP, kuni 512 KB, tehakse 128 × 128 JPEG-iks). Muu töö salvestatakse `refused`.
  - Ootel töö aegub 120 s pärast. Atom loetakse vaikseks 30 s pärast.
- Server töötab päriselt: `https://narva3.roboarena.org`, nginx, Let's Encrypt sertifikaat 04.12, küsib parooli.
- Atomi püsivara: HTTPS koos ISRG Root X1 kontrolliga (mitte `setInsecure`). Postil käib iga 5 s (1–60 s), vea korral pikendab 30 s-ni. Üks tulemus jääb meelde ja saadetakse pärast katkestust uuesti. Atomi lehel on rõhuanduri seaded, atmosfääri nullimine, serveri aadress, võti ja "Test Post Office Poll".
- `src/atom_bridge.py`: Atom serialiga → jaama `/api/state`.
- Kaamerad (`mg400_grid_website_v19_3`): USB 1280 × 720 @ 15 fps MJPEG, XIAO voog `192.168.4.1:81`.
- `droplet_setup.md` (14.11): eraldi kasutaja, root ja parooliga sisselogimine välja, UFW, uuendused.

**Puudu:**
- README on töölehe koopia. CHECKLIST: 163 kasti, kõik tühjad. Päevikus ei ole L2 kohta midagi.
- Tähe töö on tühi koht: `atom_bridge.py` prindib, ootab 1,5 s ja vastab "done". Robot ei joonista midagi.
- `data/sequences.json` on `{}`, nii et ka `preset` tööd ei tööta.
- Latentsus (30 sõnumit, kaks küsimisvahet), katkestus keset tööd, Atom lahti ühendatud, telefon väljaspool võrku.
- Kaamerate viide, kaadrisagedus, ribalaius ja juhtimise latentsus kaameratega.
- Ohutuskokkulepe, `bom.md`, draw.io, uuesti ehitamise aeg.
- nginx ja HTTPS seadistus ei ole kirjas. `droplet_setup.md` ütleb veel, et lahti on ainult port 22.
- `server_api.md` ütleb DNS 174.138.3.104, `droplet_setup.md` SSH-ga 143.198.250.135.

**1. Server paneb töö olekusse `dispatched` hetkel, kui annab selle Atomile. Mis juhtub, kui see vastus läheb teel kaduma? Ja kui robot joonistab 95 s, mida näeb kasutaja, ja mis saab hiljem tulevast `done`-st?**
Mida kuulata: töö jõuab kohale kõige rohkem ühe korra. Kadunud vastus = kadunud töö, aga mitte topelt tehtud töö, ja robotile on see õige valik. `dispatched` olekul ei ole aegumist, see jääb sinna igaveseks. Atom ootab jaama 90 s ja saadab siis "refused", kuigi robot veel töötab. Hilisem `done` saab serverilt 404. Atomil on mälu ainult ühele tulemusele, teine kirjutab esimese üle. Parandus: `dispatched` olekule oma ajapiir, ja olek "töös", mitte vale "refused". Lisaks: `/api/atom/result` võtab vastu ka `pending` töö tulemuse, mida kunagi välja ei antud.

**2. Atom kontrollib serverit ISRG Root X1 sertifikaadiga. Mida see kaitseb? Atomi lehel ei ole parooli ja AP parool `atoms3r123` on repos. Kuidas saab keegi teie API võtme kätte ilma TLS-i murdmata?**
Mida kuulata: juursertifikaat kontrollib ainult, et serveri sertifikaat on Let's Encrypti oma, mitte et see on just teie server. Kes Atomi AP-ga liitub, saab lehel serveri aadressi enda omaks muuta, ja Atom saadab võtme sinna. Iga Let's Encrypti sertifikaat läheb kontrollist läbi. Parandus: Atomi lehele parool, AP vaikimisi välja või vaikeparool ära, serveri nimi lukku. Lisaküsimus: serveri leht paneb kasutaja teksti `innerHTML`-i (`j.arg`, `j.why`). Mis juhtub, kui keegi tellib "tähe" `<img onerror=…>`?

**3. Teie sild vastab tähe tööle "done" pärast 1,5 s ootamist ja presetid on tühjad. Mida teie leht kaitsmisel tegelikult tõestab? Kuidas mõõdaksite 30 sõnumit 1 s ja 5 s küsimisvahega, ja mida ootate?**
Mida kuulata: ausus, et ahel lõpeb tühja kohaga. Ooteaeg tuleb keskmiselt pool küsimisvahest (0,5 s ja 2,5 s), pluss TLS ühendus igal postilkäigul (uus ühendus iga kord, see blokeerib ka nuppu ja lehte kuni 8 s), pluss jaama aeg. 5 s juures on 720 postilkäiku tunnis, 1 s juures 3600. Võrdlus L1 numbriga, mida neil ei ole. Mõõta ühel kellal, või video. Lisaküsimus: XIAO ja Atomi AP on mõlemad 192.168.4.1. Kuidas jaam mõlemat kätte saab?
