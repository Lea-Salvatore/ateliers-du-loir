# Inventaire des actifs

**Objectif :** savoir ce que l'entreprise possède, et ce qu'il faut protéger en premier.

## Ma conclusion

Les modèles 3D des clients sont l'actif le plus important : s'ils fuitaient, ils pourraient être revendus à la concurrence et le studio perdrait la confiance de ses clients.

## Inventaire

| Actif | Type | Responsable | Importance | Pourquoi |
| --- | --- | --- | --- | --- |
| Modèles 3D des clients | Données | Responsable des artistes 3D | Critique | Secrets, ils pourraient être revendus à la concurrence |
| Comptabilité et paie | Données | Comptabilité | Critique | Données personnelles et financières |
| Contrats de confidentialité | Données | Direction | Élevée | Engagent la responsabilité du studio |
| Fichier clients | Données | Commerciaux | Élevée | Données personnelles |
| Serveur de fichiers (FS01) | Serveur | Administratrice | Critique | Contient tous les modèles 3D |
| Sauvegardes (BKP01) | Serveur | Administratrice | Critique | Dernier recours en cas d'attaque |
| Ferme de rendu (RENDU01) | Serveur | Administratrice | Élevée | En panne, le studio est ralenti mais pas arrêté |
| Postes de travail | Matériel | Chaque salarié | Élevée | Point d'entrée possible d'une attaque |
| Portables des commerciaux | Matériel | Commerciaux | Élevée | Utilisés hors du studio, risque de vol |
| Téléphones professionnels | Matériel | Chaque salarié | Élevée | Donnent accès aux e-mails, faciles à perdre |

Le pare-feu (FW01) et le contrôleur de domaine (DC01) seront ajoutés quand ils seront installés.

## Niveaux d'importance

- **Critique** : sans cet actif, l'entreprise s'arrête ou subit un préjudice grave.
- **Élevée** : l'activité est fortement gênée.
- **Moyenne** : une solution temporaire existe.
