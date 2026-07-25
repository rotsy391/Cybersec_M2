# TLS (Transport Layer Security)

Client (C)                         Serveur (S)

1. Bonjour TLS

C  ----------------------------->  S
2. Certificat du serveur
(CA + identité + clé publique S)
C  <-----------------------------  S
3. Vérification du certificat
C vérifie :

- la signature de la CA
- le nom du serveur
- la validité du certificat

1. Création d'une clé de session

C génère une clé secrète K
2. Chiffrement de K avec la clé publique du serveur
C  ----------------------------->  S
 Enc(K, clé publique S)
3. Le serveur récupère K
S utilise sa clé privée :
Décoder(Enc(K, clé publique S))
= K

C ============================= S
        AES(K)

Toutes les données utilisent K

A01 Broken access control (tsy mifanaraka @ role any ny zavatra afaka ataony )



A02 Cryptographic failures

A03injection SQL-XSS

A04 Insecure Design 

A05 Security Misconfiguration (oh erreur trop exposee (500, 400) => mettre des erreurs generiques, trop de persmisssions, ..)

A06 Vullnerable And Outdated Components

'utilisation de **bibliothèques, frameworks, logiciels ou composants qui contiennent des vulnérabilités connues**.

A07 Indentification and Authentification Failures

Le mécanisme « qui es-tu ? » est faible.

A08 Software and Data INtegrity Failures

On fait confiance à des artefacts non vérifiés.

A09- Security Logging And MOnitoring Failures

L’attaque a lieu… et personne ne le voit.

A10- SSRF SERVER SIDE REQUEST FORGERY