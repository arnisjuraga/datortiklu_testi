# Datortīklu testi

Vienkārša testēšanas platforma par datortīklu tēmām. Katrs dalībnieks izveido
kontu (vārds, uzvārds, e-pasts, parole), tad kārto testus — rezultāti tiek
saglabāti. Katrs
dalībnieks redz tikai savus rezultātus; visu dalībnieku rezultāti redzami tikai
admin panelī.

## Struktūra

- `data/tests.json` — testu reģistrs (id, nosaukums, apraksts, jautājumu fails)
- `data/<test-id>.json` — konkrēta testa jautājumi
- `server/` — Express serveris + SQLite (better-sqlite3)
- `public/` — statiskais frontend (vārda reģistrācija, testu saraksts, testa lapa)

Katrs tests ir pieejams pa savu URL: `/testi/<test-id>` (piem. `/testi/kabeli`).

## Jauna testa pievienošana

1. Izveido `data/<jauns-id>.json` ar jautājumu masīvu:
   ```json
   [
     { "q": "Jautājuma teksts?", "opts": ["A", "B", "C", "D"], "a": 1 }
   ]
   ```
   (`a` ir pareizās atbildes indekss masīvā `opts`, sākot no 0.)
2. Pievieno ierakstu `data/tests.json`:
   ```json
   { "id": "jauns-id", "title": "Testa nosaukums", "description": "...", "file": "jauns-id.json" }
   ```
3. Viss cits (UI, reģistrācija, rezultāti) darbojas automātiski.

### Attēls un dropdown atbildes (piem. shēmu simbolu atpazīšana)

Testam `data/tests.json` ierakstā var pievienot `"answerType": "dropdown"` —
tad atbilžu poga-saraksts tiek aizstāts ar meklējamu (autocomplete) lauku.
Katram jautājumam papildus var pievienot `"image": "/img/.../fails.svg"` —
attēls parādās virs jautājuma teksta gan testa lapā, gan atbilžu apskatē.
`opts`/`a` shēma paliek tā pati — vienkārši ērtāk parādīt garu variantu
sarakstu kā meklējamu lauku, nevis pogas. Skat. `data/elektrika.json` un
`public/img/elektrika/*.svg` piemēram (vājstrāvas komponenšu simboli).

### Jaukts tests ("Sesija")

`data/sesija.json` ir fiksēts 45 jautājumu komplekts, kas vienreiz nejauši
izvēlēts no visu pārējo testu jautājumiem. Visiem pildītājiem jautājumi ir
vienādi, atšķiras tikai to secība. Tā ir kopija: ja maina avota testus,
Sesija nemainās. Jautājumiem var būt papildu lauki `"topic"` (tēmas
nosaukums, redzams virs jautājuma un atbilžu apskatē) un `"answerType"`
(piem. `"dropdown"` elektrības simboliem), kas aizstāj testa kopējo
`answerType`.

## Konti un pieslēgšanās

- Reģistrācijā jānorāda vārds, uzvārds, e-pasts (tas ir arī lietotājvārds) un
  parole (vismaz 8 simboli, jāievada divreiz). E-pastam jābūt unikālam; vārds
  un uzvārds drīkst sakrist citiem dalībniekiem.
- Paroles glabājas tikai kā `scrypt` jaucējvērtība ar sāli.
- Pēc pieslēgšanās serveris iestata `httpOnly` sīkdatni `dt_session` (derīga
  30 dienas); datubāzē glabājas tikai tās SHA-256 jaucējvērtība.
- Pēc 10 neveiksmīgiem pieslēgšanās mēģinājumiem 15 minūšu laikā konkrētajam
  e-pastam no tās pašas IP pieslēgšanās uz laiku tiek bloķēta.
- Paroles atjaunošana pa e-pastu nav — aizmirstas paroles gadījumā admins
  iestata jaunu paroli admin panelī (tas izbeidz visas dalībnieka sesijas).
- Lietotāji no agrākās versijas (tikai vārds, bez e-pasta) paliek datubāzē kā
  "vecie lietotāji": viņu rezultāti saglabājas un redzami adminam, bet ar tiem
  pieslēgties nevar.

## Admin panelis

`/admin` — aizsargāts ar paroli no vides mainīgā `ADMIN_PASSWORD`. Tur var:

- atvērt atsevišķu rezultātu lapu `/admin/rezultati` ar visu dalībnieku
  rezultātiem (vārds, tests, režīms, datums, rezultāts, atzīme) un filtriem pēc
  dalībnieka, testa un režīma. Atzīme ir lineāra 10 ballu skalā (rezultāts / maksimums × 10),
  rādīta ar vienu zīmi aiz komata un noapaļota līdz veselam. Režīms tiek
  saglabāts katram rezultātam iesniegšanas brīdī; rezultātiem, kas saglabāti
  pirms tā ieviešanas, režīms nav zināms. Rezultāti sagrupēti pa dalībniekiem;
  katram testam jaunākais mēģinājums (ņemot vērā filtrus) iezīmēts kā
  "PĒDĒJAIS", un var rādīt tikai tos. Katru rezultātu var atzīmēt kā
  "ievadītu žurnālā" (saglabājas datums), arī visus redzamos pēdējos uzreiz;
  filtrs "Žurnālā" (neievadīti/ievadīti) skatās uz pēdējo mēģinājumu, tāpēc
  pārkārtots tests atkal parādās kā neievadīts;
