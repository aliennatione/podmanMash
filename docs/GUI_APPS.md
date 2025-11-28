# GUI Apps - Desktop Containerizzati

MASH Podman Edition include un ruolo flessibile `gui-apps` per deployare applicazioni desktop containerizzate accessibili via browser.
Utilizziamo le immagini ufficiali di **KasmWeb** (basate su KasmVNC) per garantire alte prestazioni, supporto audio e clipboard.

## 🚀 Come Aggiungere una Nuova App

Non è necessario modificare il codice del ruolo. Basta aggiungere una voce alla lista `mash_gui_apps` nel file `group_vars/all.yml`.

### Esempio Configurazione

```yaml
mash_gui_apps:
  # Esempio 1: Desktop Completo (VPN Only)
  - name: "desktop"
    image: "kasmweb/debian-bookworm-desktop:1.14.0"
    port: 6901
    vpn_only: true
    shm_size: "1g"
    description: "Debian Desktop"

  # Esempio 2: Browser (Pubblico)
  - name: "chrome"
    image: "kasmweb/chrome:1.14.0"
    port: 6902
    vpn_only: false
    shm_size: "512m"
    description: "Google Chrome"
```

### Parametri Disponibili

| Parametro | Descrizione | Default |
|-----------|-------------|---------|
| `name` | Nome univoco dell'app (usato per URL e servizio) | **Richiesto** |
| `image` | Immagine Docker KasmWeb da utilizzare | **Richiesto** |
| `port` | Porta univoca sull'host (deve essere libera) | **Richiesto** |
| `vpn_only` | Se `true`, accessibile solo via VPN Netbird | `true` |
| `shm_size` | Dimensione memoria condivisa (es. `512m`, `1g`) | `512m` |

## 🌐 Accesso alle App

Le applicazioni saranno accessibili ai seguenti URL:

- `https://<name>.<tuo-dominio>`
- Esempio: `https://desktop.example.com`

**Credenziali Default**:
- User: `kasm_user`
- Password: Definita in `vault_gui_apps_password` (default: `password`)

## 📦 Immagini Disponibili

Puoi usare qualsiasi immagine compatibile KasmVNC. Ecco alcune delle più popolari da [KasmWeb DockerHub](https://hub.docker.com/u/kasmweb):

- **OS**: `kasmweb/ubuntu-jammy-desktop`, `kasmweb/kali-linux-desktop`
- **Browser**: `kasmweb/chrome`, `kasmweb/firefox`, `kasmweb/brave`
- **Productivity**: `kasmweb/libreoffice`, `kasmweb/onlyoffice`
- **Media**: `kasmweb/vlc`, `kasmweb/gimp`, `kasmweb/blender`
- **Dev**: `kasmweb/vscode`, `kasmweb/sublime-text`

## 🖼️ Galleria di Configurazioni

MASH supporta diverse "filosofie" di desktop. Scegli quella che fa per te:

### 1. Standard: Debian Desktop
Il classico. Stabile, familiare, perfetto per chi vuole "solo che funzioni".
```yaml
  - name: "desktop"
    image: "kasmweb/debian-bookworm-desktop:1.14.0"
    port: 6901
    vpn_only: true
    shm_size: "1g"
```

### 2. Flex: Arch Linux
Per chi vuole dire "I use Arch btw" anche via browser.
```yaml
  - name: "arch"
    image: "kasmweb/arch-linux-desktop:1.14.0"
    port: 6903
    vpn_only: false
    shm_size: "512m"
```
*Tip: `sudo pacman -Syu fastfetch && fastfetch`*

### 3. Minimal: Alpine Linux
Leggerissimo ed efficiente. Ideale per macchine con risorse limitate.
```yaml
  - name: "alpine"
    image: "kasmweb/alpine-3-desktop:1.14.0"
    port: 6904
    vpn_only: false
    shm_size: "256m"
```

> [!NOTE]
> **Perché XFCE?**
> Le immagini ufficiali Kasm usano XFCE perché è il compromesso migliore tra leggerezza e compatibilità con VNC/Audio via web.
> Anche se Alpine potrebbe girare con Openbox o Sway, l'implementazione XFCE di Kasm garantisce che clipboard, audio e ridimensionamento funzionino out-of-the-box.

## 🤖 Gestione via SemaphoreUI

Puoi gestire le tue GUI Apps direttamente da SemaphoreUI senza toccare la riga di comando.

1. Crea un **Task Template** in Semaphore.
2. Playbook: `site.yml`
3. **Task Arguments** (Extra CLI Arguments): `--tags gui-apps`

Ora, ogni volta che modifichi `group_vars/all.yml` (magari via Codium), basta premere **Run** su questo task per applicare le modifiche (creare nuove app, rimuovere vecchie, aggiornare configurazioni) in pochi secondi.

## 🔒 Sicurezza

- **HTTPS**: Tutto il traffico è cifrato via Traefik.
- **VPN Whitelist**: Se `vpn_only: true`, l'app è invisibile da internet pubblico.
- **Isolamento**: Ogni app gira nel suo container rootless.
- **Persistenza**: La home directory `/home/kasm-user` è persistente su volume.

## 🔧 Troubleshooting

### Audio non funziona
Assicurati di usare un browser moderno (Chrome/Firefox) e che l'audio non sia mutato nella tab.

### Performance lente
Aumenta `shm_size` a `1g` o `2g` per applicazioni pesanti come browser o IDE.

### Schermo nero
Verifica i log del container:
```bash
podman logs gui-app-<name>
```
