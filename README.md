# Örkelljunga Dart Festival 2027

Webbapp för dart-turneringen (gruppspel + slutspel). **Adress:** https://dartfestival.se

- **Schema** (startsida): tider för incheckning, lottning, gruppspel, slutspel och final, med status i realtid.
- **Tabell**: grupptabeller och alla gruppmatcher.
- **Slutspel**: slutspelsträd.
- **Spelare**: följ en spelare och se dennes matcher.
- **Storskärm**: `https://dartfestival.se/#storskarm` på datorn som är kopplad till TV/projektor. Visar lottningen live,
  sedan grupptabellerna och till sist slutspelsträdet. Admin styr lottningen från mobilen (Admin → Starta lottning på storskärm).
- **Admin** (logga in): evenemang, schema, spelare, upplägg (301/501/701, single/double out, legs eller set, bäst av X)
  och resultat (tryck på en match → tryck på slutresultatet).
- Logotyp och grafik finns i `public/brand/` (SVG + PNG i 1024 och 3000 px).
- Testa utan att röra databasen: lägg till `?demo` i adressen.

---

## Konfigurera Firebase steg för steg

### 1. Skapa projektet
1. Gå till https://console.firebase.google.com → **Create a project / Lägg till projekt**.
2. Namn: `Dart-turnering`. Google Analytics behövs inte, så stäng av det → **Create project**.

### 2. Firestore-databasen
1. Vänstermenyn **Build → Firestore Database** → **Create database**.
2. Välj **Standard edition** om du får frågan. Database ID: lämna `(default)`.
3. Location: **europe-north2 (Stockholm)** → Next.
4. Välj **Start in production mode** → **Create**.

### 3. Inloggning (Email/Password)
1. **Build → Authentication** → **Get started**.
2. Fliken **Sign-in method** → **Email/Password** → slå på **Enable** (den översta, inte "Email link") → **Save**.
3. Fliken **Settings** → **User actions** → bocka **ur "Enable create (sign-up)"** → **Save**. Då kan ingen skapa konton själv, bara de du lägger till.
4. Fliken **Settings** → **Authorized domains** → **Add domain** → `pontusdaahl.github.io` → Add.
   (Lägg även till din egen domän när du har köpt den, se nedan.)

### 4. Skapa admin-kontot
1. **Authentication → Users** → **Add user** → din admin-e-post och ett starkt lösenord.
2. Kopiera **User UID** som visas i listan (en lång sträng).
3. **Firestore Database → Data** → **+ Start collection**
   - Collection ID: `admins`
   - Document ID: *klistra in UID:t*
   - Fält: `role` (string) = `admin` → **Save**.

> Tittarkonto behövs inte, eftersom alla får läsa utan inloggning. Vill du ändå ha ett gemensamt
> tittarkonto kan du lägga till det under Users. Det kan bara läsa och syns inte i `admins`.

### 5. Säkerhetsregler
**Firestore Database → Rules** → ersätt allt med innehållet i [`firestore.rules`](firestore.rules) → **Publish**.

Reglerna gör att alla kan *läsa* turneringen men bara konton som finns i `admins` kan *ändra* den.

### 6. Registrera webbappen och klistra in config
1. Kugghjulet → **Project settings** → längst ned **Your apps** → ikonen **`</>`** (Web).
2. Smeknamn: `Dart-turnering`. Firebase Hosting behövs inte, så bocka inte i det → **Register app**.
3. Du får ett block `const firebaseConfig = { apiKey: ..., ... }`. Kopiera värdena.
4. Öppna `public/index.html` och ersätt `firebaseConfig` högst upp i `<script>`-delen (markerat med "1. FIREBASE-KONFIG").
   Värdena är inte hemliga och får ligga i ett publikt repo. Skyddet sköts av säkerhetsreglerna.

### 7. Slå på GitHub Pages
1. Repot på GitHub → **Settings → Pages**.
2. Source: **Deploy from a branch**, Branch: `main` och `/ (root)` → **Save**.
3. Efter någon minut finns appen på https://pontusdaahl.github.io/Dart-turnering/

### 8. Kör turneringen
1. Öppna appen → 🔒 → logga in som admin → fliken **Admin** → **Skapa**.
2. Välj antal grupper, hur många som går vidare och matchformat.
3. Lägg till spelarna (ett namn per rad) → **Lotta grupper**.
4. Tryck på en match för att köra **live-scoring** eller **fylla i resultat**.
5. När gruppspelet är klart: **Starta slutspel**. Gruppettor seedas mot grupptvåor, spelare från
   samma grupp undviks i första omgången, och det blir walk-over om antalet inte går jämnt upp.

Förslag för 20–32 spelare: **4 grupper, 2 vidare** ger kvartsfinal (8 spelare), och **8 grupper, 2 vidare** ger åttondelsfinal (16 spelare).

---

## Egen domän (Loopia) + hosting på Cloudflare

Appen använder bara relativa sökvägar och fungerar därför direkt på vilken domän som helst.

### 1. Köp domänen i Loopia
Köp domänen som vanligt i Loopia, t.ex. `dindoman.se`.

### 2. Lägg domänen i Cloudflare (DNS)
1. Cloudflare → **Add a domain** → skriv domänen → välj gratisplanen (**Free**).
2. Cloudflare visar två namnservrar, t.ex. `xxx.ns.cloudflare.com` och `yyy.ns.cloudflare.com`.
3. Loopia Kundzon → domänen → **Namnservrar / DNS** → välj egna namnservrar → klistra in Cloudflares två → spara.
4. Vänta tills Cloudflare visar domänen som **Active** (oftast inom en timme, ibland upp till ett dygn).

### 3. Publicera appen på Cloudflare
1. Cloudflare → **Workers & Pages** → **Create application** → importera repot `Dart-turnering` från GitHub.
2. Låt standardvärdena stå kvar: Build command tomt, Deploy command `npx wrangler deploy`.
   Filen `wrangler.jsonc` talar om att innehållet i mappen `public/` ska publiceras.
3. **Deploy**. Appen hamnar på `https://dart-turnering.<ditt-konto>.workers.dev`.
   Varje push till `main` publiceras sedan automatiskt.

### 4. Koppla domänen
1. Projektet → **Settings → Domains & Routes** → **Add → Custom domain** → t.ex. `dart.dindoman.se` (eller `dindoman.se`).
2. Cloudflare skapar DNS-posten och HTTPS-certifikatet automatiskt.

### 5. Firebase
**Authentication → Settings → Authorized domains** → lägg till den egna domänen (t.ex. `dart.dindoman.se`)
och gärna även `workers.dev`-adressen.

GitHub Pages behövs då inte. Hoppa över steg 7 ovan.
