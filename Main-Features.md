## Description of main features 

### _Upload file_

In the right section you can drag and drop the file to upload, or you can manually select it by the button choose file.

You can only upload one file at a time. If you upload a second file, and in particular a configuration file (_.json_), all the previous configurations will be deleted and setted with the new one.
Accept any type of file format, in particular, if the file is _.json_ it will set the configuration, otherwise it will show on text editor.
At the end of the completed upload, the section will be closed automatically.

### _Download project_

The user can download a configuration file .json and inside we find, by default in json format, the solver options, programs and output.
Example:
```javascript
{
  "language": "asp",
  "engine": "dlv",
  "option": [
    {
      "name": "filter",
      "value": [
        "text"
      ]
    }
  ],
  "runAuto": "true",
  "tab": [
    "editor1"
  ],
  "program": "text(1). text(2). test(5)",
  "output": "{text(1), text(2)}"
}
```
It is possible to choose to save, apart from the option, only the output.

### _Run Options Panel_

Run options of LoIDE can be customized, along with the behaviour of the underlying systems of use. The options that the user can interact are:

* language: possibility to change the language (now support only ASP language);

* solver: possibility to change the solver for the executions of logic programs;

* solver options: Possibility to add one or more options solver contemporary for the executions of logic programs. Specific options can be selected for each solver, with predefined typical settings available for the most common.

* run automatically: Possibility to run automatically programs at the end of each statement, so that the output dynamically changes as the user is crafting the program; this increases the interaction with the system.

* choose tab to execute: Possibility to select multiple tabs to run together as if they were a single program. If none is selected, it will execute the program in the open tab. The tabs reference will be automatically added or deleted whenever the user adds or deletes a tab in the main panel.

* reset options: Reset the options to default value, deleting all the solver options if they have been added.

### _Multiple Tab editor support_

LoIDE support multiple files management: you can have more editors at the same time thanks to the tabs feature; you can add or delete them, but if you want to delete one of them, you have to confirm it (in order to avoid mistakes).

### _Rename Tab_

With right mouse click on the tab is possible to change the name of the tab.
 
### _Autocomplete and Snippets_

LoIDE offer autocomplete and snippets for supported languages. That is useful to write logic programs faster and more accurate.
See the [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Languages-Supported) of supported languages for further details.

### _Syntax highlighting_

LoIDE offer a basic support for syntax highlighting for supported languages programs. 
See the [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Languages-Supported) of supported languages for further details.

### _Keyboard shortcuts_

There are a lot of shortcuts provided by Ace and also we add specific shortcuts to Save and Load files and to Run the logic programs. For further information see this [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Keyboard-Shortcuts).

### _Toolbar_
LoIDE has a toolbar in the main panel that has many buttons with useful functionalities to the opened tab:
* undo: undo changes that have been made to the editor
* redo: restores the changes that were made to the editor
* run this tab: the program on the opened tab will be executed
* share: it will open a popover where the user can share the logic program with URL or download a text file the logic program inside.

### _Download Tab Content_

It’s possible to download the logic program on the editor from share popover. It will create a _.txt_ file and will have the name "LogicProgram_ _NameTab_" where _NameTab_ is the name of the tab opened

### _Share Tab Content With URL_

It’s possible to share the logic program on the editor via URL from share popover. LoIDE will generate an URL that will contain the content of the editor. Once the user opens the link, it will open the LoIDE web page with the text loaded on the first tab.

### _Editor layout and appearance_

The user can customize layout and appearance of the “Input” and the “Output” fields of the IDE.
The user can change theme and fonts of each part of the interface, independently.
The user can also activate and disable the dark mode.

Moreover, size and position of the two fields are customizable as well. It’s worth noticing that the all the options are automatically saved in the Web Storage, in order to make the persistent also across different the current browser user sessions.

### _Output highlighting_
When the user selects an element of the output (for instance, a predicate name), all the elements with the same “name” will be automatically highlighted. The user can dynamically play with such highlighting and, as a consequence, the analysis of the results might be dramatically simplified.
