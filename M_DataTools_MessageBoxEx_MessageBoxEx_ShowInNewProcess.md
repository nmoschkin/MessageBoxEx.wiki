# MessageBoxEx.ShowInNewProcess Method 
 

Start the message box out-of-process to change visual styles.

**Namespace:**&nbsp;<a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx</a><br />**Assembly:**&nbsp;MessageBoxEx (in MessageBoxEx.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MessageBoxExResult ShowInNewProcess(
	MessageBoxExConfig config,
	bool visualStyles = true
)
```

**VB**<br />
``` VB
Public Shared Function ShowInNewProcess ( 
	config As MessageBoxExConfig,
	Optional visualStyles As Boolean = true
) As MessageBoxExResult
```


#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">DataTools.MessageBoxEx.MessageBoxExConfig</a><br />The <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">MessageBoxExConfig</a> object to use to configure the dialog box.</dd><dt>visualStyles (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to enable Visual Styles by calling <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.application.enablevisualstyles#System_Windows_Forms_Application_EnableVisualStyles" target="_blank">EnableVisualStyles()</a>.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a><br />A <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> value

## See Also


#### Reference
<a href="T_DataTools_MessageBoxEx_MessageBoxEx">MessageBoxEx Class</a><br /><a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx Namespace</a><br />