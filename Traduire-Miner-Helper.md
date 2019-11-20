# **CETTE DOCUMENTATION N'EST (pour le moment) PLUS A JOUR !**

Voici la procédure pour créer une traduction pour Miner Helper
--

Miner Helper utilise le format XML pour ses fichiers de traductions et il est donc très simple de créer une traduction.

Pour cela allez dans le dossier lang/ de Miner Helper et copier le fichier fr.xml puis renommer le selon la langue dans laquelle vous souhaitez le traduire (ex: en.xml pour l'anglais (ENglish))

Une fois que c'est fait ouvrez votre fichier XML.

Au début du fichier vous allez voir:

```
<LANG_NAME>Français</LANG_NAME>
```

Changer par le nom de la langue dans laquelle vous souhaite traduire Miner Helper, par exemple English

```
<LANG_NAME>English</LANG_NAME>
```

Ensuite pour le reste il suffit de changer les textes en Français par les textes traduits dans la langue dans laquelle vous souhaitez traduire Miner Helper.

Petit exemple:

Version FR:

```
	<CONFIG_TITLE>Configuration de MinerHelper</CONFIG_TITLE>
	<GPU_CHOICE>Veuillez indiquer le type de carte graphique:</GPU_CHOICE>
	<BTN_VALIDATE>Valider</BTN_VALIDATE>
```

Version anglaise:

```
	<CONFIG_TITLE>Configuration of MinerHelper</CONFIG_TITLE>
	<GPU_CHOICE>Please indicate the type of graphics card:</GPU_CHOICE>
	<BTN_VALIDATE>Validate</BTN_VALIDATE>
```

Le principal étant de ne jamais modifier les balises, c'est à dire les textes entre < et > ou entre </ et >

<br/>

**NOTE:** 

Certaines phrases peuvent contenir parfois des caractères du type {0} ou {1} etc.. il s'agit de variable qui seront remplacé par des valeur par Miner Helper, il faut donc absolument les garder dans vos phrases traduite

Par exemple ici:

```
<PREPARE_MINER>Préparation pour {0}...</PREPARE_MINER>
```

A l'affichage sur Miner Helper donnera par exemple "Préparation pour claymore"


D'autre phrase peuvent contenir les caractères "\n" il sera interprété comme un saut à la ligne par Miner Helper, cela évite d'avoir des phrases trop longue sur la même ligne, comme par exemple des les boîtes de dialogue.

Ex:

```
<UPDATE_CLOSE_ALERT>Cela entrainera l'arrêt du téléchargements des soft de mining\nEtes vous sur de vouloir arrêter ?</UPDATE_CLOSE_ALERT>
```
