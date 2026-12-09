# TP DHCP : mise en œuvre d'un serveur Kea

| | |
|---|---|
| **École** | DGI-ESP / UCAD |
| **Niveau** | L3 GLSI |
| **Cours** | Services Réseaux Avancés |
| **Année universitaire** | 2026-2027 |
| **Enseignant** | Dr. Kéba GUEYE |
| **Étudiante** | Fatou Seck |

> Toutes les captures d'écran sont disponibles dans ce dépôt ; leur numéro suit l'ordre du TP.

## Plan

1. [Objectif du TP](#objectif-du-tp)
2. [Vocabulaire](#vocabulaire)
3. [Architecture mise en place](#architecture-mise-en-place)
4. [Partie 1 : installation et configuration de Kea](#partie-1--installation-et-configuration-de-kea)
5. [Partie 2 : contrôle de la configuration et démarrage](#partie-2--contrôle-de-la-configuration-et-démarrage)
6. [Partie 3 : analyse de l'échange DHCP avec Wireshark](#partie-3--analyse-de-léchange-dhcp-avec-wireshark)
7. [Partie 4 : test de la réservation](#partie-4--test-de-la-réservation)
8. [Partie 5 : stockage MySQL et API REST](#partie-5--stockage-mysql-et-api-rest)
9. [Difficultés notables](#difficultés-notables)
10. [Bilan](#bilan)

---

## Objectif du TP

Sur un réseau, chaque machine a besoin d'une adresse IP, d'un masque, d'une passerelle et d'un serveur DNS. Le protocole **DHCP** permet de les distribuer automatiquement depuis un serveur central, au lieu de configurer chaque poste à la main.

Le TP consiste à déployer **Kea**, le serveur DHCP de l'ISC, puis à :
- déclarer un sous-réseau, une plage d'adresses et une adresse réservée ;
- vérifier la configuration avant de lancer le service ;
- observer l'échange entre client et serveur avec Wireshark ;
- contrôler que la réservation fonctionne ;
- enregistrer les baux dans MySQL et les consulter par l'API REST de Kea.

## Vocabulaire

| Mot | Sens |
|---|---|
| **DHCP** | *Dynamic Host Configuration Protocol* : protocole d'attribution automatique de la configuration IP. Il fonctionne sur UDP, port 67 pour le serveur et 68 pour le client |
| **Bail** | Durée pendant laquelle un client a le droit d'utiliser l'adresse reçue ; il doit ensuite la renouveler |
| **Plage (pool)** | Ensemble d'adresses que le serveur peut distribuer à n'importe quel client |
| **Réservation** | Adresse toujours attribuée à la même machine, reconnue par son adresse MAC |
| **Adresse MAC** | Adresse matérielle d'une carte réseau, sur 6 octets |
| **DORA** | Discover, Offer, Request, Acknowledge : les quatre messages d'une première attribution |
| **Identifiant de transaction** | Numéro choisi par le client et répété dans tous les messages d'un même échange, pour les relier entre eux |
| **NetworkManager** | Service qui gère les connexions réseau sur Ubuntu et sur la Debian graphique ; il se pilote avec `nmcli` |
| **Hook** | Extension chargée par Kea ; `lease_cmds` ajoute les commandes de gestion des baux |
| **Agent de contrôle** | `kea-ctrl-agent`, service HTTP qui reçoit les commandes de l'API et les transmet au serveur |
| **AppArmor** | Protection d'Ubuntu qui limite ce que chaque programme a le droit de lire ou d'ouvrir |

## Architecture mise en place

Le serveur DHCP ne doit pas répondre aux appareils du réseau domestique. Le TP se déroule donc sur un **réseau interne VirtualBox**, appelé `reseau-tp`, qui ne relie que mes deux machines virtuelles.

| Machine | Rôle | Interfaces |
|---|---|---|
| Ubuntu 24.04 (`fatou-seck-VirtualBox`) | Serveur Kea | `enp0s3` : NAT (accès Internet, `10.0.2.15`) ; `enp0s8` : `reseau-tp`, adresse fixe `192.168.50.1/24` |
| Debian 13 (`Debian-FATOU`) | Client | `enp0s3` : accès Internet ; `enp0s8` : `reseau-tp`, MAC `08:00:27:83:09:12`, en DHCP |

| Paramètre DHCP | Valeur |
|---|---|
| Sous-réseau | `192.168.50.0/24` |
| Plage | `192.168.50.100` – `192.168.50.200` |
| Adresse réservée au client Debian | `192.168.50.50` |
| Passerelle annoncée | `192.168.50.1` |
| DNS annoncé | `8.8.8.8` |
| Durée de bail | 3600 secondes |

---

## Partie 1 : installation et configuration de Kea

### Installation des paquets

```bash
sudo apt update
sudo apt install kea-dhcp4-server kea-ctrl-agent kea-admin wireshark -y
kea-dhcp4 -V
```

`kea-dhcp4-server` est le serveur DHCPv4, `kea-ctrl-agent` fournit l'API REST, `kea-admin` sert à préparer la base de données et `wireshark` à analyser le trafic. La commande `kea-dhcp4 -V` indique la version **2.4.1** et confirme que Kea sait utiliser MySQL (`MySQL backend 19.0`).

### Préparation du réseau

Dans VirtualBox, j'ai activé un deuxième adaptateur sur la VM Ubuntu, en mode « Réseau interne », nommé `reseau-tp`, et relié la carte `enp0s8` de la VM Debian à ce même réseau.

Le serveur reçoit une **adresse statique** sur cette carte, car un serveur DHCP ne peut pas dépendre de lui-même pour obtenir son adresse :

```bash
sudo nmcli con add type ethernet ifname enp0s8 con-name dhcpnet ipv4.method manual ipv4.addresses 192.168.50.1/24
sudo nmcli con up dhcpnet
```

La commande `ip a` montre ensuite `192.168.50.1/24` sur `enp0s8`.

### Fichier de configuration

Kea lit sa configuration dans `/etc/kea/kea-dhcp4.conf`, au format JSON. Le fichier d'origine a été mis de côté (`kea-dhcp4.conf.orig`) et remplacé par :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "lease-database": {
      "type": "memfile",
      "lfc-interval": 3600
    },
    "valid-lifetime": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",
        "pools": [ { "pool": "192.168.50.100 - 192.168.50.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.50.1" },
          { "name": "domain-name-servers", "data": "8.8.8.8" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:83:09:12",
            "ip-address": "192.168.50.50",
            "hostname": "client-debian"
          }
        ]
      }
    ]
  }
}
```

- **`interfaces`** : le serveur n'écoute que sur `enp0s8`, donc uniquement sur le réseau du TP ;
- **`control-socket`** : canal local par lequel l'agent de contrôle pourra envoyer des commandes au serveur (utilisé en partie 5) ;
- **`lease-database`** : stockage des baux dans un fichier (`memfile`) ; `lfc-interval` indique toutes les combien de secondes ce fichier est nettoyé ;
- **`subnet4`** : le sous-réseau, sa plage d'adresses et les options transmises aux clients ;
- **`reservations`** : la carte dont la MAC est `08:00:27:83:09:12` reçoit toujours `192.168.50.50`. Cette adresse est en dehors de la plage, ce qui évite qu'elle soit donnée à une autre machine.

---

## Partie 2 : contrôle de la configuration et démarrage

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

L'option `-t` analyse le fichier sans lancer le serveur. C'est une étape de sécurité : un fichier JSON mal formé ou une valeur invalide empêcherait le service de démarrer. Lors d'un premier essai, la commande a d'ailleurs refusé une adresse MAC incomplète en indiquant la ligne fautive (`invalid host identifier value`). Après correction, l'analyse ne signale aucune erreur : le sous-réseau `192.168.50.0/24` est accepté et Kea annonce qu'il écoutera sur `enp0s8`.

```bash
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
```

Le service est **actif** (`active (running)`) et **activé** au démarrage (`enabled`).

---

## Partie 3 : analyse de l'échange DHCP avec Wireshark

```bash
sudo usermod -aG wireshark $USER
```

Cette commande m'ajoute au groupe `wireshark`, autorisé à capturer le trafic sans lancer Wireshark en administrateur. La capture est faite sur `enp0s8`, avec le filtre d'affichage **`bootp`** (ancien nom du filtre DHCP, toujours accepté).

Côté client, la Debian graphique est gérée par NetworkManager : la demande d'adresse se provoque en déconnectant puis reconnectant la carte.

```bash
sudo nmcli device disconnect enp0s8
sudo nmcli device connect enp0s8
```

### Premier constat : seulement Request et ACK

La première capture ne contenait que deux messages : **DHCP Request** (de `0.0.0.0` vers `255.255.255.255`) puis **DHCP ACK** (de `192.168.50.1` vers `192.168.50.50`).

Ce n'est pas une anomalie. Le client avait conservé son bail précédent, encore valide. Au lieu de chercher un serveur (Discover) et d'attendre une proposition (Offer), il demande directement à réutiliser son ancienne adresse ; le serveur accepte par un ACK. C'est le **renouvellement après redémarrage** prévu par le protocole (état *INIT-REBOOT*).

### Cycle DORA complet

Pour forcer une première attribution, il faut effacer le bail mémorisé par NetworkManager, puis redémarrer ce service pour qu'il l'oublie aussi en mémoire :

```bash
sudo nmcli device disconnect enp0s8
sudo sh -c 'rm -f /var/lib/NetworkManager/*.lease'
sudo systemctl restart NetworkManager
```

Le `sh -c` est nécessaire : le dossier `/var/lib/NetworkManager/` n'est lisible que par root, et l'étoile `*.lease` doit donc être interprétée par un shell lancé en root.

La nouvelle capture montre les quatre messages, avec le **même identifiant de transaction** `0x4d0a74d4` :

| N° | Message | Source | Destination |
|---|---|---|---|
| 1 | **Discover** | `0.0.0.0` | `255.255.255.255` |
| 2 | **Offer** | `192.168.50.1` | `192.168.50.50` |
| 3 | **Request** | `0.0.0.0` | `255.255.255.255` |
| 4 | **ACK** | `192.168.50.1` | `192.168.50.50` |

Le détail du Discover confirme que le client n'a encore aucune adresse (`Client IP address: 0.0.0.0`), indique sa MAC (`08:00:27:83:09:12`) et les ports UDP utilisés (68 vers 67). Le Discover et le Request sont envoyés en **broadcast**, puisque le client ne peut pas encore être joint individuellement.

---

## Partie 4 : test de la réservation

Après chaque déconnexion et reconnexion de `enp0s8`, la commande `ip a show enp0s8` sur Debian affiche :

```
inet 192.168.50.50/24 brd 192.168.50.255 scope global dynamic enp0s8
```

- l'adresse est toujours **`192.168.50.50`**, celle de la réservation ;
- le mot `dynamic` montre qu'elle a été obtenue par DHCP et non saisie à la main ;
- `valid_lft` décompte le temps restant sur le bail de 3600 secondes.

La machine dont la MAC est déclarée reçoit donc systématiquement l'adresse fixée.

---

## Partie 5 : stockage MySQL et API REST

### Base de données

La base `kea` existait déjà sur ma machine (créée lors de la séance avec l'enseignant). J'ai vérifié l'utilisateur et fixé son mot de passe :

```sql
CREATE USER IF NOT EXISTS 'kea'@'127.0.0.1' IDENTIFIED BY 'passer123';
ALTER USER 'kea'@'localhost' IDENTIFIED BY 'passer123';
ALTER USER 'kea'@'127.0.0.1' IDENTIFIED BY 'passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'127.0.0.1';
FLUSH PRIVILEGES;
```

- `IF NOT EXISTS` évite une erreur si l'utilisateur existe déjà ;
- `ALTER USER` remplace le mot de passe d'un utilisateur existant ;
- les droits sont limités à la base `kea`.

L'initialisation du schéma (`kea-admin db-init`) avait déjà été faite. Je l'ai contrôlée :

```bash
sudo kea-admin db-version mysql -u kea -p passer123 -n kea
```

La réponse **19.0** correspond à la version de schéma attendue par Kea 2.4.1 : les tables sont en place.

### Passage du serveur sur MySQL

Dans `kea-dhcp4.conf`, le bloc `lease-database` est remplacé et le hook `lease_cmds` est ajouté :

```json
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passer123",
      "host": "127.0.0.1"
    },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
```

L'hôte est `127.0.0.1` et non `localhost` : avec `localhost`, Kea tente d'ouvrir le fichier socket de MariaDB, ce que son profil **AppArmor** interdit ; avec `127.0.0.1`, la connexion passe par TCP, ce qui est permis.

Après redémarrage, le journal du service indique `LEASE_CMDS_INIT_OK`, `opening MySQL lease database: host=127.0.0.1` puis `DHCP4_STARTED`.

Une nouvelle demande d'adresse du client crée le bail dans la base :

```bash
sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, valid_lifetime, expire, hostname FROM kea.lease4;"
```

| ip | mac | valid_lifetime | expire | hostname |
|---|---|---|---|---|
| 192.168.50.50 | 080027830912 | 3600 | 2026-12-09 01:10:58 | client-debian |

`INET_NTOA` et `HEX` convertissent l'adresse IP (stockée comme un entier) et la MAC (stockée en binaire) dans un format lisible.

### Agent de contrôle

L'agent `kea-ctrl-agent` n'était pas installé sur ma machine ; je l'ai ajouté (`sudo apt install kea-ctrl-agent -y`). Il exige un mot de passe pour l'API, enregistré dans `/etc/kea/kea-api-password`, lisible uniquement par root et par le groupe `_kea` :

```bash
echo -n "passer123" | sudo tee /etc/kea/kea-api-password
sudo chown root:_kea /etc/kea/kea-api-password
sudo chmod 640 /etc/kea/kea-api-password
sudo systemctl restart kea-ctrl-agent
```

Le service passe à `active (running)` et ouvre son interface HTTP sur le port 8000.

### Consultation des baux par l'API

```bash
curl -s -u kea-api:passer123 -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": [ "dhcp4" ] }' \
  http://127.0.0.1:8000/ | python3 -m json.tool
```

La requête est authentifiée (`-u`), envoyée en POST avec un corps JSON qui désigne la commande et le service visé. La réponse est mise en forme par `python3 -m json.tool` :

```json
{
  "arguments": {
    "leases": [
      {
        "client-id": "01:08:00:27:83:09:12",
        "hostname": "client-debian",
        "hw-address": "08:00:27:83:09:12",
        "ip-address": "192.168.50.50",
        "state": 0,
        "subnet-id": 1,
        "valid-lft": 3600
      }
    ]
  },
  "result": 0,
  "text": "1 IPv4 lease(s) found."
}
```

`result: 0` signifie que la commande a réussi. Les données renvoyées par l'API sont celles de la table MySQL : la requête traverse l'agent (HTTP, port 8000), le socket de contrôle, le serveur Kea et son hook `lease_cmds`, qui lit la base.

---

## Difficultés notables

| Situation | Explication | Solution |
|---|---|---|
| Capture Wireshark limitée à Request + ACK | Le client réutilisait son bail précédent (INIT-REBOOT) | Effacer le bail en root et redémarrer NetworkManager |
| Kea ne pouvait pas joindre MariaDB par `localhost` | AppArmor bloque l'accès au socket local | Utiliser `127.0.0.1` (TCP) |
| Agent de contrôle absent | Paquet `kea-ctrl-agent` non installé | Installation du paquet et création du fichier de mot de passe |

## Bilan

Ce TP m'a permis de mettre en place un service DHCP de bout en bout : configuration JSON de Kea, validation avant démarrage, puis vérification du fonctionnement côté client. L'analyse avec Wireshark m'a montré que le cycle DORA complet n'apparaît que lors d'une première attribution, alors qu'un client qui connaît déjà son adresse se contente d'un Request et d'un ACK.

La dernière partie montre ce qui distingue Kea d'un serveur DHCP classique : les baux sont conservés dans une base MySQL interrogeable en SQL, et le serveur peut être piloté à distance par une API REST protégée par mot de passe.
