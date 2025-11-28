# 🚀 MASH Podman Edition: Self-Hosting Rootless

Questa è una *fork architetturale* del celebre MASH Playbook, riprogettata per utilizzare **Podman** come runtime container primario anziché Docker. Tutti i servizi sono eseguiti in modalità **Rootless** sotto un utente non privilegiato, garantendo un isolamento e un profilo di sicurezza superiore.

## 🔑 Principi Architetturali

1. **Rootless Execution:** Tutti i container sono gestiti tramite `systemctl --user`.
2. **Networking Host:** Viene utilizzata la modalità `--network host` per consentire ai container Rootless di comunicare tramite `localhost` (ad esempio, l'API N8N si connette al DB PostgreSQL su `localhost:5432`).
3. **Autenticazione Unificata:** Combinazione di **Netbird** (VPN Overlay) e **Authelia** (Reverse Proxy Auth) con **Traefik**.

## 🛠️ Requisiti

- Un server Linux con **Ansible** installato.
- L'utente Ansible deve essere configurato per il login SSH.
- **Ansible Vault** è obbligatorio per tutte le credenziali (`vault_...`).

## 📦 Struttura del Repository

```
mash-podman-edition/
├── group_vars/
│   └── all.yml             # Variabili non segrete (es. mash_base_hostname)
├── vars/
│   └── vault.yml           # Variabili segrete (Password, Keys, etc.) - CRIPTATO
├── roles/
│   ├── common/             # (Dipendenza Ansible standard)
│   ├── traefik-base/       # (Ruolo standard Traefik)
│   ├── podman-server/      # [INFRA] Installa Podman & Lingering
│   ├── postgresql-podman/  # [DB] Postgres Rootless
│   ├── homepage/           # [APP] Dashboard
│   ├── semaphore/          # [APP] Ansible UI
│   ├── vaultwarden/        # [APP] Password Manager
│   ├── codium-server/      # [APP] IDE Web
│   ├── forgejo/            # [APP] Git Server
│   ├── n8n/                # [APP] Workflow Automation
│   ├── vikunja/            # [APP] Task Management
│   ├── netbird/            # [NET] Netbird Management Server
│   ├── authelia/           # [AUTH] Authelia SSO Gateway
│   ├── gui-apps/           # [GUI] Desktop Apps (KasmVNC)
│   ├── minio-server/       # [BACKUP] S3 Storage Backend
│   ├── restic/             # [BACKUP] Restic Client & Scheduler
│   └── monitoring/         # [MONITOR] Prometheus, Grafana, Exporters
└── site.yml                # Playbook principale
```

## 🚀 Quick Start

### 1. Configura l'Inventory

Crea un file `inventory.ini`:

```ini
[mash_servers]
your-server.example.com ansible_user=your_user
```

### 2. Configura le Variabili

Modifica `group_vars/all.yml` con il tuo hostname base:

```yaml
mash_base_hostname: example.com
```

### 3. Crea il Vault

Crea e cripta `vars/vault.yml`:

```bash
ansible-vault create vars/vault.yml
```

Vedi `vars/vault.yml.example` per le variabili richieste.

### 4. Esegui il Playbook

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## 📚 Documentazione

- **[Inizia Qui: Guida Zero-to-Hero](docs/GETTING_STARTED.md)** - Setup ambiente e primo deployment
- [Architettura](docs/ARCHITECTURE.md) - Dettagli architetturali e design decisions
- [Deployment Guide](docs/DEPLOYMENT.md) - Guida completa al deployment
- [Troubleshooting](docs/TROUBLESHOOTING.md) - Risoluzione problemi comuni
- [GUI Apps](docs/GUI_APPS.md) - Desktop containerizzati (KasmVNC)
- [Guida Semaphore](docs/SEMAPHORE_GUIDE.md) - Gestione visuale infrastruttura
- [GitHub Pages](docs/GITHUB_PAGES.md) - Pubblicazione documentazione online

## 🔒 Sicurezza

- **Rootless Execution**: Tutti i container senza privilegi root
- **VPN Whitelist**: Servizi sensibili (Codium, Vaultwarden, Semaphore) accessibili solo via Netbird
- **SELinux Support**: Labels applicati correttamente (`:z`)
- **Ansible Vault**: Tutte le credenziali criptate
- **SSO + 2FA**: Authelia per autenticazione centralizzata

## 📦 Servizi Inclusi

### Infrastruttura
- **Traefik**: Reverse proxy con SSL automatico (Let's Encrypt)
- **PostgreSQL**: Database condiviso per tutti i servizi
- **Netbird**: VPN overlay per accesso sicuro

### Applicazioni
- **Homepage**: Dashboard centralizzata (pubblicamente accessibile)

## 📝 Licenza

MIT License - vedi [LICENSE](LICENSE) per dettagli.
