# --------------------S5L2 - Architecture de Sécurité---------------------------

# Bastion d'admin

- `Centraliser l'authentification` : il vérifie l'identité de l'administrateur avant de lui donner accès aux équipements du réseau (serveurs, pare-feu, etc.).

- `Tracer et enregistrer toutes les actions` : il garde un historique complet (des logs) de tout ce que fait l'administrateur sur les serveurs cibles. Par exemple, il enregistre chaque commande tapée dans un terminal Linux.

- `Stocker les secrets d'administration` : il possède un coffre-fort numérique qui conserve les mots de passe ou clés d'accès aux serveurs, évitant ainsi de les exposer directement sur le poste de l'administrateur.

# Règles

Il faut limiter le réseau d'admin aux seules opérations d'admin. Par exemple, *Internet is denied*.

# Auth forte

L'authentification forte désigne l'authentification à double facteur ou multifacteur.

---

# --------------------Bureaux d'études 1--------------------

# Cloisonnement

En architecture de sécurité réseau, le cloisonnement consiste à regrouper des ressources ayant des besoins de sécurité et des profils d'accès homogènes, plutôt que d'isoler chaque serveur individuellement.

# Pare-feu interne

Il permet de contrôler et filtrer les communications `entre les différentes zones` de sécurité du réseau (par exemple : salle des marchés, réseau bureautique, serveurs, administration).

Il permet notamment de :

- autoriser uniquement les communications nécessaires entre les zones ;
- réaliser un routage entre les différents `VLAN` définis.

# Poste d'admin

C'est tout simplement l'ordinateur de travail standard d'un employé.

# Réseau et poste d'admin : recommandations de l'ANSSI

Utiliser `un poste d'administration dédié` (coupé d'Internet et de la messagerie) qui communique avec `une interface réseau d'administration dédiée sur chaque serveur` à travers `un réseau et un pare-feu d'administration strictement isolés des flux de production`, via des protocoles chiffrés et une authentification forte.

# DMZ

Une DMZ est une zone réseau isolée dans laquelle on place `des serveurs accessibles depuis Internet` ou `depuis certaines zones du réseau interne`, afin de contrôler les communications et de protéger le réseau interne.

## Nombre de DMZ

En règle générale, dans une entreprise classique qui expose des services sur Internet, on met bien en place `au moins 2 DMZ distinctes` pour `ne jamais mélanger les flux entrants et les flux sortants` :

**1. Une DMZ sortante**

- `Rôle` : gérer et filtrer les connexions initiées par les employés vers Internet.
- `Équipements typiques (on y met quoi ?)` : proxy web, serveur DNS relais, réplica de l'annuaire (en lecture seule), sonde de détection.
- `Sens du flux` : `Interne --> DMZ --> Internet`.

**2. Une DMZ entrante**

- `Rôle` : héberger les services de l'entreprise qui doivent être accessibles depuis Internet par des clients ou des utilisateurs nomades.
- `Équipements typiques` : serveur web public (site vitrine, espace client), passerelle de messagerie (relais SMTP), concentrateur VPN pour les télétravailleurs, reverse proxy, WAF, sonde IPDS.
- `Sens du flux` : `Internet --> DMZ [--> éventuellement Interne via des règles très strictes]`.

# Concentrateur ou passerelle VPN

C'est un `équipement` qui reçoit toutes les connexions VPN des employés à distance, vérifie leur identité et leur permet d'accéder de manière sécurisée au réseau de l'entreprise.

Un concentrateur VPN peut être :

- un équipement dédié (pare-feu, routeur VPN) ;
- un serveur physique ;
- un serveur virtuel (logiciel installé sur un PC ou un serveur).

# SAS : Sous-réseau d'Accès Sécurisé

C'est une zone réseau intermédiaire qui permet de contrôler et de filtrer les flux entrants ou sortants entre Internet et le réseau interne.

En général :

- `SAS-IN` : gère les flux entrants, initiés depuis Internet vers l'hôpital.
- `SAS-OUT` : gère les flux sortants, initiés depuis l'hôpital vers Internet.

---

# -------------------BE 2-------------------

- `Bien support` : élément technique qui stocke, traite ou transporte des informations (serveur, ordinateur, réseau).
- `Valeur métier` : information ou activité essentielle au fonctionnement de l'hôpital.

# PC avec ou sans domaine : signification

- `PC avec domaine` : l'ordinateur est rattaché à l'annuaire de l'entreprise. Les administrateurs peuvent centraliser la gestion des utilisateurs, des mots de passe et des droits.
- `PC sans domaine` : l'ordinateur fonctionne indépendamment. Il utilise ses propres comptes et mots de passe locaux.

# PSSI = Politique de Sécurité des Systèmes d'Information

C'est un document officiel qui définit les règles, les mesures et les responsabilités à respecter pour protéger le système d'information d'une organisation.

## Charte informatique

Elle formalise les règles d'utilisation du SI et les obligations des employés.

> `Qui` + `Quand` + `D'où` = traçabilité minimale obligatoire.
