# Présentation

Le composant **AJUI_Tip** est livré avec l'application **AJUI_Tip_Lab**. 

Cette application de productivité, fournie avec son code source sur Github, est destinée à devenir votre laboratoire créatif et de test pour la mise en œuvre du composant **AJUI_Tip**.

**AJUI_Tip_Lab** a pour but de faciliter l’intégration du composant **AJUI_Tip** dans votre application. Ces trois principaux avantages sont :
1. Il raccourcit le temps de développement nécessaire pour définir vos Tips. 
2. Il permet un rendu visuel dynamique de votre Tips.
3. Il offre une gestion simple et rapide de vos différents modèles qui pourront être importés dans vos applications utilisant le composant **AJUI_Tip**.

Le Lab vous propose une interface graphique qui expose toutes les propriétés avec un affichage dynamique du résultat.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_view.png">
</p>
 
Une fois que vous aurez obtenu la représentation graphique espérée de votre Tip, il ne vous restera plus qu'à le sauvegarder sous forme de modèle.

Le Lab vous permettra de créer autant de modèles que vous le désirez. Il est fourni avec un nombre de modèles de base assez important et couvrant un large spectre de type de Tip. Vous pourrez dupliquer ceux-ci pour les décliner et ainsi servir de base à vos propres modèles. 

L’application vous met également à disposition des formulaires HDI (How Do I) vous présentant différents contextes d’utilisation de **AJUI_Tip**.



# Les modèles

Un modèle représente une instance d’**AJUI_Tip**. Le Lab permet d’accéder aux différentes propriétés de cette instance et de modifier leurs valeurs. 

Pour pouvoir manipuler ces propriétés, le Lab offre une listbox dynamique contenant les valeurs de ces propriétés. L’utilisateur peut interagir avec la listbox afin de modifier ces valeurs comme il le ferait avec la fenêtre de la liste des propriétés de l’éditeur de formulaire de 4D.

Certaines propriétés sont associées à des boutons alternatifs permettant notamment d’ouvrir la palette de couleur ou encore pour sélectionner un chemin de fichier pour les images par exemple.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_Lb.png">
</p>

## Aperçu

Le lab est séparé en trois parties distinctes.
La première partie concerne la gestion des modèles, cela concerne notamment le stockage, création, sauvegarde, suppression, etc.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesBar.png">
</p>

La deuxième partie permet d’éditer les différentes propriétés de vos modèles.
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_properties.png">
</p>

La dernière partie est la zone d’affiche du Tip dynamique.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_resultArea.png">
</p>

## Stockage
Les modèles de base sont stockés dans le dossier /Resources/AJUI_Tip_Templates dans le dossier de ressources de l'application Lab. Les modèles dans ce dossier sont libellés avec comme suffixe "(G)" dans le menu de sélection des modèles.

Deux autres emplacements de dossier sont à votre disposition vous permettant de stocker vos modèles : le chemin de dossier Personnel (P) et le chemin dossier Partagé (S) que vous pourrez définir à votre convenance. 

Le Lab gère un fichier de préférence vous permettant de modifier les chemins à ces deux dossiers (le fichier est sauvé dans le dossier de préférence de votre ordinateur).

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesPath.png">
</p>
 
À chaque lancement du Lab, l’application consultera le fichier de préférence afin de récupérer les différents modèles présents dans les dossiers indiqués dans votre fichier de préférence.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templateList.png">
</p>

Un filtre est à votre disposition, si vous désirez réduire la liste des modèles à un dossier spécifique.
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_filter.png">
</p>

## Gestion des modèles

Le Lab propose huit boutons vous permettant de gérer vos modèles. La fonction de chacun de ces boutons est décrite grâce un Tip qui s'affiche lors du survol de la souris sur ceux-ci.  

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesTip.png">
</p>
 
Description de leurs fonctionnalités :

<br>

### Nouveau modèle

Cette fonctionnalité permet de créer un nouveau modèle. Le modèle créé est automatiquement sauvegardé dans le dossier de préférence sélectionné.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_new.png">
</p>

<br>
 
### Dupliquer un modèle

Crée une copie du modèle dans le même dossier ou celui-ci se trouve. La copie est suffixée par « _copy ».  Si vous dupliquez à nouveau le même modèle d'origine sans avoir renommé la précédente copie, alors cette dernière sera écrasée par le nouveau fichier dupliqué.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_duplicate.png">
</p>

<br>

### Renommer un modèle

Permets de renommer le modèle et de redéfinir le dossier de destination.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_rename.png">
</p>

<br>

### Sauvegarder un modèle

Permets de sauvegarder le modèle dans le dossier sélectionné. Si vous aviez choisi un modèle du dossier Global (G) et que vous le sauvegardez dans votre dossier personnel (P), le modèle dans le dossier Global n’est pas déplacé dans le dossier personnel (P) mais est dupliqué dans ce dernier.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_save.png">
</p>

Vous pouvez réaliser un quick save en utilisant **option + clic (mac)** ou **alt + clic (window)**, cela aura pour effet de passer la confirmation et de sauvegarder le template sur son même emplacement.

<br>

### Supprimer un modèle

Cette fonctionnalité supprime le modèle sélectionné.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_delete.png">
</p>

<br>

### Recharger un modèle

Permets d’effacer des modifications en cours en rechargeant l’instance du modèle dans l’état où elle se trouvait lors de la dernière sauvegarde ou lors de son chargement si aucune sauvegarde n’a été faite entre temps.
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_reload.png">
</p>

<br>

### Protéger un modèle

Cette fonctionnalité rend inaccessibles les propriétés d’un modèle et donc permets d’éviter qu’elles soient modifiées malencontreusement.  
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_protect.png">
</p>

Une bannière est affichée lorsqu’un modèle est protégé.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_banner.png">
</p>

<br>

### Code d'un modèle

Cette fonctionnalité affiche sous forme de code les formules de chaque propriété présente dans la listbox avec leurs valeurs passées en paramètre. Ce code peut être copié pour être réutilisé dans vos applications si vous ne souhaitez pas passer par l’importation du modèle. Il sert également d’exemple pour la liste des formules.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_code.png">
</p>


# Marquage des propriétés modifiées
La listbox du lab marque en gras, les propriétés dont la valeur actuelle est différente de la valeur par défaut. En maintenant la touche « control » et en faisant un clic gauche sur la propriété, vous pouvez réinitialiser à sa valeur par défaut.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_markedProp.png">
</p>
  
