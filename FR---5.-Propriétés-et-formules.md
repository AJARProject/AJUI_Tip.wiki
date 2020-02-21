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

Properties related to the text displayed in the container on the second level of the object : tip.**text** 

| Formule | Description |
| --- | --- |
| **TextLabel** -> string<br>_Par défaut_ : Stylish example text<br>_Paramètre_ :<br> * Container text (string) | Text to be displayed. |
| **TextFontColor** -> string<br>_Par défaut_ : black<br>_Paramètre_ :<br> * Font color (string) | Font color. |
| **TextFontName** -> string<br>_Par défaut_ : Helvetica,Arial,MS Sans Sherif<br>_Paramètre_ :<br> * Font name (string) | Name of the font to use. Several fonts can be entered by separating them with a comma without spaces. The component will search for the first usable font available. |
| **TextFontSize** -> longint<br>_Par défaut_ : 11<br>_Paramètre_ :<br> * Font size (longint) | Font size. |
| **TextOpacity** -> longint<br>_Par défaut_ : 100<br>_Paramètre_ :<br> * Text opacity (longint) | Text opacity. Value expressed in percent  |
| **TextRotation** -> string<br>_Par défaut_ : empty string<br>_Paramètre_ :<br> * Text rotation (string) | Rotation of the text :<br> - left<br> - right |

## Arrow

Properties related to the drawing of the Tip arrow on the second level of the object : tip.**arrow**

| Formule | Description |
| --- | --- |
| **ArrowPosition** -> string<br>_Par défaut_ : middle<br>_Paramètre_ :<br> * Arrow position (string) | Position of the arrow (see chapter Tooltips for the positions available). |
| **ArrowHeight** -> longint<br>_Par défaut_ : 16<br>_Paramètre_ :<br> * Height (longint) | Height size of the arrow. |
| **ArrowWidth** -> longint<br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Width (longint) | Width size of the arrow. |
| **ArrowOffset** -> longint<br>_Par défaut_ : 10<br>_Paramètre_ :<br> * Offset value (longint) | Allows you to add an offset of the arrow from its initial position related to the border (no effect when center and middle positions are set). |
| **Curved** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Curved arrow (boolean) | Allows to curve the angles of the arrow. |
| **ArrowCurve** -> real<br>_Par défaut_ : 0.9<br>_Paramètre_ :<br> * Ratio (real) | Ratio to be applied to the angle of the arrow tip (see chapter Tooltips). |
| **CornerCurveStart** -> real<br>_Par défaut_ : 0.5<br>_Paramètre_ :<br> * Ratio (real) | Ratio to be applied, which defines the starting point of the curve for both the start and end angles of the arrow (see chapter Tooltips). |
| **CornerCurveEnd** -> real<br>_Default value_ : 0.15<br>_Paramètre_ :<br> * Ratio (real) | Ratio to be applied, which defines the end point of the curve for both the start and end angles of the arrow (see chapter Tooltips). |

<br>

## Subform

Properties related to the subform of the container at the second level of the object : tip.**subform**

| Formule | Description |
| --- | --- |
| **SubformName** -> string<br>_Par défaut_ : empty string<br>_Paramètre_ :<br> * Name of the form in the Host database (string) | Name of the form associated with the container subform. |

<br>

## Closebox

Properties related to the closebox located at the second level of the object : tip.**closeBox**

| Formule | Description |
| --- | --- |
| **CloseBoxDisplay** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Display (boolean) | Display the closebox in the Tip container. When this value is set to true, the property "onClick" is also set to true. |
| **ActivateOnClickCB** -> boolean<br>_Default value_ : False<br>_Paramètre_ :<br> * Enable the onClick event (boolean) | Enabling the onClick event of the closeBox. |
| **CloseBoxSize** -> longint<br>_Par défaut_ : 5<br>_Paramètre_ :<br> * Size between 2 and 20 (longint) | Size of the closeBox. Must be a value between 2 min. and 20 max. |

<br>

## Animations

Properties related to the animations on the second level of the object : tip.**animation**

| Formule | Description |
| --- | --- |
| **ActivateAnimation** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Enable animations (boolean) | Enables animations (does not concern fade in and fade out). |
| **AnimationRefresh** -> longint<br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Refresh value (longint) | Refresh value of animations. Expressed in number of drawing refreshes per second. This value applies to animations and for Fade in and Fade out effects. |

<br>

## Blink

Properties related to the Blink animation on the third level of the object : tip.animation.**blink**

| Formule | Description |
| --- | --- |
| **BlinkNumber** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Number of effects (longint) | Number of Blink. |
| **BlinkDuration** -> longint <br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Duration of a blink (longint) | Duration of a Blink (in milliseconds). |
| **BlinkOn** -> longint <br>_Par défaut_ : 50<br>_Paramètre_ :<br> * Percent time for the Blink ON (longint) | Display time proportionally to the total duration of a blink (value in percent). |

<br>

## Jump

Properties related to the Jump animation on the third level of the object : tip.animation.**jump**

| Formule | Description |
| --- | --- |
| **JumpNumber** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Number of effects (longint) | Number of jump effects. |
| **JumpDuration** -> longint <br>_Par défaut_ : 1000<br> _Paramètre_ :<br> * Duration of a jump (longint) | Duration of the jump effect, this includes the round trip (milliseconds). |
| **JumpOffset** -> longint <br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Jump distance (longint) | Distance to go for the jump effect. |
| **JumpkOn** -> longint <br>_Par défaut_ : 50<br _Paramètre_ :<br> * Percent time for the Jump ON (longint) | Time of going up proportionally to the total duration of a jump (value in percent). |

<br>

## Fade in and out

Properties related to the Fade effects on the third level of the object : tip.animation.**fade**

| Formule | Description |
| --- | --- |
| **ActivateFadeIn** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Enable effect (boolean) | Enables the fade in animation. |
| **ActivateFadeOut** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Enable effect (boolean) | Enables the fade out animation. |
| **TimerFadeIn** -> longint<br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Duration (longint) | Duration of the fade in effect (milliseconds). |
| **TimerFadeOut** -> longint<br>_Par défaut_ : 1000<br>_Paramètre_ :<br> * Duration (longint) | Duration of the fade out effect (milliseconds). |