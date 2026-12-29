# --------------------------------S3L1------------------------------------

# WEP (Wired Equivalent Privacy)

Protocole de sécurité Wi-Fi de première génération, obsolète, vulnérable en raison de l'utilisation d'une clé maîtresse partagée statique et du chiffrement `RC4`.

# WPA (Wi-Fi Protected Access)

Standard de sécurisation des liaisons sans fil conçu pour pallier les failles du `WEP`, introduisant la gestion dynamique de secrets individualisés et décliné en trois versions (`WPA1`/`2`/`3`).

- `WPA1` : il apporte la gestion dynamique des clés de session (via `TKIP`).
- `WPA2` utilise `AES` avec le protocole `CCMP` (chiffrement par bloc de 128 bits).
  - `CCMP` : deux étapes — une pour chiffrer, une pour signer le message.
- `WPA3` utilise `AES` avec le protocole `GCMP` (ou `CCMP-256 bits`), offrant une sécurité encore plus robuste et un chiffrement renforcé.
  - `GCMP` : plus moderne et plus rapide, il fait les deux opérations en même temps, ce qui permet d'avoir un meilleur débit internet tout en étant plus sécurisé.

## Modes

- `WPA-Enterprise` : a besoin d'un serveur d'authentification (`802.1X`, `RADIUS`, `EAP`).
- `WPA-Personal (PSK)` : n'en a pas besoin, car il repose sur un secret de 256 bits partagé à l'avance. C'est plus léger, mais moins robuste, car ce secret est statique.

# RADIUS (Remote Authentication Dial-In User Service)

Protocole réseau assurant les fonctions `AAA` (Authentification, Autorisation, Comptabilité) pour relier un point d'accès Wi-Fi (client `RADIUS`) à un serveur d'authentification centralisé.

# 4-Way Handshake

Vous et un ami avez un mot de passe commun (la `PMK`). Ce soir, vous voulez parler en code, mais `sans réutiliser ce mot de passe` tel quel et `sans le dire à voix haute`. Vous décidez donc de fabriquer un code jetable pour la soirée :

- chacun annonce un nombre au hasard, à voix haute ;
- chacun mélange les deux nombres avec le mot de passe commun ;
- vous obtenez le même code des deux côtés.

Quelqu'un qui écoute les deux nombres ne peut pas refaire le mélange, puisqu'il n'a pas le mot de passe. C'est exactement le principe du `4-way handshake`.

> **NB** : ici c'est de l'`AES` : symétrique. À ne pas confondre avec Diffie-Hellman (`RSA` : asymétrique).

---

# --------------------------S3L2 - Crypto--------------------------------------

# Algorithmes de hachage

1. `BLAKE 2` et `3` : ultra-modernes et extrêmement rapides.
2. `SHA 1`, `2` et `3`.
3. `MD5` : totalement cassé et obsolète.

# Hash vs HMAC

- `Le Hash` (le condensé) : c'est le résultat d'une fonction de hachage appliquée uniquement sur des données en clair. Il garantit uniquement `l'intégrité du message` (détecter si le texte a été modifié). Si un attaquant modifie le texte, il peut simplement recalculer un nouveau Hash valide et remplacer l'ancien.

- `Le HMAC` : c'est un mécanisme qui combine une `fonction de hachage` et `une clé secrète partagée`. Il garantit à la fois l'intégrité et l'authenticité du message. Un attaquant qui modifie le texte ne peut pas générer un `HMAC` valide, car il ne possède pas la clé secrète nécessaire au calcul.

- `Signature électronique` : c'est un mécanisme qui consiste à chiffrer le `Hash d'un message avec la clé privée de l'émetteur`. Elle garantit `l'intégrité, l'authenticité`, et apporte en plus `la non-répudiation` (l'émetteur ne peut pas nier avoir signé le message).
  Un attaquant ne peut pas usurper la signature, car il ne possède pas la clé privée correspondante, et le destinataire valide l'ensemble en déchiffrant la signature avec la clé publique de l'émetteur pour la comparer au Hash local.

