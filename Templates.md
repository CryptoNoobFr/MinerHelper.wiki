Depuis la version 1.9.1b de MinerHelper un système de template a été ajout, ces templates vont vous permettre de personnaliser les pages html du contrôle à distance.

Bien que  ce soit de simple fichier html il y a quelques petites exceptions propre à MinerHelper, qui utilise un système de variables:

Toutes les chaînes de caractères étant dans les fichiers de langue (ex: fr.xml) peuvent être utilisé via $nom_du_tag_xml$, par exemple $REMOTE_TITLE$

En plus de cela les template utilise quelques autres variables propre au contrôle, celles-ci commence et termine par le symbole '%':

%CURRENT_MINING% Renvoie le wallet actuellement utilisé pour miner ou rien le cas échéant<br/>
%WALLETS_FORM_LIST% Génère une liste de type <select> avec tous vos wallets<br/>
%MINERS_FORM_LIST% Génère une liste de type <select> de tous les soft de mining installés<br/>
%ALGOS_FORM_LIST% Génère une liste de type <select> de tous les algos disponibles<br/>

%GPU0_TEMP% Renvoie la température du GPU0<br/>
%GPU1_TEMP% Renvoie la température du GPU1 ou rien si pas de GPU1<br/>
...<br/>
%GPU11_TEMP% Renvoie la température du GPU11 ou rien si pas de GPU11<br/>


Les fichiers de templates sont les suivants:

header.html Contient l'en-tête de tous les fichiers html du contrôle à distance, il doit contenir de &lt;html&gt; jusqu'à &lt;body&gt;<br/>
footer.html Contient le pied de page de tous les fichiers html du contrôle à distance, il doit contenir de &lt;/body&gt; à &lt;/html&gt;<br/>
index.html C'est la première page que vous voyez (après l'identification) qui vous permet de démarrer ou arrêter le minage<br/>
newwallet.html C'est la page qui vous permet de créer un nouveau wallet depuis le contrôle à distance<br/>
gputemp.html C'est la page qui vous indique la température de vos GPUs<br/>
auth.html C'est la page qui vous permet de vous identifier

<hr>

A partir de la version 1.9.5b de MinerHelper un système de screenshot automatique a été ajouté, pour l'utiliser il vous faudra d'abord activer l'option via l'onglet "configuration", une fois l'activation fait, vous pourrez créer une nouvelle page de template ou en modifier une, et y insérer le code suivante:

&lt;img src="/takescreenshot"/&gt;

Afin d'afficher la capture d'écran sur votre page, un simple rafraichissement de la page suffit à prendre une nouvelle capture d'écran.