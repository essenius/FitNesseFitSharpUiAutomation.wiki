## Locators

Many of the functions use a search criterion to locate the control they act on. This criterion takes the form method:criterion. You can also specify a default method (Name, if not overridden via a Search By command), and then only use the criterion. The available methods are shown in the table below.

Search Method|Explanation
--|--
AccessKey|The access key character for the control
ClassName|The class name of the control
ControlType|Type of control, e.g. Button, TreeItem, Text, Document
HelpText|The help text string
Id|Automation ID property of the control
IsEnabled|Whether the control is enabled
IsPassword|Whether the control contains protected content
Name<br/>Caption|Name property of the control (which is usually the caption as well)
ProcessId|process ID (only relevant for windows)
WindowHandle|Native window handle

A default is taken if no method is specified. Unless `Search By` is used, the default is `Name`. If you only specify a colon, everything will match. Should you want to use a criterion with a colon in it, then explicitly use the search method.

You can also use more than one locator in a search; they will then be both applied (logical ‘and’). To separate locators use a double ampersand surrounded by two spaces (`&&`). 

Examples:
`| Select Item   | id:MainTab |`	                Selects an item with the Automation ID MainTab
`| Click Control | Cancel     |`	                Click the control named Cancel (default=Name).
`| Search By     | Id         |`	                Set default search method to Id
`| Select Item   | MainTab    |`	                Select the item with the automation ID MainTab 
`| Check       | Control Exists | Name:Note: |` 	Looks for a control named Note:
`|Click Control|ControlType:Button && Name:OK|`  	Look for a Button control named OK.
