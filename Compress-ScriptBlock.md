```
NAME
    Compress-ScriptBlock
    
SYNOPSIS
    Compresss a script block
    
    
SYNTAX
    Compress-ScriptBlock [-ScriptBlock] <ScriptBlock> [[-Name] <String>] [-Anonymous] [-GZip] [-DotSource] [-NoBlock] 
    [[-OutputPath] <String>] [-PassThru] [<CommonParameters>]
    
    
DESCRIPTION
    Compresss a script block into a minified version of itself.
    
    Minified scripts remove documentation and minimize the spacing between statements.
    
    This makes scripts significantly smaller and less readable, and also makes them more embeddable.
    
    Additionally, Compress-ScriptBlock can -GZip the content to further compress the output.
    If -NoBlock is passed, the minified and compressed output will be returned in a single line.
    
    ScriptBlocks can be given a -Name, which will declare them as a variable.
    This will happen automatically when piping in a command.
    This can be avoided by passing -Anonymous.
    

RELATED LINKS

REMARKS
    To see the examples, type: "get-help Compress-ScriptBlock -examples".
    For more information, type: "get-help Compress-ScriptBlock -detailed".
    For technical information, type: "get-help Compress-ScriptBlock -full".
```