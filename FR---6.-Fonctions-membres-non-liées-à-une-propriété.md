**Show**() et **Hide**() sont deux formules du composant qui ne sont pas directement liées à une propriété.

La méthode **Show**() permet de lancer la génération du Tip et de le rendre visible. 
 
La méthode **Hide**() permet de rendre le Tip invisible en appliquant éventuellement un effet de fade out s’il a été défini. Elle s’occupe également d’interrompre le ou les différents Worker(s) à l’œuvre si une animation était en cours.

**Export** (templateName  { ; TemplateFolderPath}) 
- Cette formule de créer un template de votre objet AJUI Tip dans un fichier au format JSON. La formule requiert en premier paramètre le nom à associer au template (nom du fichier). Un deuxième paramètre optionnel vous permet de spécifier le chemin de dossier, sinon il sera exporté dans le dossier par défaut (…/Ressources/AJUI_Tip_Templates/).
