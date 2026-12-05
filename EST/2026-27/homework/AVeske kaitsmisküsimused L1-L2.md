# AVeske meeskond: kaitsmisküsimused, Labor 1 ja 2

**Meeskond:** Ats, Serafima, Ivan, Daniil (nii on arenduspäevikus)
**Kaitsmine:** 12.11.26 pärast 19:15, Robootika labor. L1 ja L2 kõigis kolmes aines korraga.
**Repod:** [Robootika](AVeske/Robootika/) tag `smart-solutions-lab2` = `39ae26e`; [ESP32-Image-Server-Fork](AVeske/ESP32-Image-Server-Fork/) `bebe80d`; [mg400-base-Fork](AVeske/mg400-base-Fork/) `ed4defd`

Kõik kuus tagi on sama commiti peal. Ühiskatsete videod on kaustas `Robootika/ÜldResult/Lab1&2/`. Labori README-d on enamasti täitmata töölehe koopiad: päris sisu on arenduspäevikutes ja `docs/` failides.

Iga küsimuse all on "Mida kuulata": mis on hea vastuse tuum. Küsimused on tehtud nende endi numbrite ja koodi pealt.

---

## 3D printimine L1: kuup, paindlik tükk, pastakahoidik

**Repos on:** kuubi STL ja bgcode, hoidiku neli versiooni (`.3mf`, üks `.stl`), fotod, `Pastakahoidik.md` (kuidas versioonid muutusid).
**Puudu:** lõtkude numbrid kuubist, paindliku tüki paindumise ja murdumise numbrid, STL iga prindi kohta, AGENTS.md.

**1. Mis lõtkuga teie kuubi silinder pöörles ja mis lõtkuga sulas kinni? Kas see number on sama kõrguse suunas (Z) ja külje suunas (XY)?**
Mida kuulata: number millimeetrites, mitte "töötas". XY ja Z annavad erineva lõtku: Z-s on samm 0,2 mm kiht, ja esimene kiht surutakse laiemaks. Ava tuleb väiksem kui joonisel. Päevikus on ainult "3 ebaõnnestunud printi vale failiformaadi pärast". Sama number läheb L2-s käiku kaks korda (Gridfinity jalg ja pesa), nii et ilma selleta on L2 pesad pakkumine.

**2. Teie hoidik annab järele ovaalse ava kaudu. Mitu mm pastakas üles annab ja kui suure jõuga? Miks te pidite Z-alampiiri −72 pealt −140 peale panema "katse-eksituse" teel, et robot ei läheks Collision vea peale?**
Mida kuulata: vetruva hoidiku mõte on, et õpetatud Z võib paar mm vale olla. Kui hoidik annab järele 3 mm, aga Z-viga on 5 mm, siis surub robot lauda ja MG400 kokkupõrke tuvastus lööb välja. Collision viga tähendab: hoidik on liiga jäik või käik liiga lühike. Hea vastus: käik mm-ites on suurem kui Z-viga, ja jõud on nii väike, et robot seda kokkupõrkeks ei loe.

**3. Kus on teie paindliku tüki piir: kuni kuhu paindub ja tuleb tagasi, kust jääb kõveraks, kus murdub? Mis suunas oli vetruv osa prinditud ja mis juhtub sellega pärast sajandat tähte?**
Mida kuulata: PLA vetru jaoks loeb printimise suund. Kui painutad kihtide vahelt, tuleb kiht lahti. Kui painutad kihi tasapinnas, peab kauem vastu. PLA roomab: pinge all olev vedru väsib ja nõrgeneb, eriti soojas. Number, mille juures tükk kõveraks jääb, ütleb, kui suure käigu hoidikule võib anda.

---

## 3D printimine L2: Gridfinity hoidikud, refit test, kaks kaamerat

