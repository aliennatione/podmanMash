# Troubleshooting - MASH Podman Edition

## Problemi Comuni

### 1. Servizi Non Si Avviano

#### Sintomo
```bash
systemctl --user status SERVICE_NAME
# Output: Failed to start...
```

#### Diagnosi

```bash
# Controlla i log dettagliati
journalctl --user -u SERVICE_NAME -n 50

# Verifica che l'utente abbia lingering abilitato
loginctl show-user $USER | grep Linger
# Output dovrebbe essere: Linger=yes

# Verifica XDG_RUNTIME_DIR
echo $XDG_RUNTIME_DIR
# Dovrebbe essere: /run/user/$(id -u)
```

#### Soluzioni

```bash
# Riabilita lingering
sudo loginctl enable-linger $USER

# Ricarica systemd daemon
systemctl --user daemon-reload

# Riavvia il servizio
systemctl --user restart SERVICE_NAME
```

### 2. Container Non Riesce a Connettersi al Database

#### Sintomo
```
Error: could not connect to database
Connection refused on localhost:5432
```

#### Diagnosi

```bash
# Verifica che PostgreSQL sia in esecuzione
systemctl --user status postgresql

# Verifica che PostgreSQL ascolti sulla porta corretta
ss -tlnp | grep 5432

# Testa connessione locale
podman exec postgresql psql -U postgres -c "SELECT 1;"
```

#### Soluzioni

```bash
# Riavvia PostgreSQL
systemctl --user restart postgresql

# Verifica che il servizio usi --network host
systemctl --user cat postgresql | grep "network host"

# Attendi che PostgreSQL sia pronto
sleep 10
systemctl --user restart SERVICE_NAME
```

### 3. Permessi SELinux

#### Sintomo
```
Error: permission denied
SELinux is preventing access
```

#### Diagnosi

```bash
# Controlla audit log
sudo ausearch -m avc -ts recent

# Verifica modalità SELinux
getenforce
```

#### Soluzioni

```bash
# Opzione 1: Usa :z flag per volumi (già implementato)
# Verifica che i template usino :z

# Opzione 2: Disabilita label per servizi specifici
# Già implementato con --security-opt label=disable

# Opzione 3: Genera policy custom (avanzato)
sudo ausearch -m avc -ts recent | audit2allow -M mypolicy
sudo semodule -i mypolicy.pp
```

### 4. Podman Pull Fallisce

#### Sintomo
```
Error: error pulling image
connection timeout
```

#### Diagnosi

```bash
# Verifica connettività
ping -c 3 docker.io

# Verifica registries configurati
cat /etc/containers/registries.conf
```

#### Soluzioni

```bash
# Configura registries alternativi
mkdir -p ~/.config/containers
cat > ~/.config/containers/registries.conf <<EOF
[registries.search]
registries = ['docker.io', 'quay.io']
EOF

# Riprova il pull manualmente
podman pull docker.io/library/postgres:16-alpine

# Se dietro proxy, configura proxy
export HTTP_PROXY=http://proxy:port
export HTTPS_PROXY=http://proxy:port
```

### 5. Systemd User Services Non Persistono al Reboot

#### Sintomo
Dopo il riavvio del server, i servizi non si avviano automaticamente.

#### Diagnosi

```bash
# Verifica lingering
loginctl show-user $USER | grep Linger

# Verifica che i servizi siano enabled
systemctl --user list-unit-files | grep enabled
```

#### Soluzioni

```bash
# Abilita lingering (CRUCIALE)
sudo loginctl enable-linger $USER

# Verifica che i servizi siano enabled
systemctl --user enable postgresql
systemctl --user enable vaultwarden
# ... per tutti i servizi

# Riavvia il server per testare
sudo reboot
```

### 6. Traefik Non Trova i Container

#### Sintomo
Traefik non espone i servizi, 404 o 502 errors.

#### Diagnosi

```bash
# Verifica che Traefik possa vedere i container Podman
# Nota: Traefik deve essere configurato per Podman provider

# Verifica labels sui container
podman inspect CONTAINER_NAME | grep -A 10 Labels
```

#### Soluzioni

```bash
# Assicurati che Traefik sia configurato per Podman
# Verifica la configurazione Traefik (non inclusa in questo progetto)

# Verifica che i container abbiano le label corrette
systemctl --user cat SERVICE_NAME | grep traefik.enable

# Riavvia Traefik
systemctl restart traefik  # O systemctl --user se rootless
```

### 7. Restic Backup Fallisce

#### Sintomo
```
Fatal: unable to open repository
repository does not exist
```

#### Diagnosi

```bash
# Verifica che MinIO sia raggiungibile
curl -I https://s3.example.com

# Verifica credenziali S3
cat ~/restic/restic.env

# Testa connessione S3
podman run --rm --env-file ~/restic/restic.env \
  restic/restic snapshots
```

#### Soluzioni

```bash
# Inizializza repository se non esiste
podman run --rm --env-file ~/restic/restic.env \
  restic/restic init

# Verifica che il bucket esista in MinIO
# Accedi alla console MinIO e crea il bucket se necessario

# Riprova il backup
systemctl --user start restic-backup.service
```

### 8. Out of Memory (OOM)

#### Sintomo
```
Container killed by OOM
System becomes unresponsive
```

#### Diagnosi

```bash
# Controlla memoria disponibile
free -h

# Verifica uso memoria per container
podman stats

# Controlla OOM kills
dmesg | grep -i oom
```

