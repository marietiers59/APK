# APK

Applications Android de Marie TIERS, prêtes à installer.

## Rempart — filtre d'appels

| Version | Fichier | Taille | SHA-256 |
|---|---|---|---|
| 1.0.3 | [Rempart-1.0.3.apk](Rempart-1.0.3.apk) | 17,9 Mo | `239b99fc60faabf7cecf46f88bc385fa0aeb841d4b64d55bab290bc069a01f6b` |

Filtre les appels entrants et sortants (liste noire, liste blanche, démarchage ARCEP, numéros masqués…).
Android 10 ou plus récent, processeur 64 bits (arm64). Aucune permission Internet.

### Installer ou mettre à jour
1. Sur le téléphone, ouvrir le fichier `.apk` ci-dessus, puis « Télécharger » (icône ⬇ ou « View raw »).
2. Ouvrir le fichier téléchargé ; autoriser au besoin l'installation depuis le navigateur.
3. Une nouvelle version s'installe **par-dessus** l'ancienne : listes et réglages sont conservés.

Les versions sont toutes signées avec le même certificat
(SHA-256 `8d023a8b…a9eab9`) : Android refuse toute copie modifiée.

## Timer — minuteur de sport

| Version | Fichier | Taille | SHA-256 |
|---|---|---|---|
| 0.2 | [Timer-0.2.apk](Timer-0.2.apk) | 2,7 Mo | `357fb1aa9febb148d5e80d893a1bed5364e502aea1fa6373f909765c67f14ad4` |

Compte à rebours par séries et pauses, chiffres géants lisibles de loin, jauge sur le pourtour de l'écran,
bips et voix de repère, musique (fichiers du téléphone, drive, ou pilotage de Spotify, Deezer…).
Continue en arrière-plan pendant une séance (notification « séance en cours »).
Android 8 ou plus récent. Aucune permission Internet.

### Installer ou mettre à jour
Comme pour Rempart ci-dessus. La 0.2 s'installe par-dessus la 0.1 : réglages conservés.

Certificat de signature du Timer : SHA-256 `1f945680…e6e5b29e`.

## Trouve-moi — retrouver son téléphone à la voix (prototype)

| Version | Fichier | Taille | SHA-256 |
|---|---|---|---|
| 0.3 | [TrouveMoi-0.3.apk](TrouveMoi-0.3.apk) | 68,5 Mo | `ca7b09d3f75a9346eb49d6b0798112215bf1aeeacbb125f4a5609b453d3b514d` |

Le téléphone sonne quand il entend une phrase enregistrée, dite par une voix enregistrée (la sienne ou celle d'un proche).
Chaque voix enregistre 3 prises par phrase ; l'appli reconnaît ensuite la phrase et la personne.
Sonne sur le canal « alarme » : fonctionne en mode silencieux et en mode avion. Écoute écran éteint (notification « Trouve-moi écoute »).
Android 8 ou plus récent. Aucune permission Internet : tout est calculé sur le téléphone.

**Nouveau en 0.3 : mémo d'objets** (désactivé par défaut, onglet Mémo). En arrivant chez soi (Wi-Fi de la box, Bluetooth ou zone GPS),
le téléphone demande « Où allez-vous déposer vos clés ? » ; on répond en maintenant un bouton, la dictée est reconnue hors-ligne.
Déposer ne demande rien ; relire le lieu demande l'empreinte (ou le code du téléphone) puis un code 2FA (Google Authenticator, Aegis…).
Aussi pour le portefeuille et les lunettes. Les lieux restent chiffrés sur le téléphone. L'APK embarque le modèle de dictée française, d'où sa taille.

### Installer
Comme pour Rempart ci-dessus. Puis, pour que l'écoute ne soit pas coupée en arrière-plan :
- **Oppo (ColorOS)** : Paramètres › Applis › Gestion des applis › Trouve-moi › Utilisation de la batterie › autoriser l'activité en arrière-plan et le lancement automatique.
- **LG** : Paramètres › Applis et notifications › ⋮ › Accès spécial › Exclusions de l'économie d'énergie › Trouve-moi.

Après un redémarrage du téléphone, relancer l'écoute à la main (règle d'Android).

La 0.3 s'installe **par-dessus** la 0.2 (même certificat) : voix, phrases et réglages conservés.
La 0.1 (certificat de développement) a été retirée : si elle est installée, la désinstaller une fois avant d'installer la 0.3.

Certificat de signature de Trouve-moi : SHA-256 `26f28a8c…5bd2c9`.
