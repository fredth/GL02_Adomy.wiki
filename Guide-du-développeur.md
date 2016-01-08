# Fonctionnement de la librairie
La librairie se situe dans le dossier "lib".
C'est une libraire en javascript programmée en orienté objet, et séparé en différents fichiers correspondant aux différentes fonctions de la librairie.
## Le fichier "emploi_du_temps"
Le fichier emploi_du_temps est le fichier dans lequel se trouvent les fonctions de traitement des emplois du temps. Il possède un tableau de booléens correspondant aux interventions sur une semaine (pdt), un tableau d'interventions et un objet intervenant (défini dans le constructeur de l'emploi du temps).
Les différentes fonctions appelables de emploi_du_temps sont :
### calculerUnion et calculerIntersection :
Ces fonctions sont appelées par un emploi_du_temps et prend en paramètre un autre emploi_du_temps. Elles créent un nouvel emploi_du_temps auquel, dans le cas de union, elle ajoute chacun des deux emploi_du_temps, et dans le cas de l'intersection, teste si l'entrée est dans les deux emploi_du_temps et l'ajoute si c'est le cas. Puis renvoie cet emploi_du_temps
### calculerComplementaire : 
Créé un emploi_du_temps, génère le tableau booléen des interventions (generateBooleanArray) et échange toutes les valeurs du tableau.

### calculerVolumeHoraire : 
Prend le tableau booléen et renvoie le nombre d'entrées "true" multiplié par 0,5 car ils correspondent à une demi-heure.
### calculerNombreIntervention : 
Renvoit la taille du tableau "interventions".

### exportiCal et exportCsv : 
Créé l'emploi du temps au format iCal ou CSV: ajoute toutes les informations pour que le format soit valide puis créé le fichier au format iCal ou CSV.

## Le fichier "csv"
Contient le parser qui permet d'importer un fichier au format csv. (en appelant la fonction "parsefile").

## Le fichier "ical_parser"
Contient le parser qui permet d'importer un fichier au format ical. (en appelant la fonction "parsefile").

## Le fichier "interventions"
Ce fichier se situe dans le dossier "model" et contient le format correct pour une intervention : c'est un modèle.