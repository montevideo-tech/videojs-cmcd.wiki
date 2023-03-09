# CMCD Keys
#### This document provides information about the CMCD keys, how are them obtained, and the dificulty of doing so.

|Description|Key Name|Header Name|Type and Unit|How to obtain it's value|Difficulty|Comments|
|--|--|--|--|--|--|--|
|Buffer length|bl|CMCD-Request|Integer milliseconds | | |
|Deadline|dl|CMCD-Request|Integer milliseconds| | |
|Measured throughput|mtp|CMCD-Request|Integer kilobits per second (kbps)|| |
|Next object request|nor|CMCD-Request|String | | |
|Next range request|nrr|CMCD-Request|String of the form "\<range-start>-<range-end\>"| | |
|Startup|su|CMCD-Request|Boolean| | |
|Encoded bitrate|br|CMCD-Object|Integer kbps | | |
|Object duration|d|CMCD-Object|Integer milliseconds | | |
|Object type|ot|CMCD-Object|Token - one of [m, a,v,av,i,c,tt,k,o]| | |
|Top bitrate|tb|CMCD-Object|Integer Kbps| | |
|Buffer starvation|bs|CMCD-Status|Boolean | | |
|Requested maximum throughput|rtp|CMCD-Status|Integer kilobits per second (kbps) | | |
|Content ID|cid|CMCD-Session|String | If not specified it will be a hash of the MPD url |Difficult |Same decision was made on dash.js plugin
|Playback rate|pr|CMCD-Session|Decimal| "player.playbackRate()" method|Easy|
|Streaming format|sf|CMCD-Session|Token - one of [d,h,s,o]| "player.currentType()" method | Easy| I.E. 'application/x-mpegURL' is dash ('d')
|Session ID|sid|CMCD-Session|String| If not specified it will be a a function that create an universally unique identifiers (UUID)|Difficult |
|Stream type|st|CMCD-Session|Token - one of [v,l]| If the player's "duration" property is infinite then it's live, otherwise it's VOD  | Difficult |
|CMCD version|v|CMCD-Session|Integer |Currently there is only one version available which is version 1|Easy|