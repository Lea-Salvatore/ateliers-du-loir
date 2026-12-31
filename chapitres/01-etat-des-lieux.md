# Chapitre 1 : état des lieux

**État : en cours**
# Chapitre 1 : état des lieux

**État : en cours**

## Le problème

J'arrive dans l'entreprise. Rien n'est documenté et toutes les machines sont sur le même réseau.

## Ce que j'ai fait

J'ai reproduit le réseau de départ dans GNS3 : cinq postes reliés au même switch, tous dans le réseau 192.168.1.0/24.

![Réseau de départ](../images/chapitre-1-topologie.png)

Depuis le poste de Marc, le comptable, j'ai testé la connexion vers toutes les autres machines.

![Pings depuis le poste de Marc](../images/chapitre-1-pings.png)

## Ce que j'ai constaté

Marc peut joindre directement le serveur de fichiers, la ferme de rendu et le serveur de sauvegarde. Si son poste était infecté, par exemple par un mail piégé, un attaquant pourrait s'en servir pour essayer d'atteindre les données des clients et leurs copies de secours.

## Les problèmes que j'ai rencontrés et mes solutions

- **GNS3 ne fonctionnait pas** : il cherchait à se connecter à un ancien serveur distant qui ne répondait plus. J'ai activé le serveur local et remis le port 3080.
- **Les adresses IP avaient disparu au redémarrage** : je ne les avais pas enregistrées. J'ai refait la configuration avec la commande `save`.

## Ce que j'ai appris

- Monter un réseau dans GNS3 et donner une adresse IP à chaque poste
- Lire le résultat d'un ping et de la commande `arp`
- Chercher la cause d'une panne au lieu de repartir de zéro
- Enregistrer la configuration, sinon elle est perdue au redémarrage

## Prochaines étapes

Le réseau de départ est complet. Il reste à :

- [ ] Compléter l'[inventaire des actifs](../gouvernance/01-inventaire-des-actifs.md)
- [ ] Séparer le réseau en zones, au chapitre 2
