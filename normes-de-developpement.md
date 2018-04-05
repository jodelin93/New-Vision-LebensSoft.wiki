# Normes de développement

PSR-0 : autoloading
L'objectif de la PSR-0 est de rendre standard le chargement des classes afin d'éviter les "include" et "require". Ce système d'autoloading repose sur la bonne utilisation des namespaces. Voici la liste des principales règles :

Les classes et les espaces de noms entièrement qualifiés doivent disposer de la structure suivante\<Nom du Vendor>\(<Espace de noms>\)*<Nom de la Classe>.
Chaque espace de noms doit avoir un espace de noms racine. ("Nom du Vendor").
Chaque espace de noms peut avoir autant de sous-espaces de noms qu'il le souhaite.
Chaque séparateur d'un espace de noms est converti en DIRECTORY_SEPARATOR lors du chargement à partir du système de fichiers.
Chaque "_" dans le nom d'une CLASSE est converti en DIRECTORY_SEPARATOR. Le caractère "_" n'a pas de signification particulière dans un espace de noms.
Les classes et espaces de noms complètement qualifiés sont suffixés avec ".php" lors du chargement à partir du système de fichiers.
Les caractères alphabétiques dans les noms de vendors, espaces de noms et noms de classes peuvent contenir n'importe quelle combinaison de minuscules et de majuscules

PSR-1 : La norme de codage de base
La PSR-1  décrit les éléments standards de codage nécessaires pour assurer un niveau élevé d'interopérabilité technique pour le partage du code PHP. Cette norme concerne : les fichiers, les espaces de nom et noms des classes ainsi que les constantes de classe, propriétés et méthodes :

Les fichiers DOIVENT utiliser seulement les tags <?php et <?=.
Les fichiers de code PHP DOIVENT être encodés uniquement en UTF-8 sans BOM.
Les fichiers DEVRAIENT soit déclarer des symboles (classes, fonctions, constantes, etc.) soitcauser des effets secondaires (par exemple, générer des sorties, modifier paramètres .ini), mais NE DOIVENT PAS faire les deux.
Les espaces de noms et les classes DOIVENT suivre PSR-0.
Les noms des classes DOIVENT être déclarés comme StudlyCaps.
Les constantes de classe DOIVENT être déclarées en majuscules avec un sous-tiret en séparateurs.
Les noms des méthodes DOIVENT être déclarés comme camelCase.

PSR-2 : Guide pour le style d'écriture de code
La norme PSR-2 complète la PSR-1 et décrit les bonnes pratiques en matière de programmation. Vous trouverez ci-dessous la vue d'ensemble des points décrit dans la documentation officielle :

Le code DOIT suivre les PSR-1.
Le code DOIT utiliser 4 espaces pour l'indentation et aucune tabulation.
Il NE DOIT PAS exister une limite stricte sur la longueur de la ligne, la limite acceptable DOIT être de 120 caractères; les lignes DEVRAIENT comprendre 80 caractères ou moins.
Il DOIT y avoir une ligne vide après la déclaration de l'espace de noms, et il   DOIT y avoir une ligne vide après le bloc de déclarations use.
L'ouverture des accolades pour les classes DOIT figurer sur la ligne suivante, les accolades de fermeture DOIVENT figurer sur la ligne suivante après le corps de la classe.
L'ouverture des accolades pour les méthodes DOIT figurer sur la ligne suivante, les accolades de fermeture DOIVENT figurer sur la ligne suivante après le corps de la méthode.
La visibilité DOIT être déclarée sur toutes les propriétés et méthodes; abstract et finaldoivent être déclarés avant la visibilité; static DOIT être déclaré après la visibilité.
La structure des mots-clés de contrôle DOIT avoir un espace après eux, les méthodes et les appels de fonction NE DOIVENT PAS en avoir.
L'ouverture des accolades pour les structures de contrôle DOIT figurer sur la même ligne, et la fermeture des accolades DOIT figurer sur la ligne suivante après le corps.
l'ouverture des parenthèses pour les structures de contrôle NE DOIT PAS contenir d'espace après eux, la fermeture de parenthèses pour les structures de contrôle NE DOIT PAS contenir d'espace avant.

## Types d'éléments à gérer sous configuration
On donne ici la liste de ces types d'éléments (ex.: classe, page html, fichier, code java, code de test, etc.)

## Nomenclature des éléments du projet
Inscrire ici les règles de nomenclature (comment on nomme les choses: classes, variables, fichiers, etc.)

Etc.