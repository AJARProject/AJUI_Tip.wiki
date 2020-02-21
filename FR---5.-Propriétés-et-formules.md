Une info-bulle possède un ensemble de propriétés qui vont permettre de définir sa représentation et ses interactions avec le formulaire hôte. Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de **Setter** et également de **Getter** si on ne leur passe aucun paramètre. Toutes les formules pourront être appelées au premier niveau de l’objet.

 Il est recommandé de ne pas modifier manuellement les propriétés dont les valeurs ne sont pas définies par des formules car elles sont gérées en interne par le composant.

NB : Dans les sections suivantes de ce chapitre 2 nous serons amenés à utiliser le terme en anglais Tip en lieu et place d'Info-bulle pour des soucis de cohérences avec les noms définis anglais dans les formules.


## Global

Propriétés globales se trouvant au deuxième niveau de l’objet : tip.**global**

| Formule | Description |
| --- | --- |
| **TipName** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom du tip (string) |Nom de l'info-bulle (tip). |
| **TipDuration** -> real<br>_Par défaut_ : 0<br> _Paramètre_ :<br> * Durée de vie/affichage du Tip  (real) | Temps d’apparition du Tip (valeur en milliseconde). En cas de valeur zéro, le Tip n’aura pas de limite de temps d'affichage. |
| **AutoRebuid** -> boolean<br>_Par défaut_ : False<br> _Paramètre_ :<br> * Activer auto rebuild (boolean) | Permet de forcer la reconstruction du Tip automatiquement après chaque utilisation d'une formule (à l'exception des formules liées aux animations). Activer ce mode risque de produire de nombreux appels, il doit être utilisé modérément. |

<br>

## Target

Propriétés liées au target se trouvant au deuxième niveau de l’objet : tip.**target**

| Formule | Description |
| --- | --- |
| **TargetName** -> string<br>_Par défaut_ : chaîne vide<br> _Paramètre_ :<br> * Nom de l'object cible (string) | Nom de l’objet formulaire cible qui sera lié au Tip. |
| **TargetCoordinates** -> object<br>_Par défaut_ : 0 pour chaque coordonnée<br> _Paramètre_ :<br> * Coordonnée gauche (longint)<br> * Coordonnée haut (longint) (optionnel)<br> * Coordonnée droit (longint) (optionnel)<br> * Coordonnée bas (longint) (optionnel) | Cet objet va contenir les valeurs des coordonnées du target (left, top, right et bottom). Les valeurs sont calculées automatiquement si la cible est définie. |
| **TipPosition** -> string<br>_Par défaut_ : right-middle<br> _Paramètre_ :<br> * position (string)<br> * Applique la position de flèche par défaut (boolean) (optionnal) | Position du Tip par rapport à la cible (target). |
| **TargetMargin** -> longint<br>_Par défaut_ : 0<br> _Paramètre_ :<br> * Marge gauche (longint)<br> * Marge haut (longint) (optionnel)<br> * Marge droite (longint) (optionnel)<br> * Marge bas (longint) (optionnel) | Permet de fixer un écart entre le Tip et la cible (target). |
| **TargetOffset** -> longint<br>_Par défaut_ : 0<br> _Paramètre_ :<br> * Décalage du Tip (longint) | Permet de décaler le Tip rapport à la cible (target).|

<br>

## Container

Propriétés liées au container se trouvant au deuxième niveau de l’objet  : tip.**container**

