# Listbox

Si l’on désire afficher une info-bulle sur un élément (cellule, en-tête, rangée, pied de colonne, etc.) d’une lisbox on utilisera le ciblage par l’emploi de coordonnées au lieu du nom de l’objet cible. 

Concernant la récupération des coordonnées, nous vous conseillons de récupérer les valeurs Mouse X et Mouse Y sur le clic sur la listbox pour ensuite déterminer la cellule pointée. Une fois le calcul réalisé, vous pourrez définir les coordonnées de la cellule pour générer l’info-bulle. Un exemple vous est fourni avec l’application de test **AJUI_Tip_Lab**.


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_listbox.png">
</p>

# Multipages

Nous allons traiter ici le cas ou votre formulaire comprend plusieurs pages et que vous désirez afficher des info-bulles sur différentes pages.

Concrètement rien de changé par rapport aux prérequis habituels. Il faudra simplement prendre la précaution de dupliquer l’objet sous-formulaire « AJUI_Tip_sf » sur chacune des pages et d'ajouter le suffixe "_page" + numéro de page. (Exemple : AJUI_Tip_sf_page2 pour la page 2). Cette règle ne s'applique pas à la page 1 qui conserve le nom initial « AJUI_Tip_sf ».

Faites attention à toujours bien générer vos info-bulles dans le bon contexte de page. Par exemple, si vous générer sur la méthode de chargement du formulaire votre info-bulle et qu’ensuite vous enchainer sur un changement de page, il y aura un problème car le composant l’aura créée dans la première page mais pas dans la page ouverte courante.


# Sous-formulaires

Dans ce chapitre nous traitons de l’utilisation des info-bulles associées à un objet cible inclut dans un sous-formulaire. Ce cas de figure est assez simple à traiter. 

NB: Il est important de comprendre que l’objet sous-formulaire « AJUI_Tip_sf » doit absolument être au niveau du formulaire principal afin de pouvoir être totalement visible et au premier plan.

Une fois défini, le composant se chargera de remonter les informations de l’info-bulle au premier niveau afin que celle-ci apparaisse dans son contexte. 

### Aperçu sur trois niveaux :


<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Tip_subform.png">
</p>

# Utilisation de la commande Form de 4D dans un sous-formulaire

Il est possible d'associer l’objet **Form** de 4D dans le contexte du sous-formulaire du Tip. Pour cela, vous **DEVEZ** définir `Form.tip_sf_details:=new object ( )` dans le formulaire principal dans lequel le Tip sera affiché. Vous pouvez ensuite ajouter toutes les propriétés donc vous avez besoin à cet objet. Une fois cela fait, il est possible de communiquer via cet attribut entre le formulaire principal et le sous-formulaire chargé dans le Tip.
