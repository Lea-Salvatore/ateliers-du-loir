# Plan réseau

Ce document décrit la cible. Il sera mis à jour après les tests dans GNS3.

## Plan d'adressage

La règle : chaque zone utilise le réseau `10.41.X.0/24`, où X est le numéro du VLAN. La passerelle est toujours en `.254`.

| VLAN | Zone | Réseau | Passerelle | Machines |
| --- | --- | --- | --- | --- |
| 10 | ADMIN | 10.41.10.0/24 | 10.41.10.254 | PC-ADMIN-01 (.10), WAZ01 (.20) |
| 20 | SERVEURS | 10.41.20.0/24 | 10.41.20.254 | DC01 (.10), FS01 (.11) |
| 30 | BUREAUX | 10.41.30.0/24 | 10.41.30.254 | Artistes 3D et bureaux, en DHCP (.100 à .199) |
| 40 | RENDU | 10.41.40.0/24 | 10.41.40.254 | RENDU01 (.10) |
| 50 | SAUVEGARDE | 10.41.50.0/24 | 10.41.50.254 | BKP01 (.10) |
| - | VPN commerciaux | 10.41.99.0/24 | Tunnel WireGuard | Adresses attribuées par le VPN |

Rôle des machines : FW01 (pare-feu), DC01 (contrôleur de domaine et DNS), FS01 (fichiers), RENDU01 (calcul des images), WAZ01 (supervision), BKP01 (sauvegardes).

## Matrice des flux

Tout ce qui n'est pas autorisé ici est refusé et journalisé.

### Flux autorisés

| Source | Destination | Ports | Justification |
| --- | --- | --- | --- |
| BUREAUX | DC01 | 53, 88, 135, 389, 445, 464, 636, 3268, 49152-65535 | Ouverture de session et stratégies de groupe |
| BUREAUX | FS01 | 445 | Modèles 3D et documents |
| BUREAUX | Internet | 80, 443 | Navigation |
| RENDU | FS01 | 445 | Lire les modèles et déposer les images calculées |
| DC01 | Internet | 53 | Résolution DNS pour toute l'entreprise |
| SERVEURS | Internet | 443 | Mises à jour uniquement |
| Toutes les zones | WAZ01 | 1514, 1515 | Envoi des journaux à la supervision |
| DC01, FS01 | BKP01 | 8007 | Sauvegardes |
| VPN | DC01, FS01 | Ports Active Directory, 445 | Travail à distance |
| ADMIN | Toutes les zones | 22, 443, 3389, 5985 | Administration |

### Refus importants

| Source | Destination | Justification |
| --- | --- | --- |
| RENDU | Internet | Éviter le vol de modèles et le détournement des machines |
| BUREAUX | RENDU | Les artistes passent par le serveur de fichiers, jamais en direct |
| BUREAUX, RENDU, VPN | BKP01 | Un poste infecté ne doit pas atteindre les sauvegardes |
| SERVEURS | BUREAUX, RENDU | Un serveur ne contacte pas un poste de lui-même |
| VPN | ADMIN, RENDU | Un accès distant ne donne pas accès à tout |
| Toutes sauf ADMIN | Interface web de pfSense | Seul le poste d'administration gère le pare-feu |

## Questions à trancher

- La ferme de rendu joint-elle FS01 par son adresse IP, ou faut-il l'autoriser à interroger le DNS de DC01 ?
- Comment mettre à jour RENDU01 sans lui donner un accès permanent à Internet ?