| Formule | Description |
| --- | --- |
| **BackgroundColor** -> string<br>_Par défaut_ : yellow<br> _Paramètre_ :<br> * Couleur de fond (string) | Couleur de fond du container.<br><br>Peut-être indifféremment le nom d'une couleur (Ex : "red") ou une valeur en hexa représentant la couleur RGB (Ex : "#FF0000") |
| **BackgroundOpacity** -> longint<br>_Par défaut_ : 50<br> _Paramètre_ :<br> * Pourcentage d'opacité (longint) | Opacité du fond du container . Valeur en pourcent |
| **BorderColor** -> string<br>_Par défaut_ : gray<br> _Paramètre_ :<br> * Couleur de bordure (string) | Couleur de la bordure.<br><br>Peut-être indifféremment le nom d'une couleur (Ex : "red") ou une valeur en hexa représentant la couleur RGB (Ex : "#FF0000") |
| **BorderOpacity** -> longint<br>_Par défaut_ : 100<br> _Paramètre_ :<br> * Pourcentage d'opacité (longint) | Opacité de la bordure   |
| **BorderSize** -> longint<br>_Par défaut_ : 1<br> _Paramètre_ :<br> * Taille (longint) | Taille de la bordure. |
| **CornerRadius** -> longint<br>_Par défaut_ : 5<br> _Paramètre_ :<br> * Valeur du radius (longint) | Valeur du radius appliqué aux 4 angles du Tip. |
| **Padding** -> longint<br>_Par défaut_ : 10<br> _Paramètre_ :<br> * Taille de la marge intérieur (longint) | Valeur du padding a appliqué au Tip. |
| **TipboxMaxHeight** -> longint<br>_Par défaut_ : 0<br> _Paramètre_ :<br> * Hauteur maximum du conteneur (longint) | Permet de définir la hauteur maximum de la zone de texte dans le container. N’est pas pris en compte si maxWidth est supérieur à zéro. |
| **TipboxMaxWidth** -> longint<br>_Par défaut_ : 0<br> _Paramètre_ :<br> * Largeur maximum du conteneur (longint) | Permet de définir la largeur maximum de la zone de texte dans le container. A la priorité sur maxHeight pour des raisons pratiques de redimensionnement de la zone. |
| **ActivateShadow** -> boolean<br>_Par défaut_ : False<br> _Paramètre_ :<br> * Activer l'effet (boolean) | Activer l’effet d’ombre. |
| **ShadowOffset** -> longint<br>_Par défaut_ : 2<br> _Paramètre_ :<br> * Valeur du décalage (longint) | Décalage de l’ombre par rapport à l’info-bulle. |

## Text

Propriétés liées au texte affiché dans le container se trouvant au deuxième niveau de l’objet : tip.**text** 

| Formule | Description |
| --- | --- |
| **TextLabel** -> string<br>_Par défaut_ : Texte d'example stylét<br>_Paramètre_ :<br> * Texte du conteneur (string) | Texte à afficher.  |
| **TextFontColor** -> string<br>_Par défaut_ : black<br>_Paramètre_ :<br> * Couleur de police (string) | Couleur de police. |
| **TextFontName** -> string<br>_Par défaut_ : Helvetica,Arial,MS Sans Sherif<br>_Paramètre_ :<br> * Nom de la police (string) | Nom de la police à utiliser. Plusieurs polices peuvent être entrées en les séparant par une virgule sans espace. Le composant recherchera la première police utilisable par rapport à votre OS. |
| **TextFontSize** -> longint<br>_Par défaut_ : 11<br>_Paramètre_ :<br> * Taille de police (longint) | Taille de police. |
| **TextOpacity** -> longint<br>_Par défaut_ : 100<br>_Paramètre_ :<br> * Opacité du texte (longint) | Opacité du texte. Valeur exprimée en pourcent  |
| **TextRotation** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Rotation du texte (string) | Rotation du texte :<br> - left<br> - right |

## Arrow

Propriétés liées au dessin de la flèche du Tip se trouvant au deuxième niveau de l’objet : tip.**arrow**

| Formule | Description |
| --- | --- |
| **ArrowPosition** -> string<br>_Par défaut_ : middle<br>_Paramètre_ :<br> * Position de la flèche (string) | Position de la flèche au niveau du Tip. (voir dans le chapitre Les info-bulles les positions disponibles). |
| **ArrowHeight** -> longint<br>_Par défaut_ : 16<br>_Paramètre_ :<br> * Hauteur (longint) | Taille en hauteur de la flèche. |
| **ArrowWidth** -> longint<br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Largeur (longint) | Taille en largeur de la flèche. |
| **ArrowOffset** -> longint<br>_Par défaut_ : 10<br>_Paramètre_ :<br> * Valeur du décalage (longint) | Permet d’ajouter un décalage de la flèche par rapport à sa position initiale (aucun effet sur les positions center et middle). |
| **Curved** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Arrondir la flèche (boolean) | Permet d’arrondir les angles de la flèche. |
| **ArrowCurve** -> real<br>_Par défaut_ : 0.9<br>_Paramètre_ :<br> * Ratio (real) | Ratio à appliquer sur l'angle de la pointe de la flèche (voir le chapitre sur les info-bulles). |
| **CornerCurveStart** -> real<br>_Par défaut_ : 0.5<br>_Paramètre_ :<br> * Ratio (real) | Ratio à appliquer et qui permet de définir le point de départ de l'arrondi concernant les angles de départ et de fin de la flèche (voir le chapitre sur les info-bulles). |
| **CornerCurveEnd** -> real<br>_Default value_ : 0.15<br>_Paramètre_ :<br> * Ratio (real) | Ratio à appliquer et qui permet de définir le point de fin de l'arrondi concernant les angles de départ et de fin de la flèche (voir le chapitre sur les info-bulles). |

