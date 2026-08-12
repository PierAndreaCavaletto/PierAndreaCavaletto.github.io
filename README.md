# piercavaletto.com

Sito personale. Hugo + tema su misura (nessuna dipendenza esterna, nessun font
remoto, nessun tracker).

## 1. Installa Hugo

```
winget install Hugo.Hugo.Extended
```

Chiudi e riapri il terminale, poi verifica:

```
hugo version
```

## 2. Lavorare in locale

Dalla cartella del progetto:

```
hugo server -D
```

Apri http://localhost:1313 — si aggiorna da solo a ogni salvataggio.
Il flag `-D` mostra anche le bozze (`draft: true`).

## 3. Struttura

```
content/
  _index.md                 testo della homepage
  about.md                  pagina About
  projects/                 progetti (ordinati con "weight")
    market-making-execution.md
    opentankshadow.md
    brain-storm.md
  notes/                    il blog
    a-well-supported-no.md  BOZZA da completare
layouts/                    template HTML
assets/css/main.css         tutto lo stile, un file solo
static/CNAME                dominio per GitHub Pages
hugo.toml                   configurazione, link social, menu
```

## 4. Scrivere una nota nuova

```
hugo new notes/titolo-della-nota.md
```

Poi apri il file, scrivi in Markdown, togli `draft: true` quando e' pronto.

Front matter minimo:

```
---
title: "Titolo"
date: 2026-08-20
summary: "Una riga che compare nell'elenco e nei metadati."
tags: ["market making"]
---
```

## 5. Da completare prima di pubblicare

- [ ] **La foto.** Metti la tua immagine in `static/img/` (quadrata, almeno
      400x400, jpg o png) e aggiorna `avatar` in `hugo.toml`:
      `avatar = "/img/profile.jpg"`. Adesso c'e' un segnaposto grigio.
- [ ] `hugo.toml` — `x` e' un link vuoto: mettici il tuo profilo X
      o cancella la riga per far sparire l'icona
- [ ] `hugo.toml` — controlla `github`, `linkedin`, `email`
- [ ] `content/projects/opentankshadow.md` — link al repository
- [ ] `content/projects/brain-storm.md` — link al repository
- [ ] `content/about.md` — email in fondo

## 6. Pubblicare

```
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<utente>/<repo>.git
git push -u origin main
```

Poi su GitHub: **Settings → Pages → Source: GitHub Actions**.
Il workflow in `.github/workflows/deploy.yml` fa il resto a ogni push.

## 7. Collegare il dominio

Su Cloudflare (DNS del dominio), aggiungi:

```
Tipo    Nome    Valore
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     <utente>.github.io
```

Metti il proxy Cloudflare su **DNS only** (nuvola grigia), altrimenti il
certificato di GitHub Pages non si emette.

Poi su GitHub: **Settings → Pages → Custom domain → piercavaletto.com**,
e spunta **Enforce HTTPS** quando il certificato e' pronto (10-30 minuti).

## Note di design

- Serif per la prosa, sans per navigazione e metadati, mono per i dati.
- Tema chiaro e scuro automatici, secondo le impostazioni del sistema.
- Zero JavaScript, zero font esterni, zero richieste a terzi.
- Larghezza di lettura ~40rem: la misura dei paper, non dei blog.
