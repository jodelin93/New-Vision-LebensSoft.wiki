# Guide du développeur

Guide du Développeur
Comme toute équipe qui développe du logiciel doit nécessairement maintenir ou faire évoluer le logiciel nous trouvons qu’il est impératif que nous produisions un document qui servira de guide pour les éventuelles équipes ou développeurs qui vont interagir avec le code source de l’application. A l’aide de ce document les développeurs qui auront à faire la maintenance vont pouvoir être capable de faire cette maintenance le plus vite possible et le plus efficacement possible.
# Environnement de Programmation intégré(IDE) 
Comme Environnement de Programmation intégré nous utilisons Visual Studio Code qui est un éditeur de code source développé par Microsoft pour Windows, Linux et MacOs. Il inclut la prise en charge du débogage, du contrôle Git intégré, de la mise en évidence de la syntaxe, de l'achèvement de code intelligent, des extraits et du refactoring de code. Il est également personnalisable, de sorte que les utilisateurs peuvent modifier le thème de l'éditeur, les raccourcis clavier et les préférences. C'est gratuit et open-source, bien que le téléchargement officiel soit sous licence exclusive. 
Visual Studio Code est basé sur Electron, une infrastructure utilisée pour déployer des applications Node.js pour le bureau exécuté sur le moteur de mise en page Blink. Dans l'enquête Stack Overflow 2018 Developer, Visual Studio Code a été classé outil d'environnement de développement le plus populaire, avec 34,9% des 75 398 répondants déclarant l'utiliser
Pour télécharger Visual Studio Code vous pouvez cliquer sur le lien suivant 
https://code.visualstudio.com/download
Pour avoir accès a la documentation de l’outils, nous utilisons ce lien
https://code.visualstudio.com/docs
# Liste des Plugins utilisé dans l’application
JQUERY, version 3.3.1, jQuery est une bibliothèque JavaScript libre et multiplateforme créée pour faciliter l'écriture de scripts côté client dans le code HTML des pages web2
La bibliothèque contient notamment les fonctionnalités suivantes :
parcours et modification du DOM (y compris le support des sélecteurs CSS 1 à 3 et un support basique de XPath) ;
•	Événements ;
•	Effets visuels et animations ;
•	Ajax ;
•	Plugins ;
•	Utilitaires (version du navigateur web…).
Lien vers la documentation https://api.jquery.com/
Lien vers son téléchargement https://jquery.com/download/
 

JQUERY UI, version 1.12.1 jQuery UI est une collection de widgets graphiques, d'effets visuels animés et de thèmes implémentés avec jQuery (une bibliothèque JavaScript), Cascading Style Sheets et HTML.  Selon le service d'analyse JavaScript, Libscore, jQuery UI est utilisé sur plus de 197 000 des 1 million de sites Web les plus populaires, ce qui en fait la deuxième bibliothèque JavaScript la plus populaire. Lien vers la documention https://api.jqueryui.com/
Lien vers son téléchargement https://jqueryui.com/download/

Bootstrap, version 4.1.1, Créez des projets réactifs et mobiles sur le Web avec la bibliothèque de composants frontaux la plus populaire au monde.
Bootstrap est une boîte à outils open source pour le développement avec HTML, CSS et JS. Protégez rapidement vos idées ou créez votre application entière avec nos variables et mixins Sass, un système de grille réactif, de nombreux composants prédéfinis et des plugins puissants construits sur jQuery

Lien vers sa documentation https://getbootstrap.com/docs/4.1/getting-started/introduction/
Lien vers son téléchargement https://github.com/twbs/bootstrap/archive/v4.1.1.zip
  
Raphael, version 2.2.7 Raphaël est une bibliothèque JavaScript multi-navigateurs qui dessine des graphiques vectoriels pour les sites Web. Il utilisera SVG pour la plupart des navigateurs, mais utilisera VML pour les anciennes versions d'Internet Explorer. Raphaël prend actuellement en charge Chrome 5.0+ Firefox 3.0+, Safari 3.0+, Opera 9.5+ et Internet Explorer 6.0+. Selon le service d'analyse JavaScript, 
Lien vers sa documentation https://dmitrybaranovskiy.github.io/raphael/reference.html
Lien vers son téléchargement   https://raw.githubusercontent.com/DmitryBaranovskiy/raphael/master/raphael.min.js
 
