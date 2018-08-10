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

- getLoopInterval()
> La fonction getLoopInterval() renvoie le nombre de minutes entre chaque appel des fonctions OnLoop() des scripts

## Notes concernant les pool ##

Avec les fonction de script de MinerHelper seuls les pool compatibles peuvent être utilisés, pour le moment il s'agit uniquement de pool basés sur Yiimp et disposant d'un explorateurs de blocks.


## Base de script pour MinerHelper ##

Un script pour MinerHelper doit absolument comporter les 2 fonctions suivants:
- OnLoad()
> La fonction OnLoad() sera appelée lors du chargement du script

- OnLoop()
> La fonction OnLoop() sera appelée toutes les X minutes (10 minutes par défaut)

Un script pour MinerHelper ressemblera de base à cela:

```lua
function OnLoad()

end

function OnLoop()

end
```

## Exemple de script ##

Le script ci-dessous permet d'alterner le minage entre plusieurs coins toutes les heures:


```lua


--
-- Script qui switch de coin toutes les heures
--

-- Déclaration d'un tableau qui contiendras les divers informations
coinsList = {}

-- Ici on déclare une variable qui vas nous permettre de savoir
-- sur quel coin on est actuellement
-- Je met la valeur à -1 pour indiqué a du code que l'on verra plus bas
-- que la variable n'a pas encore été utilisée
currentCoin = -1

-- Ici je déclare une variable qui me permettra plus bas d'indiqué
-- Le nombre de coin que j'ai ajouté
totalCoins = 0

-- Fonction appelée au chargement du script:
function OnLoad()
	
	-- Iici j'ajoute un premier coin
	-- Les noms doivent être ceux des wallets correspondant
	coinsList[0] = "SCRIV"
	
	-- Puis un second
	coinsList[1] = "NSHC"
	
	-- Ici j'indique que j'ai 2 coins de stockés
	totalCoins = 2

	-- débuter le minage du premier coin:
	currentCoin = 0
	startMining(coinsList[currentCoin])
end

-- ici je déclare une variable qui vas me permettre de vérifier le temps écoulé
currentMinute = 0

-- Fonction appelée toutes les X minutes (10 minutes par défaut)
function OnLoop()

	currentMinute = currentMinute + 10
	
	if currentMinute == 60 then
		-- Ici si currentMinute vaut 60 c'est qu'une heure viens de s'écouler depuis le dernier décompte
		-- ou le cas échéant depuis le chargement du script
		
		-- On commence donc à ré-initialisé ce compteur pour le prochain cout:
		currentMinute = 0
		
		-- Maintenant on vas écrire le code qui vas nous permettre de changer de coin
		
		-- On ajoute 1 à currentCoin pour aller au coin suivant
		currentCoin = currentCoin + 1
		
		-- Ici on vérifie que le currentCoin ne soit pas en dehors des limites
		-- afin de ne pas utilisé un numéro de notre tableau qui n'existerais pas
		-- C'est à dire ne pas utilisé le coin numéro 3 alors qu'on a que 2 coin par exemple
		if currentCoin > totalCoins then
			-- Si je dépasse le nombre total de coins alors je ré-initialise à 0 soit au premier coin
			currentCoin = 0
		end
		
		-- Maintenant je lance donc le mining sur le coin sélectionner:
		startMining(coinsList[currentCoin])
	end
end



```