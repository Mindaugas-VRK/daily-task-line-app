# Daily Task Line – įdiegimas

Programėlė veikia naršyklėje ir įsidiegia kaip programa kompiuteryje ir telefone. Kiekvienas workspace saugomas atskirai: **tik šiame įrenginyje** arba **savo Google paskyros Drive** (pvz., Personal → asmeninis Gmail, Work → darbo paskyra).

Pirmą kartą atidarius yra tik **Personal**. Kitus workspace'us susikuriate patys (**+ Workspace**). Jų sąrašas saugomas tik tame įrenginyje.

Viską reikia padaryti vieną kartą, užtrunka apie 15 minučių.

---

## 1. Įkelkite programėlę į internetą (GitHub Pages, nemokamai)

1. Prisijunkite arba užsiregistruokite <https://github.com>.
2. Spauskite **+ → New repository**. Pavadinimas, pvz., `tasks`, pasirinkite **Public** ir spauskite **Create repository**.
3. Spauskite **uploading an existing file** ir nutempkite visus šio aplanko failus (`index.html`, `config.js`, `sw.js`, `manifest.webmanifest` ir visus `.png`). Tada **Commit changes**.
4. **Settings → Pages**. Prie **Branch** pasirinkite `main` ir `/ (root)`, tada **Save**.
5. Po minutės ar dviejų viršuje pasirodys nuoroda, pvz., `https://jusu-vardas.github.io/tasks/`. Tai jūsų programėlės adresas.

Saugumas: viešas yra tik programos kodas. Užduotys į GitHub nepatenka, jos lieka jūsų įrenginyje arba jūsų Google Drive.

## 2. Gaukite Google prisijungimo raktą (Client ID)

Darykite prisijungę prie **asmeninės** Google paskyros.

1. Atidarykite <https://console.cloud.google.com> ir sukurkite naują projektą (viršuje projekto pasirinkimas → **New project**), pvz., `Daily Task Line`.
2. **APIs & Services → Library**: suraskite **Google Drive API** ir spauskite **Enable**.
3. **Google Auth Platform** (arba **OAuth consent screen**) → **Get started**:
   - App name: `Daily Task Line`, support email: jūsų el. paštas;
   - Audience: **External**;
   - Contact: jūsų el. paštas → **Create**.
4. **Audience → Test users → Add users**: įrašykite **visas** paskyras, kurias jungsite (asmeninį Gmail ir darbo el. paštą).
5. **Data access → Add or remove scopes**: pažymėkite `.../auth/drive.file` („See, edit, create and delete only the specific Google Drive files you use with this app“) → **Update → Save**.
6. **Clients → Create client**:
   - Application type: **Web application**;
   - **Authorized JavaScript origins → Add URI**: `https://jusu-vardas.github.io` (be `/tasks` ir be `/` gale);
   - **Create**. Nukopijuokite **Client ID** (atrodo kaip `123…-abc….apps.googleusercontent.com`).
7. GitHub repozitorijoje atidarykite `config.js`, spauskite ✏️, įklijuokite Client ID tarp kabučių ir spauskite **Commit changes**:
   ```js
   googleClientId: "123…-abc….apps.googleusercontent.com",
   ```

Programėlė mato **tik tuos Drive failus, kuriuos pati sukūrė**, o ne visą jūsų Drive.

## 3. Įsidiekite

- **Kompiuteryje (Chrome arba Edge):** atidarykite nuorodą ir spauskite įdiegimo ikoną adreso juostoje arba **Install app** puslapio apačioje.
- **Mac Safari:** **File → Add to Dock**.
- **iPhone:** atidarykite nuorodą **Safari** → Share → **Add to Home Screen**.
- **Android:** Chrome → ⋮ → **Install app** (arba **Add to Home screen**).

## 4. Prijunkite workspace'us prie Google

1. Atidarykite **Personal** skirtuką → **Sync with Google Drive** → pasirinkite asmeninę paskyrą.
2. Jei reikia darbo workspace'o: **+ Workspace** → pavadinimas, pvz., `Work` → **Create** → **Sync with Google Drive** → pasirinkite darbo paskyrą.
3. Pirmą kartą Google parodys „Google hasn't verified this app“. Tai normalu, nes programėlę sukūrėte jūs: **Continue**, tada leiskite prieigą prie Drive failų.

Kiekvienas workspace Drive'e turi savo failą, pvz., `Daily Task Line – Personal.json`. Ranka jo netaisykite.

**Naujame įrenginyje:** atidarykite programėlę, pasirinkite skirtuką ir spauskite **Sync with Google Drive** su ta pačia paskyra. Užduotys atsiras. Workspace'ą, kurį sukūrėte patys, pirma sukurkite tokiu pačiu pavadinimu, tada prijunkite: failas susiejamas pagal workspace'o pavadinimą.

## 5. Arba saugokite faile savo kompiuteryje

