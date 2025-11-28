# Guida Introduttiva: Zero-to-Hero

Questa guida ti accompagnerà passo dopo passo nella preparazione del tuo ambiente di lavoro (Control Node) e del tuo server (Managed Node) per deployare MASH Podman Edition.

**Obiettivo**: Arrivare al punto in cui puoi eseguire il comando `ansible-playbook` con successo.

---

## Parte 1: Il Tuo Computer (Control Node)

Il "Control Node" è il computer da cui eseguirai i comandi Ansible. Può essere il tuo laptop (Windows, Mac, Linux).

### 1. Installazione Software Base

#### 🪟 Windows
Su Windows, raccomandiamo vivamente di usare **WSL2** (Windows Subsystem for Linux).

1.  Apri PowerShell come Amministratore ed esegui:
    ```powershell
    wsl --install
    ```
2.  Riavvia il computer se richiesto.
3.  Apri "Ubuntu" dal menu Start e completa la configurazione iniziale (username e password).
4.  D'ora in poi, tutti i comandi "Linux" andranno eseguiti nel terminale Ubuntu.

#### 🍎 macOS
1.  Apri il Terminale.
2.  Installa i Command Line Tools (include Git):
    ```bash
    xcode-select --install
    ```
3.  (Opzionale ma raccomandato) Installa [Homebrew](https://brew.sh/).

#### 🐧 Linux
Sei già a posto! Assicurati solo di avere `git` e `python3` installati.

### 2. Installazione Ansible

Ansible è scritto in Python. Il modo più pulito per installarlo è tramite `pip` (o `pipx`).

```bash
# Aggiorna pip
python3 -m pip install --user --upgrade pip

# Installa Ansible
python3 -m pip install --user ansible

# Verifica installazione
ansible --version
```
*Se il comando non viene trovato, potresti dover aggiungere `~/.local/bin` al tuo PATH.*

### 3. Configurazione SSH Key

Per collegarti al server senza password (necessario per l'automazione), devi generare una chiave SSH.

1.  **Genera la chiave** (se non ne hai già una):
    ```bash
    ssh-keygen -t ed25519 -C "mash-deploy"
    ```
    Premi Invio per accettare il percorso di default e (opzionalmente) imposta una passphrase.

2.  **Copia la chiave sul server**:
    Sostituisci `utente` e `indirizzo-ip` con i dati del tuo server.
    ```bash
    ssh-copy-id -i ~/.ssh/id_ed25519.pub utente@indirizzo-ip
    ```
    Ti verrà chiesta la password dell'utente sul server una sola volta.

3.  **Testa la connessione**:
    ```bash
    ssh utente@indirizzo-ip
    ```
    Dovresti entrare senza digitare la password.

### 4. Ottenere il Progetto

Clona questo repository sul tuo computer:

```bash
git clone https://github.com/aliennatione/podmanMash.git
cd podmanMash
```

---

## Parte 2: Il Server (Managed Node)

Il server è la macchina dove gireranno i tuoi servizi.

### Requisiti Minimi
- **OS**: Ubuntu 20.04/22.04 LTS, Debian 11/12, Fedora, o CentOS Stream.
- **Risorse**: 2 CPU, 4GB RAM, 50GB Disco.
- **Accesso**: SSH attivo e utente con privilegi `sudo`.

### Preparazione Iniziale (Opzionale ma Raccomandata)

Se hai appena noleggiato un VPS, è buona norma aggiornarlo e creare un utente dedicato se non vuoi usare `root`.

1.  Accedi come root:
    ```bash
    ssh root@indirizzo-ip
    ```
2.  Crea l'utente `mash` (o altro nome):
    ```bash
    useradd -m -s /bin/bash mash
    passwd mash
    # Imposta una password forte
    ```
3.  Dai privilegi sudo:
    ```bash
    usermod -aG sudo mash       # Debian/Ubuntu
    # usermod -aG wheel mash    # Fedora/CentOS
    ```
4.  Configura sudo senza password (comodo per Ansible):
    ```bash
    echo "mash ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/mash
    ```
5.  Esci e copia la chiave SSH anche per questo nuovo utente (vedi Parte 1, punto 2).

---

## Parte 3: Configurazione Progetto

Ora che le macchine sono pronte, configura MASH.

1.  **Crea l'Inventory**:
    ```bash
    cp inventory.ini.example inventory.ini
    nano inventory.ini
    ```
    Modifica inserendo l'IP del tuo server e l'utente SSH:
    ```ini
    [mash_servers]
    mash.example.com ansible_host=192.168.1.100 ansible_user=mash
    ```

2.  **Configura Variabili Globali**:
    ```bash
    nano group_vars/all.yml
    ```
    Imposta il tuo dominio base (es. `miodominio.com`).

3.  **Gestione Segreti (Vault)**:
    ```bash
    ansible-vault create vars/vault.yml
    ```
    Copia il contenuto di `vars/vault.yml.example` e inserisci le tue password reali.

---

## Parte 4: Deployment!

Sei pronto. Lancia il comando magico:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

Ansible ti chiederà la password del Vault (quella che hai scelto al punto 3) e poi inizierà a configurare tutto automaticamente.

Buon divertimento! 🚀
