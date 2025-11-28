# Architettura MASH Podman Edition

## Panoramica

MASH Podman Edition è un sistema di self-hosting completo basato su **Podman Rootless** e **Ansible**. L'architettura è progettata per massimizzare la sicurezza attraverso l'esecuzione rootless di tutti i container e l'isolamento tramite VPN overlay.

## Principi Architetturali

### 1. Rootless Execution

Tutti i container sono eseguiti come utente non privilegiato utilizzando Podman in modalità rootless. Questo garantisce:

- **Isolamento completo** dal sistema host
- **Riduzione della superficie di attacco**
- **Nessun privilegio root** richiesto per l'esecuzione dei servizi
- **Gestione tramite systemd user services** (`systemctl --user`)

### 2. Host Networking

L'architettura utilizza `--network host` per tutti i container. Questa scelta permette:

- **Comunicazione diretta** tra servizi via `localhost`
- **Semplicità di configurazione** per database e API
- **Performance ottimali** senza overhead di networking
- **Compatibilità** con Podman rootless

**Esempio**: N8N si connette a PostgreSQL tramite `localhost:5432` senza necessità di networking bridge complesso.

### 3. Autenticazione a Livelli

```
┌─────────────────────────────────────────┐
│         Internet / Clients              │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      Netbird VPN (Layer 1)              │
│  - Overlay Network Encryption           │
│  - Zero Trust Access                    │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      Traefik Reverse Proxy              │
│  - TLS Termination                      │
│  - Routing                              │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      Authelia SSO (Layer 2)             │
│  - Single Sign-On                       │
│  - 2FA / TOTP                           │
│  - Access Control                       │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│         Application Services            │
│  - Vaultwarden, Forgejo, N8N, etc.      │
└─────────────────────────────────────────┘
```

## Stack Tecnologico

### Infrastruttura Base

- **Podman**: Container runtime rootless
- **Systemd**: Gestione servizi utente
- **PostgreSQL**: Database condiviso per tutti i servizi

### Servizi Applicativi

| Servizio | Porta | Descrizione |
|----------|-------|-------------|
| Vaultwarden | 80 | Password manager (Bitwarden compatible) |
| Forgejo | 3000 | Git server self-hosted |
| N8N | 5678 | Workflow automation |
| Codium Server | 8080 | IDE web (VS Code) |
| Vikunja | 80/3456 | Task management |

### Networking & Auth

| Servizio | Porta | Descrizione |
|----------|-------|-------------|
| Netbird | 8080 | VPN overlay management |
| Authelia | 9091 | SSO gateway |
| Traefik | 80/443 | Reverse proxy |

### Backup & Monitoring

| Servizio | Porta | Descrizione |
|----------|-------|-------------|
| MinIO | 9000/9001 | S3-compatible storage |
| Restic | - | Backup client (scheduled) |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3000 | Dashboards |
| Node Exporter | 9100 | Host metrics |
| cAdvisor | 8080 | Container metrics |

## Flusso di Deployment

```mermaid
graph TD
    A[Ansible Playbook Start] --> B[Install Podman]
    B --> C[Enable User Lingering]
    C --> D[Deploy PostgreSQL]
    D --> E[Deploy MinIO]
    E --> F[Deploy Authelia]
    F --> G[Deploy Netbird]
    G --> H[Deploy Applications]
    H --> I[Deploy Monitoring]
    I --> J[Configure Backups]
    J --> K[Deployment Complete]
```

## Gestione dei Dati

### Directory Structure

```
/home/{{ ansible_user }}/
├── postgresql/          # Database data
├── vaultwarden/         # Vaultwarden data
├── forgejo/             # Git repositories
├── n8n/                 # Workflow data
├── vikunja/             # Task data
├── codium-data/         # IDE settings
├── minio/               # S3 storage
│   └── data/
├── restic/              # Backup configs
├── prometheus/          # Metrics data
├── grafana/             # Dashboards
├── authelia/            # Auth configs
└── netbird/             # VPN data
```

### Backup Strategy

1. **Restic** esegue backup giornalieri di tutti i volumi dati
2. I backup sono salvati su **MinIO** (S3-compatible)
3. Retention policy:
   - Daily: 30 giorni
   - Weekly: 12 settimane
   - Monthly: 12 mesi

## Sicurezza

### Isolamento

- **SELinux labels** applicati dove necessario (`:z` flag)
- **User namespaces** per isolamento processi
- **Nessun container privilegiato** (eccetto cAdvisor per metriche)

### Secrets Management

- Tutte le credenziali in **Ansible Vault**
- Nessuna password in chiaro nei file di configurazione
- Variabili `vault_*` per tutti i segreti

### Network Security

- **Netbird VPN** per accesso remoto sicuro
- **Authelia** per autenticazione centralizzata
- **Traefik** per TLS termination

## Scalabilità

L'architettura supporta:

- **Horizontal scaling**: Aggiunta di nuovi nodi Ansible
- **Service isolation**: Ogni servizio può essere disabilitato indipendentemente
- **Database sharing**: PostgreSQL condiviso riduce overhead
- **Backup incrementali**: Restic ottimizza storage e tempo

## Limitazioni Note

1. **Host networking**: Non supporta multiple istanze dello stesso servizio sullo stesso host
2. **Port conflicts**: Necessario gestire manualmente i conflitti di porta
3. **Rootless limitations**: Alcune funzionalità avanzate di networking non disponibili
4. **SELinux**: Può richiedere `label=disable` in alcuni casi

## Riferimenti

- [Podman Rootless](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md)
- [Systemd User Services](https://wiki.archlinux.org/title/Systemd/User)
- [Netbird Documentation](https://docs.netbird.io/)
- [Authelia Documentation](https://www.authelia.com/overview/prologue/introduction/)