#### Soluzioni

```bash
# Aggiungi limiti di memoria ai container
# Modifica i template systemd aggiungendo:
# -m 512m  # Limita a 512MB

# Aumenta swap
sudo dd if=/dev/zero of=/swapfile bs=1G count=4
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Rendi permanente
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Disabilita servizi non essenziali
systemctl --user disable SERVICE_NAME
```

### 9. Database Corrotto

#### Sintomo
```
PostgreSQL: database corruption detected
PANIC: could not open file
```

#### Diagnosi

```bash
# Ferma PostgreSQL
systemctl --user stop postgresql

# Controlla integrità filesystem
df -h
sudo fsck /dev/sdXX  # Sostituisci con il device corretto
```

#### Soluzioni

```bash
# Opzione 1: Restore da backup
# Ferma tutti i servizi che usano PostgreSQL
systemctl --user stop n8n forgejo vikunja-api authelia netbird-management

# Restore da Restic
podman run --rm --env-file ~/restic/restic.env \
  -v ~/postgresql-restore:/restore:z \
  restic/restic restore latest --target /restore --path /backup/postgresql

# Sostituisci i dati
rm -rf ~/postgresql/*
mv ~/postgresql-restore/backup/postgresql/* ~/postgresql/

# Riavvia i servizi
systemctl --user start postgresql
# Attendi che sia pronto
sleep 10
systemctl --user start n8n forgejo vikunja-api authelia netbird-management

# Opzione 2: Ricostruisci database (ULTIMA RISORSA)
# Questo cancellerà tutti i dati!
systemctl --user stop postgresql
rm -rf ~/postgresql/*
systemctl --user start postgresql
# Ri-esegui il playbook per ricreare database e utenti
```

### 10. Porte Già in Uso

#### Sintomo
```
Error: address already in use
bind: address already in use
```

#### Diagnosi

```bash
# Trova quale processo usa la porta
sudo ss -tlnp | grep :PORT_NUMBER

# Verifica container in esecuzione
podman ps
```

#### Soluzioni

```bash
# Ferma il servizio conflittuale
systemctl --user stop CONFLICTING_SERVICE

# Oppure cambia la porta nel defaults/main.yml del ruolo
# Poi ri-esegui il playbook

# Verifica che non ci siano container zombie
podman ps -a
podman rm -f CONTAINER_ID
```

## Debug Avanzato

### Abilita Debug Logging

```bash
# Per systemd services
mkdir -p ~/.config/systemd/user/SERVICE_NAME.service.d/
cat > ~/.config/systemd/user/SERVICE_NAME.service.d/debug.conf <<EOF
[Service]
Environment="PODMAN_DEBUG=1"
EOF

systemctl --user daemon-reload
systemctl --user restart SERVICE_NAME
```

### Accedi ai Container per Debug

```bash
# Esegui shell in un container in esecuzione
podman exec -it CONTAINER_NAME /bin/sh

# Oppure avvia un container temporaneo per debug
podman run --rm -it --network host IMAGE_NAME /bin/sh
```

### Analisi Logs Centralizzata

```bash
# Tutti i log user services
journalctl --user -f

# Log specifico servizio con timestamp
journalctl --user -u SERVICE_NAME --since "1 hour ago"

# Esporta log per analisi
journalctl --user -u SERVICE_NAME --since today > service.log
```

## Ottenere Aiuto

Se i problemi persistono:

1. **Raccogli informazioni**:
```bash
# System info
uname -a
cat /etc/os-release
podman version
systemctl --version

# Service status
systemctl --user status --all | grep -E 'postgresql|vaultwarden|forgejo|n8n'

# Logs recenti
journalctl --user --since "1 hour ago" > debug-logs.txt
```

2. **Apri un issue** su GitHub includendo:
   - Output dei comandi sopra
   - Descrizione del problema
   - Passi per riprodurre
   - Configurazione (senza credenziali!)

3. **Consulta documentazione upstream**:
   - [Podman Troubleshooting](https://github.com/containers/podman/blob/main/troubleshooting.md)
   - Documentazione specifica del servizio che causa problemi

## Prevenzione

### Best Practices

1. **Backup regolari**: Verifica che Restic funzioni
2. **Monitoring**: Usa Grafana per monitorare risorse
3. **Updates**: Mantieni aggiornate le immagini container
4. **Testing**: Testa modifiche in ambiente non-produzione
5. **Documentation**: Documenta modifiche custom

### Health Checks

Crea uno script di health check:

```bash
#!/bin/bash
# ~/health-check.sh

echo "=== MASH Health Check ==="
echo ""

services=(
  "postgresql"
  "vaultwarden"
  "forgejo"
  "n8n"
  "vikunja-api"
  "vikunja-frontend"
  "netbird-management"
  "authelia"
  "minio"
  "prometheus"
  "grafana"
)

for service in "${services[@]}"; do
  status=$(systemctl --user is-active $service)
  if [ "$status" = "active" ]; then
    echo "✓ $service: OK"
  else
    echo "✗ $service: FAILED ($status)"
  fi
done

echo ""
echo "=== Container Count ==="
podman ps --format "{{.Names}}" | wc -l
echo ""
echo "=== Disk Usage ==="
df -h ~
```

Esegui regolarmente:

```bash
chmod +x ~/health-check.sh
~/health-check.sh
```
