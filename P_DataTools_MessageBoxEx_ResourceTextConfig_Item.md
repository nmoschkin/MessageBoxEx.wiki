# ResourceTextConfig.Item Property 
 

Gets or sets the resource key to use for the specified index. For localization, each member of <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> has a default resource key associated with it. Use this indexer to set a different value.

**Namespace:**&nbsp;<a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx</a><br />**Assembly:**&nbsp;MessageBoxEx (in MessageBoxEx.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public string this[
	MessageBoxExResult index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As MessageBoxExResult
) As String
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="T_DataTools_MessageBoxEx_MessageBoxExResult">DataTools.MessageBoxEx.MessageBoxExResult</a><br /><a href="T_DataTools_MessageBoxEx_MessageBoxExResult">MessageBoxExResult</a> enumeration value</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A string representing a resource key

## See Also


#### Reference
<a href="T_DataTools_MessageBoxEx_ResourceTextConfig">ResourceTextConfig Class</a><br /><a href="N_DataTools_MessageBoxEx">DataTools.MessageBoxEx Namespace</a><br />