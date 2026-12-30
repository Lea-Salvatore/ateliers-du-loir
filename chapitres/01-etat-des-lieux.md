# \# Chapitre 1 : état des lieux

# 

# \*\*État : en cours\*\*

# 

# \## Le problème

# 

# J'arrive dans l'entreprise. Rien n'est documenté et toutes les machines sont sur le même réseau.

# 

# \## Avancement

# 

# \- \[x] Monter le réseau de départ dans GNS3, sans séparation

# \- \[x] Vérifier que tout le monde peut joindre tout le monde

# \- \[ ] Compléter l'\[inventaire des actifs](../gouvernance/01-inventaire-des-actifs.md)

# 

# \## Ce que j'ai fait

# 

# J'ai reproduit le réseau de départ dans GNS3 : quatre postes reliés au même switch, tous dans le réseau 192.168.1.0/24.

# 

# !\[Réseau de départ](../images/chapitre-1-topologie.png)

# 

# Depuis le poste de Marc, le comptable, j'ai testé la connexion vers toutes les autres machines.

# 

# !\[Pings depuis le poste de Marc](../images/chapitre-1-pings.png)

# 

# \## Ce que j'ai constaté

# 

# Marc peut joindre directement le serveur de fichiers et la ferme de rendu, alors qu'il n'a pas besoin de la ferme de rendu pour son travail. Si son poste était infecté, par exemple par un mail piégé, un attaquant pourrait s'en servir pour essayer d'atteindre les données des clients.

# 

# \## Le problème que j'ai rencontré et ma solution

# 

# Au départ, GNS3 ne fonctionnait pas : il cherchait à se connecter à un ancien serveur distant qui ne répondait plus. J'ai activé le serveur local et remis le port 3080.

# 

# \## Ce que j'ai appris

# 

# \- Monter un réseau dans GNS3 et donner une adresse IP à chaque poste

# \- Lire le résultat d'un ping et de la commande `arp`

# \- Chercher la cause d'une panne au lieu de repartir de zéro

# 

# \## Prochaines étapes

# 

# Cette première version contient quatre machines. Le réseau sera complété petit à petit :

# 

# \- \[ ] Ajouter le serveur de sauvegarde (BKP01) et vérifier s'il est lui aussi accessible depuis tous les postes

# \- \[ ] Compléter l'inventaire des actifs

# \- \[ ] Séparer le réseau en zones, au chapitre 2

