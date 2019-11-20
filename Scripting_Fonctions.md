# **CETTE DOCUMENTATION N'EST PLUS A JOUR**

**Sur cette page vous trouverez la liste complète des fonctions** _(Listée sur la version 2.4.6b)_
<br/>

```
OnLoad()			- Fonction appelée lors du chargement du script [doit obligatoirement être présente]
OnLoop()			- Fonction appelée toutes les X minutes (toutes les 10min par défaut) [doit obligatoirement être présente]


getVersion()		- Renvoie la version de Miner Helper

getLoopInterval()	- Renvoie l'interval auquel OnLoop() est appelée
getTimeStamp()		- Renvoie le timestamp actuel

getDay()			- Renvoie le jour actuel (Ex: pour le 11 janvier renverra: 11)
getMonth()			- Renvoie le mois actuel (Ex: 1 pour janvier)
getYear()			- Renvoie l'année actuel

getHour()			- Renvoie l'heure actuelle
getMinute()			- Renvoie les minutes actuelles
getSecond()			- Renvoie les secondes actuelles

getIdleTime()		- Renvoie le temps (en secondes) d'inactivité de l'utilisateur

getGPUType()		- Renvoie le type de GPU (AMD,NVIDIA ou BOTH) utiliser par l'utilisateur

getLang()			- Renvoie quelle langue est configurer pour MinerHelper
getLangStr()		- Permet de récupérer une traduction dans un fichier de langue accompagnant le script, prend en paramètre le nom du fichier de langue (ex: fr) et le tag
formatString()		- Permet de formaté une chaîne de caractères contenant des variables [utile pour getLangStr()]

download()			- Permet de télécharger un fichier, prend en paramètre l'adresse de téléchargement [nécessite que l'option ait été activée dans les options de MinerHelper]
unzip()				- Permet d'extraire un fichier zip, prend en paramètre l'emplacement du fichier zip [nécessite que l'option ait été activée dans les options de MinerHelper]


OnWalletBoxClick()		- Appelée lors du click sur le champs de saisie de l'adresse de wallet
OnPoolBoxClick()		- Appelée lors du click sur le champs de saisie de l'adresse de pool
OnProtoBoxClick()		- Appelée lors du click sur la liste de sélection du protocole de pool
OnPortBoxClick()		- Appelée lors du click sur le champs de saisie du port du pool
OnPassBoxClick()		- Appelée lors du click sur le champs de saisie du mot de passe
OnAlgoBoxClick()		- Appelée lors du click sur la liste de sélection d'algorithme
OnMinerBoxClick()		- Appelée lors du click sur la liste de sélection de miners
OnDiffBoxClick()		- Appelée lors du click sur le champs de saisie de difficulté
OnParamBoxClick()		- Appelée lors du click sur le champs de saisie des paramètres additionnels
OnIntensityBoxClick()	- Appelée lors du click sur la sélection de l'intensité



setWalletBox()			- Permet de définir l'adresse de wallet dans le champs de saisie correspondant
setProtoBox()			- Permet de définir le protocole dans le champs de saisie
setPoolBox()			- Permet de définir l'adresse du server de pool dans le champs de saisie
setPortBox()			- Permet de définir le port du server de pool dans le champs saisie
setPassBox()			- Permet de définir le mot de passe dans le champs de saisie
setAlgoBox()			- Permet de définir le choix de l'algo dans la liste de sélection
setMinerBox()			- Permet de définir le choix du miner dans la liste de sélection
setMailBox()			- Permet de définir l'adresse mail dans le champs de saisie (onglet configuration)
setWorkerBox()			- Permet de définir le nom du worker dans le champs de saisie (onglet configuration)
setLoginBox()			- Permet de définir le login dans le champs de saisie (onglet configuration)

switchTab()				- Permet de changer d'onglet sur Miner Helper, prend en paramètre le numéro de l'onglet (ex: switchTab(0) pour l'onglet de gestion de de wallets)

OnMinerStarted()	- Fonction appelée lorsqu'un minage commence
OnMinerStoped()		- Fonction appelée lorsqu'un minage s'arrête


getMinersForAlgo()	- Renvoie un tableau des soft de mining gérant l'algorithem donner en paramètres [les soft sont uniquement ceux qui sont compatible avec le type de GPU configurer par l'utilisateur]
getPoolListbyAlgo() - Renvoie une liste de pool sous le format pool:port pour l'algo donné en paramètre

createWallet()		- Permet de créer un nouveau wallet prend les argumens suivant: nom de wallet, addresse du wallet, protocole de pool, port du pool, mot de passe du pool, miner, algo, itensité, difficulté, et en dernier un tableau contenant les paramètres additionnels
					Renvoie True si la création du wallet réussi et False le cas échéant

getWalletList()		- Renvoie la liste des wallets de l'utilisateur
startWallet()		- Permet de démarrer un mining, prend en paramètre le nom du wallet à utiliser
startMining()		- Permet de démarrer un mining en prenant en paramètre: adresse de wallet, protocole de pool, adresse + port de pool, miner, algo
stopMining()		- Arrête le mining en cours (si un mining est en cours)
isMining()			- Renvoie True si un minage est en cours ou False dans le cas contraire



getCoinDiff()		- Permet d'obtenir la difficulté d'un coin, prend une adresse de pool et un coin en paramètre [Nécessite un pool compatible (yiimp avec explorateurs de blocks), ex: onepool.fr]
getCoinValue()		- Permet de récupérer la valeur d'un coin en dollars, prend en paramètre le nom du coin (ex: bitcoin) et renvoie la valeur en dollar du coin ou -1 le cas échéant
addCoinToSwitch()	- Permet d'ajouter un coin à une liste de switch, prend en paramètre le nom abrégé du coin et le nom du wallet à utiliser pour ce coin
OnSwitch()			- Fonction appelée lors du click sur un des boutons du siwtch rapide, reçois en paramètres le nom du wallet utilisé
autoSwitch()		- Cette fonction vas vérifier les difficulté des coins ajouté avec la fonction addCoinToSwitch() et démarrer le mining du coin avec la difficulté la moins élevée, prend en paramètre une adresse de pool compatible [voir getCoinDiff()]


pop()				- Permet d'afficher un message à l'écran, prend en paramètre le message à afficher
popYesNo()			- Permet d'afficher un message à l'écran avec un bouton "Yes" et un bouton "No", prend en paramètre le message, renvoie true pour "yes" et false pour "no"
popAsk()			- Permet d'afficher un message à l'écran et demande une info à l'utilisateur, prend en paramètre le message, renvoie l'info renseigner par l'utilisateur (string)
```