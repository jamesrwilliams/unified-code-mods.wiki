## Overall Flow

```mermaid
flowchart TD
    start(["Entry"])
    start-->settings["Options + ChangeFiles"]
    settings-->loopOneStart    
    loopOneStart[/forEach Change in Changefile\]
    loopOneStart-->source
    source["source target files based on settings and filters"]
    source-->loopTwoStart
    loopTwoStart-->process
    process-->loopTwoEnd
    loopTwoEnd-->loopOneEnd
    process["Process change via inteceptor"]
    loopOneEnd[\END changeFile Loop/]
    loopTwoStart[/forEach file in target files\]
    loopTwoEnd[\END targetFile Loop/]
    loopOneEnd-->finished
    finished([This is the text in the box])
```

## Project Term Definitions 

| Term        | Description |
|-------------|-------------|
| `Processor` | These are the functions that wrap Unified AST and apply, via plugins, apply the changes per file type |
| `Interceptor` | Each `Processor` has an `Interceptor` for that target file type which handles the modifications |
| `Modifier` | A Modifier is used in an `Interceptor` to preform actions on a particular entity for that file type. e.g. the Attribute Modifier for the HTML Interceptor | 