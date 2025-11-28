# Guida al Deployment - MASH Podman Edition

## Prerequisiti

> [!TIP]
> **Nuovo utente?**
> Se non hai mai usato Ansible o non hai ancora configurato il tuo computer, inizia dalla nostra **[Guida Zero-to-Hero](GETTING_STARTED.md)**.

### Server Requirements

- **OS**: Linux (Fedora, RHEL, CentOS, Ubuntu 20.04+)
- **RAM**: Minimo 4GB, raccomandato 8GB+
- **Storage**: Minimo 50GB, raccomandato 100GB+
- **CPU**: 2+ cores
- **Network**: Connessione internet stabile

### Software Requirements

- **Ansible**: 2.10+
- **Python**: 3.8+
- **SSH**: Accesso SSH configurato

## Passo 1: Preparazione del Server

### 1.1 Crea l'utente Ansible

```bash
# Sul server target
sudo useradd -m -s /bin/bash mash
sudo usermod -aG wheel mash  # Per RHEL/Fedora
# oppure
sudo usermod -aG sudo mash   # Per Ubuntu/Debian

# Configura sudo senza password (opzionale ma raccomandato)
echo "mash ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/mash
```

### 1.2 Configura SSH Key

```bash
# Dalla tua macchina locale
ssh-keygen -t ed25519 -C "mash-deployment"
ssh-copy-id mash@your-server.example.com
```

## Passo 2: Configurazione Ansible

### 2.1 Clona il Repository

```bash
git clone https://github.com/aliennatione/podmanMash.git
cd podmanMash
```

### 2.2 Crea l'Inventory

```bash
cp inventory.ini.example inventory.ini
```

Modifica `inventory.ini`:

```ini
[mash_servers]
mash.example.com ansible_user=mash
```

### 2.3 Configura le Variabili

Modifica `group_vars/all.yml`:

```yaml
mash_base_hostname: "example.com"
mash_timezone: "Europe/Rome"
```

### 2.4 Crea il Vault

```bash
# Crea il file vault
ansible-vault create vars/vault.yml
```

Inserisci le credenziali (vedi `vars/vault.yml.example` per la struttura completa):

```yaml
---
# PostgreSQL
vault_postgresql_podman_root_password: "STRONG_PASSWORD_HERE"

# Vaultwarden
vault_vaultwarden_admin_token: "RANDOM_TOKEN_HERE"

# ... (continua con tutte le altre credenziali)
```

**Suggerimento**: Genera password sicure con:

```bash
openssl rand -base64 32
```

## Passo 3: Verifica Pre-Deployment

### 3.1 Test Connessione

```bash
ansible -i inventory.ini all -m ping --ask-vault-pass
```

### 3.2 Verifica Sintassi Playbook

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

### 3.3 Dry Run

```bash
ansible-playbook -i inventory.ini site.yml --check --ask-vault-pass
```

## Passo 4: Deployment

### 4.1 Esegui il Playbook Completo

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

**Tempo stimato**: 15-30 minuti (dipende dalla connessione internet)

### 4.2 Deployment Parziale (Opzionale)

Per deployare solo specifici ruoli:

```bash
# Solo infrastruttura
ansible-playbook -i inventory.ini site.yml --tags "common,podman-server,postgresql-podman" --ask-vault-pass

# Solo applicazioni
ansible-playbook -i inventory.ini site.yml --tags "vaultwarden,forgejo,n8n" --ask-vault-pass
```

## Passo 5: Post-Deployment

### 5.1 Verifica Servizi

SSH nel server e verifica i servizi:

```bash
ssh mash@your-server.example.com

# Verifica servizi systemd user
systemctl --user status traefik
systemctl --user status postgresql
systemctl --user status homepage
systemctl --user status semaphore
systemctl --user status vaultwarden
systemctl --user status codium-server
systemctl --user status forgejo
systemctl --user status n8n
systemctl --user status vikunja-api
systemctl --user status vikunja-frontend
systemctl --user status netbird-management
systemctl --user status authelia
systemctl --user status minio
systemctl --user status prometheus
systemctl --user status prometheus
systemctl --user status grafana
systemctl --user status gui-app-desktop  # Se abilitato
systemctl --user status gui-app-arch     # Se abilitato
systemctl --user status gui-app-alpine   # Se abilitato

# Verifica container in esecuzione
podman ps
```

### 5.2 Configura DNS

Aggiungi record DNS per tutti i servizi:

```
# Dashboard
hub.example.com        -> IP_SERVER

# Admin Tools (VPN-only)
vault.example.com      -> IP_SERVER
code.example.com       -> IP_SERVER
semaphore.example.com  -> IP_SERVER

# Applications
git.example.com        -> IP_SERVER
n8n.example.com        -> IP_SERVER
tasks.example.com      -> IP_SERVER

# Infrastructure
traefik.example.com    -> IP_SERVER
netbird.example.com    -> IP_SERVER
auth.example.com       -> IP_SERVER
s3.example.com         -> IP_SERVER
console.s3.example.com -> IP_SERVER

# Monitoring
grafana.example.com    -> IP_SERVER
prometheus.example.com -> IP_SERVER

# GUI Apps (KasmVNC)
desktop.example.com    -> IP_SERVER
arch.example.com       -> IP_SERVER
alpine.example.com     -> IP_SERVER
```