- `L'Autorité de Certification (AC)` : c'est un tiers de confiance qui valide et signe des certificats électroniques pour lier l'identité d'un utilisateur à sa clé publique. Elle permet de diffuser les clés publiques de manière sécurisée en centralisant la confiance.

# Le Groupe Diffie-Hellman

C'est un ensemble identifié par un numéro (ex. `DH 19`) qui fournit les paramètres de base indispensables pour effectuer un échange de clés sécurisé.

- `P (Le Module)` : un nombre premier géant (ex. 2048 bits) qui définit la taille maximale des clés et délimite l'espace des calculs mathématiques.
- `G (Le Générateur)` : un petit nombre entier fixe (souvent 2 ou 5) utilisé comme base mathématique commune, qui est élevé à la puissance des secrets.
- `La structure algébrique` : l'équation mathématique de base utilisée pour le calcul, qui est soit une opération `DH` classique `modulo (P)`, soit une `courbe elliptique (ECDH)`.

La sécurité des échanges `DH` repose sur le problème du logarithme discret, réputé calculatoirement difficile pour certains groupes `DH`.

---

# ----------------------S3L3 - PKI----------------------------

# Certificat - composants (X.509)

- `Subject` : l'identité (morale ou non) du titulaire.
- `Issuer` : l'identité de l'AC émettrice.
- `La signature électronique de l'AC`.
- `La période de validité`.
- `Le numéro de série` : un identifiant unique attribué par l'AC pour tracer le certificat et permettre sa révocation si nécessaire.
- `Fonction de hachage utilisée`.
- `L'algorithme de chiffrement asymétrique associé`.

# Root CA

C'est l'autorité de certification située au sommet absolu de la chaîne de certification. Son certificat est `auto-signé`.

_Les clés publiques des CA racines sont intégrées par défaut et de manière native dans les systèmes d'exploitation (Windows, Linux, macOS) et les navigateurs web (Chrome, Firefox)._

# La Chaîne de Certification

C'est la suite ininterrompue de certificats qui relie le certificat d'un utilisateur final (par exemple, un site web) à une CA racine de confiance.

# Procédure de vérification

Pour valider le certificat d'un site, votre machine remonte la chaîne étape par étape :

- elle vérifie la signature du site grâce à la clé publique de la CA intermédiaire ;
- puis la signature de la CA intermédiaire grâce à la clé publique de la CA racine ;
- si toute la chaîne est valide jusqu'à la racine, le certificat est accepté.

# PKI : Infrastructure de Gestion de Clés Publiques

C'est un système d'infrastructure dont l'objet est de `créer, gérer, distribuer, stocker et révoquer des certificats électroniques` afin de garantir la confiance et la sécurité des échanges.

# Les 5 composants

- `Registre` : les utilisateurs y font leurs demandes.
- `CA` : l'entité centrale qui se charge de valider les informations transmises par l'AE, puis d'apposer sa propre signature électronique pour sceller le certificat émis.
- `Le Service d'Annuaire` : le lieu de stockage et de conservation centralisé.
- `Le Service de Validation` : pour vérifier si un certificat est toujours valide ou s'il a été compromis.
- `Key Escrow` : un service `optionnel` proposé par certaines PKI pour conserver de manière sécurisée des copies de sauvegarde de certaines clés privées.

# Le flag « Basic Constraints »

C'est une extension standard de la norme `X.509` qui indique si le détenteur du certificat est une Autorité de Certification (CA) ou une simple entité finale (un site web ou un utilisateur).

- `À True` : le certificat appartient à une CA.
- `À False` : le certificat est une feuille finale.

---

# ---------------TP1 - PKI---------------------------

# CSR : Certificate Signing Request

Un formulaire de demande que l'on envoie à une autorité de certification pour obtenir un certificat.

# Sous-commandes OpenSSL

## 1. Les sous-commandes principales

- `rsa` : gère uniquement les paires de clés de type RSA (création, modification, extraction de clé publique et affichage des composants mathématiques).
- `req` : gère les demandes de certificats (CSR) ainsi que la création de certificats auto-signés (racines).
- `x509` : gère et affiche les certificats numériques finalisés au format X.509. C'est l'outil de référence pour la lecture et la vérification des certificats.
- `ca` : permet de transformer une machine en Autorité de Certification (CA) afin de signer les demandes de certificats, de révoquer des certificats ou de mettre à jour la base de données `index.txt`.

