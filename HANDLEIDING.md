# Mijn Dag online – handleiding

Drie pagina's:

- **index.html** – Mijn Dag voor de tablet (Fully Kiosk opent deze).
- **beheer.html** – beheerpagina voor de familie (telefoon of pc).
- **setup.html** – maakt eenmalig de database in Nhost aan.

De gegevens staan in jullie Nhost-project (EU). Op GitHub staat alleen de programmacode, geen gegevens.

## 1. Op GitHub zetten (gratis)

1. github.com → **+ → New repository**. Naam: `mijn-dag`. Kies **Public** (nodig voor gratis GitHub Pages; er staan geen gegevens in). Create repository.
2. Klik **uploading an existing file** en sleep `index.html`, `beheer.html` en `setup.html` erin. **Commit changes**.
3. **Settings → Pages**. Bij *Branch*: kies `main` en `/ (root)`, klik **Save**.
4. Na 1–2 minuten staat bovenaan het adres, bijvoorbeeld `https://jouwnaam.github.io/mijn-dag/`.

## 2. Database inrichten (eenmalig)

1. Nhost-dashboard → je project → **Settings → Sign-In Methods → Email and Password**: staat *Require verified emails* aan, zet het dan **uit** (anders moet elk account eerst een e-mail bevestigen).
2. Open `https://jouwnaam.github.io/mijn-dag/setup.html`.
3. Vul subdomain, regio en de **admin secret** in (Nhost → Settings → Secrets). Klik **Database inrichten**. Wacht tot er "klaar!" staat. Deel de admin secret met niemand.

## 3. Gezin aanmaken

1. Open `https://jouwnaam.github.io/mijn-dag/beheer.html` op je telefoon.
2. **Nieuw account maken** (eigen e-mail en wachtwoord), daarna **Gezin aanmaken**.
3. Bij **Instellingen** staat de **koppelcode**. Geef die aan je broers: zij maken een eigen account en kiezen **Aansluiten met koppelcode**.
4. Tip: zet de beheerpagina op het beginscherm van je telefoon (deelknop → *Zet op beginscherm*).

## 4. Tablet koppelen

1. Fully → Start URL: `https://jouwnaam.github.io/mijn-dag/` (dat kan ook via de beheerpagina van Fully).
2. Op de tablet in Mijn Dag: 5× op de klok, code 1, **Instellen & koppelen**.
3. Vul subdomain, regio, een **apart e-mailadres voor de tablet** met wachtwoord, en de koppelcode in. Vink *Nieuw account voor de tablet maken* aan bij de eerste keer. **Koppelen**.
4. De tablet zet zijn gegevens online; daarna zie je ze in de beheerpagina. Wijzigingen gaan binnen ± 30 seconden heen en weer.

## Wat werkt in deze versie

- Taken, familie (WhatsApp-nummers, foto's), personen, codes: aanpassen in de beheerpagina.
- Vandaag-overzicht: wat is afgevinkt, wat niet, tablet online/batterij.
- Berichten naar de tablet, met gelezen/antwoord.
- Logboek en meldingen (niet afgevinkt, hulpvraag, foute pincodes).

Nog niet: pushmeldingen op de telefoon (kijk in de beheerpagina bij Vandaag → Meldingen), echt WhatsApp-bellen vanuit een webpagina (komt met de Android-app).
