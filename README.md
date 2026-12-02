# Blackjack-akademin

Svensk utbildningsapp för blackjack (strategi, korträkning, träning, examination) med **riktiga multiplayer-bord och en veckotävling med Competitive Points (CP)**. Allt spelas med virtuella pengar – ingen riktig spelverksamhet.

Projektet består av **två delar**:

| Del | Mapp | Vad det är |
|---|---|---|
| **Klient** (det du ser) | `client/index.html` | En enda HTML-fil med all kod och design. Behöver ingen byggprocess. Kan öppnas direkt i webbläsaren eller läggas på valfri statisk webbplats. |
| **Server** (backend) | `server/` | Node.js-program som äger konton, lösenord, tävlingssaldon, CP, XP och multiplayer-borden. Prata med klienten via WebSocket. Sparar allt i filer på disken (**ingen separat databas behövs**). |

```
Webbläsare (client/index.html)  ──WebSocket (wss://)──►  Server (Node.js, server/)  ──►  Filer på disk (STORE_DIR)
```

> **Ärlig status:** allt är testat lokalt (riktiga WebSocket-anslutningar och en riktig webbläsare på samma dator). Servern har **inte** körts på en publik adress, med riktig domän/TLS eller på riktiga enheter. Se [Vad som är testat](#vad-som-är-testat).

---

## Innehåll

```
client/index.html        Klienten (version V22.1), en fil
server/                  Servern (Node.js). server.js är startfilen
  deploy/                Dockerfile, Caddy (HTTPS), systemd, deploy-/rollback-skript, admin-setup.js
  test-*.js              Serverns automatiska tester
  package.json           Beroenden (endast "ws")
tests-client/            Webbläsartester (kräver Playwright/jsdom, se nedan)
tests-needing-old-versions/  Två tester som kräver äldre serverversioner (se README där)
docs/                    Alla rapporter och guider (säkerhet, migrering, admin, CP-regler, tester …)
.env.example             Exempel på inställningar (inga riktiga hemligheter)
.gitignore               Ser till att hemligheter och data aldrig hamnar i git
```

## Krav

* **Node.js 22** (18 eller nyare fungerar enligt `package.json`, men det är 22 som testats). Ladda ner från nodejs.org.
* Ingen databas, inga andra tjänster. För driftsättning med HTTPS behövs en server (VPS), en domän och t.ex. Docker eller Caddy.

---

## 1. Kör allt på din egen dator (rekommenderat första steg)

```bash
cd server
npm ci                       # installerar beroendet "ws"
mkdir -p ../local-data       # mapp där servern sparar sin data (ignoreras av git)
STORE_DIR=../local-data node server.js
```

Servern lyssnar nu på port 8080. Kontrollera: öppna <http://127.0.0.1:8080/health> – du ska se `"ok":true` och `"version":"22.1.0"`.

Öppna sedan `client/index.html` i webbläsaren (dubbelklicka). Gå till **Konto**, skriv serveradressen `ws://127.0.0.1:8080`, tryck **Anslut** och sedan **Registrera**.

*Windows:* sätt variabeln på ett annat sätt, t.ex. i PowerShell `$env:STORE_DIR="..\local-data"; node server.js`.

Utan server fungerar träning, lektioner och bordssimulatorn ändå (lokalt läge); konton, topplista och tävling kräver servern.

### Första administratör
Administratörsrollen kan aldrig fås via registrering. Tre säkra sätt (detaljer i `docs/V22-1-ADMIN-ACCESS.md` och `docs/V22-1-ANTE-SETUP.md`):

* **Nytt konto vid första start:** `ADMIN_BOOTSTRAP_USER=Namn ADMIN_BOOTSTRAP_PASSWORD_FILE=/sökväg/till/fil node server.js` (filen innehåller bara lösenordet, minst 12 tecken).
* **Gör ett befintligt konto till admin (och döp om det):** stoppa servern och kör
  `node deploy/admin-setup.js --data ../local-data --list` (se konton) och därefter
  `node deploy/admin-setup.js --data ../local-data --from DittNamn --name Ante`.
  Verktyget tar en säkerhetskopia, ändrar aldrig lösenord och stannar om namnet redan är taget.
* **Glömt admin-lösenord:** se `docs/V22-1-ADMIN-ACCESS.md`, avsnitt C.

Som admin: **Konto → Administration → Hitta mitt konto** låter dig lägga till/dra av tävlingspengar på ditt eget konto.

---

## 2. Lägg projektet på GitHub (för nybörjare)

1. Skapa ett konto på github.com och klicka **New repository**. Namn t.ex. `blackjack-akademin`. Välj **Private** om du inte vill visa koden. Kryssa **inte** i "Add a README" (det finns redan ett).
2. Packa upp ZIP-filen på din dator.
3. **Alternativ A – GitHub Desktop (enklast):** installera GitHub Desktop → *File → Add local repository* → välj mappen → *Publish repository*.
4. **Alternativ B – kommandoraden:**
   ```bash
   cd blackjack-akademin
   git init
   git add .
   git status        # kontrollera att ingen .env, secret.key eller data-mapp finns med
   git commit -m "Blackjack-akademin V22.1"
   git branch -M main
   git remote add origin https://github.com/DITT-ANVÄNDARNAMN/blackjack-akademin.git
   git push -u origin main
   ```
5. Dra **inte** och släpp mappen i webbläsaren: GitHubs webbuppladdning tar högst 100 filer åt gången och projektet har fler.

> Lägg aldrig lösenord, `.env`, `secret.key` eller serverns datamapp i git. `.gitignore` skyddar mot det, men dubbelkolla med `git status` före varje push. Om en hemlighet ändå hamnar på GitHub räcker det **inte** att radera filen – byt hemligheten.

Licens: `server/package.json` anger `UNLICENSED` (alla rättigheter förbehållna). Lägg till en `LICENSE`-fil om du vill att andra ska få använda koden.

---

## 3. Driftsättning med riktig backend-server

Kort översikt – full guide med alla inställningar: `docs/SERVER-DEPLOY.md`, `docs/V22-DATABASE-MIGRATIONS.md` och `server/deploy/`.

**Du behöver:** en VPS (Linux), en domän som pekar på den, och beständig disk. Kör **en** serverinstans per datakatalog (skala inte ut; servern tar ett lås och vägrar start om en annan kör).

### Inställningar (miljövariabler)
Kopiera `.env.example` och fyll i. De viktigaste:

| Variabel | Betydelse |
|---|---|
| `STORE_DIR` | Katalog där all data sparas (konton, saldon, tävling). **Säkerhetskopiera den.** |
| `SERVER_SECRET` | Hemlig nyckel (minst 16 tecken) som signerar inloggningar. Byt aldrig utan att veta konsekvensen (alla loggas ut). |
| `ALLOWED_ORIGINS` | Adressen där klienten ligger, t.ex. `https://spela.example`. Obligatoriskt i drift. |
| `TRUST_PROXY` | `1` bakom Caddy/nginx. |
| `PORT` | Standard 8080. |
| `BACKUP_DIR`, `BACKUP_PASSPHRASE`, `BACKUP_INTERVAL_MS` | Automatiska krypterade säkerhetskopior. |

`node server.js --check-config` kontrollerar inställningarna utan att starta.

### Alternativ A: Docker (Caddy ger automatiskt HTTPS)
```bash
cd server
cp deploy/staging.env.example deploy/staging.env     # fyll i; staging.env får ALDRIG läggas i git
sh deploy/gen-secrets.sh                              # skriver ut nya slumpade hemligheter att klistra in
docker compose -f deploy/docker-compose.staging.yml --env-file deploy/staging.env up -d --build
```
`STAGING_HOST` i env-filen ska vara din domän. (Filen heter "staging" men fungerar som utgångspunkt för drift. Docker-avbildningen har byggts och provkörts utanför Docker men **inte** i en riktig Docker-miljö här – se status.)

### Alternativ B: systemd (utan Docker)
Se `server/deploy/blackjack.service`, `server/deploy/deploy.sh` och `server/deploy/rollback.sh` (releasemappar, hälsokontroll, automatisk återgång). Lägg TLS-terminering (Caddy/nginx) framför – klienten kräver `wss://` när sidan ligger på `https://`.

### Klienten
`client/index.html` är en statisk fil. Lägg den på valfri statisk värd (Netlify, Cloudflare Pages, GitHub Pages m.fl.; vissa kräver att filen ligger i rotmappen eller en särskild mapp – flytta/kopiera den vid behov). Skriv in serveradressen `wss://din-server` i appen under **Konto**, och sätt `ALLOWED_ORIGINS` till klientens adress.

### Backup och återställning
Servern kan göra krypterade säkerhetskopior (`BACKUP_*`). Återställning och rollback mellan versioner: `docs/V22-DATABASE-MIGRATIONS.md`. Ta alltid en kopia av `STORE_DIR` före uppgradering.

---

## 4. Tester

Serverns tester (inga extra beroenden, kör efter `npm ci` i `server/`):
```bash
cd server
node test-ws.js
node test-v22-accounts.js        # konton och lösenord
node test-v22-admin.js           # administration
node test-v22-cp.js              # CP-utdelning
node test-v22-1-admin.js         # admin-konto och eget tävlingssaldo
node test-v22-1-setup.js         # deploy/admin-setup.js
```
Fler: `test-v22-security.js`, `test-v22-backup.js`, `test-v21-*.js` m.fl. (migrerings- och rollbacktesterna ligger i `tests-needing-old-versions/`). Varje fil skriver `N/N godkända` när den är klar.

Klientens tester (webbläsare):
```bash
cd tests-client
npm install
npx playwright install chromium
node blackjack-tests.js                 # spelmotor/regler i jsdom
node blackjack-v22-ui-tests.js          # kontoflöden och admin i riktig webbläsare
node blackjack-v22-1-ui-tests.js        # admin lägger till eget tävlingssaldo
```

## Vad som är testat

* **Testat (lokalt):** över 2 300 spelmotorkontroller, serverns konto-, admin-, CP-, säkerhets-, migrerings-, backup- och rollbacktester samt webbläsartester mot en riktig serverinstans (inkl. omstart och mobilbredd 320 px).
* **Inte testat:** körning på publik server/riktig domän, riktig TLS, riktiga mobila enheter, flera samtidiga serverinstanser, externt penetrationstest.
* Den fullständiga regressionskörningen (V1–V22.1) blev inte helgrön i en enda körning; tidskänsliga tester är dokumenterade i `docs/V22-1-REGRESSION.md`.

Mer: `docs/V22-1-FINAL-REPORT.md` (senaste versionen), `docs/V22-SECURITY-REPORT.md`, `docs/V22-CP-RULES.md`, `docs/V22-ADMIN-GUIDE.md`.
