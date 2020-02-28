# Overview

The **AJUI_Tip** component is delivered with the **AJUI_Tip_Lab** application. This productivity application, provided with its source code on Github, is intended to become your creative and test laboratory for the implementation of the **AJUI_Tip** component.

**AJUI_Tip_Lab** is aimed at facilitating the integration of the "AJUI_Tip" component into your application. The three main advantages are:
1. It shortens the development time required to define your Tips. 
2. It allows a dynamic visual rendering of your Tips.
3. It offers a simple and fast management of your different models that can be imported into your own applications that use the **AJUI_Tip** component.

The Lab provides you with a graphical interface that exposes all properties with a dynamic display of the result.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_view.png">
</p>
 
Once you have obtained the expected graphical representation of your Tip, all you have to do is to save it as a template.

The Lab will allow you to create as many templates as you wish. It is supplied with a fairly large number of basic templates and covers a wide range of Tip types. You can duplicate these to make them available and thus serve as a basis for your own templates. 

The application also provides you several HDI forms (How Do I) presenting different contexts of use of the **AJUI_Tip** component.


# The templates

A template represents an instance of **AJUI_Tip**. The Lab allows you to access the different properties of this instance and modify their values. 

To be able to manipulate these properties, the Lab offers a dynamic listbox containing the values of these properties. The user can interact with the listbox to modify these values as he would with the 4D form editor's property list window.

Some properties are associated with alternative buttons allowing you to open the color palette or to select a file path for images for example.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_Lb.png">
</p>

## Preview

The lab is divided into three distinct parts.
The first part concerns model management, including storage, creation, backup, deletion, etc.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesBar.png">
</p>

The second part allows you to edit the different properties of your models. 
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_properties.png">
</p>

The last part is the display area of the dynamic Tip.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_resultArea.png">
</p>

## Storage
The basic templates are stored in the /Resources/AJUI_Tip_Templates folder in the Lab application's resource folder. The templates in this folder are labeled with the suffix"(G)" in the template selection menu.

Two other folder locations are available for storing your templates: the Personal folder path (P) and the Shared folder path (S), which you can define at your convenience. 

The Lab generates a preference file allowing you to change the paths to these two folders (the file is saved in your computer's preference folder).

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesPath.png">
</p>
 
Each time the Lab is launched, the application will check the preference file in order to recover the different templates present in the folders indicated in your preference file.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templateList.png">
</p>

A filter is available, if you want to reduce the list of templates to a specific folder.
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_filter.png">
</p>

## Template management

The Lab features eight buttons that allow you to manage your templates. The function of each of these buttons is indicated by a Tip that is displayed when the mouse hovers over them. 

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_templatesTip.png">
</p>
 
We will describe here what each of these features is used for.

<br>

### New Template

This feature allows you to create a new model. The created template is automatically saved in the selected preference folder.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_new.png">
</p>

<br>
 
### Duplicate Template

Creates a copy of the template in the same folder where it is located. The copy is suffixed as "_copy".  If you duplicate the same template again without renaming its copy, it will be overwritten by the new duplicated file.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_duplicate.png">
</p>

<br>

### Rename Template

Allows you to rename the template and its specific folder if it has one.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_rename.png">
</p>

<br>

### Save Template

Allows you to save the template in the selected preference folder. If you had chosen a template from the Global folder (G) and save it in your personal folder (P), the template in the Global folder is not moved to the personal folder (P) but is duplicated in the latter.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_save.png">
</p>

You can make a quick save using **option + click (mac)** or **alt + click (window)**, this will pass the confirmation and save the template in the same location.

<br>

### Delete a Template

This will delete the selected template.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_delete.png">
</p>

<br>

### Reload a Template

Allows you to clear current changes by reloading the template instance in the state it was in when it was last saved or when it was loaded if no saving has been made in the meantime.
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_reload.png">
</p>

<br>

### Protect a Template

This will make the properties of a model inaccessible and thus prevent them from being accidentally modified.  
 
<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_protect.png">
</p>

A banner is displayed when a template is protected.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_banner.png">
</p>

<br>

### Template in code form

This feature displays in code form the formulas of each property present in the listbox with their values passed as parameters. This code can be copied for future use in your applications if you do not want to import the model. It is also used as an example for the list of formulas. 

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_code.png">
</p>


# Marking modified properties

The lab listbox marks properties in bold when the current value is different from the default value. By holding down the control key and left clicking on the property, you can set it back to its default value.

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Tip/blob/master/wikiMedia/Lab/Lab_markedProp.png">
</p>
  