### 5.3 Configura Traefik

Assicurati che Traefik sia configurato per:

- **TLS/SSL**: Certificati Let's Encrypt
- **Authelia Integration**: Forward auth per servizi protetti
- **Label Discovery**: Scoperta automatica servizi Podman

### 5.4 Configura Authelia

1. Accedi al server
2. Crea il file utenti:

```bash
# Genera hash password
podman run --rm authelia/authelia:latest authelia crypto hash generate argon2 --password 'YOUR_PASSWORD'

# Crea users_database.yml
cat > ~/authelia/users_database.yml <<EOF
users:
  admin:
    displayname: "Admin User"
    password: "HASH_FROM_ABOVE"
    email: admin@example.com
    groups:
      - admins
      - users
EOF
```

3. Riavvia Authelia:

```bash
systemctl --user restart authelia
```

### 5.5 Configura Netbird

1. Accedi a `https://netbird.example.com`
2. Completa il setup iniziale
3. Crea una setup key per i client
4. Aggiorna `vault.yml` con la setup key generata

### 5.6 Inizializza MinIO

```bash
# Accedi a https://console.s3.example.com
# Usa le credenziali da vault_minio_server_access_key e vault_minio_server_secret_key

# Crea il bucket per Restic
# Nome bucket: restic-backups
```

### 5.7 Test Backup

```bash
# Esegui manualmente il primo backup
systemctl --user start restic-backup.service

# Verifica lo stato
systemctl --user status restic-backup.service

# Controlla i log
journalctl --user -u restic-backup.service -f
```

### 5.8 Configura Semaphore (Opzionale)

> [!NOTE]
> Semaphore richiede accesso SSH all'host per eseguire playbook. Configura una chiave SSH dedicata per il container.

1. Genera una chiave SSH dedicata:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/semaphore_key -N ""
```

2. Aggiungi la chiave pubblica a `~/.ssh/authorized_keys`:
```bash
cat ~/.ssh/semaphore_key.pub >> ~/.ssh/authorized_keys
```

3. Nella UI di Semaphore:
   - Crea un nuovo Key Store
   - Incolla il contenuto di `~/.ssh/semaphore_key` (chiave privata)
   - Crea un nuovo Inventory puntando a `localhost`
   - Crea un Repository puntando al progetto MASH

## Passo 6: Accesso ai Servizi

### 6.1 Homepage Dashboard

- URL: `https://hub.example.com`
- **Pubblicamente accessibile** - mostra tutti i servizi disponibili

### 6.2 Semaphore (VPN-only)

- URL: `https://semaphore.example.com`
- Username: Da `vault_semaphore_admin_user`
- Password: Da `vault_semaphore_admin_password`
- **Accessibile solo via VPN Netbird**

### 6.3 Vaultwarden (VPN-only)

- URL: `https://vault.example.com`
- Admin panel: `https://vault.example.com/admin`
- Token: Da `vault_vaultwarden_admin_token`

### 6.4 Forgejo

- URL: `https://git.example.com`
- Completa il setup wizard al primo accesso

### 6.5 N8N

- URL: `https://n8n.example.com`
- Crea l'account owner al primo accesso

### 6.6 Codium Server (VPN-only)

- URL: `https://code.example.com`
- Password: Da `vault_codium_server_password`

### 6.7 Vikunja

- URL: `https://tasks.example.com`
- Registra il primo utente

### 6.8 Grafana

- URL: `https://grafana.example.com`
- Username: `admin`
- Password: Da `vault_grafana_admin_password`

**Configurazione Prometheus Data Source**:
1. Settings → Data Sources → Add data source
2. Seleziona Prometheus
3. URL: `http://localhost:9090`
4. Save & Test

## Troubleshooting

Vedi [TROUBLESHOOTING.md](TROUBLESHOOTING.md) per problemi comuni e soluzioni.

## Aggiornamenti

Per aggiornare i servizi:

```bash
# Aggiorna le immagini nei defaults/main.yml di ogni ruolo
# Poi ri-esegui il playbook
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Backup e Restore

### Backup Manuale

```bash
ssh mash@your-server.example.com
systemctl --user start restic-backup.service
```

### Restore

```bash
# Lista snapshot disponibili
podman run --rm --env-file ~/restic/restic.env restic/restic snapshots

# Restore specifico snapshot
podman run --rm --env-file ~/restic/restic.env \
  -v /home/mash/restore:/restore:z \
  restic/restic restore SNAPSHOT_ID --target /restore
```

## Sicurezza

- **Cambia tutte le password di default** nel vault
- **Abilita 2FA** su Authelia per tutti gli utenti
- **Configura firewall** per bloccare porte non necessarie
- **Monitora i log** regolarmente via Grafana
- **Testa i backup** periodicamente

## Supporto

Per problemi o domande:
- Apri un issue su GitHub
- Consulta la documentazione ufficiale dei singoli servizi
- Verifica i log: `journalctl --user -u SERVICE_NAME -f`
