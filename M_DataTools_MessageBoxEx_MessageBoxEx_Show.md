# MessageBoxEx.Show Method (MessageBoxExConfig)
 

Shows a message box according to a <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">MessageBoxExConfig</a> object. Custom return values will be found in the <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">MessageBoxExConfig</a> object after the dialog box closes. This method allows more flexibility in how your dialog box behaves.

**Namespace:**&nbsp;<a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx</a><br />**Assembly:**&nbsp;MessageBoxEx (in MessageBoxEx.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MessageBoxExResult Show(
	MessageBoxExConfig config
)
```

**VB**<br />
``` VB
Public Shared Function Show ( 
	config As MessageBoxExConfig
) As MessageBoxExResult
```


#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">DataTools.MessageBoxEx.MessageBoxExConfig</a><br />The <a href="T_DataTools_MessageBoxEx_MessageBoxExConfig">MessageBoxExConfig</a> object to use to configure the dialog box.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a><br />A <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> value

## See Also


#### Reference
<a href="T_DataTools_MessageBoxEx_MessageBoxEx">MessageBoxEx Class</a><br /><a href="Overload_DataTools_MessageBoxEx_MessageBoxEx_Show">Show Overload</a><br /><a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx Namespace</a><br />