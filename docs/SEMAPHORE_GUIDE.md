# Guida a SemaphoreUI - Gestione Visuale dell'Infrastruttura

**SemaphoreUI** è il cuore operativo di MASH. Ti permette di gestire, aggiornare e mantenere l'intera infrastruttura tramite una comoda interfaccia web, accessibile via VPN.

## 🚀 Setup Iniziale

### 1. Accesso
- **URL**: `https://semaphore.<tuo-dominio>` (Accessibile solo via VPN)
- **Credenziali**: Definite in `vault.yml` (`vault_semaphore_admin_user`)

### 2. Configurazione Progetto
Al primo accesso, crea un nuovo progetto (es. "MASH Infrastructure").

#### Key Store
Vai su **Key Store** e aggiungi le chiavi necessarie:
1. **SSH Key**: La chiave privata per accedere all'host (quella generata in fase di deployment).
   - Type: SSH Key
   - Name: `MASH Host Key`
2. **Vault Password**: La password per decriptare `vars/vault.yml`.
   - Type: Login Password (o simile, dipende dalla versione)
   - Name: `Ansible Vault Pass`

#### Inventory
Vai su **Inventory** e crea un inventory statico:
- Name: `Localhost`
- Content:
  ```ini
  [mash_servers]
  localhost ansible_connection=local
  ```
  *(Nota: Poiché Semaphore gira in un container sulla stessa rete, può usare `local` o l'IP dell'host. Se usi `local`, assicurati che il container abbia accesso ai file necessari, altrimenti usa l'IP della VPN dell'host e la chiave SSH).*

#### Repository
Vai su **Repositories** e collega il tuo repo Git:
- Name: `MASH Repo`
- URL: `https://github.com/aliennatione/podmanMash.git` (o il tuo fork privato)
- Branch: `main`

## 🛠️ Creazione Task Templates

I "Task Templates" sono i comandi che eseguirai regolarmente. Ecco i fondamentali da creare:

### 1. Deploy All (Aggiornamento Completo)
Esegue l'intero playbook. Utile per aggiornamenti massivi.
- **Playbook**: `site.yml`
- **Inventory**: `Localhost`
- **Repository**: `MASH Repo`
- **Vault Password**: `Ansible Vault Pass`

### 2. Manage GUI Apps (Aggiornamento Rapido)
Esegue solo il ruolo `gui-apps`. Usalo quando aggiungi/rimuovi app desktop.
- **Playbook**: `site.yml`
- **Inventory**: `Localhost`
- **Repository**: `MASH Repo`
- **Vault Password**: `Ansible Vault Pass`
- **Extra CLI Arguments**: `--tags gui-apps`

### 3. Update Containers (Aggiornamento Immagini)
Aggiorna solo i container (pull delle nuove immagini).
- **Playbook**: `site.yml`
- **Extra CLI Arguments**: `--tags update` (Se implementato, o usa `--tags all` per un aggiornamento completo che include il pull)

### 4. Backup Now
Esegue un backup immediato con Restic.
- **Playbook**: `site.yml`
- **Extra CLI Arguments**: `--tags restic`

## 🔄 Workflow Tipico

1. **Modifica Configurazione**:
   - Apri **Codium** (`https://code.<tuo-dominio>`).
   - Modifica `group_vars/all.yml` (es. aggiungi una nuova GUI App).
   - Fai Commit & Push delle modifiche.

2. **Applica Modifiche**:
   - Vai su **SemaphoreUI**.
   - Seleziona il task appropriato (es. "Manage GUI Apps").
   - Clicca **Run**.

3. **Verifica**:
   - Guarda i log in tempo reale su Semaphore.
   - Verifica che la nuova app sia online.

## 🤖 Automazione (Opzionale)

Puoi configurare Semaphore per eseguire task automaticamente:
- **Cron**: Esegui "Update Containers" ogni notte alle 04:00.
- **Webhooks**: Esegui "Deploy All" automaticamente quando fai push su GitHub.

---

**Nota**: SemaphoreUI è potente. Usalo con cautela e verifica sempre i log!
