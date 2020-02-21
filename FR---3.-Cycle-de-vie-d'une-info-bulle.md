# Phase 1 : initialisation et paramétrage

La première phase consiste à **définir** les propriétés de l'info-bulle qui va être affichée. Pour cela, le composant offre une méthode générant un objet de base représentant une définition par défaut. Libre ensuite à l’utilisateur d’utiliser les fonctions attachées à l’objet afin de personnaliser ses propriétés à sa guise. A noter que le composant propose d’importer et d’exporter ces objets au format JSON, ceci permet d'utiliser des modèles.

Cette étape est très importante, car toutes les autres étapes se baseront sur ce qui a été définit dans l’objet.

# Phase 2 : calculations et génération

La deuxième phase qui est la plus conséquente pour le composant est la création de l'info-bulle basée sur sa définition. Durant cette phase, il va se charger de récupérer les propriétés de l’objet afin d’effectuer une série de calcul et de contrôle afin de générer/affecter les différents éléments qui vont composer cet ensemble qu’on nomme l'info-bulle ou tipbox (anglais).

Cette phase se termine avec le positionnement de l'info-bulle en fonction de la cible (Target) et des éléments associés qui ont été abordé précédemment.

# Phase 3 : Affichage

La troisième phase consiste à rendre visible l'info-bulle à l’utilisateur. Elle se déclenche automatiquement à la fin de l’étape précédente. 

Son apparition peut se faire de deux façons différentes. Dans le premier cas tout simplement en passant l’objet d’un état invisible à visible. Dans le second cas, si l’utilisateur a paramétré un effet de fondu à l'affichage (effet de fondu enchainé ou fade in) alors le composant se chargera d’augmenter graduellement son opacité jusqu’à atteindre sa forme finale.

# Phase 4 : Durée de vie et animations

Dans la quatrième phase, le composant se charge de la durée d'affichage ou durée de vie et des animations préalablement paramétrées en phase 1. Actuellement deux animations sont disponibles, le saut (jump) et le clignotement (blink). Il n'est pas possible de lancer plusieurs animations simultanément pour une même info-bulle. Le composant se chargera de lancer une seule et unique animation lors de cette phase. La priorité étant le clignotement si les deux animations sont définies et activées. Les animations sont sensibles à la durée de vie de l’objet.

Par défaut, la durée de vie d’une info-bulle est égale à zéro (indéterminé et donc affichage illimité) et donc n’impacte pas le déclenchement d’une animation. Par contre, si le temps calculé d’une animation est supérieur à la durée de vie définie alors, le composant n'aura pas le temps de finir l'animation et l'info-bulle sera fermée.

# Phase 5 : Fermeture

La cinquième phase est déclenchée automatiquement et gérée par le composant si une durée de vie est définie. Dans le cas contraire, c’est à l’utilisateur de la déclencher soit par l’utilisation du bouton de fermeture sur l'info-bulle (CloseBox) s’il est actif, soit en déclenchant la méthode du composant qui permet de la cacher. Il est à noter que si d’autres info-bulles sont générées et s'il s'agit d'une même instance alors la fermeture sera faite automatiquement.

Quant à la fermeture en soi, elle s’effectue de la même façon que pour l’affichage mais en sens inverse. C’est-à-dire soit par le passage de visible à invisible de l’objet, soit par en fondu en sorti (fade out), dans ce cas le composant réduit graduellement l’opacité du Tip jusqu’à zéro %.