- "Dalībnieki" sadaļā vecu lietotāju (tikai vārds, bez konta) ar "Pievienot
  kontam" piesaistīt dalībnieka kontam — visi viņa rezultāti pāriet uz kontu
  (oriģinālais lietotājs tiek atcerēts `results.legacy_user_id`). Konts tiek
  ieteikts pēc vārda, bet izvēle jāapstiprina adminam;
- labot dalībnieka vārdu un uzvārdu un iestatīt jaunu paroli ("Dalībnieki"
  sadaļā);
- katram testam ieslēgt/izslēgt pieejamību (izslēgts tests pazūd no publiskā
  saraksta un vairs nav uzsākams, kamēr atkal netiek ieslēgts);
- katram testam pārslēgt režīmu starp **Mācīšanās** un **Kontroldarbs**:
  - *Mācīšanās* — pēc katras atbildes uzreiz redzama pareizā atbilde, drīkst
    mainīt izvēli, kamēr tests nav pabeigts.
  - *Kontroldarbs* — pareizā atbilde netiek rādīta testa laikā, redzams tikai,
    ka jautājums ir atbildēts; drīkst brīvi pārvietoties starp jautājumiem un
    mainīt atbildes, līdz nospiests "Beigt testu".

Katrā testa reizē jautājumu secība tiek sajaukta no jauna.

Iesāktais mēģinājums (sajauktā secība, jau dotās atbildes, pašreizējais
jautājums) tiek saglabāts pārlūkā (`localStorage`) un pārdzīvo nejaušu lapas
pārlādēšanu — pazūd tikai pēc testa pabeigšanas vai apzinātas "Testēt
vēlreiz" nospiešanas. Izlogojoties šie saglabātie mēģinājumi tiek dzēsti, lai
nākamais lietotājs uz koplietota datora tos neredzētu.

## Atbilžu apskate

Katram saglabātajam rezultātam tiek atcerēta arī pati atbilžu secība un
izvēle — pieejama `/rezultati/<id>`. Tur redzams, kāds bija jautājumu klāsts
un secība tam konkrētajam mēģinājumam, ko dalībnieks izvēlējās un vai tas
bija pareizi.

Piekļuve tai ir ierobežota:

- **Admins** (ar `x-admin-password`) redz jebkuru rezultātu vienmēr —
  neatkarīgi no zemāk minētā pārslēga.
- **Pieslēdzies dalībnieks** var redzēt tikai *savus* rezultātus, un tikai
  tad, ja admins konkrētajam testam admin panelī ir ieslēdzis "Atbilžu
  apskate". Pēc noklusējuma tā ir izslēgta.

Kad atbilžu apskate testam ir ieslēgta, sākumlapā pieteiktam dalībniekam
parādās sadaļa "Mani rezultāti" ar visiem viņa pašu mēģinājumiem un saitēm uz
to apskati.

Bez `ADMIN_PASSWORD` iestatīšanas admin panelis ir bloķēts.

## Faili

`/upload` — atsevišķa failu lapa ar savu paroli no vides mainīgā
`UPLOAD_PASSWORD` (admin parole to neatver, un admin panelī faili nav
redzami). Tur var augšupielādēt vairākus failus vai veselas mapes uzreiz
(izvēloties vai ievelkot), tos lejupielādēt un dzēst. Izmēra ierobežojuma nav
— nginx `/api/upload/files` ir `client_max_body_size 0`. Faili glabājas datu
volumē (`uploads/`). Pēc 10 nepareizām parolēm 15 minūšu laikā no vienas IP
piekļuve uz laiku tiek bloķēta. Bez `UPLOAD_PASSWORD` iestatīšanas lapa ir
bloķēta.

## Lokāla izstrāde

```bash
cp .env.example .env   # iestati savu ADMIN_PASSWORD
npm install
npm run dev
```

Serveris uz `http://localhost:3000`.

## Palaišana ar Docker

```bash
cp .env.example .env   # iestati savu ADMIN_PASSWORD
docker compose up -d --build
```

Dati (SQLite datubāze) tiek glabāti Docker volumē `datortiklu-testi-data`,
tāpēc paliek pāri konteinera pārbūvēm/pārstartēšanai.

### Rezerves kopijas

`scripts/backup-db.sh` izveido konsekventu `app.db` kopiju (SQLite online
backup konteinerī) mapē `/home/www/espar.lv/t1/backups/app-auto-*.db` un dzēš
automātiskās kopijas, kas vecākas par 30 dienām (manuālās kopijas netiek
aiztiktas). Palaižams katru dienu ar `t1.espar.lv` lietotāja cron:

```
30 3 * * * /bin/sh /home/www/espar.lv/t1/public_html/scripts/backup-db.sh >> /home/www/espar.lv/t1/log/backup-db.log 2>&1
```

Augšupielādētie faili (`uploads/`) šajā kopijā neietilpst.

### nginx

`deploy/nginx/t1.espar.lv.conf` ir servera nginx konfigurācijas kopija
(`/etc/nginx/sites-available/t1.espar.lv.conf`), ieskaitot
`/api/upload/files` bez izmēra ierobežojuma. Mainot to serverī, atjauno arī šo
kopiju.
