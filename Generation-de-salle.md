# Réflexion sur la génération de salle

## Actuellement, nous avons : 

✔ Un niveau de donjon comprenant une collection de salle

✔ Chaque salle peut avoir un nombre de porte et/ou d'ouverture aléatoire

✔ On peut définir une contrainte lors de la création d'une salle (aléatoire mais avec au moins une porte au nord)

✔ La collection de salle d'un niveau possède l'information de la position de chacune des salles

❌ Les salles sont toutes à la même position

❌ Les salles ont toutes la même taille

## Réflexion : 

![GenerationDeSalle](https://github.com/rogue-roan/Rogue-Roan/assets/43149177/0cfd9f64-6292-4fe1-9149-903860022143)
&nbsp;&nbsp; *Le rectangle gris = Niveau de donjon &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; les carrées noires = pièces &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; les points rouge = origine (pour positionner les salles)*

La génération et le positionnement de chaque salle se fait en fonction des précédentes.

Dans l'image, la pièce 1 a une porte Sud et une porte Est.
La pièce 2 a une porte Ouest pour se lier à la porte Est de la salle 1 et se positionne à sa droite.