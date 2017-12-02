## Description of main features 

* _**Syntax highlighting**_

We introduced a basic support for syntax highlighting of ASP programs. 

* _**Editor layout and appearance**_

The user can customize layout and appearance of the “_Input_” and the “_Output_” fields of the IDE. The user can change theme and fonts of each part of the interface, independently. Moreover, size and position of the two fields are customizable as well. It’s worth noticing that the all the options are automatically saved in the Web Storage, in order to make the persistent also across different the current browser user sessions.

* _**Output highlighting**_     

When the user selects an element of the output (for instance, a predicate name), all the elements with the same “name” will be auto- matically highlighted. The user can dynamically play with such highlighting and, as a consequence, the analysis of the results might be dramatically simplified.

* _**Keyboard shortcuts**_     

There are a lot of shortcuts provided by Ace and also we add specific shortcuts to Save and Load files and to Run the logic program. For further information see this [_page._](https://github.com/DeMaCS-UNICAL/LoIDE/wiki/Shortcuts)

* _**Options**_      

Settings of LoIDE can be customized, along with the behaviour of the underlying systems of use. The user can select the logic programming language of choice; for each language, the solver to be used in order to run the program can be set as well. Moreover, specific options can be selected for each solver, with predefined typical settings available for the most common. There are also more general options; for instance, the user can ask to automatically run the program at the end of each statement, so that the output dynamically changes as the user is crafting the program; this increases the interaction with the system.

* _**Upload file**_     

In the right section you can drag and drop the file to upload, or you can manually select it by the button _choose file_.     
You can only upload one file at a time. If you upload a second file, and in particular a configuration file _(.json)_, all the previous configurations will be deleted and setted with the new one.     
Accept any type of file format, in particular, if the file is .json it will set the configuration, otherwise it will show on text editor.     
At the end of the completed upload, the section will be closed automatically.

* _**Download**_

You can download a configuration file _.json_ and inside we find, by default in json format, the solver options, program and output.    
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
It is possible to choose to save, apart from the option, or only input or only output.

* _**Multiple file support**_     

LoIDE support multiple files management: you can have more editors at the same time thanks to the tabs feature; you can add or delete them, but if you want to delete one of them, you have to confirm it (in order to avoid mistakes). If there is only one tab, you can delete it and will automatically add another.
In the solver options panel we find the possibility to execute more programs at the same time selecting which tab to execute. If none is selected, it will execute the program in the tab open.
The options of the tab in this panel, will automatically add or delete whenever you add or delete a tab in the main panel.