**Repos on:** arenduspäevikus kaks videolinki (esemete teisaldamine, kaamerad). `Kirjeldus.md`-s neli asendit.
**Puudu:** hoidikute ja kaamerakinnituste lähtefailid, STL ja `.3mf`, `docs/layout.md`, `docs/refit_test.csv`, `docs/bom.md`, tööriista kaal enne ja pärast, veebikaamera värisemise number.

**1. Kui võtate hoidiku ruudustikust välja ja panete tagasi, mitu mm nihkub klaasi keskpunkt? Kust see nihe tuleb: Gridfinity jala lõtkust või pesa lõtkust?**
Mida kuulata: lõtku on kaks järjest, jalg ruudustikus ja detail pesas, ja need liituvad. Mõlemad tulevad L1 kuubi numbrist. Refit test (viis ringi, neli klaasi, kokku 20) ütleb, kui palju lõtku järgmised laborid peavad taluma. Ilma `refit_test.csv`-ta seda numbrit ei ole.

**2. Teie asendites on teise pesa kohal X = 273, aga pesas X = 270 (ja Y on kirjas Z-na). Mis juhtub klaasiga, kui napp läheb pessa viltu alla? Mida teeb siin sissejuhtiv kaldserv ja kui suurt viga ta andestab?**
Mida kuulata: alla ja üles peab minema otse, ainult Z muutub. Viltu laskumine nihutab klaasi pesa servale. Kaldserv juhib detaili pessa ainult siis, kui viga on kaldserva laiusest väiksem. Hea vastus seob kaldserva laiuse refit testi nihkega.

**3. Kust XIAO kaamera tööriista otsas toite saab? Mis juhtub kaabliga, kui käsi pöörleb R-teljel ja sõidab ühest laua otsast teise? Mitu grammi tööriist juurde sai?**
Mida kuulata: liikuva käe otsas on kaabel kõige nõrgem koht. Ta väsib ja jääb millegi taha kinni. Valikud on kaabel mööda kätt koos tõmbetõkisega või aku tööriista küljes, ja kummalgi on oma hind (kaal, laadimine). Kaal loeb, sest MG400 kandevõime ja kiirendus jagatakse tööriista ja detaili vahel.

---

## Andmehõive L1: andur, ja kompressor, mis ise seisma jääb

**Repos on:** palju päris numbreid. 100 Hz logija (998 rida 9,96 s jooksul), ADC samm 0,819 mV = 127 Pa, müra 8,7 / 12,0 LSB, spekter nimedega (19,5 Hz pump, 39,1 Hz 2. harmooniline), riba −15 / −30 kPa, 1 s seisuaja alampiir, 10 käivitust minutis, leke klaasil 0,019 kPa/s, USB välja → pump välja alla 0,1 s.
**Puudu:** tehase targa kasti 5 minuti logi ja selle numbrid, `sensor_choice.md`, `bom.md`, `pump_control.md` eraldi failina (numbrid on `data/README.md`-s), robot võtab klaasi 10 korda päris robotiga (`pick_web.py` on proovitud ainult simulaatoriga).

**1. Panite atmosfääriks 96,2 kPa ADC järgi, kuigi multimeeter näitas 0,833 V ehk 98,5 kPa. Mis vea te sellega ära peidate ja mis vea mitte? Mis juhtub teie rõhuga, kui anduri 5 V toide on tegelikult 4,85 V?**
Mida kuulata: nullimine atmosfääri järgi võtab ära nihke vea, aga mitte võimenduse vea. 1,8 % ADC viga kasvab koos vaakumiga. MPX5700AP väljund on toitega võrdeline: kui toide on 3 % madalam, on iga lugem 3 % madalam ja valem `Vout / 5,0` valetab. Pumba otsuse jaoks on suhteline rõhk korras. Absoluutse numbri jaoks tuleb toide mõõta.

