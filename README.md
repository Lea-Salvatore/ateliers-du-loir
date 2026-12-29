# Les Ateliers du Loir : sécuriser le réseau d'un studio 3D

> Projet personnel en cours, mené pendant ma formation en cybersécurité chez Jedha.
> L'entreprise est fictive et le réseau est construit dans un lab isolé.

## Pourquoi ce projet

Je voulais apprendre à sécuriser un réseau à partir d'un cas concret, plutôt qu'avec des exercices séparés. J'ai choisi un studio de modélisation 3D parce que c'est un univers qui m'intéresse, et parce que ses fichiers sont précieux : une image dévoilée trop tôt peut faire perdre un client.

## Le scénario

Les Ateliers du Loir est un studio de 25 personnes qui crée des modèles 3D pour des jeux vidéo et des marques.

Le prestataire informatique est parti sans laisser de documentation. Tout le monde partage le même réseau, et personne ne sait si les sauvegardes fonctionnent.

Un client important veut confier au studio un produit encore secret. Avant de signer, il demande des garanties de sécurité, avec un délai de six mois.

Mon rôle : comprendre l'existant, réorganiser le réseau, le sécuriser, puis montrer au client que les mesures fonctionnent.

## Le réseau cible

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    NET([Internet]) --- FW[FW01<br/>pfSense]
    VPN([VPN commerciaux<br/>10.41.99.0/24]) --- FW
    FW ---|trunk| SW[Switch]
    SW --- V10[Admin<br/>VLAN 10<br/>10.41.10.0/24]
    SW --- V20[Serveurs<br/>VLAN 20<br/>10.41.20.0/24]
    SW --- V30[Bureaux et artistes<br/>VLAN 30<br/>10.41.30.0/24]
    SW --- V40[Ferme de rendu<br/>VLAN 40<br/>10.41.40.0/24]
    SW --- V50[Sauvegardes<br/>VLAN 50<br/>10.41.50.0/24]
```
Le réseau est séparé en cinq zones. Par défaut, le pare-feu bloque tout : seuls les échanges utiles et justifiés sont autorisés.

La ferme de rendu regroupe les machines qui calculent les images finales. Elle n'a pas accès à Internet, pour éviter qu'un modèle ne soit volé ou que ses machines ne soient détournées.

## Avancement

Chaque chapitre associe une partie technique et un livrable de gouvernance.

| Chapitre | Technique | Gouvernance | État |
| --- | --- | --- | --- |
| 1. État des lieux | Réseau de départ, inventaire | Inventaire des actifs | À faire |
| 2. Segmentation | VLAN, règles pfSense, VPN | Matrice des flux justifiée | À faire |
| 3. Identités | Active Directory, groupes, GPO | Procédure d'arrivée et de départ | À faire |
| 4. Supervision | Wazuh, Sysmon, journaux | Procédure de gestion d'incident | À faire |
| 5. Reprise | Sauvegardes, test de restauration | Plan de reprise | À faire |
| 6. Dossier client | Scan de vulnérabilités, correctifs | Analyse de risques, conformité | À faire |

## Documentation

- [Scénario et besoins de l'entreprise](docs/01-scenario-et-besoins.md)
- [Plan réseau et matrice des flux](docs/02-plan-reseau.md)
- [Chapitre 1 : état des lieux](chapitres/01-etat-des-lieux.md)
- [Gouvernance : inventaire des actifs](gouvernance/01-inventaire-des-actifs.md)

## Ce que je veux apprendre

- Construire et segmenter un réseau d'entreprise
- Écrire des règles de pare-feu et savoir les justifier
- Relier chaque choix technique à un risque réel

## Outils prévus

GNS3, pfSense, Open vSwitch, WireGuard, Active Directory, Wazuh.
