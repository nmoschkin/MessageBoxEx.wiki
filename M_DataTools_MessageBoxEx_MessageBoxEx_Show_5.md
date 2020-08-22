# MessageBoxEx.Show Method (String, String, String, MessageBoxExType, MessageBoxExIcons, Boolean)
 

Shows a message box with a message, title, standard buttons, a standard icon, and an option toggle.

**Namespace:**&nbsp;<a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx</a><br />**Assembly:**&nbsp;MessageBoxEx (in MessageBoxEx.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MessageBoxExResult Show(
	string message,
	string title,
	string optionText,
	MessageBoxExType type,
	MessageBoxExIcons icon,
	out bool optionResult
)
```

**VB**<br />
``` VB
Public Shared Function Show ( 
	message As String,
	title As String,
	optionText As String,
	type As MessageBoxExType,
	icon As MessageBoxExIcons,
	<OutAttribute> ByRef optionResult As Boolean
) As MessageBoxExResult
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Text to display in the dialog box</dd><dt>title</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Title of the dialog box</dd><dt>optionText</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Option toggle button message</dd><dt>type</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExType">DataTools.MessageBoxEx.MessageBoxExType</a><br />A standard <a href="T_DataTools_MessageBoxEx_MessageBoxExType">MessageBoxExType</a> value</dd><dt>icon</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExIcons">DataTools.MessageBoxEx.MessageBoxExIcons</a><br />A standard <a href="T_DataTools_MessageBoxEx_MessageBoxExIcons">MessageBoxExIcons</a> value</dd><dt>optionResult</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />The result of the option toggle button</dd></dl>

#### Return Value
Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a><br />A <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> value

## See Also


#### Reference
<a href="T_DataTools_MessageBoxEx_MessageBoxEx">MessageBoxEx Class</a><br /><a href="Overload_DataTools_MessageBoxEx_MessageBoxEx_Show">Show Overload</a><br /><a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx Namespace</a><br />