Kompiuteryje (Chrome arba Edge) workspace'ą galima saugoti savo `.json` faile: **Settings → File on this computer** arba viršuje **Use a file on this computer**, tada pasirinkite failą. Jei failo dar nėra, spauskite **Create a new file**.

- Tinka failas, kurį programėlė sukūrė anksčiau, pvz., iš Google Drive atsisiųstas `Daily Task Line – Personal.json`. Jo užduotys sujungiamos su esamomis.
- Kitokio JSON failo programėlė neprijungs ir nepakeis.
- Laikykite failą Dropbox, OneDrive ar iCloud Drive aplanke, ir kitame kompiuteryje galėsite pasirinkti tą patį failą.
- Iš naujo paleidus naršyklę, ji gali paprašyti leidimo dar kartą. Viršuje paspauskite **Allow access**. Iki tol pakeitimai saugomi įrenginyje.
- Telefone ir Safari ši galimybė neveikia. Ten naudokite Google Drive.

## Ką verta žinoti

- **Prisijungimas galioja apie valandą.** Po to viršuje atsiras **Reconnect**: vienas paspaudimas. Pakeitimai per tą laiką neprarandami, jie išsisaugo įrenginyje ir nusiunčiami prisijungus.
- **Paskyros nesusimaišo.** Jei jungdamiesi pasirinksite ne tą paskyrą, programėlė to neleis. Paskyrą galima pakeisti tik per **Settings → Switch account**.
- **Darbo paskyra:** jei įmonės Google administratorius blokuoja nepatvirtintas programėles, darbo workspace'ui pasirinkite **This device only** (Settings) arba paprašykite administratoriaus leidimo.
- **Klientai (Account):** pridėdami užduotį, laukelyje **Account** įrašykite kliento pavadinimą (siūlomi jau naudoti). Veikia kaip Category: eilutėje rodoma žymė, virš sąrašo galima filtruoti pagal klientą ir kategoriją kartu, o užduotyje ir tvarkaraštyje klientą galima pakeisti. Didžiosios ir mažosios raidės nesvarbios: „acme“ taps „Acme“.
- **Next actions (sekantys žingsniai):** atidarę užduotį, spauskite **+ Next action** ir surašykite tiek žingsnių, kiek reikia: kiekvienam data, laikas (nebūtina) ir ką daryti. Enter teksto laukelyje prideda kitą žingsnį. Dabartinis žingsnis (anksčiausia data, be datos – gale) paryškintas: pagal jį rodomi „Act today“, „Next action missed“ ir priminimai. Padarę pažymėkite varnelę: žingsnis nusileidžia žemyn su data, o dabartiniu tampa kitas. Nuėmus varnelę, žingsnis grįžta. Eilutėje matosi, pvz., „Next: Call Jonas (+2)“ ir ☑ 1/3. Ankstesni Description sąrašai (checklist) automatiškai tapo Next actions.
- **Darbo laikas (Work log), kaip Jira „Log work“:** atidarę užduotį, apačioje įrašykite sugaištą laiką (pvz., `1h 30m`, `45m`, `1.5h`, `1d` = 8h), datą ir ką darėte, tada **Log time** arba Enter. Eilutėje matosi ⏱ suma, viršuje – kiek užregistruota šiandien.
- **Nuorodos (Links), kaip Jira:** atidarę užduotį, laukelyje **Links** įrašykite kitos užduoties pavadinimą (siūlomi variantai) arba įklijuokite interneto adresą ir spauskite Enter. Ryšys su užduotimi matosi abiejose užduotyse, o paspaudus pavadinimą atsidaro ta užduotis (atliktos – archyve). Eilutėje matosi, pvz., 🔗 2.
- **Atlikimo procentai (Completion):** kiekviena užduotis rodo procentą pagal savo statusą: Pending 0 %, Blocked 25 %, In progress 50 %, atlikta 100 %. Skaičius ir savo statusų procentus pakeisite **Settings → Completion by status** (arba užduotyje prie Status spauskite **Change**). Tušti laukeliai procento nerodo. Nustatymai sinchronizuojasi kartu su workspace'u.
- **Suplanuotos užduotys (Scheduled):** skiltyje **Scheduled → + New schedule** nustatote pavadinimą (pažymėjus **Each line is a next action**, kiekviena Description eilutė tampa atskiru žingsniu), pirmą datą ir pasikartojimą (kasdien, kas savaitę, kas mėnesį, kas metus). Užduotis sąraše atsiranda tą dieną, kai atidarote programėlę. Jei programėlės ilgai neatidarėte, sukuriama tik paskutinė praleista užduotis, o ne visos iš eilės.
- **Priminimai:** puslapio apačioje **Turn on reminder notifications**. Kompiuteryje ir Android veikia, kol programėlė atidaryta arba fone. iPhone pranešimai iš tokių programėlių riboti.
- **Atnaujinimas:** įkelkite naujus failus į GitHub. Programėlė atsinaujins kitą kartą ją atidarius.
