## Overall Flow

> Until GitHub supports MermaidJS in wikis you can see this diagram on [mermaid.live](https://mermaid.live/edit#pako:eNptUj1vwjAQ_SuWp6KC2Bm6lHSqSiXY4gzGuSRWiR3ZlwJC_PeeY0OCaJThPt67e_eSC1e2BL7i1cEeVSMdst1aGEaPR8pecsEzg-4seDGb1BeLNw-I2tSeEJsOtTWevbL3RpoaPvQBPDESIQGJc7C22xjYhhGhFQHTar6srMukatIopk2KKhoqRPFMCVps7xSkdUNMqmLACFIDskD3bC89lMyauygmTRl6CG6ieGAmvbujHdaMi28VAnTOKvA-9lIy8jJTPrAoH024NxONFH_HiKl4-q-WdD6Cgg6tu6sb-bkQ2dc6wYPp7JN6y-JZ6mhr8CGYOrXlwdaoM42OqH9HRwl0T6WN9g2ka27ZS75rtGf0YkMfAU44bKV4b0_FjM95C66VuqSf7xKoglOzBcFXFJbS_QguzJVwfVdKhKzUZAJfoethzmWPdns26pZHzFrL2sk2Fq9_Vdj8ig0)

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