# TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

**Établissement** : DGI-ESP, L3 GLSI
**Cours** : Services Réseaux Avancés (Dr. GUEYE), année 2025-2026
**Auteur** : [Fatou Seck]
**Date** : 21/11/2026

---

## Objectif

Configurer et utiliser RDP pour accéder à distance à un ordinateur Windows, depuis plusieurs types de clients (mobile, Linux), puis exposer une machine virtuelle via le serveur RDP intégré de VirtualBox (VRDE).

## Rappel théorique

**RDP (Remote Desktop Protocol)** est un protocole propriétaire de Microsoft qui transporte l'affichage d'une machine (le serveur) vers une autre (le client) et renvoie en sens inverse les actions de l'utilisateur (clavier, souris).

- **Port** : 3389 (TCP, et UDP pour de meilleures performances)
- **Couche** : application (couche 7 du modèle OSI)
- **Sécurité** : chiffrement TLS, authentification NLA
- **Serveur** : Windows Pro, Enterprise ou Education (la version Famille ne peut être que cliente)
- **Fonctionnalités** : presse-papiers partagé, redirection de lecteurs et d'imprimantes, multi-écrans

## Environnement du TP

| Rôle | Machine | Adresse IP |
|---|---|---|
| Serveur RDP | PC Windows 11 Professionnel (`Fatou-SECK`) | 192.168.1.5 |
| Client mobile | iPhone (application Windows App) | 192.168.1.19 |
| Client Linux | VM Ubuntu (VirtualBox, accès par pont, Remmina 1.4.43) | 192.168.1.94 |
| Serveur VRDE | VirtualBox sur l'hôte Windows | 192.168.1.5:3380 |

Un compte de test non administrateur, `tprdp`, a été créé pour illustrer le contrôle d'accès.

---

## Partie 1 : Activer le Bureau à distance sur le serveur Windows

### 1.1 Vérification de l'édition de Windows

![Édition de Windows](01_version_windows.png)

L'édition est **Windows 11 Professionnel**, ce qui permet de servir de serveur RDP. Le nom de l'appareil est `Fatou-SECK`.

### 1.2 Activation du Bureau à distance

![Bureau à distance activé](02_bureau_distance_active.png)

Le Bureau à distance est **activé** dans *Paramètres > Système > Bureau à distance*. Le nom du PC (`Fatou-SECK`) peut servir à se connecter.

### 1.3 Adresse IP du serveur

![ipconfig](05_ipconfig.png)

La commande `ipconfig` donne l'adresse IPv4 **192.168.1.5** (carte Wi-Fi). L'adresse 172.24.192.1 appartient au commutateur virtuel Hyper-V et n'est pas utilisable par les autres machines.

### 1.4 Contrôle d'accès

![Utilisateurs du Bureau à distance](06_utilisateurs_rdp.png)

Le compte standard `tprdp` est autorisé explicitement. Les membres du groupe Administrateurs (ici `HP`) sont autorisés d'office.

### 1.5 Pare-feu

![Pare-feu Windows](07_pare_feu.png)

La règle **Bureau à distance** est cochée en profil Privé et Public, ce qui autorise le trafic RDP (port 3389).

### 1.6 Le serveur écoute sur le port 3389

![netstat 3389](08_netstat_3389_listening.png)

La commande `netstat -an | findstr 3389` montre le port 3389 en écoute (`LISTENING`) en TCP et en UDP, sur IPv4 et IPv6.

---

## Partie 2 : Connexion depuis un client (mobile)

Le TP prévoit un second poste Windows. Faute de deuxième PC, un smartphone a servi de client RDP (application *Windows App* de Microsoft). Le principe est identique : un client distinct se connecte au serveur par le réseau.

### 2.1 Tentative de connexion à soi-même (échec expliqué)

![Limite de session](10b_limite_session.png)

Une connexion depuis le PC vers lui-même (`127.0.0.2`) échoue : *« Le nombre de connexions à cet ordinateur est limité et toutes les connexions sont actuellement utilisées »*. Windows 11 Pro n'autorise qu'**une seule session interactive** à la fois. Le multi-sessions nécessite Windows Server avec Remote Desktop Services.

