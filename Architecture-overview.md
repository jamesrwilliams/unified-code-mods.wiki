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