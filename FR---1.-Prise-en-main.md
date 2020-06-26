# Installation

**AJUI_Tip** doit être placé dans le dossier composant (Components) de votre application.

# Principes d'utilisation

Dans cette partie, nous décrivons la suite d’opération à réaliser afin de générer un simple Tip dans le contexte du formulaire principale.

## Prerequisites

**AJUI_Tip** possède un formulaire partagé (container) qui sert à créer visuellement l’ensemble des éléments du Tip. Cependant, il faut le rendre disponible au niveau du formulaire de l’application principale. Pour cela, AJUI Tip a besoin d’un objet sous-formulaire qui va servir de modèle. Cet objet est fourni avec la librairie [AJUI_Library](https://github.com/AJARProject/AJUI_Library) que vous pouvez ouvrir depuis votre application (/File/Open/Object Library...) et il vous suffira de faire glisser (Drag & Drop) l'objet "subform Tip" sur votre formulaire principal.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Library/blob/master/wikiMedia/AJUI_Library2.png">
</p>
 
Pourquoi cela ? Parce que lorsqu’on voudra afficher un Tip avec la méthode « Show », le composant va se baser sur le nom passé en propriétés pour voir si un objet Tip correspondant à celui-ci existe déjà. Si ce n’est pas le cas, il va dupliquer le sous-formulaire modèle que vous aurez ajouté et y associer une instance du formulaire partagé.

Donc, la première chose lorsque vous avez décidé quel formulaire va accueillir le ou les Tip que vous allez utiliser, c’est d’y ajouter cet objet. 


## Noms et propriétés réservées

Le composant utilise des noms ou propriétés qui lui sont propres et qu’il considère comme réservé. 
- **AJUI_Tip_container** : Nom du formulaire partagé par le composant.
- **AJUI_Tip_sf** : Nom que doit porter le sous-formulaire servant de modèle (voir prérequis).

 
## Mise en place d’un premier Tip

La première étape consiste à appeler la méthode d’initialisation (new AJUI_Tip) afin de récupérer dans un objet, une instance contenant l’ensemble des propriétés d’un Tip par défaut ainsi que ses formules. Nous vous recommandons d’utiliser directement la variable « Form » pour stocker l’instance courante afin de facilement naviguer entre votre méthode formulaire et celles de vos objets formulaires.

La deuxième étape consiste à utiliser les formules de votre objet afin de définir les propriétés de l’instance Tip selon vos besoins. Le minimum consiste à définir le nom d’une cible (target), c'est à dire l'objet de formulaire, auquel l’instance Tip sera attaché. Il est aussi possible de définir des coordonnées précises le cas échéant, si le tip ne s'applique pas à un objet 4D de formulaire. Ensuite il vous faut définir un nom qui restera associé à l'instance Tip. Et finalement assurez-vous de définir un texte à afficher. Ce texte pourra être du texte multistyle, il sera possible de mettre des mots ou lettres en gras, en italique ou en couleur à l’intérieur d’une zone de texte.


```4d
$evt:=Form event code
Case of
  :($evt=On Load)
  
  Form.tip:=New AJUI_Tip

  Form.tip.TargetName("test_tip")
  Form.tip.TipName("Test")
  Form.tip.TextLabel("Hello world")
End Case
```

Pour finir, il faut utiliser la formule « Show » afin de lancer la génération de l'instance Tip. Faite-le par exemple sur un de vos objets de formulaire avec un évènement « On Clicked ».

```4d
$evt:=Form event code
Case of
  :($evt=On Clicked)
  
  Form.tip.Show()

End Case
```

Si les précédentes étapes ont été bien respectées, vous devriez voir s'afficher votre Tip.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_example1.png">
</p>

## Utiliser un formulaire à la place du texte

Les opérations faites dans ce chapitre sont les mêmes à la différence qu’il est possible d’associer un formulaire plutôt que du texte dans un Tip. Pour cela, utiliser la formule « SubformName » afin d’y associer le nom du formulaire de votre application que vous souhaitez afficher dans la tipBox.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_example2.png">
</p>

Il n’est pas possible de définir l'affichage d’un texte et d’un formulaire dans un Tip et donc dans un tel cas le composant utilisera en priorité le formulaire. :warning: Attention l’affichage d’un formulaire désactive les effets de fondu en entrée et de fondu en sortie (fade in/ fade out).

## Ajouter des animations

**AJUI_Tip** offre la possibilité aux utilisateurs d’animer une info-bulle. (voir le chapitre sur le cycle de vie).

Actuellement, le composant permet de réaliser les animations suivantes :
- Fondu en entrée
- Clignotement
- Saut
- Fondu en sortie

Les fondus ont leur propre cycle d’animation donc il est possible de tous les activer. Par contre les autres animations ont un cycle commun donc une seule pourra être ajouté aux effets de fondus.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_fade.png">
</p>

Passons à la mise en place des animations. Nous partons du principe que vous avez préparé votre info-bulle tel que décrit dans le sous-chapitre « mise en place d’un premier Tip ». Il ne reste plus qu’à définir les propriétés des animations que vous désirez appliquer. 

### Fondus en entrée et en sortie  :

La mise en place de ces deux effets est à peu près similaire. Il faut activer les effets (activateFadeIn, activateFadeOut) via les formules. Il est également possible de spécifier la durée de chaque effet.

```4d
Form.tip.ActivateFadeIn (True)
Form.tip.ActivateFadeOut (True)

Form.tip.TimerFadeIn (3000)
Form.tip.TimerFadeOut (300)
Form.tip.TipDuration (3000)

Form.tip.Show()
```

### Clignotement :

La mise en place de l’effet de clignotement (Blink) nécessite la définition de trois propriétés dont une obligatoire (BlinkNumber) qui définit le nombre de cycles de l’effet (une valeur de zéro n’activera pas l’effet). Les deux autres propriétés concernent la durée d’un cycle ainsi que la proportion de temps alloué (en pourcentage) à sa visibilité.

```4d
Form.tip.BlinkNumber (5)
Form.tip.BlinkDuration (1000)
Form.tip.BlinkOn (50)

Form.tip.Show()
```

### Saut :

La mise en place de l’effet de saut (Jump) est similaire à celle de l’effet de clignotement. Elle nécessite a minima de spécifier le nombre de cycles de l’effet. Il est également possible de modifier la durée d’un cycle, la distance à parcourir du saut et la répartition (en pourcentage) de la durée entre la phase aller et la phase retour.

```4d
Form.tip.JumpNumber (3)
Form.tip.JumpDuration (1000)
Form.tip.JumpOn (50)
Form.tip.JumpOffset (20)

Form.tip.Show()
```

## Bonnes pratiques de stockage des instances
Il est recommandé d'utiliser un conteneur différent pour chaque tip différents. Un **tip** est différent lorsque son **tip** name change. Si vous définissez un tip "info" puis un tip "alert" constitué de propriétés spécifiques, il est recommandé d'utiliser un conteneur spécifique à chacune de ces définitions pour éviter des conflits d'instance lors d'animations (Ex: Form.info et Form.alert).

# AJUI_Tip classe

Depuis la V18R3, vous pouvez remplacer l'instance retournée par **New AJUI_Tip** par l'appel de la classe Tip. Les fonctions de la classe Tip utilisent les mêmes noms et les mêmes paramètres que pour les formules obtenable par **New AJUI_Tip**. Les valeurs par défaut sont également les mêmes.

La seule différence en terme de code se trouvent lors de la création de l'instance : 

````4d
  //avec les formules
    $myTip:=new AJUI_Tip ()

  //avec la classe
    $myTip:= AJUI_Tip.new ()
````