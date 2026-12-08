# NGINX README dokumentacijos vertinimas

**Vertinamas dokumentas:** [nginx/README.md](https://github.com/nginx/nginx/blob/master/README.md)
**Tikslinė auditorija:** pradedantieji NGINX naudotojai
**Vertinimo kriterijai:** struktūra, turinys, aiškumas, organizacija, vizualinės priemonės

## 1. Apžvalga

NGINX README yra įvadinis dokumentas, skirtas supažindinti pradedančiuosius su NGINX: kas tai yra, kaip veikia, kaip jį įdiegti (iš paketų ir iš šaltinio kodo) ir kur ieškoti pagalbos. Pats dokumentas nurodo, kad detaliai informacijai reikia naudoti pilną dokumentaciją nginx.org.

Bendras įspūdis: dokumentas gerai struktūruotas ir aiškus, bet daugiausia veikia kaip nuorodų rinkinys, o ne savarankiška mokymosi medžiaga.

## 2. Stiprybės

### Struktūra ir organizacija
- Pradžioje pateiktas išsamus turinys (Table of contents).
- Logiška skyrių eilė: apžvalga → veikimas → diegimas → pradžia → kompiliavimas → pagalba → licencija.
- Aiškiai atskirti du diegimo būdai: paruošti paketai ir kompiliavimas iš šaltinio.

### Aiškumas
- Pirmame sakinyje trumpai paaiškinta, kas yra NGINX, ir kaip tariamas pavadinimas.
- Aiškiai nurodyta, kam dokumentas skirtas, ir kur rasti išsamesnę informaciją.
- Svarbios pastabos išskirtos GitHub žymėmis (`Important`, `Tip`, `Note`, `Warning`).

### Turinys
- Komandos pateiktos kodo blokuose, jas galima kopijuoti.
- Yra patikrinimo žingsnis (`curl localhost` ir tikėtinas rezultatas).
- Pateiktos nuorodos į changelog, licenciją, palaikymo ir indėlio (contributing) gaires.

## 3. Silpnybės ir tobulintinos vietos

1. **Beveik nėra vizualinių priemonių.** Nėra diagramų ar ekrano nuotraukų. Ypač trūksta master/worker procesų veikimo schemos.
2. **Nėra konfigūracijos pavyzdžio.** Rašoma, kad NGINX konfigūruojamas direktyvomis, bet nėra nė vieno `nginx.conf` pavyzdžio.
3. **Daug skyrių yra tik nuorodos.** Skyriai apie SSL/TLS, apkrovos balansavimą, užklausų ribojimą ir talpyklą (caching) tik nukreipia į kitus puslapius ir pačiame README nieko nemoko.
4. **Linux diegimo skyriuje nėra konkrečių komandų.** Aprašomas procesas, bet pačių žingsnių skaitytojas turi ieškoti kitur.
5. **Pavyzdžiai tik Debian/Ubuntu (`apt`).** Nėra RHEL/CentOS (`dnf`), Alpine ar macOS instrukcijų.
6. **Trumpi Windows ir FreeBSD skyriai.** Svarbus Windows apribojimas (tik Proof-of-Concept) paminėtas pastraipos viduryje.
7. **Nėra trikčių šalinimo (Troubleshooting) skyriaus.** Nepaaiškinta, ką daryti, kai užimtas 80 prievadas, serveris nepasileidžia, kaip skaityti žurnalus.
8. **Nėra terminų žodynėlio.** Pradedančiajam gali būti nesuprantami terminai (reverse proxy, API gateway, directive, upstream).
9. **Nėra greitos pradžios (Quick start).** Iki pirmo veiksmo reikia perskaityti daug teksto.
10. **Trūksta pagrindinių valdymo komandų.** Nepaminėta, kaip sustabdyti ar perkrauti serverį (`nginx -s stop`, `nginx -s reload`).

## 4. Pasiūlymai tobulinti

| Problema | Pasiūlymas |
|---|---|
| Nėra diagramų | Pridėti master/worker procesų ir užklausos kelio diagramą |
| Nėra konfigūracijos pavyzdžio | Pridėti minimalų `nginx.conf` su vienu `server` ir `location` bloku |
| Skyriai tik su nuorodomis | Prie kiekvieno pridėti trumpą (5-10 eilučių) veikiantį pavyzdį |
| Tik `apt` komandos | Pridėti `dnf`, `apk` ir `brew` variantus |
| Nėra Troubleshooting | Pridėti 3-5 dažniausias klaidas, sprendimus ir žurnalų vietas |
| Nėra Quick start | Po įžangos pridėti 3 žingsnių greitą paleidimą |
| Nėra žodynėlio | Pridėti trumpą pagrindinių terminų žodynėlį |
| Trūksta valdymo komandų | Pridėti `nginx -s stop/reload/quit` ir `nginx -t` aprašymą |

## 5. Išvada

README yra aiškus, logiškai sudarytas ir tinka kaip įvadas bei nuorodų žemėlapis. Pagrindiniai trūkumai: nėra vizualinių elementų, praktinių pavyzdžių ir trikčių šalinimo dalies. Pridėjus diagramas, minimalią konfigūraciją, Quick start ir Troubleshooting skyrių, dokumentas taptų visiškai savarankišku pradedančiojo vadovu.
