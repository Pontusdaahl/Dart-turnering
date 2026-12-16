# Dart-turnering

Webbapp för en dart-turnering (gruppspel + slutspel) med live-resultat i mobilen.
**Adress:** https://pontusdaahl.github.io/Dart-turnering/

- **Tittare** öppnar länken och ser allt direkt, utan att logga in: live-ställningar, grupptabeller, slutspelsträd och statistik.
- **Admin** loggar in (🔒 uppe till höger) och kan lägga till spelare, lotta grupper, starta slutspel och fylla i resultat (antingen live-scoring kast för kast eller bara antal legs).
- Matchformat: 301 / 501 / 701, single eller double out, bäst av 1–11 legs (separat för gruppspel, slutspel och final).
- Lägg på hemskärmen: Safari → Dela → *Lägg till på hemskärmen* (iPhone), Chrome → ⋮ → *Lägg till på startskärmen* (Android).

Tills Firebase är inlagt körs appen i **demoläge**, där data bara sparas i den egna webbläsaren.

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
4. Öppna `index.html` och ersätt `firebaseConfig` högst upp i `<script>`-delen (markerat med "1. FIREBASE-KONFIG").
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

## Egen domän

Appen använder bara relativa sökvägar och fungerar därför direkt på en egen domän.

1. Köp domänen hos valfri registrar (t.ex. Loopia, One.com, Namecheap eller Cloudflare).
2. Lägg in DNS-poster hos registraren:
   - **Subdomän**, t.ex. `dart.dindoman.se` (enklast, rekommenderas):
     `CNAME`  `dart` → `pontusdaahl.github.io`
   - **Hela domänen**, t.ex. `dindoman.se`: fyra `A`-poster för `@` →
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
     plus `CNAME` `www` → `pontusdaahl.github.io`.
3. GitHub → repot → **Settings → Pages → Custom domain** → skriv domänen → **Save**
   (GitHub skapar då en fil `CNAME` i repot). Vänta tills DNS-kontrollen blir grön och bocka i **Enforce HTTPS**.
4. Firebase → **Authentication → Settings → Authorized domains** → lägg till den nya domänen.
5. Den gamla github.io-adressen skickas automatiskt vidare till den nya domänen.
   Den som redan lagt appen på hemskärmen behöver lägga till den igen från den nya adressen.

Tips: verifiera domänen under GitHub → ditt konto → **Settings → Pages → Add a domain**, så kan ingen annan kapa den.
