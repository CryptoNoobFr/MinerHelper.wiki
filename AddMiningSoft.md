**ATTENTION !** Depuis la nouvelle intégration des softs de mining apparu en version 2.1.0b certains nouveaux soft de mining que vous tenterez d'ajouter peuvent ne pas s'intégrer correctement dans MinerHelper, si tel était le cas n'hésitez pas à passé sur le discord pour le signalé en indiquant le nom du soft de mining sa version et le lien de téléchargement !
<hr>

Ajouter un nouveau soft de mining à MinerHelper:

1 - Dans le répertoire miners/ créer un nouveau répertoire du nom du miner (ou du nom que vous souhaitez) du soft que vous souhaitez ajouter

2 - Dans le répertoie que vous venez de créer installez y le soft de mining

3 - Créer un fichier .ini qui aura le même nom que l'exécutable du soft de mining

Le fichier ini doit avoir la forme suivante:

[URL]<br>
liens de téléchargement du soft de mining

[EXE]<br>
nom de l'exécutable (sans le .exe)

[NAME]<br>
nom du soft de mining (qui doit être le même que celui du répertoire)

[GPU]<br>
ici vous avez le choix entre: NVIDIA AMD ou BOTH<br>
le BOTH c'est pour les soft compatible AMD et NVIDIA

[ALGO]<br>
à la suite mettez les algorithm de minage que le soft de mining permet d'utiliser, le cas échéant laissez vide

[ALGOBOX]<br>
si le soft laisse le choix des algo mettez true sinon false

[DIFFBOX]<br>
si il y a la possibilité d'indiquer une difficulté de minage (le cas pour la majorité des soft, mais pas tous) mettez à true sinon à false

[ADDPARAMS]<br>
si le soft de mining peu prendre d'avantage de param que ceux que vous définirez plus bas mettez à true sinon false

[LAUNCH]<br>
Ici c'est la partie la plus délicate, il s'agit des paramètres de lancement du soft de mining, mais afin de l'utilisé avec MinerHelper

il vas faloir utilisé des variables.

Voici la liste des variables possible:

%POOL% - Indique l'adresse du pool avec le port<br>
%POOL_ADDR% - Indique l'adresse du pool sans le port<br>
%POOL_PORT% - Indique le port du pool<br>
%WALLET% - c'est le wallet de l'utilisateur<br>
%WORKER% - le nom du worker<br>
%MAIL% - indique le mail de l'utilisateur (le cas échéant MinerHelper ignorera cette variable)<br>
%PASS% - le mot de passe défini par le user (le cas échéant MinerHelper remplacera par x)<br>
%DIFF% - correspond à la difficulté de minage défini par l'utilisateur (dans le cas où l'utilisateur n'a pas défini de difficulté,le paramètre ",d=%DIFF%" sera ignoré par MinerHelper)<br>
%MAX_GPU_TEM% - correspond à la température maximum défini par l'utilisateur où le cas échéant celle défini par défaut par MinerHelper<br>
%PARAMS% - correspond au paramètres additionels que l'utilisateur peut indiquer le cas échéant MinerHelper ignorera la variable<br>


En exemple de fichier ini voici celui de EWBF's miner:

[URL]<br>
https://github.com/nanopool/ewbf-miner/releases/download/v0.3.4b/Zec.miner.0.3.4b.zip

[EXE]<br>
miner

[NAME]<br>
ewbf

[GPU]<br>
NVIDIA

//[ALGO]<br>

[ALGOBOX]<br>
false

[DIFFBOX]<br>
true

[ADDPARAMS]<br>
true

[LAUNCH]<br>
--fee 0.0 --server %POOL% --user %WALLET%.%WORKER%.%MAIL% --pass %PASS%,d=%DIFF%  --tempunits C --templimit %MAX_GPU_TEMP% %PARAMS%