## 2. L'ensemble des options courantes (drapeaux / flags)

Ces options se combinent avec les sous-commandes pour préciser l'action à effectuer :

- `-in [fichier]` : spécifie le fichier à lire en entrée (*Input*).
- `-out [fichier]` : spécifie le fichier à créer en sortie (*Output*). Si cette option n'est pas renseignée, le résultat s'affiche directement à l'écran.
- `-text` : décode le contenu binaire ou encodé afin de l'afficher sous forme de texte lisible par un humain.
- `-noout` : empêche OpenSSL d'afficher le bloc de données encodées (par exemple `-----BEGIN...-----`). Permet de ne conserver que les informations décodées à l'écran.
- `-config [fichier]` : indique à OpenSSL d'utiliser un fichier de configuration spécifique (comme `openssl.cnf`) au lieu du fichier de configuration par défaut du système.

# Fichier de configuration d'OpenSSL

**`[ default ]`**

Définit des variables globales réutilisables dans le reste du fichier.

- `base_url = http://ca.mooc.imt` : URL racine du serveur de l'autorité de certification (CA).
- `aia_url = $base_url/cacert.pem` : URL où n'importe qui peut télécharger le certificat public de la CA.
- `crl_url = $base_url/crl.pem` : URL où est publiée la liste des certificats révoqués (CRL).
- `ocsp_url = http://ocsp.mooc.imt:8888` : URL du serveur OCSP pour vérifier en temps réel la validité des certificats.

**`[ ca ]`**

- `default_ca = CA_default` : indique à la commande `openssl ca` d'utiliser par défaut la section nommée `[ CA_default ]`.

**`[ CA_default ]`**

Définit l'environnement de travail de votre autorité de certification.

- `dir = .` : le répertoire courant est la racine de la CA.
- `certs = $dir/certs` : dossier où sont stockés les certificats émis.
- `crl_dir = $dir/crl` : dossier où sont stockées les listes de révocation.
- `database = $dir/index.txt` : fichier texte servant de base de données pour lister les certificats valides et révoqués.
- `new_certs_dir = $dir/newcerts` : dossier où OpenSSL enregistre une copie de chaque nouveau certificat sous son numéro de série.
- `certificate = $dir/ca.crt.pem` : chemin vers le certificat de votre CA.
- `serial = $dir/serial` : fichier contenant le prochain numéro de série à attribuer (au format hexadécimal).
- `crlnumber = $dir/crlnumber` : fichier contenant le numéro de la prochaine liste de révocation (CRL) à générer.
- `crl = $dir/crl.pem` : chemin vers la liste de révocation actuelle.
- `private_key = $dir/private/ca.key.pem` : chemin vers la clé privée secrète de la CA.
- `RANDFILE = $dir/private/.rand` : fichier contenant des données aléatoires pour sécuriser la génération des clés.
- `name_opt = ca_default / cert_opt = ca_default` : définit le format d'affichage par défaut des noms et des champs du certificat à l'écran.
- `copy_extensions = copy` : autorise la CA à copier les extensions spécifiques demandées par l'utilisateur (comme `subjectAltName`) directement dans le certificat final.
- `default_days = 365` : durée de validité par défaut des certificats signés (1 an).
- `default_crl_days = 30` : durée de validité avant l'expiration de la prochaine liste de révocation (30 jours).
- `default_md = sha384` : algorithme de hachage utilisé pour signer (SHA-384).
- `preserve = no` : permet à OpenSSL de réorganiser l'ordre des champs d'identité pour respecter le standard.
- `policy = policy_match` : applique les règles de la section `[ policy_match ]` pour valider les demandes.

**`[ policy_match ]`**

Définit les règles d'identité pour qu'un certificat soit accepté par la CA.

