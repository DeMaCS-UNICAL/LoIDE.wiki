## Description of main features 
* _Upload file_     

In the right section you can drag and drop the file to upload, or you can manually select it by the button _choose file_.     
You can only upload one file at a time. If you upload a second file, and in particular a configuration file _(.json)_, all the previous configurations will be deleted and setted with the new one.     
Accept any type of file format, in particular, if the file is .json it will set the configuration, otherwise it will show on text editor.     
At the end of the completed upload, the section will be closed automatically.

* _Download_

You can download a configuration file _.json_ and inside we find, by default in json format, the solver options, program and output.    
Example:     
```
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

* _Tabs_     
  
There is the possibility to have more editor open contemporarily thanks to the tabs, to add or delete them, with the difference that if you want to delete one of them, you have to confirm it. If there is only one tab, you can delete it and will automatically add another.     
In the solver options panel we find the possibility to execute more programs at the same time selecting which tab to execute. If none is selected, it will execute the program in the tab open.     
The options of the tab in this panel, will automatically add or delete whenever you add or delete a tab in the main panel.