### 2.2 Configuration du client mobile

![Configuration client mobile](10_config_client_mobile.jpeg)

Le client est configuré avec l'adresse du serveur `192.168.1.5`. Les options de redirection (presse-papiers, son) correspondent aux ressources locales décrites dans le cours.

### 2.3 Authentification et session unique

![Session unique](12b_session_unique.jpeg)

L'authentification de `tprdp` réussit. Windows prévient qu'un autre utilisateur est connecté et qu'il sera déconnecté si l'on continue : c'est la limite de session unique.

### 2.4 Session ouverte et connexion établie

![Connexion établie depuis le mobile](15_connexion_etablie_mobile.jpeg)

Le bureau de `tprdp` est affiché sur le téléphone. La commande `netstat -an | findstr 3389` exécutée dans la session montre :

- `192.168.1.5:3389` en `LISTENING` (le serveur écoute),
- une connexion `ESTABLISHED` entre `192.168.1.5:3389` et `192.168.1.19:50874` (le téléphone).

Le client utilise un **port éphémère** (50874), le serveur le port fixe 3389.

---

## Partie 3 : Connexion depuis un client Linux (Remmina)

### 3.1 Réseau de la VM en accès par pont

![Réseau VirtualBox](15b_reseau_pont.png)

La VM Ubuntu est en **accès par pont** sur la carte Wi-Fi de l'hôte, ce qui la place sur le même réseau que le serveur.

### 3.2 Adresse IP de la VM et test du ping

![ip a et ping](15e_ping_reussi.png)

La VM reçoit l'adresse **192.168.1.94** et atteint le serveur 192.168.1.5. Le ping fonctionne ici car une règle de pare-feu `Autoriser ping` (ICMPv4 entrant) a été ajoutée sur Windows : par défaut, le pare-feu bloque l'ICMP, mais cela n'empêche pas le RDP, qui utilise le port TCP 3389. Un pare-feu filtre chaque protocole et chaque port séparément.

### 3.3 Installation de Remmina

![Remmina installé](15_remmina_installe.png)