- `countryName = match` : le pays du demandeur doit être identique à celui de la CA (FR).
- `stateOrProvinceName = match` : la région doit être identique à celle de la CA (France).
- `organizationName = match` : l'organisation doit être identique à celle de la CA (AA MOOC IMT).
- `organizationalUnitName = optional` : le service dans l'entreprise est facultatif (NETWORK SECURITY par défaut).
- `commonName = supplied` : le nom du serveur ou de l'utilisateur doit obligatoirement être fourni.
- `emailAddress = optional` : l'adresse e-mail est facultative.

**`[ req ]`**

Configure les paramètres de la commande `openssl req` (création de demandes).

- `default_bits = 1024` : taille de clé par défaut si non spécifiée (ici écrasée par vos commandes à 2048).
- `default_keyfile = privkey.pem` : nom de fichier par défaut pour la clé privée générée.
- `distinguished_name = req_distinguished_name` : oriente vers la section qui gère les questions d'identité.
- `attributes = req_attributes` : oriente vers la section des attributs facultatifs.
- `req_extensions = req_extensions` : oriente vers les extensions à ajouter à une demande de certificat.
- `string_mask = nombstr` : restreint les types de caractères autorisés pour garantir la compatibilité.

**`[ req_distinguished_name ]`**

Définit les questions posées au clavier et leurs valeurs par défaut (`_default`).

- `countryName / countryName_default / _min / _max` : code pays sur 2 lettres (FR).
- `stateOrProvinceName / _default` : nom de la région (France).
- `0.organizationName / _default` : nom de l'entreprise (AA MOOC IMT).
- `organizationalUnitName / _default` : département informatique (NETWORK SECURITY).
- `commonName / _max` : nom unique du certificat (ex. `MOOC_CA` ou `www.mooc.imt`).
- `emailAddress / _max` : adresse e-mail du contact.

**`[ req_attributes ]`**

- `req_attributes` : bloc vide. Permet d'ajouter des contraintes supplémentaires comme un mot de passe de défi (*challenge password*).

**`[ req_extensions ]`**

- `req_extensions` : contient des exemples d'extensions pour les demandes (lignes désactivées par les symboles `#`).

**`[ ocsp_info ]`**

- `caIssuers;URI.0 = $aia_url` : ajoute l'accès aux informations de l'autorité (lien vers le certificat de la CA).
- `OCSP;URI.0 = $ocsp_url` : ajoute l'adresse du répondeur OCSP configurée dans `[ default ]`.

**`[ crl_info ]`**

- `URI.0 = $crl_url` : ajoute le lien de téléchargement de la liste de révocation (CRL) défini dans `[ default ]`.

**`[ server ]`**

Extensions injectées lorsqu'on signe le certificat d'un serveur.

- `keyUsage = digitalSignature,keyEncipherment` : autorise la clé à servir pour les signatures numériques et le chiffrement de données.
- `basicConstraints = CA:false` : interdit formellement à ce serveur de se comporter comme une CA.
- `extendedKeyUsage = serverAuth,clientAuth` : spécifie que le certificat est valide pour authentifier un serveur TLS (HTTPS) et un client.
- `subjectKeyIdentifier = hash` : génère un identifiant unique basé sur le hachage de la clé publique du serveur.
- `authorityKeyIdentifier = keyid:always` : copie l'identifiant de la clé de la CA pour chaîner les certificats.
- `authorityInfoAccess = @ocsp_info` : inclut les liens vers le serveur OCSP.
- `crlDistributionPoints = @crl_info` : inclut le lien vers la CRL.

**`[ client ]`**

Extensions injectées lorsqu'on signe le certificat d'un utilisateur (client).

- `keyUsage = digitalSignature` : autorise la clé uniquement pour la signature numérique.
- `basicConstraints = CA:false` : interdit à l'utilisateur de se comporter comme une CA.
- `extendedKeyUsage = clientAuth` : limite l'usage à l'authentification d'un client (connexion au site web).
- `subjectKeyIdentifier / authorityKeyIdentifier / authorityInfoAccess / crlDistributionPoints` : jouent le même rôle d'identification et de vérification (OCSP/CRL) que pour le serveur.

**`[ ocsp_ext ]`**

Extensions pour le certificat du serveur OCSP lui-même.

