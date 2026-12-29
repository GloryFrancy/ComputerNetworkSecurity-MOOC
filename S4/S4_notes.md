# -----------------------S4L1 - IDS/IPS--------------------------------

`Intrusion` = tout ce qui est contraire à la politique de sécurité.

`IDS` = composant matériel ou logiciel ayant pour but de détecter et analyser toute tentative d'intrusion.

`IPS` = composant matériel ou logiciel ayant pour but d'empêcher toute activité suspecte détectée au sein d'un système.

# Types de détection

À base :

- `de signature` :
- `d'anomalie ou comportementale` : on compare par rapport à un cas nominal.

# 4 types d'IPDS

- `NIDS/NIPS` : Network-based IDS / Network-based IPS

  Surveille le trafic réseau afin de détecter des activités suspectes (scans de ports, tentatives d'intrusion, etc.).

  Un NIDS analyse le contenu du trafic en profondeur jusqu'au `niveau applicatif`.

- `HIDS/HIPS` : Host-based IDS / Host-based IPS

  Surveille l'activité d'une machine (fichiers système, processus, logs, modifications suspectes, etc.).

- `WIPS/WIDS` : Wireless IPS / Wireless IDS

  Surveille les réseaux sans fil (Wi-Fi) afin de détecter et de bloquer les intrusions (`Rogue Access Points`, `Evil Twin`, appareils non autorisés, etc.).

- `NBA` : Network Behavior Analysis (*Monitors networks traffic to identify special threats such as DDOS, botnets, unusual traffic flows... échappant généralement au firewall*)

# Positionnement

Un IDS en :

- `amont du firewall` : trop de logs, induisant une illisibilité ;
- `aval du firewall` : peu d'attaques passent, donc les logs sont plus clairs.

# How to evaluate an IDS

- `Sensibilité` : aptitude à détecter correctement une attaque (`TP/TP+FN`).
- `Spécificité` : aptitude à détecter correctement qu'il n'y a pas eu d'attaque (`TN/TN+FP`).

Un `IDS performant` est celui qui permet d'obtenir simultanément des `valeurs élevées de sensibilité et de spécificité`.

# Outils

## Open Source NIDS
- Snort
- Suricata

## Open Source HIDS
- OSSEC
- AIDE
- Tripwire

## Commercial IDS/IPS
- McAfee
- Huawei IPS
- Cisco NGIPS

## NBA tools
- Arbor SP platform
- Netflow

---

# ---------------S4L2 - SIEM--------------------

# SIEM : Security Information and Events Management

C'est un ensemble d'outils qui permet de monitorer en temps réel le système.

`Rôles` : collecter, agréger, corréler les alertes et logs provenant de sources diverses, et les visualiser.

# Architecture

Pas celle du SIEM, mais plutôt celle de `l'architecture de sécurité du système d'information dans laquelle le SIEM est intégré`.

## 1. Edge (périphérie du réseau)

C'est la zone où sont déployés les équipements de sécurité qui observent et filtrent l'activité, comme :

- `IDS` (NIDS, HIDS) : détectent les activités suspectes.
- `Pare-feu` : filtrent le trafic réseau.
- `Systèmes d'authentification` : gèrent les connexions.
- `Systèmes de contrôle d'accès` : vérifient les autorisations.

Ces équipements produisent des `logs` et des `alertes`.

## 2. Core (cœur du réseau)

C'est la zone centrale qui héberge le SIEM et où sont centralisées les informations provenant des équipements de l'Edge.

# Corréler : lier les éléments entre eux

> Au lieu de prendre 1 000 000 de pings isolés, se rendre compte qu'il s'agit plutôt d'une même attaque DDoS.

## Types de corrélation

- `Explicite` : on définit une relation entre alertes en fonction des scénarios d'attaques connus, en utilisant des règles.

  **Ex** : `Alert1 && Alert2 --> OS Scan`

- `Implicite` : on exploite des similarités pour en déduire une corrélation.

  **Ex** : `10 alertes avec la même source`

# Outils SIEM

## Commercial
- HP ArcSight
- IBM QRadar
- Splunk

## Open Source
- OSSIM
- Prelude
- Sguil

---

# ----------------S4L3 - CERT--------------------

# Vocabulaire

- `CERT` : Computer Emergency Response Team
- `CSIRT` : Computer Security Incident Response Team

_Ces deux termes désignent les mêmes personnes... sauf que le premier est devenu une marque déposée._

Principalement chargé de la `réponse aux incidents de sécurité` (investigation, confinement, éradication, récupération et coordination).

- `SOC` : Security Operation Center

  Structure chargée de la surveillance continue (`monitoring`) de la sécurité du système d'information.

- `TTP` : Techniques, Tactiques, Procédures

# Rôles du CERT

- Pompiers de la cyber.
- Mais aussi de la prévention.

Ils ont donc deux grandes missions :

## Réaction : curatif

Intervenir lorsqu'un incident survient (cyberattaque, ransomware, fuite de données, etc.).

## Prévention : préventif

Anticiper les menaces, rechercher les vulnérabilités, publier des alertes et conseiller les organisations.

---

# -------------------S4L4 - Security Administration-----------------

# SOC

- `N1` : Junior
- `N2` : Analyste confirmé
- `N3` : Expert