**2. Kirjutate, et 50 Hz võrgumüra "ei ole näha", sest 100 Hz juures on see Nyquisti sagedus. Kas ta päriselt puudub või läks kuhugi? Ja 10 Hz tipp, mille allikas on lahti: millise ühe katsega te selle kinni naelutaksite?**
Mida kuulata: 100 Hz juures ei kao 50 Hz ära. Ta voldib alla (aliasing) ja võib istuda 0 Hz peal või aeglase triivina, ja seda ei saa enam eristada. Kontrolliks ostsilloskoobi FFT või palju kõrgem ADC sagedus. 10 Hz kohta on neil kahtlus juba olemas: logija prindib iga 10. rea. Katse: muuda printimise sagedus 7 Hz peale. Kui tipp liigub 7 Hz peale, ongi allikas see.

**3. USB välja tõmmates läheb pump välja, aga ise kirjutate: kui Pythoni protsess tapetakse, jääb DO üles ja pump töötab edasi. Kuhu peab ajapiir kolima ja miks just sinna? Ja miks läks rõhk pärast väljalülitust −33 pealt veel −48,6 peale?**
Mida kuulata: ohutu olek peab tulema sellest seadmest, mis DO-d hoiab või pumpa toidab. Kui ta ei kuule kindla aja jooksul "elan veel" signaali, lülitab ta ise välja. Ajapiir arvutis kaitseb ainult neid vigu, mille ajal arvuti ise veel töötab. Rõhu ületus tuleb sellest, et pump veereb edasi ja voolik on anduri ja napi vahel. Seepärast hoiab haare tegelikult −38 kPa, mitte −30, ja riba tuleb valida seda teades.

---

## Andmehõive L2: op-amp, lihtne aga keeruline

**Repos on:** kolm skeemi (1 ainult võimendab, 2 ei tööta ja on seletatud Thevenini järgi, 3 töötab: 0,4…2,6 V), LM358, kahe kanaliga 100 Hz logi (GPIO33 toores, GPIO25 op-amp), `config` veerg, sirge sobitus `k ≈ 5,24`, `b ≈ −1,27 V` (60 punkti, 21 küllastuses), müra op-ampiga 0,42 kPa vs toores 1,25 kPa klaasil.
**Puudu:** multimeetri mõõtmised kolmes rõhus koos arvutatuga, skoobi pilt kahe kanaliga, Falstadi skeem op-ampist, parandus (uus siht ja takistid vanade kõrval), spektrid kõrvuti, SNR dB-des, pooliku haarde katse, `bom.md`. `GAIN` ja `OFFSET` koodis on vanad (ise kirjas).

**1. Teie lõplik väljund on 0,4…2,6 V, aga `result.csv`-s on 21 punkti 60-st laes 3,148 V juures. Kust see lagi tuleb: op-ampist või ADC-st? Miks ei saa 3,3 V-ni minna?**
Mida kuulata: piire on kaks. LM358 väljund ei jõua ülemise toiteni, jääb umbes 1,5 V allapoole. ESP32-S3 ADC on 11 dB juures ülemises otsas mittelineaarne ja küllastub enne 3,3 V. Sihtvahemik valitakse mõõdetud piiride järgi, mitte toite järgi, ja varuga mõlemas otsas. Lab tahab seda ühe lausena: "kuidas te edaspidi sihtvahemikku valite".

**2. Skeem 2 ei töötanud, sest jaguri väljundtakistus (7,5 kΩ) läks võimenduse valemisse sisse. Kuidas te selle Skeem 3-s ära hoidsite? Mis reegel ütleb, millal jagur koormust "ei tunne"?**
Mida kuulata: jagur on pingeallikas sisetakistusega, nagu nad ise arvutasid. Kui koormus on sellega samas suurusjärgus, muutuvad nii nihe kui võimendus. Reegel: koormus vähemalt 10 korda suurem kui jaguri väljundtakistus, või jaguri järele puhver. LM358-s on kaks op-ampi, teine on vaba.