- `extendedKeyUsage = OCSPSigning` : donne explicitement le droit exclusif de signer les réponses de statut des certificats (protocole OCSP).
- `keyUsage = nonRepudiation, digitalSignature, keyEncipherment` : les droits de clés sont configurés pour la signature numérique, le chiffrement et la non-répudiation.

**`[ v3_ca ]`**

Extensions appliquées pour votre commande actuelle (création de la CA racine).

- `subjectKeyIdentifier = hash` : identifiant unique de la clé de la CA.
- `authorityKeyIdentifier = keyid:always,issuer:always` : lie l'autorité à elle-même (nécessaire pour un certificat auto-signé).
- `basicConstraints = CA:true` : ligne la plus importante du bloc. Elle donne officiellement le statut d'autorité de certification à ce certificat.
- `keyUsage = cRLSign, keyCertSign` : donne le droit de signer d'autres certificats (`keyCertSign`) et de signer des listes de révocation (`cRLSign`).
- `subjectAltName = email:copy` : copie l'adresse e-mail de l'identité dans les extensions alternatives.
- `issuerAltName = issuer:copy` : copie l'identité de l'émetteur.

# Un plus

- Télécharger : CA → B
  ```bash
  scp authority@CA:/home/authority/ca.crt.pem /etc/apache2/certs/
  ```

- Envoyer : B → CA
  ```bash
  scp /etc/apache2/certs/ca.crt.pem authority@CA:/home/authority/
  ```

# Fichier PKCS#12 : `*.cert.pem` + `*.key.pem`

Pour `importer un certificat et sa clé privée dans un navigateur web`, il est nécessaire de `stocker` ces différents éléments dans un `conteneur` sécurisé : un `fichier au format PKCS#12`. Ce format de fichier est un format d'échange standardisé par RSA. Il est utilisé pour les échanges de tout le matériel relatif à un certificat (clé privée, clé publique, certificat et chaîne de certification). Il permet de simplifier et de sécuriser les opérations d'importation.

# Configuration Apache – Authentification par certificat

- `SSLCertificateChainFile /etc/apache2/certs/ca.crt.pem`

  Sert à fournir la chaîne de certificats intermédiaires aux navigateurs des utilisateurs afin qu'ils puissent valider la sécurité de votre site Internet.

- `SSLCACertificateFile /etc/apache2/certs/ca.crt.pem`

  Indique à Apache quelle CA utiliser pour vérifier les certificats présentés par les clients.

- `SSLVerifyClient require`

  Oblige chaque client à présenter un certificat électronique pour établir une connexion HTTPS.

  Sans cette directive, le certificat client n'est pas obligatoire.

- `SSLVerifyDepth 10`

  Définit la profondeur maximale de vérification de la chaîne de certification.

  Ici, Apache accepte une chaîne comportant jusqu'à 10 niveaux de certification.

- `SSLOptions +ExportCertData +StrictRequire`

  - `ExportCertData` : permet d'exposer les informations des certificats dans des variables d'environnement.
  - `StrictRequire` : impose le respect des exigences SSL pour accéder aux ressources protégées.

- `SSLUserName SSL_CLIENT_S_DN_CN`

  Permet de récupérer le champ `CN` (Common Name) du certificat client pour identifier l'utilisateur.

  Exemple : `CN=goodguy` → utilisateur identifié comme `goodguy`.

- Le bloc `Directory` :

  ```apache
  <Directory />
      Require expr "%{SSL_CLIENT_S_DN_O} == 'AA MOOC IMT'"
  </Directory>
  ```

  Définit une règle d'autorisation :
  - si le champ Organisation (O) du certificat vaut `AA MOOC IMT` → accès autorisé ;
  - sinon → accès refusé.

# Gestion des chaînes de certification – Apache et navigateur

**0. Principe commun** : celui qui présente un certificat doit fournir ses CA intermédiaires. Celui qui vérifie doit avoir la CA racine dans son magasin de confiance.

## Côté Apache : authentification du serveur par le navigateur

**1. Organisation** :

```
/etc/apache2/certs/
├── server.crt.pem
├── server.key.pem
├── chain.pem          # intermédiaires du serveur (sans la racine)
└── ca-clients.pem     # CA de confiance pour les clients (mTLS)
```

**2. Config Apache** :

### Authentification du serveur

