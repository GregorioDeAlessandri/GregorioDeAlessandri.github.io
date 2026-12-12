# Sito di Gregorio De Alessandri — file sorgente

Sito accademico costruito con Jekyll e pubblicato gratis su GitHub Pages.
Non serve installare nulla: GitHub costruisce il sito da solo ogni volta che modifichi un file.

## Dove si modifica cosa

| Cosa | File |
|---|---|
| Nome, email, riga "job market", link CV, foto, profili (Scholar, GitHub...) | `_config.yml` |
| Testo di presentazione, interessi, visiting | `index.html` |
| Articoli pubblicati (uno per file) | `_publications/` |
| Lavori in corso (uno per file) | `_wip/` |
| News | `_data/news.yml` |
| Indirizzo e pagina contatti | `contact.html` |
| Colori e stile | `assets/css/style.css` (variabili in cima) |
| CV in PDF | `assets/pdf/cv.pdf` → poi scrivi `cv: "/assets/pdf/cv.pdf"` in `_config.yml` |
| Foto | `assets/images/profile.jpg` → poi scrivi `photo: "/assets/images/profile.jpg"` |

Nei file di `_publications/` e `_wip/` puoi aggiungere `abstract`, `coauthors`, `pdf`,
`presentations` (vedi gli esempi commentati con `#`).

## Come aggiungere foto, CV e quadro (dal sito di GitHub, senza installare nulla)

**Foto**
1. Ritaglia la foto quadrata (almeno 400×400 px) e chiamala `profile.jpg`.
2. Nel repository apri la cartella `assets/images` → **Add file → Upload files** → trascina `profile.jpg` → **Commit changes**.
3. Apri `_config.yml` → icona della matita (Edit) → cambia `photo: ""` in `photo: "/assets/images/profile.jpg"` → **Commit changes**.

**CV**
1. Chiama il PDF `cv.pdf`.
2. Apri la cartella `assets/pdf` → **Add file → Upload files** → trascina `cv.pdf` → **Commit changes**.
3. In `_config.yml` cambia `cv: ""` in `cv: "/assets/pdf/cv.pdf"` → **Commit changes**.
   Compariranno il pulsante "Download CV" e la voce "CV" nel menu.
   Per aggiornare il CV in futuro basta ricaricare un file con lo stesso nome `cv.pdf`.

**Quadro in testata**
1. Scarica il quadro (vedi sotto) e chiamalo `hero.jpg`; caricalo in `assets/images` come la foto.
2. Se scegli un quadro diverso da *The Oxbow*, aggiorna `hero_credit` in `_config.yml`.
3. Per toglierlo: `hero_image: ""`.

Quadri della Hudson River School di pubblico dominio, scaricabili in alta risoluzione
gratis dalla Open Access del Metropolitan Museum (metmuseum.org, pulsante di download
sotto l'immagine) o da Wikimedia Commons:
- Thomas Cole, *The Oxbow* (1836) — Met
- Asher B. Durand, *Kindred Spirits* (1849) — Crystal Bridges
- Frederic Edwin Church, *Heart of the Andes* (1859) — Met
- Albert Bierstadt, *The Rocky Mountains, Lander's Peak* (1863) — Met

Dopo ogni "Commit", il sito si aggiorna da solo in 1–2 minuti
(se non vedi la modifica, ricarica la pagina con Ctrl+Shift+R).

## Pubblicare su GitHub Pages (la prima volta)

1. Crea un account su github.com (se non lo hai).
2. Crea un nuovo repository **pubblico** chiamato esattamente `TUONOMEUTENTE.github.io`.
3. Nel repository: **Add file → Upload files**, trascina tutto il contenuto di questa cartella
   (non la cartella stessa), poi **Commit changes**.
4. Vai in **Settings → Pages**: in "Build and deployment" scegli *Deploy from a branch*,
   branch `main`, cartella `/ (root)`. Dopo 1–2 minuti il sito è su `https://TUONOMEUTENTE.github.io`.

## Collegare gregoriodealessandri.it (IONOS)

1. In GitHub **Settings → Pages → Custom domain** scrivi `gregoriodealessandri.it` e salva.
2. In IONOS, DNS del dominio:
   - record **A** per `@` verso: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (togli gli A record vecchi che puntano a Netlify/IONOS)
   - record **CNAME** per `www` verso `TUONOMEUTENTE.github.io`
3. Quando GitHub conferma il DNS, spunta **Enforce HTTPS**.
4. Solo dopo, puoi eliminare il vecchio sito da Netlify.
