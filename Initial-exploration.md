## What should json-xf be?

How about:  
**NOT** JSON-SLT (JSON version of XSLT) but something simple built for JSON, optimized for big data loads and adding -LD context.

## Some research about the current state-of-the-art

Existing solutions:

| Name | Tech | Notes | 
| ---- | ---- | ----- |
| [JSON2JSON][1] | Node | |
| [node-transfuse][2] | Node | |
| [JOLT][3] | Java + template-like language | |
| [JsonT][4] | | Transform JSON to anything, not optimized for JSON<->JSON |
| [JsonPath][5] | | Like XPath |

[1]: https://github.com/joelvh/json2json
[2]: https://github.com/substack/node-transfuse
[3]: https://github.com/bazaarvoice/jolt
[4]: http://goessner.net/articles/jsont/
[5]: http://goessner.net/articles/JsonPath/

Also, there's an informative topic on stackoverflow:  
<http://stackoverflow.com/questions/1618038/xslt-equivalent-for-json>