```apache
SSLCertificateFile      /etc/apache2/certs/server.crt.pem
SSLCertificateKeyFile   /etc/apache2/certs/server.key.pem
SSLCertificateChainFile /etc/apache2/certs/chain.pem   # déprécié
```

### Authentification des clients (mTLS)

```apache
SSLCACertificateFile    /etc/apache2/certs/ca-clients.pem
SSLVerifyClient         require
SSLVerifyDepth          2
```

**3. `chain.pem`**

Dans le fichier `chain.pem`, on place ainsi `tous` les certificats `intermédiaires` du plus proche du serveur vers le plus proche de la CA racine.

_La CA racine n'est pas nécessaire dans `chain.pem` : elle est déjà présente dans le magasin de confiance (trust store) du navigateur ou du système._

**`chain.pem`** : `cat intermediate-7.pem ... intermediate-1.pem > chain.pem`

_En supposant que `intermediate-7` soit le signataire du certificat du serveur._

## Côté navigateur : authentification du client par certificat (mTLS)

**1. Organisation**

```
client/
├── client.crt.pem      
├── client.key.pem      
├── chain-client.pem    # intermédiaires du client (si besoin)
└── client.p12          # conteneur PKCS#12
```

**2. Conteneur PKCS#12**

```bash
openssl pkcs12 -export -inkey client.key.pem -in client.crt.pem \
  -certfile chain-client.pem -out client.p12
```

**3.** Importer le fichier `client.p12` résultant.

---

# Liste des certificats révoqués (CRL)

Lors d'une demande de révocation, le numéro de série du certificat concerné est ajouté à la liste des certificats déjà révoqués, et cette liste est signée par le gestionnaire de la PKI de manière à ce que les utilisateurs puissent lui faire confiance (révoquer un certificat est une opération qui doit être faite avec autant de sérieux que la signature d'un certificat).

Avec `openssl`, la révocation d'un certificat se fait en deux étapes :

1. La révocation du certificat lui-même. Le fait que le certificat soit révoqué est consigné dans le fichier `index.txt` de votre CA. Pour le certificat concerné, on y trouve la date de révocation et la raison de cette révocation.

2. La génération de la liste de révocations. `openssl` utilise l'ensemble des renseignements disponibles dans le fichier `index.txt` pour établir la liste de révocations. Cette liste est alors signée par la CA.

## Révocation d'un certificat

```bash
openssl ca -config openssl.cnf -revoke badboy.crt.pem -crl_reason keyCompromise
```

**Autres `CRL_Reasons`** : `CACompromise`, `affiliationChanged`, `unspecified`, ...

Le fichier `openssl.conf` permet ici de connaître :

- `database` : l'emplacement du fichier `index.txt` qui répertorie les certificats délivrés et leur état.
- `private_key` : l'emplacement de la clé privée de la CA.
- `certificate` : l'emplacement du certificat de la CA.
- `default_crl_days` : la durée de validité par défaut des CRL.
- `default_md` : l'algorithme de hachage utilisé pour les signatures.
- (...)

## Génération de la liste de révocations

```bash
openssl ca -config openssl.cnf -gencrl -out crl.pem
```

# Serveur web et liste de révocations

Pour que notre serveur web puisse tenir compte des informations de révocation, nous devons y recopier la liste de révocations et modifier le fichier de configuration du serveur Apache pour qu'elle soit prise en compte.

- `[1]` `SSLCARevocationFile crl.pem` : désigne la liste de révocations à prendre en compte.
- `[2]` `SSLCARevocationCheck chain` : spécifie le mode de vérification que le serveur doit mettre en œuvre.

## Modes

- `chain` : on vérifie toute la chaîne.
- `leaf` : on vérifie seulement le certificat.
- `none` : on désactive la CRL.

# OCSP : Online Certificate Status Protocol

Nous venons de voir que, pour que la `révocation d'un certificat` soit prise en compte, un certain nombre d'opérations sont nécessaires :

- il faut interroger régulièrement la CA pour savoir si des mises à jour de la liste de révocations ont été faites ;
- faire une copie de la liste de révocations sur son serveur web ;
- relancer le serveur web pour que la nouvelle liste soit prise en compte.

