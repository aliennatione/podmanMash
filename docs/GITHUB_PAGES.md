# GitHub Pages - Guida alla Pubblicazione

Questa guida spiega come pubblicare la documentazione di MASH Podman Edition su GitHub Pages usando MkDocs.

## 📋 Prerequisiti

- Repository Git su GitHub
- Python 3.8+ installato localmente (per test)
- Accesso push al repository

## 🚀 Setup Iniziale

### 1. Installa MkDocs Localmente (Opzionale)

Per testare il sito in locale prima di pubblicarlo:

```bash
# Installa MkDocs con tema Material
pip install mkdocs-material

# Testa il sito localmente
mkdocs serve
```

Il sito sarà disponibile su `http://127.0.0.1:8000/`

### 2. Verifica la Configurazione

Il file `mkdocs.yml` nella root del progetto contiene la configurazione del sito:

```yaml
site_name: MASH Podman Edition
site_description: Self-Hosted Infrastructure with Podman Rootless & Ansible
repo_url: https://github.com/aliennatione/podmanMash
theme:
  name: material
  # ... altre configurazioni
```

**Importante**: Aggiorna `repo_url` con l'URL del tuo repository GitHub.

### 3. Struttura Documentazione

```
podmanMash/
├── mkdocs.yml              # Configurazione MkDocs
├── docs/
│   ├── index.md            # Homepage (copia di README.md)
│   ├── GETTING_STARTED.md  # Guida introduttiva
│   ├── ARCHITECTURE.md     # Architettura
│   ├── DEPLOYMENT.md       # Deployment
│   ├── TROUBLESHOOTING.md  # Troubleshooting
│   ├── EXTENSIONS.md       # Estensioni
│   └── PROJECT_SUMMARY.md  # Riepilogo
└── .github/
    └── workflows/
        └── ci.yml          # GitHub Actions per deployment
```

## 🔄 Deployment Automatico

### GitHub Actions Workflow

Il file `.github/workflows/ci.yml` è già configurato per pubblicare automaticamente il sito quando fai push su `main` o `master`.

**Come funziona**:

1. Ogni volta che fai push su `main`/`master`, GitHub Actions:
   - Installa Python e MkDocs Material
   - Genera il sito statico
   - Pubblica il contenuto sul branch `gh-pages`

2. GitHub Pages serve il contenuto dal branch `gh-pages`

### Abilitare GitHub Pages

1. Vai su GitHub → **Settings** del tuo repository
2. Scorri fino a **Pages** (nella sidebar sinistra)
3. In **Source**, seleziona:
   - Branch: `gh-pages`
   - Folder: `/ (root)`
4. Clicca **Save**

**Nota**: Il branch `gh-pages` verrà creato automaticamente al primo push.

## 📝 Primo Deployment

### Passo 1: Aggiorna `mkdocs.yml`

Modifica `mkdocs.yml` e aggiorna:

```yaml
repo_url: https://github.com/aliennatione/podmanMash
repo_name: podmanMash
```

### Passo 2: Commit e Push

```bash
git add .
git commit -m "Setup GitHub Pages with MkDocs"
git push origin main
```

### Passo 3: Verifica Deployment

1. Vai su **Actions** nel tuo repository GitHub
2. Dovresti vedere il workflow "Publish Docs" in esecuzione
3. Attendi il completamento (circa 1-2 minuti)
4. Il sito sarà disponibile su:
   ```
   https://aliennatione.github.io/podmanMash/
   ```

## 🎨 Personalizzazione

### Cambiare Tema Colori

Modifica `mkdocs.yml`:

```yaml
theme:
  palette:
    - scheme: default
      primary: indigo  # Cambia colore primario
      accent: pink     # Cambia colore accent
```

Colori disponibili: `red`, `pink`, `purple`, `deep purple`, `indigo`, `blue`, `light blue`, `cyan`, `teal`, `green`, `light green`, `lime`, `yellow`, `amber`, `orange`, `deep orange`.

### Aggiungere Nuove Pagine

1. Crea un nuovo file `.md` in `docs/`
2. Aggiungi la pagina a `mkdocs.yml`:

```yaml
nav:
  - Home: index.md
  - Nuova Pagina: nuova_pagina.md
  # ... altre pagine
```

### Aggiungere Icone e Emoji

MkDocs Material supporta emoji e icone Material Design:

```markdown
:material-rocket: Rocket icon
:fontawesome-brands-github: GitHub icon
:octicons-heart-fill-24: Heart icon
```

## 🔧 Troubleshooting

### Il sito non si aggiorna

1. Verifica che il workflow sia completato con successo in **Actions**
2. Controlla che GitHub Pages sia configurato su branch `gh-pages`
3. Aspetta qualche minuto (cache CDN di GitHub)
4. Forza refresh del browser (Ctrl+F5 o Cmd+Shift+R)

### Errore "Page build failed"

1. Controlla i log in **Actions** → Workflow fallito
2. Verifica la sintassi di `mkdocs.yml`
3. Assicurati che tutti i file `.md` referenziati esistano

### Link rotti nella documentazione

- Usa percorsi relativi: `[Link](GETTING_STARTED.md)` invece di percorsi assoluti
- Per immagini: `![Alt](../assets/image.png)`

## 📚 Risorse Utili

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## 🎯 Best Practices

1. **Testa localmente** prima di fare push:
   ```bash
   mkdocs serve
   ```

2. **Usa link relativi** per la navigazione tra pagine

3. **Ottimizza immagini** prima di aggiungerle (max 500KB)

4. **Mantieni la struttura** coerente con `nav` in `mkdocs.yml`

5. **Scrivi commit message** descrittivi per le modifiche alla documentazione

## 🔐 Dominio Personalizzato (Opzionale)

Per usare un dominio custom (es. `docs.example.com`):

1. Crea un file `docs/CNAME` con il tuo dominio:
   ```
   docs.example.com
   ```

2. Configura i DNS del tuo dominio:
   ```
   Type: CNAME
   Name: docs
   Value: aliennatione.github.io
   ```

3. In GitHub → Settings → Pages → Custom domain, inserisci `docs.example.com`

---

**Fatto!** Ora hai una documentazione professionale pubblicata automaticamente. 📖✨