**3. Op-ampi kanalil on klaasil müra 0,42 kPa, toorel 1,25 kPa. Kas see on päriselt op-ampi teene, kui `GAIN` ja `OFFSET` on vanad? Ja labori põhiküsimus: mitu sekundit kulub, enne kui poolik haare on korralikust eristatav, mõlema signaaliga?**
Mida kuulata: kPa-des müra arvutati vana võimendusega, nii et skaala võib olla vale. Võrdlemiseks on õigem LSB-des müra või SNR dB-des. Op-amp vähendab ADC sammu viga, aga anduri enda müra võimendab ta sama palju kui signaali. Eristusaja hinnang tuleb nende endi numbritest: rõhu muutumise kiirus korraliku haarde puhul on 0,019 kPa/s. Pooliku haarde kiirus tuleb mõõta. Aeg ≈ müra / (kiiruste vahe). Mida väiksem müra, seda kiiremini otsus tuleb. See on põhjus, miks op-amp üldse vahel on, mitte ADC vahemiku täitmine.

---

## Nutikad Lahendused L1: robot, ekraan ja täht

**Repos on (forkides):** captive portal (DNSServer, kõik nimed → Atom), `TEST DISPLAY` nupp ja `/test-display`, `letter_selector` (lühike vajutus A → Z), `letter_sender` WiFi või COM pordi kaudu (valik kompileerimisel), jaamas `/api/letter`, järjekord taustalõimes, tähed punktidena, 24 mm kõrged. Telefonikatse on kirjeldatud (`Framer` võrk, popup avanes). Videod: täht veebist ja otse Atomist (H).
**Puudu:** `data/positions.json`, `docs/pick_test.csv`, `docs/latency.csv` (30 vajutust, kolm ajatemplit), `letters.md`, `letter_channel.md`, aadressiplaan ja DO kontroll, `bom.md`, draw.io skeem.

**1. Mis aadressi teie telefon WiFi-ga liitudes küsis ja mida Atom talle vastas? Miks telefon üldse "logi sisse" teavituse näitab? Mis juhtub, kui telefon küsib HTTPS aadressi?**
Mida kuulata: Android küsib `generate_204` ja ootab tühja 204 vastust, iPhone küsib `hotspot-detect.html` ja ootab "Success". Kui vastus on midagi muud, otsustab telefon, et võrk tahab sisselogimist, ja avab lehe. HTTPS-i ei saa ümber suunata, sest Atomil ei ole selle nime sertifikaati. Lab palus logida, mida telefon küsis: Android ja iPhone küsivad erinevaid aadresse.

**2. Atomi nupp kerib A…Z, aga jaama `letters.py` oskab ainult 9 tähte (A B C S D I T H E). Mis juhtub, kui valid Q ja hoiad nuppu all? Kes saab teada, et midagi ei joonistatud, ja kus ta seda näeb?**
Mida kuulata: jaam vastab 400. Kas Atom näitab seda ekraanil või jääb kasutaja ootama? Ja ka siis, kui täht on olemas, tähendab 202 ainult "järjekorras", mitte "joonistatud". Joonistamise vead lähevad praegu ainult jaama konsooli. Hea vastus: lubatud tähtede nimekiri peab tulema sealt, kes tähte joonistab, ja kasutaja peab tulemust nägema seal, kus ta nuppu vajutas.

**3. Kus teie ahelas kulub aeg: Atom saatis → jaam sai → jaam saatis esimese käsu robotile? Mida te nende ajatemplite saamiseks peaksite tegema, kui Atomi ja jaama kell ei ole sünkroonis?**
Mida kuulata: see on L1 analüüsi number ja L2 latentsust võrreldakse just sellega. Kahe seadme kellade vahet ei saa otse lahutada. Lahendused: mõõta edasi-tagasi aega ühel kellal, sünkroonida kellad enne mõõtmist või filmida nii nupp kui robot samal videol, nagu nad L2 jaoks juba plaanisid. Iga hüppe keskmine ja maksimum ütleb, kus on pudelikael.

---

## Nutikad Lahendused L2: server internetis ja kaks kaamerat