C'est pour répondre à ce problème que le protocole `OCSP` (Online Certificate Status Protocol) a été proposé. L'idée est la suivante :

Toute autorité de certification peut mettre en œuvre un service de validation en ligne des certificats qu'elle a signés. Dans chacun des certificats est indiquée l'URL de ce service de validation. Il suffit d'interroger ce service pour vérifier la validité du certificat qui est présenté. Pour s'assurer de la validité de cette vérification, les informations échangées sont signées par l'autorité de certification elle-même ou par un certificat habilité (signé par cette CA et disposant de l'extension d'usage `OCSPSigning`).

Si vous étudiez les informations contenues dans les certificats, vous pourrez constater qu'ils disposent de l'attribut `authorityInfoAccess`, qui a pour valeur `OCSP;URI:http://ocsp.mooc.imt:8888`. Cet attribut indique simplement comment et où contacter le serveur OCSP géré par notre CA.

Pour mettre en œuvre un service OCSP, la première chose à faire est de lui créer un certificat. Ce certificat lui permettra d'indiquer aux utilisateurs qu'il est légitime à signer des réponses OCSP pour notre CA (`extendedKeyUsage=OCSPSigning`).

Comme pour notre serveur web, la création du certificat pour le serveur OCSP se fait en 3 étapes :

- création d'une clé RSA ;
- génération de la `Certificate Signing Request` en précisant bien que le champ `CN` a pour valeur `ocsp.mooc.imt` ;
- et enfin génération et signature d'un certificat possédant les bonnes extensions `-extensions ocsp_ext`.

## Directives dans `openssl.cnf` (déjà présent pour le TP)

- Indiquer où joindre le serveur OCSP.

```apache
[ server_ext ]                   # (et client_ext, etc.)

authorityInfoAccess = OCSP;URI:http://ocsp.mooc.imt:8888
SSLOCSPEnable           on
```

- Une section pour le certificat du serveur OCSP lui-même :

```
[ ocsp_ext ]

basicConstraints   = CA:FALSE
keyUsage           = critical, digitalSignature
extendedKeyUsage   = critical, OCSPSigning
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid
```

## Mettre en place le service OCSP (étapes)

1. Clé RSA du serveur OCSP

   ```bash
   openssl genrsa -out ocsp.key.pem 2048
   ```

2. CSR avec `CN = ocsp.mooc.imt`

   ```bash
   openssl req -new -key ocsp.key.pem -out ocsp.req.pem -subj "CN=ocsp.mooc.imt"
   ```

3. Signature par la CA avec les bonnes extensions

   ```bash
   openssl ca -config openssl.cnf -extensions ocsp_ext -in ocsp.req.pem -out ocsp.crt.pem
   ```

4. Lancer le service OCSP :

   ```bash
   openssl ocsp -port 8888 -index index.txt -CA ca.crt.pem -rsigner ocsp.crt.pem -rkey ocsp.key.pem -req_text
   ```

   > `-req_text` : affiche le contenu de la requête sur l'écran.

# OCSP et cache des navigateurs

Les navigateurs `conservent` temporairement les réponses OCSP en `cache` pour éviter de solliciter le serveur OCSP à chaque connexion.

Ainsi, lorsqu'un certificat est révoqué, le navigateur peut continuer à utiliser une ancienne réponse `good` jusqu'à son expiration.

> `Conséquence` : la révocation n'est pas nécessairement prise en compte immédiatement.

# OCSP stapling

## Problème de l'OCSP classique

Chaque `client` interroge le service OCSP à chaque connexion. Ça fait beaucoup de requêtes, c'est lent, et ça expose la CA à la charge.

## Idée du stapling (agrafage)

C'est le `serveur` qui interroge le répondeur OCSP, pour son propre certificat, à intervalle régulier (`la réponse étant signée par le répondeur`). Il `garde la réponse signée en cache` et `l'agrafe à son certificat` pendant la poignée de main TLS. Le client n'a plus rien à demander à la CA.

## Activation

```apache
# Activer
SSLUseStapling on

# Configurer le cache
SSLStaplingStandardCacheTimeout 3600
SSLStaplingErrorCacheTimeout 600

