# Scénario et besoins

## L'entreprise

| Élément | Détail |
| --- | --- |
| Activité | Modélisation 3D pour des jeux vidéo et des marques |
| Site | Un bâtiment : bureaux et salle des machines de rendu |
| Effectif | 25 salariés |
| Répartition | Direction (2), administratif et comptabilité (3), artistes 3D (13), chefs de projet (3), commerciaux (3), informatique (1) |
| Données sensibles | Modèles 3D de produits non annoncés, contrats de confidentialité, fichier clients, paie |
| Travail à distance | Les 3 commerciaux se connectent depuis l'extérieur |

## Comment travaille le studio

1. Un artiste crée un modèle 3D et l'enregistre sur le serveur de fichiers.
2. La ferme de rendu récupère le modèle et calcule les images finales.
3. Elle dépose les images sur le serveur de fichiers.
4. Le chef de projet les vérifie, puis les envoie au client.

## Les personnages

- **Claire**, directrice : veut rassurer le grand client
- **Marc**, comptable : reçoit beaucoup d'e-mails, donc une cible de phishing
- **Sofia**, responsable des artistes 3D : ses modèles sont le trésor du studio
- **Hugo**, commercial : toujours en déplacement, se connecte depuis des hôtels

## Les problèmes de départ

- Un seul réseau pour tout le monde
- Aucune documentation
- Des mots de passe écrits sur des post-it
- Des sauvegardes jamais vérifiées

## Les besoins

| Besoin | Pourquoi | Réponse prévue | Chapitre |
| --- | --- | --- | --- |
| Savoir ce qu'on possède | On ne protège pas ce qu'on ne connaît pas | Inventaire et cartographie | 1 |
| Séparer les services | Limiter la propagation d'une attaque | 5 VLAN derrière un pare-feu | 2 |
| Protéger la ferme de rendu | Ses machines puissantes peuvent être détournées, par exemple pour miner de la cryptomonnaie | Zone isolée, sans accès à Internet | 2 |
| Travailler à distance | Les commerciaux sont souvent en déplacement | VPN limité aux serveurs utiles | 2 |
| Éviter les fuites de modèles | Une fuite avant l'annonce ferait perdre le client | Droits par projet avec Active Directory | 3 |
| Repérer une attaque | Réagir vite | Supervision avec Wazuh | 4 |
| Repartir après une panne | Perdre les modèles arrêterait tous les projets | Sauvegardes isolées et testées | 5 |
| Rassurer le grand client | Il exige des preuves dans les six mois | Dossier de sécurité | 6 |