**Repos on:** droplet `narva1.roboarena.org`, UFW (22, 80, 443), Caddy HTTPS, gunicorn + systemd, Flask: `/api/jobs`, `/api/poll`, `/api/result`, `/api/status`, `X-API-Key`, ootel töö aegub 30 s pärast, OFFLINE 10 s pärast, lubatud tööd `letter` ja `show_image`, 12 serveritesti, PNG üleslaadimine. Atom proovib tulemust saata uuesti iga 5 s järel. Videod: katkestus keset tööd (robot lõpetab, olek muutub Done-ks), kaks kaamerat ühel lehel.
**Puudu:** `Docs/lab2_latency.csv` ja `Docs/lab1_latency.csv` (README lingib, faile ei ole), katsete protokollis on kõik read "Mõõtmata", kaamerate viide, kaadrisagedus ja ribalaius, juhtimise latentsus kaameratega, rõhuanduri seaded Atomi lehel, ohutuskokkulepe, draw.io skeem, `bom.md`, uuesti ehitamise kogemus.

**1. Server võtab töö järjekorrast välja hetkel, kui annab selle pollile. Mis juhtub, kui see vastus läheb teel kaduma? Ja töö aegub ainult ootel olles: kui täht seisab jaama järjekorras kaks minutit, kas robot hakkab ikkagi liikuma?**
Mida kuulata: praegu jõuab töö kohale kõige rohkem ühe korra. Kaotsi läinud vastus tähendab kadunud tööd, aga mitte topelt tehtud tööd, ja robotil on see õige valik. Oskavad nad seda põhjendada? Aegumine peab olema kontrollitud seal, kus töö käima pannakse. Serveri kontroll ei näe jaama järjekorda. Töölehe näites oli poll-vastuses väli `"left"` (kehtib kuni). Neil seda ei ole, ja ise kirjutavad, et see on lahti. Teine lahtine asi: serveri restart nullib ID loenduri, ja vana tulemus võib uue tööga kokku minna.

**2. Atom räägib serveriga HTTPS-iga, aga `setInsecure()`-ga. Mida see kaitseb ja mida mitte? Ja brauseri poolel `POST /api/jobs` ei küsi midagi: kes saab praegu teie robotit liigutada ja kus on kirjas, kes tohib?**
Mida kuulata: liiklus on krüpteeritud, aga Atom ei kontrolli, kellega ta räägib. Võlts-server samas võrgus saab API võtme kätte. Parandus: Atomile juursertifikaat või serveri sertifikaadi sõrmejälg. Brauseri pool: igaüks, kes lingi teab, saab robotile tähe tellida. Lab nõudis ohutuskokkulepet (kes tohib sõnumeid jätta, ja robot võtab vastu ainult siis, kui ruumis on inimene hädastopi juures), ja seda failina repos ei ole. Lihtsaim kasutaja kontroll on Caddy tasemel parool.

**3. XIAO kaamera on liitunud Atomi enda WiFi võrguga (`AtomFramer`) ja saadab MJPEG VGA voogu. Samal ajal käib Atom postil. Mida see teeb postilkäigu ja roboti juhtimise latentsusega? Mis on oodatav lisaviide 1 s ja 5 s küsimisvahe juures, ja kuidas te mõõdaksite, kui suur osa sellest tuleb kaamerast?**
Mida kuulata: Atomil on üks raadio. Ta on korraga pääsupunkt kaamerale ja klient labori võrgus, mõlemad samal kanalil, nii et kaamera voog ja postilkäik jagavad sama eetriaega. MJPEG kvaliteedi eest maksad ribalaiusega. Küsimisvahest tulev ooteaeg on keskmiselt pool vahest (0,5 s ja 2,5 s), ja seda nad ise ka kirjutasid. Mõõtmine: sama 30 sõnumit kaamerateta, ühe ja kahe kaameraga, nagu lab küsib. Hea vastus pakub ka parandust: kaamera labori võrku, mitte Atomi oma.
