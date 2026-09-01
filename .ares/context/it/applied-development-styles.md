# Stili di sviluppo applicati — @ares/media

## Stile di programmazione

- JavaScript ES6+ con moduli ES (`type: "module"`)
- Modulo attualmente vuoto: `index.js` contiene solo un commento autore e note di progettazione
- Nessuna dipendenza runtime nel `package.json` (solo `@ares/scd` come devDependency)
- Nessuna build step o compilazione

## Contratto dell'albero directory/file

```
media/
├── .ares/
│   ├── context/
│   │   └── it/
│   │       ├── module-goals.md
│   │       ├── applied-development-styles.md
│   │       ├── cli-overview.md
│   │       └── dependencies-overview.md
│   ├── docs/
│   │   ├── en/
│   │   └── it/
│   └── tasks/
├── index.js
├── package.json
└── README.md
```

### Generato automaticamente

- `node_modules/` (se presente)
- `.git/`
- `.gitignore`

### Manuale (scritto dall'autore)

- `index.js` — entrypoint (attualmente placeholder)
- `.ares/docs/` — documentazione
- `.ares/context/` — contesto modulare
- `package.json`, `README.md`

## Note

- Modulo in fase very early stage; il codice sorgente non è ancora implementato
- Le note di progettazione in `index.js` suggeriscono una classe che riceve URL/file path/oggetto File e un driver per interpretarlo
