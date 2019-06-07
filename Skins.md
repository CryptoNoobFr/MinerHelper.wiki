# Le système de skin de MinerHelper

Depuis la version 1.6.0b il est possible de "customiser" un peu MinerHelper via un système de skin relativement simple, ce dernier ce compose d'un simple fichier texte, et éventuellement une image.

Voici à quoi ressemble le fichier de skin par défaut de MinerHelper:

```
BACKCOLOR=#292c33
LABELBACK=#292c33
LABELTEXT=#3b788a
FIELDBACK=#ffffff
FIELDTEXT=#000000
MINERBACK=#000000
MINERTEXT=#FFFFFF
TITLECOLOR=#FFFFFF
HELPCOLOR=#3b788a
LINKCOLOR=#00FF00
MININGCONF_IMG=mining_config.png
POOLLIST_IMG=pool2.png
MINER_IMG=miner_output.png
MHCONF_IMG=mh_config.png
CLOSE_IMG=close.png
CONF_BASE=mh_config.png
CONF_RC=rc.png
CONF_SCPT=scripts.png
CONF_PLUG=plugins.png
CONF_ADV=advanced.png
CONF_BENCH=benchmark.png
```

Pour créer un skin il faut aller dans le répertoire skins/ de MinerHelper, créer un nouveau dossier du nom du futur skin, par exemple "monskin", dans ce nouveau dossier créer un fichier du nom du futur skin donc ici pour l'exemple ça sera "monskin.txt" et dans ce fichier y mettre les mêmes informations que l'on trouve dans le skin par défaut.

Une fois que cela est fait on vas pouvoir passé à la modification du skin afin que ce soit un nouveau skin et pas un copier/coller du skin de base.

NOTE: Les couleurs sont à exprimées en hexadécimale.
```
BACKCOLOR - Défini la couleur de fond des principaux onglets
LABELBACK -Il s'agit de la couleur de fond des textes
LABELTEXT - Il s'agit de la couleur d'écriture des textes
FIELDBACK - C'est la couleur de fond des champs de saisie
FIELDTEXT - C'est la couleur d'écriture des champs de saisie
MINERBACK - C'est la couleur de fond de là où sont affiché les infos lors du minage
MINERTEXT - C'est la couleur d'écriture pour les infos de minage
TITLECOLOR - La couleur d'écriture du nom de l'application
HELPCOLOR - C'est la couleur d'écriture du texte d'aide
LINKCOLOR - Correspond à la couleur des liens

MININGCONF_IMG - Il s'agit de l'image de menu permettant d'accéder à la configuration de minage
POOLLIST_IMG - Image d'accès à la liste des pools
MINER_IMG - Image d'accès à la sortie des soft de mining
MHCONF_IMG - Image du menu pour accéder à la configuration de Miner Helper
CLOSE_IMG - Image sur laquelle on click pour quitter Miner Helper

Image affichées sur la page de configuration (en haut à droite du menu)

CONF_BASE   - Image pour la configuration de base de Miner Helper
CONF_RC      - Image pour configurer le contrôle à distance 
CONF_SCPT     - Image pour la configuration des scripts
CONF_PLUG     - Image pour la configuration des plugins
CONF_ADV      - Image pour la configuration avancée de Miner Helper
CONF_BENCH    - Image pour aller sur la page des benchmark
```

NOTE: En plus des couleurs hexadécimal il est aussi possible d'utilisé le mot "transparent", afin qu'il n'y ait pas de couleur de fond mais à la place gérer une transparence.

NOTE Bis: La couleur transparente ne peut pas s'appliquer au champs de saisie.

NOTE concernant les images: Celles-ci peuvent être des image bmp, jpg ou png, mais doivent ABSOLUMENT se trouver dans le répertoire du skin qui l'utilise.


Pour obtenir une couleur hexadécimale vous pouvez utiliser ce lien: [Google Color Picker](https://www.google.com/search?source=hp&ei=VuuGW-b4JYWRlwTP3bu4Cg&q=html+color+picker&oq=html+color+picker&gs_l=psy-ab.3..0i203k1l2j0l2j0i203k1l6.3133.5543.0.5672.18.14.0.3.3.0.81.818.14.14.0....0...1c.1.64.psy-ab..1.17.828.0..35i39k1j0i131k1j0i10k1.0.XwSTh1tcquM)