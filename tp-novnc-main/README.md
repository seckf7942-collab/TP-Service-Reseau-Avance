# TP : noVNC, accès au bureau distant depuis un navigateur

**Cours** : Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
**Enseignant** : Dr GUEYE
**Étudiante** : Fatou Seck

## Objectif

Rendre le bureau d'une machine Linux accessible depuis un navigateur web grâce à noVNC et websockify, sécuriser l'accès par un tunnel SSH, puis automatiser le démarrage des services.

## Architecture

Un navigateur ne sait parler qu'HTTP et WebSocket, pas TCP brut. **websockify** fait le pont entre le navigateur et le serveur VNC.

```
Navigateur --(WebSocket, port 6080)--> websockify --(TCP, port 5902)--> Serveur VNC
```

## Environnement

| Élément | Valeur |
|---|---|
| Serveur | VM Ubuntu 24.04 sous VirtualBox, IP `192.168.1.130` (accès par pont) |
| Client | PC Windows, navigateur Chrome |
| Serveur VNC | TigerVNC, affichage `:2`, port **5902**, écoute locale |
| noVNC | `/opt/noVNC`, proxy sur le port **6080** |

> Le TP utilise le port 5901. Ici l'affichage `:1` est occupé par la session graphique d'Ubuntu : le port **5902** est utilisé partout.

## 1. Installation de noVNC et de websockify (VM)

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
ls
```

![Clone de noVNC](01-novnc-clone.png)

Sur Ubuntu 24.04, pip refuse d'installer dans le système sans l'option `--break-system-packages` :

```bash
sudo apt install python3-pip -y
sudo pip3 install websockify --break-system-packages
websockify --help | head -3
```

![websockify installé](02-websockify.png)

## 2. Lancement de noVNC

Vérification de la session VNC :

![vncserver -list](03-vncserver-list.png)

Démarrage du proxy :

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

![novnc_proxy](04-novnc-proxy.png)

Ouverture du port dans le pare-feu :

```bash
sudo ufw allow 6080/tcp
```

![ufw 6080](05-ufw-6080.png)

## 3. Accès depuis le navigateur

Adresse : `http://192.168.1.130:6080/vnc.html`. Le navigateur affiche « Non sécurisé » et noVNC un bandeau rouge sur l'absence de HTTPS.

![Page noVNC via l'IP](06-novnc-page-ip.png)

![Terminal via l'IP](07-novnc-terminal-ip.png)

## 4. Sécurisation par tunnel SSH

Depuis PowerShell sur Windows :

```powershell
ssh -L 6080:localhost:6080 fatou-seck@192.168.1.130
```

![Tunnel SSH](08-ssh-tunnel-6080.png)

Le navigateur ouvre `http://localhost:6080/vnc.html`. Les avertissements ont disparu : `localhost` est une origine sûre et le trafic est chiffré par le tunnel.

![Page noVNC via localhost](09-novnc-page-localhost.png)

![Terminal via localhost](10-novnc-terminal-localhost.png)

## 5. Démarrage automatique (systemd)

`/etc/systemd/system/vncserver.service` :

```ini
[Unit]
Description=TigerVNC server (display :2)
After=network.target

[Service]
Type=forking
User=fatou-seck
ExecStartPre=-/usr/bin/vncserver -kill :2
ExecStart=/usr/bin/vncserver :2 -localhost yes
ExecStop=/usr/bin/vncserver -kill :2

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/novnc.service` :

```ini
[Unit]
Description=noVNC (websockify)
After=vncserver.service
Requires=vncserver.service

[Service]
User=fatou-seck
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver novnc
```

Le tiret de `ExecStartPre=-...` fait ignorer l'échec du nettoyage au premier démarrage : le statut `FAILURE` affiché pour cette ligne n'est pas une erreur.


Après le redémarrage de la VM, les deux services sont actifs sans intervention :

![Services après redémarrage](12-services-apres-reboot.png)

Bureau XFCE complet affiché dans le navigateur via le tunnel :

![Bureau après redémarrage](13-bureau-apres-reboot.png)

## Questions de réflexion

**Utilité de websockify.** Le navigateur ne peut ouvrir que HTTP et WebSocket, pas des sockets TCP. Websockify traduit les connexions WebSocket en TCP vers le serveur VNC, et inversement. Avec `novnc_proxy`, il sert aussi les fichiers web de noVNC.

**noVNC et clients VNC standards.** Les clients standards (RealVNC, TigerVNC, Remmina) sont des applications natives qui parlent RFB directement en TCP. noVNC est un client JavaScript qui s'exécute dans le navigateur et passe par websockify.

**Avantages et inconvénients de noVNC.**

| Critère | noVNC | Application native |
|---|---|---|
| Installation | Aucune | À installer |
| Plateformes | Tout navigateur moderne | Dépend de l'OS |
| Architecture | Composant en plus (websockify) | Connexion directe |
| Performances | Plus faibles | Meilleures |
| Sécurité | Pas de TLS par défaut | Selon le client |
| Fonctions | Presse-papiers limité, pas de transfert de fichiers | Plus riches |

## Adaptations du TP

| Point du TP | Adaptation |
|---|---|
| Port 5901 | Port 5902 (affichage `:1` occupé) |
| `pip install websockify` | Option `--break-system-packages` (Ubuntu 24.04) |
| Accès au port 6080 | Règle `ufw allow 6080/tcp` |
| Démarrage automatique | Deux services systemd |
| Utilisateur root | Utilisateur normal `fatou-seck` |

## Conclusion

noVNC rend le bureau distant accessible depuis un navigateur sans logiciel client. Le tunnel SSH chiffre la liaison et systemd garantit le redémarrage automatique des services. La solution est pratique mais moins performante qu'un client natif, et n'est sûre que si la liaison est protégée par un tunnel SSH ou par HTTPS.
