# MessageBoxEx.Show Method (String, String, IEnumerable(MessageBoxExButton), MessageBoxExIcons, Object)
 

Shows a message box with a message, title, custom buttons, and a standard icon.

**Namespace:**&nbsp;<a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx</a><br />**Assembly:**&nbsp;MessageBoxEx (in MessageBoxEx.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MessageBoxExResult Show(
	string message,
	string title,
	IEnumerable<MessageBoxExButton> buttons,
	MessageBoxExIcons icon,
	out Object customResult
)
```

**VB**<br />
``` VB
Public Shared Function Show ( 
	message As String,
	title As String,
	buttons As IEnumerable(Of MessageBoxExButton),
	icon As MessageBoxExIcons,
	<OutAttribute> ByRef customResult As Object
) As MessageBoxExResult
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Text to display in the dialog box</dd><dt>title</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Title of the dialog box</dd><dt>buttons</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_DataTools_MessageBoxEx_MessageBoxExButton">MessageBoxExButton</a>)<br />An <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">IEnumerable(T)</a> of <a href="T_DataTools_MessageBoxEx_MessageBoxExButton">MessageBoxExButton</a> objects</dd><dt>icon</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExIcons">DataTools.MessageBoxEx.MessageBoxExIcons</a><br />A standard <a href="T_DataTools_MessageBoxEx_MessageBoxExIcons">MessageBoxExIcons</a> value</dd><dt>customResult</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />The result of the button that was pressed</dd></dl>

#### Return Value
Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a><br />A <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> value

## See Also


#### Reference
<a href="T_DataTools_MessageBoxEx_MessageBoxEx">MessageBoxEx Class</a><br /><a href="Overload_DataTools_MessageBoxEx_MessageBoxEx_Show">Show Overload</a><br /><a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx Namespace</a><br />