```
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

Remmina **1.4.43** est installé. Les messages `Gdk-CRITICAL` viennent de la commande `remmina --version` lancée en terminal et sont sans conséquence.

### 3.4 Configuration de la connexion

![Configuration Remmina](16_config_remmina.png)

Dans Remmina : protocole **RDP**, serveur `192.168.1.5`, utilisateur `tprdp`.

### 3.5 Session déjà ouverte

![Session bloquée](17b_session_bloquee_remmina.png)

Windows signale qu'une autre session est active et demande de la déconnecter : c'est la limite de session unique de Windows Pro.

### 3.6 Session ouverte

![Session Remmina](18_session_remmina.png)

Le bureau Windows du serveur s'affiche dans la fenêtre Remmina sur Ubuntu : le protocole est **interopérable** entre systèmes.

### 3.7 Preuve de la connexion depuis Ubuntu

![netstat depuis Ubuntu](20_connexion_ubuntu_etablie.png)

La connexion `ESTABLISHED` relie `192.168.1.5:3389` et `192.168.1.94:52982` (la VM). Le même serveur accepte donc des clients de systèmes différents (iOS, Linux).

La règle de pare-feu `Autoriser ping` a été ajoutée pour un test, puis supprimée en fin de TP.

---

## Partie 4 : RDP avec VirtualBox (VRDE)

Les rôles s'inversent : la VM Ubuntu devient accessible à distance grâce au serveur RDP intégré de VirtualBox, et `mstsc` sur l'hôte Windows sert de client.

### 4.1 Configuration du serveur VRDE

![Configuration VRDE](20b_vrde_config.png)

Dans *Configuration > Affichage > Bureau à distance* :

- **Activer le serveur** : coché
- **Port** : 3380
- **Méthode de sécurité** : TLS
- **Méthode d'authentification** : Aucune (« Null » dans l'énoncé)

Le port 3389 étant déjà utilisé par le service Bureau à distance de Windows, le VRDE a été configuré sur le port **3380** pour éviter un **conflit de port**.

### 4.2 Connexion avec mstsc

![Écran Ubuntu via mstsc](24_vrde_ecran_ubuntu.png)

La connexion à `192.168.1.5:3380` affiche l'écran de connexion d'Ubuntu. Le mot de passe demandé est celui de la session Ubuntu, pas celui du RDP (authentification VRDE désactivée).

### 4.3 Preuve que l'on est dans la VM

![ip a via VRDE](25_vrde_ip_vm.png)

Le client vise l'IP de l'**hôte** (`192.168.1.5:3380`), mais la commande `ip a` affiche l'adresse **192.168.1.94**, celle de la **VM**. C'est VirtualBox, sur l'hôte, qui reçoit la connexion et transmet l'écran de la VM.

### 4.4 Connexion établie

![VRDE ESTABLISHED](26b_vrde_established.png)

Les deux lignes `ESTABLISHED` correspondent à une seule connexion TCP vue de chaque extrémité : `mstsc` (port éphémère 53503) et le VRDE (port 3380) tournent sur la même machine.

---

## Synthèse

| Partie | Serveur | Client | Preuve |
|---|---|---|---|
| 1 | Windows (192.168.1.5:3389) | : | `LISTENING` sur 3389 |
| 2 | Windows (192.168.1.5:3389) | Mobile (192.168.1.19) | `ESTABLISHED` |
| 3 | Windows (192.168.1.5:3389) | Ubuntu (192.168.1.94) | `ESTABLISHED` |
| 4 | VirtualBox VRDE (192.168.1.5:3380) | `mstsc` sur l'hôte | `ip a` = 192.168.1.94 |

## Difficultés rencontrées et enseignements

1. **Session unique de Windows Pro** : une connexion RDP vers la machine elle-même est refusée, et une connexion distante déconnecte l'utilisateur local. Le multi-sessions demande Windows Server avec Remote Desktop Services.
2. **RDP en bouclage impossible** : un client distinct (téléphone, VM) est nécessaire.
3. **Ping bloqué par défaut** : le pare-feu Windows filtre l'ICMP alors que le port 3389 reste autorisé. Une règle a été ajoutée pour le test.
4. **Conflit de port** : deux serveurs RDP ne peuvent pas écouter sur le même port. Le VRDE a été déplacé sur le port 3380.
5. **Réseau de la VM** : le mode accès par pont est indispensable pour que la VM soit sur le même réseau que le serveur.

## Sécurité

RDP chiffre les échanges (TLS), mais le port 3389 est une cible fréquente d'attaques (force brute, vulnérabilités, ransomwares). Bonnes pratiques :

- ne **jamais** exposer le port 3389 directement sur Internet,
- passer par un **VPN**,
- utiliser des **mots de passe forts**,
- activer la **NLA** (Network Level Authentication),
- limiter les utilisateurs autorisés et les adresses IP sources,
- retirer le profil **Public** de la règle de pare-feu hors du TP.

## Conclusion

Ce TP a permis de configurer un serveur RDP sous Windows, de s'y connecter depuis des clients de systèmes différents (mobile, Linux) et d'exposer une machine virtuelle via le serveur VRDE de VirtualBox. Il a aussi mis en évidence les limites de Windows Pro (session unique), le rôle du pare-feu (filtrage par protocole et par port) et l'importance de sécuriser le service avant toute exposition réseau.

## Nettoyage effectué après le TP

- Règle de pare-feu supprimée : `netsh advfirewall firewall delete rule name="Autoriser ping"`
- Compte de test supprimé : `net user tprdp /delete`
- Profil Public décoché pour la règle Bureau à distance
- Serveur VRDE désactivé dans VirtualBox

## Structure du dépôt

```
tp-rdp/
├── README.md
└── (toutes les captures)
```
