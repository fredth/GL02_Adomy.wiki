# Fonctionnement de la librairie
La librairie se situe dans le dossier "lib".
C'est une libraire en javascript programmée en orienté objet, et séparé en différents fichiers correspondants aux différentes fonctions de la librairie.

##I-   Le fichier "emploi_du_temps.js"

Le fichier emploi_du_temps est le fichier dans lequel se trouvent les fonctions de traitement des emplois du temps. Il possède un tableau de booléens correspondant aux interventions sur une semaine (pdt), un tableau d'interventions et un objet intervenant (défini dans le constructeur de l'emploi du temps).
Les différentes fonctions appelables de emploi_du_temps sont :

###1-      calculerUnion et calculerIntersection :

Ces fonctions sont appelées par un emploi_du_temps et prend en paramètre un autre emploi_du_temps. Elles créent un nouvel emploi_du_temps auquel, dans le cas de union, elle ajoute chacun des deux emploi_du_temps, et dans le cas de l'intersection, teste si l'entrée est dans les deux emploi_du_temps et l'ajoute si c'est le cas. Puis elles renvoient cet emploi_du_temps.

###2-      calculerComplementaire :
 
Créé un emploi_du_temps, génère le tableau booléen des interventions (generateBooleanArray) et échange toutes les valeurs du tableau.

###3-      calculerVolumeHoraire : 

Prend le tableau booléen et renvoie le nombre d'entrées "true" multiplié par 0,5 car ils correspondent à une demi-heure.
###4-      calculerNombreIntervention : 

Renvoie la taille du tableau "interventions".

###5-      exportiCal et exportCsv :
 
Créé l'emploi du temps au format iCal ou CSV: ajoute toutes les informations pour que le format soit valide puis créé le fichier au format iCal ou CSV.

##II-   Le fichier "csv.js"

Contient le parser qui permet d'importer un fichier au format csv (en appelant la fonction "parsefile").

##III-   Le fichier "ical_parser.js"

Contient le parser qui permet d'importer un fichier au format ical. (en appelant la fonction "parsefile").

Remarque : file.js est une partie des deux parsers "csv.js" et ical_parser.js".
Un parser est un programme qui permet de transformer un fichier écrit en un format en un format pivot exploitable par la librairie.

##IV-   Le fichier "interventions.js"

Ce fichier se situe dans le dossier "model" et contient le format correct pour une intervention : c'est un modèle.

##V-   Le fichier "app.js"

Ce fichier est le main du projet : il fait un require sur toutes les librairies et, à l'aide d'un switch, va chercher les commandes demandées par l'utilisateur.


# Propositions d'amélioration

1- La librairie n'est opérationnelle que pour l'import d'un certain type de ical, celui défini dans le parser. Or, après une étude plus approfondi sur les ical, il peut y intervenir d'autres paramètres et le parser bug directement si il rencontre un paramètre inconnu du parser.
Il faudrait mettre à jour le parser pour qu'il soit plus adaptable à d'autres types d'ical que celui indiqué dans le parser.

2- Il faudrait mettre en place une gestion des erreurs afin d'indiquer à l'utilisateur ce qui ne va pas et éviter au maximum l'affichage des erreurs de pointeurs nuls : mettre en place un "try ... catch..." pour chaque ligne de code pouvant induire une erreur.

3- La librairie devrait être plus commentée pour aider les contributions ultérieures au projet.