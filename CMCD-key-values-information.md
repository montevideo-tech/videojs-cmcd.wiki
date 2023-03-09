# CMCD Keys
#### This document provides information about the CMCD keys, how are them obtained, and the dificulty of doing so.

|Description|Key Name|Header Name|Type and Unit|How to obtain it's value|Difficulty|
|--|--|--|--|--|--|
|Buffer length|bl|CMCD-Request|Integer milliseconds | | |
|Deadline|dl|CMCD-Request|Integer milliseconds| | |
|Measured throughput|mtp|CMCD-Request|Integer kilobits per second (kbps)|| |
|Next object request|nor|CMCD-Request|String | | |
|Next range request|nrr|CMCD-Request|String of the form "- "| | |
|Startup|su|CMCD-Request|Boolean| | |
|Encoded bitrate|br|CMCD-Object|Integer kbps | | |
|Object duration|d|CMCD-Object|Integer milliseconds | | |
|Object type|ot|CMCD-Object|Token - one of [m, a,v,av,i,c,tt,k,o]| | |
|Top bitrate|tb|CMCD-Object|Integer Kbps| | |
|Buffer starvation|bs|CMCD-Status|Boolean | | |
|Requested maximum throughput|rtp|CMCD-Status|Integer kilobits per second (kbps) | | |
|Content ID|cid|CMCD-Session|String | We use a hash function in case that the cid is not specified |Difficult |
|Playback rate|pr|CMCD-Session|Decimal| We have to access the "playBackRate()" method of the player |Easy|
|Streaming format|sf|CMCD-Session|Token - one of [d,h,s,o]| We have to access the "currentType()" method of the player | Easy|
|Session ID|sid|CMCD-Session|String| We use a function that create an universally unique identifiers (UUID) in case that the sid is not specified|Difficult |
|Stream type|st|CMCD-Session|Token - one of [v,l]| We look the property "duration" of the player. If it is infinty it is live, otherwise is VOD  | Difficult |
|CMCD version|v|CMCD-Session|Integer |Nowadays is only one version available |Easy|