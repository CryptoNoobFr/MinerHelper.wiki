## Scripting LUA avec MinerHelper

Depuis la version 1.5.0b la possibilité de créer des scripts en langage LUA a été ajouter à MinerHelper, cela dans le but de permettre aux utilisateurs les pus avancés d'automatisés certaines actions et d'utilisé MinerHelper à sons maximum.

Pour en savoir plus sur le langage LUA rendez vous sur le site officiel de ce dernier ici: http://www.lua.org/


**Les fonctions LUA de MinerHelper:**
--

- getCoinDiff()
> getCoinDiff() permet de récupérer la difficulté d'un coin et prend 2 paramètres qui sont:
> - L'adresse d'un pool compatible
> - Le nom (abrégé) du coin
>
> Exemple: getCoinDiff("onepool.fr","SCRIV")

- pop()
> La fonction pop() permet d'afficher un message popup sur MinerHelper et donc en paramètre le message à afficher.
>
> Exemple: pop("Bonjour !")

- startMining()
> La fonction startMining() vous permet de lancer le mining d'un coin et prend en paramètre le nom du wallet que vous souhaitez utilisé
>
> Exemple: startMining("SCRIV")
>
> Note: Il faut que le wallet existe sinon il ne se passera rien.

- addCoinToSwitch()
> La fonction addCoinToSwitch() permet d'ajouter un coin à une liste de coin qui sera utilisé par la fonction autoSwitch(), la fonction addCoinToSwitch() prend 2 paramètres qui sont:
>
> - Le nom (abrégé) du coin
> - Le wallet a utilisé lors du mining sur ce coin

- autoSwitch()
> La fonction autoSwitch() vas vérifier la difficulté de tous les coins ajouté à la liste via la fonction addCoinToSwitch() et lancer le mining sur le coin qui possède la difficulté la plus basse. La fonction prend en paramètre une adresse de pool sur lequel allé récupérer la difficulté des coin
>
> Exemple: autoSwitch("onepool.fr")


- getTimeStamp()
> La fonction getTimeStamp() permet tout simplement de connaître le timestamp actuel.


## Notes concernant les pool ##

Avec les fonction de script de MinerHelper seuls les pool compatibles peuvent être utilisés, pour le moment il s'agit uniquement de pool basés sur Yiimp et disposant d'un explorateurs de blocks.


## Base de script pour MinerHelper ##

Un script pour MinerHelper doit absolument comporter les 2 fonctions suivants:
- OnLoad()
> La fonction OnLoad() sera appelée lors du chargement du script

- OnLoop()
> La fonction OnLoop() sera appelée toutes les X minutes (10 minutes par défaut)

Un script pour MinerHelper ressemblera de base à cela:


`function OnLoad()`

`end`

`function OnLoop()`

`end`



