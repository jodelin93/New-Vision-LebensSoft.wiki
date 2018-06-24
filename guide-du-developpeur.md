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

Procédure pour déployer l’exécutable
Une fois que vous avez la copie du code sur votre appareil, la première chose qu’on doit faire est de pouvoir lancer exécutable et tester l’application. 
Pour se faire vous allez avoir besoin de certains composants installer sur votre appareil 
Le système de gestion de base données MYSQL, si ce n’est pas déjà installer à distance sur un serveur, si c’est le cas. L’administrateur vous donnera les coordonnées pour accéder à la base de données 
Le serveur WEB Apache. Il faut que le service d’apache ait pu démarrer correctement sur votre appareil. Pour de plus ample information sur apache, essayer de vérifier ce lien. 
Est-ce qu’elle compile? A-t-on toutes les composantes? Nous manque-t-il une librairie? Nos variables d’environnement ont-elles toutes été ajustées adéquatement? Bref, cette procédure sert de test pour la complétude de ce qui précède dans ce guide. Encore là, on s’attend à une liste d’étapes de type “pas-à-pas” ou simplement le nom et l’emplacement du script si cette procédure a été en partie automatisée.

# Architecture de l’application