Chart.js, version 1.1.1 est une bibliothèque javascript utilisé pour représenter des données sur des schémas graphique, ce qui permettra aux responsables d’avoir une idée rapide afin qu’ils puissent prendre des décisions  
Lien vers la documentation et téléchargement  http://www.chartjs.org/docs/latest/

Fastclick.js version 1.0.6 est une bibliothèque JavaScript avec un Polyfill pour supprimer les retards de clic sur les navigateurs avec des interfaces utilisateur tactiles 
Liens vers documentation et téléchargement https://github.com/ftlabs/fastclick

Apache, version 2.4.4.3.3 Le serveur HTTP ou daemon HTTP c’est le logiciel prenant en charge les requêtes client-serveur du protocole HTTP.
Lien vers la documentation https://httpd.apache.org/docs/
Lien vers le téléchargement https://httpd.apache.org/download.cgi
 
PHP, Version 7.2.7 est un langage de programmation qu’on utilise principalement pour produire des pages Web dynamiques via un serveur HTTP3, mais pouvant également fonctionner comme n'importe quel langage interprété de façon locale.
Lien vers le téléchargement https://php.net/downloads
Lien vers la documentation https://php.net/docs.php

MYSQL, Version 8.0.11 est le système de gestion de bases de données relationnelles (SGBDR) qu’on utilise pour le fonctionnement de l’application
 Lien vers la documentation https://dev.mysql.com/doc/
Lien vers le téléchargement https://www.mysql.com/downloads/


Les exigences Matérielles et logicielles pour installer tous ces éléments sur votre appareil pour que le système fonctionne adéquatement :
Compatible OS: Windows, Linux, Mac Os.
Capacité d’espace minimum 1.5GB Hard Disk space.
Memory : 1GB RAM.

# Procédure pour obtenir une copie du code
Pour obtenir une copie du code de l’application, il vous suffit d’avoir une connexion internet
•	Utiliser un navigateur
•	Coller le lien suivant dans la barre d’url https://github.com/jodelin93/New-Vision-LebensSoft
•	Cliquez sur l’onglet code
•	Puis cliquer sur le bouton Clone or Download
•	Le fichier ZIP sera automatiquement téléchargé sur votre appareil 

# Environnement de déploiement

Déployer une application signifie appliquer un procédé permettant d'installer ou mettre à jour l’application sur un environnement donné. Dans cette section on va présenter notre processus de déploiement pour LBS, tout d’abord faisons les mises au point. Ce que nous entendons par la notion de déploiement logiciel, c'est à dire l'ensemble des activités permettant d'installer l’application sur une machine et ensuite de la faire évoluer dans le temps. L'exemple de déploiement se déroule dans Lebens Mission une institution de taille moyenne, son système informatique est constitué de dizaines de machines hétérogènes (PC, stations de travail, des Macs, des ordinateurs portables, des serveurs, etc..) réparties en plusieurs bureaux. L’institution travaille dans quatre secteur (Orphelinat, Micro-Crédit, Habitat, Parrainage) nous aurions pu disposer d’un serveur pour chaque branche. Mais pour l’instant Lebens Mission est constituée d'un ensemble de bureaux réunis autour d'un serveur principal.
Vu que LBS est une application WEB. La gestion de l'environnement logiciel de l'entreprise est réalisée de la manière suivante. Le serveur principal se charge de fournir l'ensemble de services pouvant être accédés à partir d’un appareil selon le droit d’accès. De cette façon l'entreprise s'assure que toutes les données sont cohérentes. L'un des intérêts de centraliser les données au niveau de l'entreprise, c'est de pouvoir le planifier. 
A la fin de chaque itération de développement, nous livrons le travail réalisé sur une instance de l’application en préproduction. Cette instance sert à la réalisation des tests de recette à partir de données fictives ou d’une copie des données de production. Lorsque les tests sont concluants, nous décidons ensemble de déployer le code depuis l’environnement de préproduction jusque sur l’environnement de production. L’environnement de production est l’environnement réellement utilisé par le client.
# Serveur de développement 
Notre application est développée par plusieurs développeurs, ainsi chaque fonctionnalité après développement sont envoyés sur un repository principale ainsi nous avons toutes les fonctionnalités dans un seul machine endroit. Il vous suffit d’avoir un compte sur GitHub, par la suite l’administrateur du projet va vous ajouter comme collaborateur au sein du projet.
# Serveur de test
Une fois les fonctionnalités sont développées, on les déploie sur un autre serveur déjà configuré, sur lequel on effectue les différents scenarios de test et aussi fusionner avec les fonctionnalités ont été développées dans les itérations précédentes. Ainsi le client va tester toutes les fonctionnalités comme s’il était sur son site de production avec des données réelles. 
# Serveur de production
Toutes les fonctionnalités sont testées et validées par le client, on les déploie sur le serveur de production chez le client qui lui-même est déjà configuré pour recevoir l’application.
# Les étapes du déploiement 
Configuration La première activité que l'on associe au déploiement concerne la configuration et l’application. L'activité est composée elle-même de sous activités. Son objectif est de mettre à disposition du client une application Opérationnelle. Pour cela, il faut d'abord configurer l'application, c'est à dire spécifier les fonctionnalités attendues et les contraintes à respecter.
Mise en Marche L'activité d'installation, comme son nom l'indique, a pour but de mettre en marche l’application sur le serveur du client puis il y a éventuellement une activité de configuration et enfin l'installation proprement dite


