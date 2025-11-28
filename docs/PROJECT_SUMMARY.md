# MASH Podman Edition - Project Summary

## 📋 Panoramica Progetto

**MASH Podman Edition** è un sistema completo di self-hosting basato su Podman rootless e Ansible, progettato per deployare un'infrastruttura containerizzata sicura e scalabile.

## ✅ Componenti Completati

### 🏗️ Infrastruttura Base (3 ruoli)
- ✅ **podman-server**: Installazione Podman e configurazione rootless
- ✅ **postgresql-podman**: Database PostgreSQL condiviso
- ⚠️ **traefik-base**: Da configurare (ruolo esterno)

### 📱 Servizi Applicativi (5 ruoli)
- ✅ **vaultwarden**: Password manager (Bitwarden-compatible)
- ✅ **codium-server**: IDE web (VS Code)
- ✅ **forgejo**: Git server self-hosted
- ✅ **n8n**: Workflow automation
- ✅ **vikunja**: Task management (API + Frontend)

### 🔐 Networking & Autenticazione (2 ruoli)
- ✅ **netbird**: VPN overlay management
- ✅ **authelia**: SSO gateway con 2FA

### 💾 Backup & Monitoring (3 ruoli)
- ✅ **minio-server**: S3-compatible storage
- ✅ **restic**: Backup automatizzati con retention
- ✅ **monitoring**: Prometheus + Grafana + Node Exporter + cAdvisor

## 📁 Struttura Repository

```
podmanMash/
├── README.md                    # Documentazione principale
├── LICENSE                      # MIT License
├── .gitignore                   # Git ignore rules
├── site.yml                     # Playbook Ansible principale
├── inventory.ini.example        # Template inventory
├── group_vars/
│   └── all.yml                  # Variabili globali
├── vars/
│   └── vault.yml.example        # Template secrets
├── docs/
│   ├── ARCHITECTURE.md          # Architettura dettagliata
│   ├── DEPLOYMENT.md            # Guida deployment
│   └── TROUBLESHOOTING.md       # Risoluzione problemi
└── roles/
    ├── podman-server/           # [INFRA]
    │   └── tasks/main.yml
    ├── postgresql-podman/       # [DB]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_postgresql.service.j2
    ├── vaultwarden/             # [APP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_vaultwarden.service.j2
    ├── codium-server/           # [APP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_codium_server.service.j2
    ├── forgejo/                 # [APP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_forgejo.service.j2
    ├── n8n/                     # [APP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/n8n.env.j2
    │   └── templates/systemd_podman_n8n.service.j2
    ├── vikunja/                 # [APP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/systemd_podman_vikunja_api.service.j2
    │   └── templates/systemd_podman_vikunja_frontend.service.j2
    ├── netbird/                 # [NET]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_netbird_management.service.j2
    ├── authelia/                # [AUTH]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/configuration.yml.j2
    │   └── templates/systemd_podman_authelia.service.j2
    ├── minio-server/            # [BACKUP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/systemd_podman_minio.service.j2
    ├── restic/                  # [BACKUP]
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/restic.env.j2
    │   ├── templates/restic-backup.sh.j2
    │   ├── templates/systemd_restic_backup.service.j2
    │   └── templates/systemd_restic_backup.timer.j2
    └── monitoring/              # [MONITOR]
        ├── defaults/main.yml
        ├── tasks/main.yml
        ├── templates/prometheus.yml.j2
        ├── templates/systemd_podman_prometheus.service.j2
        ├── templates/systemd_podman_node_exporter.service.j2
        ├── templates/systemd_podman_cadvisor.service.j2
        └── templates/systemd_podman_grafana.service.j2
```

## 🎯 Caratteristiche Principali

### Sicurezza
- ✅ **Rootless execution**: Tutti i container senza privilegi root
- ✅ **SELinux support**: Labels applicati correttamente
- ✅ **Ansible Vault**: Tutte le credenziali criptate
- ✅ **VPN overlay**: Netbird per accesso sicuro
- ✅ **SSO**: Authelia con 2FA

### Affidabilità
- ✅ **Systemd integration**: Gestione servizi robusta
- ✅ **User lingering**: Servizi persistenti al reboot
- ✅ **Backup automatici**: Restic con retention policy
- ✅ **Monitoring**: Prometheus + Grafana

### Scalabilità
- ✅ **Database condiviso**: PostgreSQL per tutti i servizi
- ✅ **Host networking**: Performance ottimali
- ✅ **Service isolation**: Ogni servizio disabilitabile
- ✅ **Modular design**: Ruoli Ansible indipendenti

## 📊 Statistiche Progetto

- **Ruoli Ansible**: 12 (11 custom + 1 esterno)
- **Servizi deployati**: 15+
- **File template**: 25+
- **Linee di codice**: ~2000+
- **Documentazione**: 3 guide complete

## 🚀 Quick Start

```bash
# 1. Configura inventory
cp inventory.ini.example inventory.ini
# Modifica con il tuo server

# 2. Configura variabili
vim group_vars/all.yml
# Imposta mash_base_hostname

# 3. Crea vault
ansible-vault create vars/vault.yml
# Usa vars/vault.yml.example come template

# 4. Deploy!
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## 📚 Documentazione

- **[README.md](../README.md)**: Overview e quick start
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Design e principi architetturali
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Guida deployment passo-passo
- **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)**: Risoluzione problemi comuni

## ⚠️ Note Importanti

### Traefik Configuration
Il ruolo `traefik-base` **non è incluso** in questo progetto. È necessario:
1. Configurare Traefik separatamente per Podman
2. Abilitare il provider Podman in Traefik
3. Configurare TLS/SSL (Let's Encrypt raccomandato)

Tutti i servizi includono già le label Traefik necessarie.

### Requisiti Minimi
- **OS**: Linux con systemd
- **RAM**: 4GB (8GB raccomandato)
- **Storage**: 50GB (100GB raccomandato)
- **Ansible**: 2.10+

### Servizi Esposti

Dopo il deployment, i seguenti servizi saranno disponibili:

| Servizio | URL | Descrizione |
|----------|-----|-------------|
| Vaultwarden | `https://vault.example.com` | Password manager |
| Forgejo | `https://git.example.com` | Git server |
| N8N | `https://n8n.example.com` | Workflow automation |
| Codium | `https://code.example.com` | Web IDE |
| Vikunja | `https://tasks.example.com` | Task manager |
| Netbird | `https://netbird.example.com` | VPN management |
| Authelia | `https://auth.example.com` | SSO gateway |
| MinIO | `https://s3.example.com` | S3 storage |
| Grafana | `https://grafana.example.com` | Dashboards |
| Prometheus | `https://prometheus.example.com` | Metrics |

## 🔄 Prossimi Passi

1. **Configurare Traefik** per il reverse proxy
2. **Configurare DNS** per tutti i domini
3. **Testare deployment** in ambiente di staging
4. **Configurare backup esterni** (opzionale)
5. **Personalizzare servizi** secondo necessità

## 🤝 Contribuire

Questo progetto è open source (MIT License). Contributi benvenuti!

## 📞 Supporto

- **Issues**: Apri un issue su GitHub
- **Documentazione**: Consulta `docs/`
- **Logs**: `journalctl --user -u SERVICE_NAME -f`

---

**Progetto completato**: Tutti i ruoli Ansible e la documentazione sono stati creati con successo! 🎉
