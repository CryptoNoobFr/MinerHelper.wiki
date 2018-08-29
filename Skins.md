# Le système de skin de MinerHelper

Depuis la version 1.6.0b il est possible de "customiser" un peu MinerHelper via un système de skin relativement simple, ce dernier ce compose d'un simple fichier texte, et éventuellement une image.

Voici à quoi ressemble le fichier de skin par défaut de MinerHelper:

```
BACKCOLOR=#F5F5F5
BACKIMG=
LABELBACK=#f5f5f5
LABELTEXT=#000000
FIELDBACK=#ffffff
FIELDTEXT=#000000
SEPARATOR=#000000
GENERALTEXT=#000000
LINKBACK=transparent
LINKTEXT=#0000ff
```

Pour créer un skin il faut aller dans le répertoire skins/ de MinerHelper, créer un nouveau dossier du nom du futur skin, par exemple "monskin", dans ce nouveau dossier créer un fichier du nom du futur skin donc ici pour l'exemple ça sera "monskin.txt" et dans ce fichier y mettre les mêmes informations que l'on trouve dans le skin par défaut.

Une fois que cela est fait on vas pouvoir passé à la modification du skin afin que ce soit un nouveau skin et pas un copier/coller du skin de base.

NOTE: Les couleurs sont à exprimées en hexadécimale.
```
BACKCOLOR - Défini la couleur de fond des principaux onglets
BACKIMG - Permet d'indiquer une image de fond à utiliser
LABELBACK -Il s'agit de la couleur de fond des textes
LABELTEXT - Il s'agit de la couleur d'écriture des textes
FIELDBACK - C'est la couleur de fond des champs de saisie
FIELDTEXT - C'est la couleur d'écriture des champs de saisie
SEPARATOR - Permet de définir la couleur des lignes de séparation de l'onglet principal de MinerHelper
GENERALTEXT - Défini la couleur général d'écriture
LINKBACK - C'est la couleur de fond des liens
LINKTEXT - C'est la couleur d'écriture des liens
```

NOTE: Comme vous avez pu le voir dans le fichier defaul.txt (fichier du skin de base de MinerHelper) certaines couleurs ne sont pas des couleurs hexadécimale, mais il est indiqué "transparent", il s'agit de l'unique exception qui permet de rendre certain fond transparent au lieu de leur appliqué une couleur.

NOTE Bis: La couleur transparente ne peut pas s'appliquer au champs de saisie.

NOTE concernant l'image de fond: Celle-ci peut être une image bmp,jpg ou png, mais doit ABSOLUMENT se trouver dans le répertoire du skin qui l'utilise.


Pour obtenir une couleur hexadécimale vous pouvez utiliser ce lien: [Google Color Picker](https://www.google.com/search?source=hp&ei=VuuGW-b4JYWRlwTP3bu4Cg&q=html+color+picker&oq=html+color+picker&gs_l=psy-ab.3..0i203k1l2j0l2j0i203k1l6.3133.5543.0.5672.18.14.0.3.3.0.81.818.14.14.0....0...1c.1.64.psy-ab..1.17.828.0..35i39k1j0i131k1j0i10k1.0.XwSTh1tcquM)