# Procédure pour déployer l’exécutable
Sur chacun de ces environnements de déploiement certains composant sont important d’être déjà installés et paramétrés sur le serveur.
Apache le serveur Web
MySQL le système de gestion de base de données
PHP notre interpréteur de script PHP
Les différents plugins qu’on a mentionné dans la partie, outils.
Puis à travers un compte FTP on peut facilement transférer le dossier contenant l’application sur le serveur voulu.

# Architecture de l’application
LBS a une architecture Client-Serveur, une application d’architecture client-serveur fonctionne ainsi Le dialogue entre les applications peut se résumer par :
Le client demande un service au serveur
Le serveur réalise ce service et renvoie le résultat au client
Un des principes fondamentaux est que le serveur réalise un traitement pour le client.
Les ressources sont centralisées.
• Un ou plusieurs serveurs sont dédiés au partage de ces ressources et en assurent la sécurité
• Les postes clients, en principe, ne partagent pas de ressources, ils utilisent celles qui sont 
Offertes par le serveur.

Cliquer sur le lien pour voir l'image de l'architecture réseau de l’application.
https://drive.google.com/file/d/1KSfmAfm9KgQcyHlE85T0ekgeVnC6Tpiu/view


# Nous avons opté pour cette architecture, parce que ça présente beaucoup d’avantage tels :
•	Serveurs à dimensionner suivant la taille du réseau et le nombre de clients.
•	Véritable politique de sécurité
•	Fonctions avancées pour les utilisateurs comme par exemple les profils qui permettent à un utilisateur de retrouver son environnement de travail sur différentes machines.
•	Ressources toujours disponibles pour les utilisateurs.
•	Les sauvegardes de données sont centralisées
•	Un administrateur gère le fonctionnement du réseau et les utilisateurs n'ont pas à s'en préoccuper
# Cette architecture ne comporte pas que des avantages il y a aussi des inconvénients
•	Mise en place beaucoup plus lourde qu'un simple "poste à poste"
•	Nécessite la présence d'un administrateur
•	Coût est évidemment plus élevé puisqu'il faut la présence d'un ou de plusieurs serveurs.
•	Si un serveur tombe en panne, ses ressources ne sont plus disponibles. Il faut donc prévoir des solutions plus ou moins complexes, plus ou moins onéreuses, pour assurer un fonctionnement au moins minimum en cas de panne.
# Fonctionnement au niveau des Données
Le serveur assure des tâches de gestion, stockage et de traitement de données. C'est le cas le plus connu de client-serveur est qui est utilisé par tous les grands SGBD :
Sur les clients, un logiciel d'accès est installé permettant d'accéder à la base de données du serveur. Tous les traitements sur les données sont effectués sur le serveur qui renvoie les informations demandées par le client
# Fonctionnement au niveau de la présentation
Dans ce cas la présentation des pages affichées par le client est intégralement prise en charge par le serveur. Cette organisation présente l'inconvénient de générer un fort trafic réseau.
# Fonctionnement au niveau du traitement
Ces traitements peuvent être réalisés par des programmes installés sur des serveurs mais également intégrés dans des bases de données (triggers, procédures stockées), dans ce cas, la partie donnée et traitement sont intégrés.



