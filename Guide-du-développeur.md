# Fonctionnement de la librairie
La librairie se situe dans le dossier "lib".
C'est une libraire en javascript programmée en orienté objet, et séparé en différents fichiers correspondant aux différentes fonctions de la librairie.
## Le fichier "emploi_du_temps"
Le fichier emploi_du_temps est le fichier dans lequel se trouvent les fonctions de traitement des emplois du temps. Il possède un tableau de booléens correspondant aux interventions sur une semaine, un tableau d'interventions et un objet intervenant (défini dans le constructeur de l'emploi du temps).
Les différentes fonctions appelables de emploi_du_temps sont :
### calculerUnion et calculerIntersection :
Ces fonctions sont appelées par un emploi_du_temps et prend en paramètre un autre emploi_du_temps. Elles créent un nouvel emploi_du_temps auquel, dans le cas de union, elle ajoute chacun des deux emploi_du_temps, et dans le cas de l'intersection, teste si l'entrée est dans les deux emploi_du_temps et l'ajoute si c'est le cas.