# fixe la taille du cache à 32 769 octets
SSLStaplingCache "shmcb:/var/run/apache2/ssl_stapling(128000)"
```

---

# ----------------------S3L4 - TLS/SSL-------------------------------

Entre les couches application et TCP... `DTLS` pour la version UDP.

# Deux étapes

- `Handshake protocol` [1] : pour se mettre d'accord sur les paramètres à utiliser.
- `Record Protocol` [2] : sécurisation des flux.

**[1]** :

- Le serveur choisit la `première suite cryptographique de la liste` qui lui convient.
- Pour protéger la `Pre-shared`, ils dérivent chacun une autre clé à partir de cette dernière, à l'aide d'une fonction de hachage.
- `ChangeCipherSpec` : « Je vais désormais chiffrer mes messages. »
- L'établissement de la session se termine par `ChangeCipherSpec & Finished`.

# Deux modes

- `Implicite` : directement en `HTTPS` ou `SMTPS`.
- `Explicite` : on démarre sans `TLS` (ex. `HTTP :80`), puis on bascule en cas de besoin en `HTTPS` grâce à la commande `STARTTLS`.

# Deux types de VPN

- `Avec client` : un vrai tunnel.
- `Sans client` : on passe par un navigateur et l'accès est limité aux applications et ressources Web publiées... bref, au menu.

---

# ------------------------S3L5 - IPsec-------------------------------

Au niveau de la couche IP...

## Deux modes

- `Transport` [1] : la sécurité uniquement sur la couche TCP.
- `Tunnel` [2] : sur les paquets IP.

# Distinction

- Tunnel d'une passerelle à une autre, géré par IPsec → `Mode Tunnel [2]`
- Entre un utilisateur nomade et une passerelle :
  - géré directement par IPsec → `Mode Tunnel` ;
  - de façon extérieure (`L2TP`) → `Mode Transport [1]`.

# Protocoles

## AH : Authentication Header

Pour l'intégrité et l'authentification.

- `En Mode Transport` : `IP_Header --> AH --> Payload`
- `En Mode Tunnel` : `New_IP_Header --> AH --> IP_Header --> Payload`

## ESP : Encapsulating Security Payload

Pour l'intégrité, l'authentification de l'origine des données et/ou la confidentialité.

- `En Mode Transport` : `IP_Header --> ESP --> Payload`
- `En Mode Tunnel` : `New_IP_Header --> ESP --> IP_Header --> Payload`

# Composants

- `SPI` : pour identifier une Security Association (`SA`).
- `SPD` : Security Policy Database — décrit à quel paquet appliquer IPsec, et avec `AH` et/ou `ESP`, quel trafic doit être protégé, dans quel sens (entrant, sortant, transféré) et avec quel protocole IPsec (ici `AH`).
- `SAD` : Security Association Database — ces `SA` définissent les paramètres cryptographiques (algorithme d'authentification `AH`, clés, `SPI`, mode tunnel, etc.) nécessaires à la protection des paquets IP.

# IKE

- Pour l'échange de clés.
- Authentification mutuelle.
- `V1` et `V2` non compatibles... le second simplifie le protocole.

## IKE v1

- `IKE SA` : bidirectionnelle.
- `IPsec SA` : unidirectionnelle.

# Lors du traitement classique d'un paquet

- `entrant` : IPsec consulte d'abord la `SAD`, puis la `SPD`.
- `sortant` : fait l'inverse.

# Quiz

_Vous voulez sécuriser une session TCP entre un client A et un serveur B, en appliquant de manière combinée les protocoles AH et ESP. Combien d'associations de sécurité faudra-t-il définir ?_

> `Réponse` : 4

# Règle anti-rejeu

L'émetteur incrémente de 1 le numéro de séquence à chaque paquet, et le récepteur, grâce à sa fenêtre glissante, rejette tout paquet dont le numéro est déjà marqué dans la fenêtre ou en dessous de celle-ci.

# Critères de négociation des algorithmes

`Le répondeur` passe en revue `ses préférences à lui` et sélectionne la `première` qui satisfait les propositions de `l'initiateur`.
