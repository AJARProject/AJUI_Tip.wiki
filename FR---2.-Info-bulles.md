# Composition d'une info-bulle

Fondamentalement l'info-bulle est un formulaire partagé (container) présent dans le composant qui sera affiché via un sous-formulaire dans le formulaire cible de la base principale. Celui-ci contient trois éléments :

- **Une variable image** : Pour construire l’image, le composant s’appuie sur un bon nombre de propriétés. Celles-ci vont permettre de dessiner un objet en langage SVG. Il en découle, un ensemble de calcul basé sur différents critères (taille du contenu, padding, radius,…) qui sera effectué afin de tracer le dessin du contour de l'info-bulle et de sa flèche. Le SVG pourra également intégrer une zone de texte et un bouton de fermeture de l'info-bulle (closebox).
- **Un sous-formulaire** : Celui-ci permet d’intégrer a l'info-bulle un formulaire provenant de la base principale. Le sous-formulaire prendra la place de la zone de texte s’il est définit.
- **Une variable objet** : Permet de conserver les propriétés de l'info-bulle nécessaire lors de diverses opérations du composant.

Cet ensemble forme ce qu’on appelle l'info-bulle ou tipbox en anglais.


# Aperçu technique

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_overview.png">
</p>

# Le positionnement de l'info-bulle

Le positionnement de l'info-bulle peut se faire manuellement en entrant les coordonnées d’un point ou en désignant un objet formulaire qui fera office de cible (target). Le composant se chargera de récupérer les coordonnées dans ce second cas.

Ensuite, il est possible de définir le placement de l'info-bulle et de la flèche qui la compose :


### Positions horizontales :

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_posH.png">
</p>

### Positions verticales :

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_posV.png">
</p>

<br>

Il est également possible de définir une marge (margin) et/ou un décalage (Offset) par rapport à la cible (target). 

# Arrondir la flèche d'une info-bulle

Depuis la version 1.4.0 **d’AJUI_Tip**, il est possible d'arrondir les trois angles de la flèche d’un Tip. Pour cela, quatre formules sont mises à disposition (voir les propriétés concernant la flèche). Dans ce chapitre, nous allons vous expliquer comment les arrondis sont calculés, afin de mieux comprendre l'utilisation de ces nouvelles formules.

### Schéma de calcul des arrondis :

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_rounding.png">
</p>

<br>

Avant toute chose, il est important de spécifier qu’un Tip est toujours dessiné en partant de la droite depuis son coin supérieur gauche.

La première courbe est calculée à partir du point de départ (P1) jusqu’au point d’arrivé (P3) et en utilisant le point d'inflexion (P2). La deuxième courbe est calculée à partir du point de départ (P4) jusqu’au point d’arrivé (P6) et en utilisant le point d'inflexion (P5). La troisième courbe est calculée à partir du point de départ (P7) jusqu’au point d’arrivé (P9) et en utilisant le point d'inflexion (P8).

Les trois points noirs sur le schéma correspondent aux trois angles initial de la flèche. Dans le cas de la fonction d'arrondi, ils vont servir de point d'inflexion pour dessiner les courbes.

Les six points gris sur le schéma sont déterminés grâce à des ratios que vous pouvez affecter pour le dessin de la flèche à l’aide des formules : **CornerCurveStart**, **CornerCurveEnd**, **ArrowCurve**. 

### Sur quelles données les ratios sont appliqués afin d’obtenir ces six points ?

Les ratios de **CornerCurveEnd** et **ArrowCurve** vont être appliqués sur la hauteur de la flèche et sur la moitié de la largeur de la flèche. Cela va nous permettre d’obtenir les valeurs en X et Y pour la position de ces points (P3, P4, P6 et P7).

Concernant **CornerCurveStart**, le ratio s’applique uniquement par rapport à la hauteur de la flèche. Le résultat de ce calcul sera ensuite soustrait ou additionné par rapport aux points d’inflexion (P2 et P8) sur la largeur.

Le fait d’appliquer ces trois ratios permet de s’assurer la réalisation d'un rendu cohérent de l'arrondi de la flèche. **AJUI_Tip_Lab** inclu un "HDI Curves" qui vous permettra de jouer avec ces ratios et fonctions. 

