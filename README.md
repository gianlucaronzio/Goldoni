# 🎭 Il Teatro di Carlo Goldoni

Un sito didattico interattivo dedicato alla vita, alle opere e alla rivoluzione teatrale di **Carlo Goldoni** (Venezia 1707 – Parigi 1793).

## 🌐 Demo

> Dopo aver abilitato GitHub Pages, il sito sarà disponibile all'indirizzo:
> `https://<tuo-username>.github.io/<nome-repository>/`

---

## 📚 Contenuti

Il sito è organizzato in **11 sezioni** navigabili tramite menu fisso:

| Sezione | Contenuto |
|---|---|
| **Biografia** | Linea del tempo dalla nascita al 1793 |
| **Venezia** | La Serenissima nel Settecento: teatro, borghesia, caffè, laguna |
| **Illuminismo** | Il pensiero illuminista e la sua influenza su Goldoni |
| **Rivoluzione Teatrale** | 6 tappe cronologiche + 7 dimensioni della riforma |
| **Mirandolina** | Approfondimento sul personaggio: autonomia, strategia, modernità |
| **Temi & Società** | I grandi temi goldoniani e la raffigurazione delle classi sociali |
| **Linguaggio & Realismo** | La lingua viva, il dialetto, l'ironia, il realismo psicologico |
| **Teatro & Mondo** | Citazioni di Goldoni, De Sanctis, Strehler, Dionisotti |
| **La Locandiera** | Trama, personaggi, ambientazione + link YouTube |
| **Glossario** | 14 voci del lessico goldoniano |
| **Quiz** | 20 domande a risposta multipla con feedback immediato |

---

## 🚀 Come pubblicare su GitHub Pages

### 1. Crea un repository GitHub

```bash
git init
git add .
git commit -m "Prima versione — Il Teatro di Carlo Goldoni"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

### 2. Abilita GitHub Pages

1. Vai su **Settings** → **Pages** nel tuo repository
2. In **Source**, seleziona `Deploy from a branch`
3. Scegli il branch `main` e la cartella `/ (root)`
4. Clicca **Save**
5. Dopo qualche minuto il sito sarà online

### 3. URL del sito

```
https://<username>.github.io/<repository>/
```

---

## 🛠️ Tecnologie utilizzate

- **HTML5** — struttura semantica
- **CSS3** — variabili custom, grid, flexbox, animazioni
- **JavaScript vanilla** — sistema di navigazione a pagine, quiz interattivo
- **Google Fonts** — Playfair Display, Crimson Pro, IM Fell English
- Nessuna dipendenza esterna, nessun framework: **zero build step**

---

## 📁 Struttura del repository

```
/
├── index.html      ← file principale (tutto il sito in un unico file)
├── .nojekyll       ← disabilita Jekyll su GitHub Pages
└── README.md       ← questo file
```

---

## ✏️ Personalizzazione

Il sito è un **single-page application** costruita interamente in `index.html`.  
Per modificare i contenuti basta aprire il file e cercare la sezione corrispondente tramite i commenti HTML:

```html
<!-- ===== MIRANDOLINA ===== -->
<!-- ===== TEMI ===== -->
<!-- ===== QUIZ ===== -->
<!-- ecc. -->
```

---

## 📄 Licenza

Contenuti a scopo didattico. Libero utilizzo per uso educativo non commerciale.

---

*«Ho avuto due libri: il Mondo e il Teatro.»* — Carlo Goldoni, Memorie
