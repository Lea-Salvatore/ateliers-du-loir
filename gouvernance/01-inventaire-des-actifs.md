# Inventaire des actifs

**Objectif :** savoir ce que l'entreprise possède, et ce qu'il faut protéger en premier.

**Version de départ**, à vérifier et à compléter pendant le chapitre 1.

| Actif | Type | Responsable | Importance | Pourquoi |
| --- | --- | --- | --- | --- |
| Modèles 3D des clients | Données | Responsable des artistes 3D | Critique | Souvent secrets avant l'annonce du produit |
| Contrats de confidentialité | Données | Direction | Élevée | Engagent la responsabilité du studio |
| Comptabilité et paie | Données | Comptabilité | Critique | Données personnelles et financières |
| Fichier clients | Données | Commerciaux | Élevée | Données personnelles |
| Serveur de fichiers (FS01) | Serveur | Administratrice | Critique | Contient tous les modèles 3D |
| Contrôleur de domaine (DC01) | Serveur | Administratrice | Critique | Gère tous les accès |
| Ferme de rendu (RENDU01) | Serveur | Administratrice | Élevée | Sans elle, les livraisons prennent du retard |
| Sauvegardes (BKP01) | Serveur | Administratrice | Critique | Dernier recours en cas d'attaque |
| Pare-feu (FW01) | Réseau | Administratrice | Critique | Sépare toutes les zones |

## Niveaux d'importance

- **Critique** : sans cet actif, l'entreprise s'arrête ou subit un préjudice grave.
- **Élevée** : l'activité est fortement gênée.
- **Moyenne** : une solution temporaire existe.
