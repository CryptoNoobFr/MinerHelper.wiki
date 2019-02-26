Avec la version 3.4.0b est apparu la possibilité de modifier les format des logs ainsi que les format de fichiers de logs de mining. Ces format utilise simplement les caractères que vous souhaitez, ainsi que la possibilité d'y ajouter quelques variables.

Par exemple le format de log par défaut est le suivant: [%DATE%_%TIME%] %LOG%

%DATE% - La date du jour
%TIME% - L'heure au moment de l'écriture de la ligne de log
%LOG% - La ligne de log elle même

Quand au format de fichier de log par défaut c'est le suivant: %DATE%_%MINER%_%ALGO%.txt

%MINER% - Le nom du soft de mining utilisé
%ALGO% - L'algorithme utilisé

Il existe aussi d'autre variable que vous pouvez utiliser tout aussi bien pour le format des logs que le format des fichiers de logs, voici la liste complètes des variables et de leurs correspondance:


%DAY% - Le jour

%MONTH% - Le mois

%YEAR% - L'année

%DATE% - La date (jour,mois et année)

%HOUR% - L'heure

%MINUTE% - Minutes actuelles (vis à vis de l'heure)

%SECOND% - Les scondes

%TIME% - L'heure (heure, minute et seconde)

%MINER% - Le nom du soft de mining

%ALGO% - L'algorithme miner

%LOG% - La ligne de log