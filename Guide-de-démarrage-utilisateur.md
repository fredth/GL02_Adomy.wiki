## I- Pré-requis nécessaire
![](https://nodejs.org/static/images/logos/nodejs.png)

L’application Node JS avec la dernière mise à jour 4.2.4 installée
Node.js est une plateforme logicielle libre et événementielle en JavaScript orientée
vers les applications réseau qui doivent pouvoir monter en charge.
Téléchargez Node [ici](https://nodejs.org/en/download/) (Compatible avec Windows, Linux et Mac)
Installez-le sur votre machine.

## II- Utilisation de la librairie

Ouvrez votre console d'exécution de ligne de commandes à l’intérieur du répertoire où est contenu le fichier app.js.
Pour utiliser la librairie, vos commandes devront être de la forme :
**node app.js nomDeLaCommande nomDufichierATraiter1 nomDufichierATraiter2(optionnel)**
Les fichier à traiter devront absolument être référencés en chemin absolu .
Sur certaines commandes, vous n'aurez qu’un seul fichier à traiter (et donc qu’une seule référence de fichier à mettre).

## III- Liste des commandes à appeler dans la console

### a) convertCsvToIcal (un fichier à  référencer)
 Cette commande effectue deux actions. Tout d’abord elle importe le fichier CSV, dont le chemin est spécifié,  dans le format pivot de la librairie. Puis elle l’exporte dans un format iCalendar.

### b) convertIcalToCsv (un fichier à  référencer)
Cette commande effectue également deux actions. Tout d’abord elle importe le fichier iCalendar, dont le chemin est spécifié,  dans le format pivot de la librairie. Puis elle l’exporte dans un format CSV.

### c) union (deux fichiers à référencer)
Cette commande prend en argument deux fichiers de type iCalendar et permet  de créer un fichier de  même type  faisant l’union des deux calendriers de base.

### d) intersection (deux fichiers à  référencer)
Cette commande, prend en argument deux fichiers de type iCalendar et permet  de créer un fichier de même type faisant l’intersection des deux calendriers de base. En d’autres mots, elle récupère l’emploi du temps de deux employés et crée un emploie du temps avec  les horaires où les deux employés travaillent.

### e) calculVolumeHoraire (un fichier à  référencer)
Elle prend en entrée un fichier de type iCalendar correspondant à l’emploi du temps d’un employé et affiche le nombre d’heures par semaines qu’effectue cet employé.

### f) nombreInterventions (un fichier à  référencer)

Elle prend en entrée un fichier de type iCalendar correspondant à l’emploi du temps d’un employé et affiche le nombre d’interventions effectuées au total par cet employé.

### g) complementaire (un fichier à  référencer)

Elle prend en entrée un fichier de type iCalendar correspondant à l’emploi du temps d’un employé et permet de créer un autre fichier de même type correspondant à toutes les horaires où l’employé ne travaille pas.




## IV- Aide intégrée
Selon ce que vous allez entrer dans la console, un message vous indiquera précisément quel type d'erreur vous avez effectué pour que la commande ne soit pas reconnue.


