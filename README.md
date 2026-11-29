# Storia Moderna — Hub didattico

Pagina vetrina per i materiali didattici di storia moderna (XVII–XVIII secolo).
Raccoglie e linka le dashboard interattive per argomento, con indicazione dello stato di ciascuna.

**GitHub Pages:** https://vfbrugnola.github.io/storia_moderna/

## Le dashboard

### Come sono costruite?
I contenuti derivano dalle lezioni dell'autore. Le dashboard sono sviluppate in *vibecoding* con Claude AI. Tutti i contenuti sono riletti e supervisionati.

### Scopo delle dashboard
Le dashboard hanno uno scopo didattico, rivolte agli studenti del liceo.

---

## Dashboard disponibili

| Argomento | Link | Stato |
|---|---|---|
| Le Rivoluzioni inglesi | [le-rivoluzioni-inglesi](https://vfbrugnola.github.io/storia_moderna/le-rivoluzioni-inglesi/) | ✅ Disponibile |
| La prima Rivoluzione industriale | [la-prima-rivoluzione-industriale](https://vfbrugnola.github.io/storia_moderna/la-prima-rivoluzione-industriale/) | ✅ Disponibile |
| La Rivoluzione americana | [la-rivoluzione-americana](https://vfbrugnola.github.io/storia_moderna/la-rivoluzione-americana/) | ✅ Disponibile |
| La Rivoluzione francese | [la-rivoluzione-francese](https://vfbrugnola.github.io/storia_moderna/la-rivoluzione-francese/) | ✅ Disponibile |

---

## Struttura del repo

```
storia_moderna/
├── index.html                            # Pagina hub — navigazione per secolo e argomento
├── shared/
│   └── style.css                         # CSS condiviso
├── le-rivoluzioni-inglesi/
│   └── index.html
├── la-prima-rivoluzione-industriale/
│   ├── index.html
│   └── img/
├── la-rivoluzione-francese/
│   ├── index.html
│   ├── linea-del-tempo.html          # Linea del tempo (app «Linee del tempo»), incorporata nella Panoramica
│   ├── la-rivoluzione-francese.linea.json   # Backup modificabile: si apre nell'app con «Apri copia»
│   └── img/
└── la-rivoluzione-americana/
    ├── index.html
    ├── linea-del-tempo.html          # Linea del tempo (app «Linee del tempo»), incorporata nella Panoramica
    ├── la-rivoluzione-americana.linea.json  # Backup modificabile per l'app
    ├── img/
    ├── data/mappa-dati.js            # Sfondo, tredici colonie ed eventi (dal KML dell'autore)
    └── lib/leaflet.js                # Leaflet 1.9.4, incluso per funzionare anche offline
```

Ogni dashboard è un file HTML **self-contained**: nessuna dipendenza da file JS o CSS esterni al repo. I dati sono inlineati direttamente nello script.

### Collegamenti tra dashboard

Ogni tab e alcune card hanno un indirizzo diretto tramite `#`: ad esempio `le-rivoluzioni-inglesi/#puritani` apre la tab giusta e scorre fino all'approfondimento. I collegamenti tra dashboard (pulsanti dorati «↗») usano questo meccanismo.

### Funzionalità di accessibilità

- **Alta leggibilità** — font OpenDyslexic con interlinea e spaziature aumentate, pensato per studenti con DSA
- **Sintesi vocale** — pulsante "▶ Ascolta" su ogni card (Web Speech API, nessuna dipendenza esterna)

---

## Aggiungere una nuova dashboard

1. Creare una cartella con il nome dell'argomento (es. `la-rivoluzione-francese/`)
2. Inserire un `index.html` self-contained con dati inline e il link `← Storia moderna` nell'header
3. Aggiungere la card nell'`index.html` dell'hub, nella sezione del secolo giusto
4. Fare il push — GitHub Pages deploya automaticamente

## Materiali di terzi

- **Leaflet 1.9.4** — © Vladimir Agafonkin, licenza BSD-2-Clause (nota di copyright conservata in `lib/leaflet.js`).
- **Confini geografici** — sfondo Natural Earth (pubblico dominio) tramite `world-atlas`. Tredici colonie ed eventi della guerra d'indipendenza dalla mappa Google My Maps dell'autore (esportazione KML); i confini delle colonie ricalcano quelli degli Stati attuali, come semplificazione didattica.

## Licenza

© Fabrizio Brugnola — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.it) (Attribuzione – Non commerciale). Testo completo nel file [LICENSE](LICENSE).

Puoi usare, condividere e modificare questi materiali **citando l'autore** e indicando le eventuali modifiche. **Non è consentito l'uso a scopo commerciale.** I materiali di terzi eventualmente inclusi (dati, immagini, librerie) restano soggetti alle rispettive licenze.
