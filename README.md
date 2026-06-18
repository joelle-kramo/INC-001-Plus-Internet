# INC-001 – Plus d'accès Internet

## Contexte
Un utilisateur signale qu'il n'a plus d'accès à Internet depuis son poste de travail.

## Syptômes
- Impossible d'accéder aux sites web
- Outlook hors connexion
- Message : " Aucune connexion Internet "

## Diagnostic

### Vérification de l'adresse IP
Commande :
ipconfig

-> Vérifier :
- IP valide (pas 169.254.x.x)
- Passerelle correcte

### Test de connectivité
ping 8.8.8.8

-> Si OK : problème DNS
-> Si KO : problème réseau

### Test DNS
nslookup google.com

-> Échec = problème DNS probable

## Cause probable
- DHCP défaillant ou bail expiré
- DNS mal configuré
- Problème de passerelle

## Résolution
ipconfig /release
ipconfig /renew
ipconfig /flushdns

Puis vérification de la connectivité

## Résultat

- Accès Internet restauré
- Résolution DNS fonctionnelle

## Compétences démontrées
- TCP/IP
- DHCP
- DNS
- Diagnostic réseau
- Commandes Windows

