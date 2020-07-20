## Description of main features 

### _Open project or multiple text files_

In the right section, you can drag and drop the file to open, or you can manually select it by the button choose file.

It's possible to open multiple files, but you can open one configuration file (_.json_) at a time. If you open a second configuration file all the previous configurations will be deleted and set with the new one. When you open multiple files in LoIDE it opens each file in different tabs with its content.
It accepts any type of file format, in particular, if the file is _.json_ it will set the configuration, otherwise, it will show on the text editor.
At the end of the completed upload, the section will be closed automatically.

### _Save project_

The user can download a configuration file .json and inside we find, by default in JSON format, the solver options, programs and output.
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

### _Share project_

It’s possible to share the project via URL from share popover clinking on the Share button. LoIDE will generate an URL that will contain all the programs of each tab with its names the language and the solver used. The link can be copied simply by clicking the copy button on the right. Once the user opens the link, it will open the LoIDE web page with the text loaded on the first tab. To avoid having a long URL to be shared we used the [is.gd](https://is.gd) URL shortening service.

### _Run Options Panel_

Run options of LoIDE can be customized, along with the behavior of the underlying systems of use. The options that the user can interact are:

* language: possibility to change the language (now support only ASP language);

* solver: possibility to change the solver for the executions of logic programs;

* executor: possibility to change the executor witch contains the solvers;

* solver options: Possibility to add one or more options solver contemporary for the executions of logic programs. Specific options can be selected for each solver, with predefined typical settings available for the most common.

* run automatically: Possibility to automatically run programs at the end of each statement, so that the output dynamically changes as the user is crafting the program; this increases the interaction with the system.

* choose tab to execute: Possibility to select multiple tabs to run together as if they were a single program. If none is selected, it will execute the program in the open tab. The tabs reference will be automatically added or deleted whenever the user adds or deletes a tab in the main panel.

* reset options: Reset the options to the default values, deleting all the solver options if they have been added.

### _Multiple Tab editor support_

LoIDE supports multiple files management: you can have more editors at the same time thanks to the tabs feature; you can add or delete them, but if you want to delete one of them, you have to confirm it (to avoid mistakes).

For each tab, you can do some actions listed in a dropdown displayed when clicked the actions button near the tab name or simply doing a right-click on the tab name:
 - _Run_: run the tab.
 - _Rename Tab_: it changes the name of the tab.
 - _Duplicate_: it creates another tab with the same content.
 - _Save content_: It creates a _.txt_ file with the tab's content and it  will have the name "LogicProgram_ _NameTab_" where _NameTab_ is the name of the current tab opened
 - _Delete_: it deletes the tab.
 
### _Autocomplete and Snippets_

LoIDE offers autocomplete and snippets for supported languages. That is useful to write logic programs faster and more accurately.
See the [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Languages-Supported) of supported languages for further details.

### _Syntax highlighting_

LoIDE offers basic support for syntax highlighting for supported languages programs. 
See the [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Languages-Supported) of supported languages for further details.

### _Keyboard shortcuts_

There are a lot of shortcuts provided by Ace and also we add specific shortcuts to Save and Open files and to Run the logic programs. For further information see this [page](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Keyboard-Shortcuts).

### _Toolbar_
LoIDE has a toolbar in the main panel that has many buttons with useful functionalities to the opened tab:
* Download content: It creates a _.txt_ file with the tab's content and it  will have the name "LogicProgram_ _NameTab_" where _NameTab_ is the name of the current tab opened
* Copy: copy the selected content or if you didn't select anything it copies all the current row
* Cut: cut the selected content or if you didn't select anything it copies all the current row
* Paste: it pastes text from the clipboard. _Note: it uses the [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API) and not all the browser supports it_
* Search/replace: it opens the ace editor search/replace box.
* Undo: undo changes that have been made to the editor
* Redo: restores the changes that were made to the editor

### _Editor layout and appearance_

The user can customize the layout and appearance of the editor and the output panel of the IDE clicking the Appearance button on the navbar.
The user can change the theme and fonts sizes of the editor and the font size of the Output panel.
The user can also activate and disable the dark mode.

It’s worth noticing that all the options are automatically saved in the Web Storage, in order to make the persistent also across different the current browser user sessions.

### _Output highlighting_
When the user selects an element of the output (for instance, a predicate name), all the elements with the same “name” will be automatically highlighted. The user can dynamically play with such highlighting and, as a consequence, the analysis of the results might be dramatically simplified.

### _Download output content_
Clicking the download button LoIDE creates a _.txt_ file with the output. The file name will be "LoIDE_output".