<br>

## Subform

Propriétés liées au sous-formulaire du conteneur se trouvant au deuxième niveau de l’objet : tip.**subform**

| Formule | Description |
| --- | --- |
| **SubformName** -> string<br>_Par défaut_ : chaîne videg<br>_Paramètre_ :<br> * Nom du formulaire de la base Hôte (string) | Nom du formulaire associé au sous-formulaire du conteneur. |

<br>

## Closebox

Propriétés liées à la closebox se trouvant au deuxième niveau de l’objet : tip.**closeBox**

| Formule | Description |
| --- | --- |
| **CloseBoxDisplay** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Affichage (boolean) | Affichage de la closebox dans le Tip. Quand cette valeur est passé à vrai, la propriété « onClick » l’est aussi. |
| **ActivateOnClickCB** -> boolean<br>_Default value_ : False<br>_Paramètre_ :<br> * Activer l'événement onClick (boolean) | Activation de l’évenement onClick de la closebox. |
| **CloseBoxSize** -> longint<br>_Par défaut_ : 5<br>_Paramètre_ :<br> * Taille entre 2 et 20 (longint) | Taille de la closebox. Comprise entre 2 et 20. |

<br>

## Animations

Propriétés liées aux animations se trouvant au deuxième niveau de l’objet : tip.**animation**

| Formule | Description |
| --- | --- |
| **ActivateAnimation** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Activer animations (boolean) | Active les animations (ne concerne pas le fade in ni le fade out). |
| **AnimationRefresh** -> longint<br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Valeur de rafraichissement (longint) | Valeur de rafraichissement des animations. Exprimé en nombre de rafraichissements par seconde. Cette valeur s'applique aux animations et pour les effets de Fade In et Fade Out. |

<br>

## Blink

Propriétés liées à l’animation Blink se trouvant au troisième niveau de l’objet : tip.animation.**blink**

| Formule | Description |
| --- | --- |
| **BlinkNumber** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Nombre d'effet (longint) | Nombre de Blink. |
| **BlinkDuration** -> longint <br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Durée d'un blink (longint) | Durée d’un Blink (en millisecondes). |
| **BlinkOn** -> longint <br>_Par défaut_ : 50<br>_Paramètre_ :<br> * Pourcentage (longint) | Répartition du temps d'affichage par rapport à la durée d'un blink (valeur en pourcent). |

<br>

## Jump

Propriétés liées à l’animation Jump se trouvant au troisième niveau de l’objet : tip.animation.**jump**

| Formule | Description |
| --- | --- |
| **JumpNumber** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Nombre d'effet (longint) | Nombre d’effet de jump. |
| **JumpDuration** -> longint <br>_Par défaut_ : 1000<br> _Paramètre_ :<br> * Durée du jump (longint) | Durée de l’effet du jump, cela comprend l’aller et le retour (millisecondes). |
| **JumpOffset** -> longint <br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Distance du jump (longint) | Distance à parcourir pour l’effet de jump. |
| **JumpkOn** -> longint <br>_Par défaut_ : 50<br _Paramètre_ :<br> * Pourcentage (longint) | Répartition du temps pour le Jump montant par rapport à la durée totale du Jump (valeur en pourcent) |

<br>

## Fade in and out

Propriétés liées aux animations de Fade se trouvant au troisième niveau de l’objet  : tip.animation.**fade**

| Formule | Description |
| --- | --- |
| **ActivateFadeIn** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Activer l'effet (boolean) | Active l’animation fade in. |
| **ActivateFadeOut** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Activer l'effet (boolean) | Active l’animation fade out. |
| **TimerFadeIn** -> longint<br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Durée (longint) | Durée de l'effet de fade in (milliseconds). |
| **TimerFadeOut** -> longint<br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Durée (longint) | Durée de l'effet de fade out (milliseconds). |