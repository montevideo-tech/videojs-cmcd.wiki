# CMCD Keys
#### This document provides information about the CMCD keys, how they are obtained, the difficulty of doing so and if they are implemented or even required.

|Description|Key Name|Header Name|Type and Unit|How to obtain it's value|Comments and calculation|Easy / Diff|Implemented
|--|--|--|--|--|--|--|--|
|Buffer length|bl|CMCD-Request|Integer milliseconds | in tech() buffered().length, buffered().end(param) and currentTime() properties | Use the last saved segment index as a parameter that receives the end() method, and with the result, subtract it from the current time position of the player | Diff | No
|Deadline|dl|CMCD-Request|Integer milliseconds| "player.playbackRate()" method and buffer length calculation | (bufferLength / playbackRate) * 1000 | Diff | No
|Measured throughput|mtp|CMCD-Request|Integer kilobits per second (kbps)| in tech, vhs.systemBandwidth property | change the unit of systemBandwidth from bits to kbps | Easy | No
|Next object request|nor|CMCD-Request|String | in vhs, playlists.media, segments property | Use the property to find the segment that is being requested and keep the next one. The relative path is in segments[i].uri | Diff | No
|Next range request|nrr|CMCD-Request|String of the form "\<range-start>-<range-end\>"|Unknown |Unknown | Diff | No 
|Startup|su|CMCD-Request|Boolean| 'loadedmetadata' and 'waiting' events | Use the events to identify "due to startup" and "seeking" moments. Set the key without a value. Debt: find a method to identify "recovery after a buffer-empty event" | Diff | No  
|Encoded bitrate|br|CMCD-Object|Integer kbps | in vhs, playlists.media, attributes.BANDWIDTH property | The result will be given in bits per second, divide it by a 1000 so it's in Kilobits | Diff | No
|Object duration|d|CMCD-Object|Integer milliseconds | in vhs playlists.media, segments[].duration property|Indicate the number of the requested segment between the "[]" characters. The result will be given in seconds, multiply it by a 1000 so it's in milliseconds | Diff | No
|Object type|ot|CMCD-Object|Token - one of [m, a,v,av,i,c,tt,k,o]| Trim format from the requested object URL after the last "." | Compare it to all posible media files and .m3u8 | Diff | No
|Top bitrate|tb|CMCD-Object|Integer Kbps| The highest bandwidth possible in the manifest or playlists | Iterate all the bandwidth's from the manifest and compare them | Diff | No
|Buffer starvation|bs|CMCD-Status|Boolean | Unknown | Unknown | Diff | No
|Requested maximum throughput|rtp|CMCD-Status|Integer kilobits per second (kbps) | Unknown | Unknown | Diff | No 
|Content ID|cid|CMCD-Session|String | If not specified it will be a hash of the MPD/M3U8 URL|Same decision was made on dash.js plugin |Diff| No
|Playback rate|pr|CMCD-Session|Decimal| "player.playbackRate()" method | |Easy| No
|Streaming format|sf|CMCD-Session|Token - one of [d,h,s,o]| "player.currentType()" method | e.g. 'application/x-mpegURL' is dash ('d') | Easy | No
|Session ID|sid|CMCD-Session|String| A function that create an universally unique identifiers (UUID)| crypto.randomUUID() | Easy | No
|Stream type|st|CMCD-Session|Token - one of [v,l]| if "player.duration()" is infinite then it's live, otherwise it's VOD  |  | Easy | No
|CMCD version|v|CMCD-Session|Integer |Currently there is only one version available which is version 1 | Ommited according to CTA-5004 specs | Easy | Yes :)