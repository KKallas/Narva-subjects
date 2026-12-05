# Failed Cube: kiired parandused, Labor 1 ja 2

Repo: [FrozenTo/RoboticsLesson](https://github.com/FrozenTo/RoboticsLesson), vaadatud tag `smart-solutions-lab2` = `1a37c0a` (04.12.26).

## Reegel: mõõtmata number vajab selgitust

Iga number, mida tööleht küsib, on README-s kas mõõdetud või selgitatud. Tühi lahter, "puudub" või "Mõõtmata" ilma selgituseta ei ole vastus. Selgitus on kolm rida:

- **Miks mõõtmata:** mis takistas (osa puudus, robot oli hõivatud, katse läks katki…).
- **Mida see number näitaks:** milleks seda vaja on.
- **Mida te selle asemel teate:** hinnang või arvutus, ja selgelt märgitud, et see on arvutus.

## Kontrollige oma tulemusi

AI kasutamine on lubatud. Aga iga number, mis tuleb AI-st, valemist või koodist, tuleb võrrelda päris asjaga: kas see on mõistlik, kas see klapib teise mõõtmisega? Praegu on repos mitu tulemust, mis ei klapi, ja keegi ei ole seda märganud:

| Kus | Mis ei klapi |
| :--- | :--- |
| 3D L2 klaasihoidik | Mudel on 30 mm klaasi jaoks (pesa 30,6 mm). Labori klaas on 24 mm, ja `layout.md` ütleb ise 24 mm |
| 3D L2 tarkvara | `layout.md` paneb tööjaama B-2 peale, robotitarkvara (`config.json`, `cells.json`) kasutab teisi ruute. Rida 1 X = 401,19, valem annab 391,5 |
| 3D L1 / L2 lõtk | 0,1 mm külje kohta sulas kuubis kinni, aga kaamera toru ava on tehtud sama lõtkuga (`socketClearance = 0,2 mm` läbimõõdule) |
| 3D L1 pastakahoidik | Fail `pastakahoidja2` sisaldab v3 kuju |
| Andmehõive L1 README | 315 − 96 = 219, mitte 230. 29 − 96 = −67, mitte −74 |
| Andmehõive L1 logi | Tööleht küsib 100 Hz, logi on 1,35 Hz. Seda ei ole kuskil mainitud |
| Andmehõive L2 võimendus | Valem 1,37 annab 2,208 V pealt 2,85 V, mõõdeti 2,800 V. Vahe tuleb potentsiomeetri takistusest (päris võimendus umbes 1,34) |
| Andmehõive L2 variant 1 | 3,124 V on alla 3,3 V sihi, aga võimendust vähendati. Küllastust ei olnud |
| Andmehõive L2 skoop | CH1 näitab 0,00 V, aga variant 2 väljund ei saa minna alla umbes 0,3 V |
| Nutilahendused L1 | draw.io näitab WiFi-d, kood kasutab USB serialit. Arvuti IP .1 vs .50 |
| Nutilahendused L2 sild | Tähe töö vastab "done", kuigi robot ei joonistanud midagi. Ka pilditöö vastab "done", kui pilt jäi näitamata |
| Nutilahendused L2 droplet | `droplet_setup.md` ütleb "lahti ainult port 22", aga HTTPS töötab. DNS aadress on kahes failis erinev |

Iga rea kohta: parandage või kirjutage, miks see nii on.

## Kõigile kolmele ainele

- [ ] **README-d.** Laborite README-d on töölehe koopiad, ja "KAARDISTA ISE" osad on tühjad. Kirjutage vastused sinna sisse. Kui päris sisu on mujal (`Nutilahendused/lab1/sketch_sep12a/`, `MG400 python apps/`, `Data-Aq/lab2/docs/`), pange README-sse link.
- [ ] **Checklistid.** Võtke linnuke ära igalt realt, mille kohta repos tõendit ei ole. Või lisage tõend: fail, number, foto.
- [ ] **`PAINDLIKT.md`.** Painde numbrid (5 / 10 / 30 mm) on näited ja soovitatud tala on 2 mm, prinditud on 1,5 mm. Märkige, et see on plaan, ja kirjutage kõrvale oma tala mõõdetud numbrid.
- [ ] **Haru `smart-lab2-postoffice`.** Seal on teine server (`app.py`), mis ei sobi teie püsivaraga. Kustutage haru või kirjutage README-sse, et see on vana proov.
- [ ] **`bom.md` igas laboris.** Mida tellisite, mitu tükki, miks just see. Kui midagi ei tellitud, kirjutage see.
- [ ] **Uus tag pärast parandusi.** Liigutage kõik kuus tagi uue commiti peale ja andke teada.

## Arenduspäevik: mis on olemas

Päevik on koht, kus on näha, kuidas te oma tulemust kontrollisite. Ilma selleta ei saa aru, kas number on mõõdetud, arvutatud või AI pakutud, ja kas keegi vaatas, kas see on mõistlik.

| Aine | Fail | Olemas | Puudu |
| :--- | :--- | :--- | :--- |
| 3D printimine | — | **Päevikut ei ole üldse.** | Kõik: kuubid, paindlik tükk, hoidiku versioonid, L2 hoidikud ja kaamerad |
| Andmehõive L1 | `Data-Aq/development-log.md` | 12.09 kirjed ainult repo ettevalmistusest, kirjas "no measurements taken" | Päris L1 tööpäevad: logimine, pump, USB katse, kes oli kohal |
| Andmehõive L2 | `Data-Aq/lab2/docs/development-log.md` | 24.10, 25.10, 30.10, 14.11. **See on hea**, nii peaks olema kõikjal | Pärast 14.11 midagi |
| Nutilahendused L1 | `Nutilahendused/development-log.md` | 03.10, palju kirjeid (nupp, COM4, tähed, alguspunkt) | Captive portal, latentsus, `pick_test` |
| Nutilahendused L2 | sama fail | 24.10 ainult "tööjuhend loetud" | **Kogu L2:** droplet, nginx, HTTPS, server, Atomi püsivara, kaamerad. Kõik see tuli 04.12, aga päevikus ei ole sõnagi |

Päevikusse kirjutage need asjad, mida repost hiljem välja lugeda ei saa ja mida ei saa eeldada:
- **makettplaat:** mida ümber ühendasite ja miks (näiteks "jagur 10k/10k → 27k/10k, sest väljund oli laes");
- **viigud:** mis viik on mis, mis viik ei töötanud ja miks (näiteks "GPIO5 annab müra, kui WiFi käib");
- **kood, mis tekitas segadust:** see koht, mis andis valesid numbreid või pani asja hanguma, ja kuidas te selle leidsite;
- **seaded, mis leiti proovides:** lõtk, Z kõrgus, ajapiir, takisti väärtus. Mis ei töötanud enne õiget;
- **osad:** mis vahetati, mis läks katki, mis tuli teistsugune kui tellitud;
- **numbrid, mis ei klapi:** mida ootasite, mida saite, mida tegite.

Igal kirjel on kuupäev ja kes olid kohal.

## 3D printimine: Fusioni ja prindifailid

Iga prinditud detaili kohta peab repos olema Fusioni fail (`.f3d` või `.f3z`), STL ja `.3mf`.

| Detail | `.f3d` / `.f3z` | STL | `.3mf` / bgcode | Parandus |
| :--- | :---: | :---: | :---: | :--- |
| Kuup 0,1 mm | ✓ `cubefinalfinalmaybev3.f3d` | ✓ | ✓ | STL-id `kuub`, `Cube5x5`, `Cube5x52` on 0 mm lõtkuga. Kirjutage, milline on milline |
| Kuup 0,2 mm | ✗ | ✗ | ✗ | Printige ära. Praegu on "vähemalt 0,2" oletus |
| Paindlik tükk | ✓ | ✓ | ✓ | — |
| Pastakahoidik v2 (108 mm) | ✗ | ✓ | ✗ | Fusioni faili ei ole. `pastakahoidja2.f3d` ja `pastakahoidja2.3mf` sees on mõlemas v3 kuju (82 mm) |
| Pastakahoidik v3 (82 mm) | ✓ aga nimega `pastakahoidja2.f3d` | ✓ | ✓ aga nimega `pastakahoidja2.3mf` | Parandage nimed |
| Klaasi sisendhoidik | ✓ `lab2_models.f3z` sees | ✓ | ✗ | **Mudel on 30 mm klaasi jaoks** (`glass_width = 30 mm`, pesa 30,6 mm). Labori klaas on 24 mm. Parandage parameeter, printige uuesti |
| Kalibreerimiskast 1×1 (41,2 × 41,2 × 20) | ✗ | ✓ | ✓ | Lisage f3d |
| `lab2_bin_1x1_legs` | ✓ f3z sees nimega `lab2_bin_1x1_gridify` | ✓ | ✗ | — |
| Atomi / aku hoidik 2×2 | ✓ f3z sees: `aku ja atom`, `(~recovered) (Copy)`, `vol2Toomas` | ✗ | ✗ | Kolm versiooni, mis on mis? Printimata? Kirjutage |
| Tööjaam, väljund, praak | ✗ | ✗ | ✗ | Printimata. Kirjutage, miks |
| Veebikaamera tala v2/v3 | ✓ | ✓ | ✓ | Kirjutage, mis muutus v2 → v3 (+10 g, +1 h 23 min) |
| `L_front_pos`, C920 proov | ✓ | ✓ / ✗ | ✓ | C920 bgcode on repo juurkaustas, tõstke `3d-printing/lab2/` alla |
| `Kamera holder.stl` | ✓ f3z sees | ✓ | ✗ | Mis see on? Mudelis on ka peidetud tühi keha |
| XIAO tööriistakaamera kinnitus | ✗ | ✗ | ✗ | Puudub. Tehke või selgitage |

- [ ] `lab2_models.f3z` on koost `lab2_2x2_grid vol2Toomas`, ja selles on 6 disaini: klaasi sisendhoidik, `lab2_bin_1x1_gridify`, `Kamera holder`, kolm 2×2 hoidikut. Kirjutage README-sse, mis on mis.
- [ ] `big_cameraholder_alumine_copy` ja `L_front_pos` on ilma ajaloota (direct) mudelid. Neid ei saa parameetritega muuta.
- [ ] Fotod: prinditud detailid ja hoidik robotil. Praegu ei ole repos ühtki fotot.

## Mõõtmata asjad: mõõta või selgitada

### 3D printimine L1
- [ ] Kuubi lõtk: mis kinni sulas, mis pöörles. Number mm-ites, külje kohta või läbimõõdu kohta.
- [ ] Paindlik tükk: kuni mitu mm tuleb tagasi, kust jääb kõveraks, kus murdub.
- [ ] Pastakahoidik: mitu mm pastakas üles annab. Tõend, et hoidik oli robotil ja joonistas tähe.

### 3D printimine L2
- [ ] `refit_test.csv`: 5 ringi × 4 klaasi. Praegu on tühi mall.
- [ ] Kalibreerimine: nihe, kauge ruudu viga, Z. Kalibreerimiskastile on vaja keskpunkti risti.
- [ ] `layout.md` "mõõdetud" veerg: Atom, klaas, aku nihikuga.
- [ ] Pesa mõõt: `layout.md` ütleb 24,4 mm, Fusioni mudel ja STL on 30,6 mm (30 mm klaasi jaoks). Klaas on 24 mm.
- [ ] Tööriista kaal enne ja pärast kaamerat. Veebikaamera kõrgus ja värisemine pikslites.
- [ ] `layout.md` ja robotitarkvara (`config.json`, `cells.json`) kasutavad eri ruute. Tehke üheks.

### Andmehõive L1
- [ ] 100 Hz logi, 10 s = umbes 1000 rida, veerud `t_ms,adc,p_kpa,pump`. Praegu on logi 1,35 Hz (12 × 20 ms + 500 ms rea kohta).
- [ ] Multimeeter vs ADC kolmes punktis.
- [ ] Müra LSB-des, pump väljas ja sees. Spekter: notebookis ei ole ühtki väljundit.
- [ ] Tehase targa kasti logi ja selle 5 numbrit.
- [ ] `pump_control.md`: riba, väljas olemise aeg, käivitusi minutis, 10 haaret, USB tõmbamise katse.
- [ ] `sensor_choice.md`.
- [ ] README rõhud: 315 − 96 = 219, mitte 230. 29 − 96 = −67, mitte −74.
- [ ] Toide: koodis 5,06 V, multimeeter 5,01 V. Parandage kood või kirjutage, miks nii.

### Andmehõive L2
- [ ] Iga mõõdetud punkti (0,300 / 0,963 / 2,800 V) kõrvale arvutatud väärtus ja anduri pinge samal hetkel.
- [ ] 30 + 30 pulssi `raw` ja `opamp` kanalis, spektrid kõrvuti, SNR dB-des enne ja pärast.
- [ ] Pooliku haarde katse: mitu sekundit, enne kui poolik on korralikust eristatav.
- [ ] `pump_control.md`: kõik lahtrid on "puudub".
- [ ] Lause "kuidas me edaspidi sihtvahemikku valime".
- [ ] Potentsiomeeter: kontrollige võimendust. Liuguri takistus (umbes 8,5 kΩ) läheb 100k-ga kokku, nii et päris võimendus on umbes 1,34, mitte 1,37. 100 Hz püsivara arvutab 1,37-ga.

### Nutilahendused L1
- [ ] Captive portal: repos ei ole. Tehke või selgitage, miks mitte.
- [ ] `latency.csv`: 30 vajutust, Atom saatis → jaam sai → robot sai käsu.
- [ ] `pick_test.csv`: `picked_up` ja `placed_correctly` on tühjad.
- [ ] `letters.md`, `letter_channel.md`, `atom_page.md`.
- [ ] draw.io: näitab WiFi-d, kood kasutab USB serialit. Joonistage nii, nagu päriselt töötab.
- [ ] Arvuti IP: README-s .1, CHECKLIST-is .50.

### Nutilahendused L2
- [ ] Tähe töö: `atom_bridge.py` ootab 1,5 s ja vastab "done", robot ei joonista. Ühendage L1 joonistajaga või kirjutage, et see on tühi koht.
- [ ] `data/sequences.json` on `{}`: presetid ei tööta.
- [ ] Latentsus: 30 sõnumit 1 s ja 5 s küsimisvahega, kaamerateta ja kaameratega.
- [ ] Katkestus keset tööd, Atom lahti ühendatud, telefon väljaspool kooli võrku (ekraanipilt).
- [ ] Kaamerad: viide, kaadrisagedus, ribalaius.
- [ ] `droplet_setup.md`: nginx, HTTPS ja lahtised pordid on kirjutamata, praegu ütleb "ainult 22". DNS aadress on `server_api.md`-s ja `droplet_setup.md`-s erinev.
- [ ] Ohutuskokkulepe, draw.io, uuesti ehitamise aeg.
- [ ] Atomi lehele parool. AP parool `atoms3r123` on repos, vahetage ära.
