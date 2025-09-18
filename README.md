# Hedeland MTB – Sporapp

Kortbaseret PWA til MTB-sporet i Hedeland: live GPS-position, rute, parkering, vandposter, MobilePay-støtte og nødkald.

## Hurtig start (lokalt)

```bash
npm install
npm run dev
```

Åbn den viste adresse (typisk `http://localhost:5173`).

## Deploy til Vercel via GitHub (klik-for-klik)

1. **Opret et GitHub-repository**
   - Gå til https://github.com/new
   - **Repository name:** `mtb-hedeland-app`
   - Vælg **Public** (eller Private) → *Create repository*

2. **Upload koden til GitHub**
   - Download repo-zippen fra ChatGPT (se link nedenfor) og pak den ud.
   - Åbn en terminal i mappen:
     ```bash
     cd mtb-hedeland-vercel-repo
     git init
     git add .
     git commit -m "Initial commit: Hedeland MTB app"
     git branch -M main
     git remote add origin https://github.com/<DIT-BRUGERNAVN>/mtb-hedeland-app.git
     git push -u origin main
     ```
   - Erstat `<DIT-BRUGERNAVN>` med dit GitHub-brugernavn.

3. **Kobl til Vercel**
   - Gå til https://vercel.com → Log ind.
   - Klik **Add New… → Project**.
   - Vælg GitHub-organisation/konto og find repo’et **mtb-hedeland-app**.
   - Vercel genkender **Vite** automatisk (ellers angiv):
     - **Framework Preset:** Vite
     - **Build Command:** `vite build`
     - **Output Directory:** `dist`
   - Klik **Deploy**.

4. **Test og installer som app**
   - Når build er færdig, får du en URL (fx `https://mtb-hedeland.vercel.app`).
   - Åbn siden på din telefon og brug **Føj til hjemmeskærm / Installer app**.

## Justeringer i appen

- **Rute**: Ligger i `public/data/hedeland-fuld-runde.geojson`. Appen forsøger at indlæse den automatisk første gang.  Du kan udskifte filen med en ny GeoJSON LineString (konverter evt. GPX til GeoJSON).
- **POIs**: Standard indeholder to parkeringer. Tilføj selv flere i appen (GPS-knapper “+ 🅿️ ved mig” / “+ 🚰 ved mig”).  Eksport/import findes under **Punkter**.
- **MobilePay**: Sat til `mobilepay://send?phone=450504`. Kan ændres i appens **Støt**-fane.

## Teknisk

- Vite + React + Tailwind + React-Leaflet.
- PWA-manifest og ikoner i `public/`.
- `vercel.json` inkluderet (frivillig – Vercel kan også autodetektere).

## Fejlfinding

- **Kortet ses, men ingen kortfliser offline**: Kortfliser kræver netadgang første gang (OSM). GPS fungerer også offline.- **iPhone “Føj til hjemmeskærm” mangler**: Brug **Safari** (Apple understøtter PWA-installation via Safari).

God tur på sporet! 🚵‍♀️
