## Overall Flow

> Until GitHub supports MermaidJS in wikis you can see this diagram on [mermaid.live](https://mermaid.live/edit#pako:eNptUj1vwjAQ_SuWp6KC2DN0KelUlUqwxRmMfUmsJnZkOwWE-O89x4YE0SjDfbx39-4lFyqMBJrRqjVH0XDryX7DNMHHecxeCkZz7e2Z0XIxq69Wbw68V7p2iNj2XhntyCt5b7iu4UO14JCRCAmInNaYfqthF0aEVgTMq8W6MjbnokmjiNIpqnAoY-UzJWgxgxWQ1o0xqooBQUgNngS6IwfuQBKj76II1zL0PNiZ4pGZ9O6PZlwzLb5VENBbI8C52EvJxMu1fGBhPplwbyYaKv6OERHx9F_F8XwPAnpv7F3dxC8Yy782CR5MJ5_YW5fPUidbgw_B1LktD7ZGnWl0RP07OkrAeyqllWsgXXPLXop9oxzB1zf4EeDkx60YH8ypXNAl7cB2XEn8-S6Byig2O2A0w1By-8Mo01fEDb3kHnKp0ASaVbx1sKR88GZ31oJm3g5wA20Ury3vEur6B0we_SA)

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