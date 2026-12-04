******

### Historique Des Versions

******

# v1.0.2

###### 2026/12/05

* `Correctif` Problème où, l'apparence suivant AutoJs6 avec une langue ou un mode nuit du système différents de ceux d'AutoJs6, les écrans s'affichaient parfois un instant dans la langue et le mode nuit du système (par exemple un flash noir) à l'ouverture d'un écran du plugin ou au retour sur celui-ci, ou après un changement d'apparence dans les paramètres; après la confirmation d'un changement d'apparence dans les paramètres, la boîte de dialogue de choix se ferme désormais avant l'actualisation de l'écran au lieu de rester environ deux secondes par-dessus l'écran actualisé
* `Correctif` Lorsque l'apparence du plugin diffère de celle du système (par exemple un système clair et le plugin qui suit un AutoJs6 sombre), l'écran de démarrage d'un démarrage à froid s'affichait d'abord dans le mode du système, puis basculait vers l'apparence du plugin. Le plugin indique désormais son apparence au système, si bien que sur Android 12 et versions ultérieures, à partir du deuxième lancement après l'installation, l'écran de démarrage l'utilise d'emblée (sur Android 11 et versions antérieures, l'écran de démarrage suit toujours le système). Lorsque le mode nuit d'AutoJs6 est réglé pour suivre le système, l'écran de démarrage change aussi avec le système quand celui-ci passe du clair au sombre ou inversement, au lieu de garder le mode d'avant le changement
* `Amélioration` Les liens de la page Historique des versions s'affichent désormais comme du texte de lien qui s'ouvre dans le navigateur au toucher, au lieu de leur balisage brut
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v1.0.1

###### 2026/11/19

* `Amélioration` La page Historique des versions se développe et se réduit désormais par version: une version réduite affiche sa date et le nombre d'entrées par catégorie, une version développée ne nomme chaque catégorie qu'une fois; toutes les versions peuvent être développées ou réduites d'un coup, et la plus récente s'ouvre développée; la page a pour sous-titre le nom du plugin

# v1.0.0

###### 2026/11/08

* `Note` API de script: [Documentation AutoJs6 > Camera](https://supermonster003.github.io/AutoJs6-Documentation/#/camera)
* `Note` Le module camera dans les scripts nécessite AutoJs6 6.8.1 (version interne 6641) ou ultérieure; le viseur et la page des paramètres du plugin ne dépendent pas d'AutoJs6
* `Note` L'icône actuelle est une proposition et peut encore changer
* `Fonctionnalité` Squelette du plugin: protocole d'activation Wake et service d'identité du centre des plugins
* `Fonctionnalité` Service de capacité caméra: une seule session peut utiliser la caméra à la fois et une caméra occupée indique son détenteur; une notification de premier plan s'affiche tant que la caméra est utilisée, et quand AutoJs6 se ferme la caméra est libérée aussitôt et la notification disparaît
* `Fonctionnalité` Quand AutoJs6 est en arrière-plan ou que le téléphone reste sur l'écran de verrouillage (Android 11 ou ultérieur), le système n'autorise pas l'usage de la caméra: ouvrir la caméra à ce moment signale CAMERA_DISABLED (selon le système, l'ouverture échoue aussitôt, ou la session le signale d'abord puis se ferme), et une nouvelle ouverture une fois AutoJs6 revenu au premier plan fonctionne normalement; une session ouverte au premier plan continue de fournir des images après le passage d'AutoJs6 en arrière-plan ou l'extinction de l'écran
* `Fonctionnalité` Images en direct: les images RGBA parviennent à AutoJs6 à tour de rôle par 3 blocs de mémoire partagée (Android 8.1 ou ultérieur) ou 3 fichiers temporaires (Android 7.0 - 8.0), avec la résolution et la fréquence choisies; les images sont redressées selon l'orientation de l'écran dès la conversion de format, AutoJs6 n'a plus qu'à les mettre en miroir si demandé et chaque image prend moins de temps; les images qui ne peuvent pas être traitées à temps sont sautées et comptées
* `Fonctionnalité` Prise de photos: le JPEG parvient à AutoJs6 sous forme de fichier en lecture seule avec ses dimensions, l'orientation EXIF, le nombre d'octets et l'indication miroir; la qualité, la résolution et le mode flash sont réglables; une photo en miroir ne voit que son orientation EXIF réécrite, sans réencodage; lorsqu'une caméra n'écrit pas l'orientation de la photo (par exemple l'émulateur Android 7.0), le plugin écrit l'orientation de 90 / 270 degrés pour que la photo s'affiche dans le sens où le téléphone était tenu (un oubli de 180 degrés ne peut pas être détecté)
* `Fonctionnalité` Aperçu: l'image s'affiche sur une surface fournie par AutoJs6 et suit la rotation de l'écran; l'aperçu de l'objectif avant est en miroir par défaut, pas les images ni les photos; quand la surface qui affiche l'aperçu disparaît, l'aperçu s'arrête de lui-même et les images comme les photos continuent
* `Fonctionnalité` Réglages: lampe torche, mode flash, zoom (rapport ou linéaire), correction d'exposition, mise au point et mesure par toucher; ce que l'appareil ne prend pas en charge (comme le flash de l'objectif avant) renvoie UNSUPPORTED
* `Fonctionnalité` Autorisation caméra: ouvrir la caméra sans elle renvoie PERMISSION_DENIED et l'autorisation peut être demandée; sur Android 13 ou ultérieur, l'autorisation des notifications est aussi demandée, pour la notification de caméra en cours d'utilisation
* `Fonctionnalité` Viseur: ouvert depuis le lanceur, il permet de changer d'objectif, d'allumer la lampe, de zoomer avec le curseur ou en pinçant et de toucher pour faire la mise au point; une photo prise ici montre seulement l'image et sa résolution et n'est pas enregistrée; l'image de l'objectif avant est en miroir à l'écran, la photo ne l'est pas
* `Fonctionnalité` camera.capture({ ui: true }) dans un script ouvre le même viseur: la photo est remise directement au script, et l'annulation renvoie null; si le viseur ne peut pas s'ouvrir parce qu'AutoJs6 est en arrière-plan, l'appel renvoie UI_REQUIRES_FOREGROUND au bout de 10 secondes au lieu d'attendre indéfiniment
* `Fonctionnalité` Quand un script utilise la caméra, le viseur indique lequel et peut l'arrêter pour reprendre la caméra
* `Fonctionnalité` Paramètres (en haut à droite du viseur): apparence (langue, mode nuit, couleur du thème, icône du lanceur), autorisations caméra et notifications, caméra par défaut, taille et fréquence d'analyse par défaut, notification du service de premier plan, diagnostic (version de CameraX, capacités de chaque objectif, qui utilise la caméra) et historique des versions
* `Fonctionnalité` Quand un script ne précise ni caméra, ni résolution, ni fréquence d'images, les valeurs par défaut des paramètres s'appliquent (au départ la caméra arrière, 640x480 et la fréquence propre à l'appareil); une valeur fixée par le script l'emporte toujours
* `Fonctionnalité` Recherche de mises à jour: voir depuis les paramètres une version plus récente publiée dans l'index officiel des plugins et ses notes, et ignorer une version au besoin; une recherche automatique a lieu à l'ouverture des paramètres (au plus une fois toutes les 12 heures, désactivable); l'autorisation réseau ne sert qu'à cette recherche, et le plugin n'envoie jamais les images de la caméra ni les photos
* `Fonctionnalité` Un paquet par ABI (arm64-v8a, armeabi-v7a, x86_64, x86) et un paquet universal pour tous les appareils; les bibliothèques natives fournies avec CameraX et Compose sont alignées sur des pages mémoire de 16 KB
* `Fonctionnalité` README, instructions du centre des plugins et journaux des modifications en 10 langues, générés à partir de sources JSON
* `Dépendance` Ajout de Jetpack CameraX 1.6.2 (ouvre la caméra, prend les photos, fournit les images et le viseur)
* `Dépendance` Ajout de Jetpack Compose BOM 2026.09.00 (écrans du plugin)
* `Dépendance` Ajout de AndroidX Activity Compose 1.12.2
* `Dépendance` Ajout de AndroidX Core KTX 1.16.0
* `Dépendance` Ajout de AndroidX ExifInterface 1.4.2 (écrit l'orientation EXIF des photos)
* `Dépendance` Ajout de Material Color Utilities (MaterialKolor) 4.1.1 (couleur du thème des écrans du plugin)
