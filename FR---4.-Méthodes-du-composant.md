**New AJUI_Tip** ( {temp_obj} ) -> object
- Cette méthode retourne une variable objet qui représente une instance d’AJUI Tip. Elle contient l’ensemble des propriétés et leurs valeurs par défaut ainsi que les formules (fonctions membres) pour les manipuler. Il est possible de lui passer en paramètre un objet afin d’importer un template d’AJUI Tip (fichier JSON). L’objet attend comme propriétés :
  - templateName : Corresponds au nom du fichier JSON à importer (template). Si le fichier n’est pas trouvé, la méthode retournera une nouvelle instance d’AJUI Tip.
  - templatePath (optionnel) : Vous pouvez préciser un chemin pour récupérer le fichier sinon, le composant cherchera dans le dossier par défaut se trouvant dans les ressources de la base hôte (…/Ressources/AJUI_Tip_Templates/). Vous pouvez utiliser "#" pour désigner le dossier de ressources de 4D dans votre chemin.


**AJUI_Tip** ( {temp_obj} ) -> classe
- Cette méthode remplace New AJUI_Tip à partir de la V18R3, elle permet de retourner la classe Tip. Les fonctions de la classe sont identiques aux formules. Il est possible de lui passer en paramètre un objet afin d’importer un template d’AJUI Tip (fichier JSON). L’objet attend comme propriétés :
  - templateName : Corresponds au nom du fichier JSON à importer (template). Si le fichier n’est pas trouvé, la méthode retournera une nouvelle instance d’AJUI Tip.
  - templatePath (optionnel) : Vous pouvez préciser un chemin pour récupérer le fichier sinon, le composant cherchera dans le dossier par défaut se trouvant dans les ressources de la base hôte (…/Ressources/AJUI_Tip_Templates/). Vous pouvez utiliser "#" pour désigner le dossier de ressources de 4D dans votre chemin.


**AJUI_Tip_info** () -> string 
- Cette méthode retourne le numéro de version du composant lorsqu’il a été compilé.

**AJUI_Tip_loadTemplates** ( {folderPath} ) -> collection
- Cette méthode permet de charger tous les fichiers modèle contenu dans un répertoire. Elle retourne le contenu du fichier sous forme de collection d’objet Tip. Il est possible d’y passer le chemin du dossier en paramètre, si ce n’est pas le cas, la méthode utilisera le chemin par défaut (voir la méthode AJUI_Tip_saveTemplate)

**AJUI_Tip_clearCache** ()
- Cette méthode vous permet de faire un nettoyage des instances stockées en interne dans une variable interprocess. **Cela est important afin de libérer de la mémoire**. Nous vous recommandons de le faire lors ce que vous fermez le process qui contient le ou les formulaires qui affiche des info-bulles. Cette méthode nettoie les instances du process courant seulement.