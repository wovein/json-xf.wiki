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

## Some scenarios

- transform messages to and from REST services to abstract/simplify/"standardize"/align with application model/normalize

### Samples

### A
From:
```json
{
   "date": "0239885435",
   "name": "boo"
}
```

To:
```json
{
   "lastModified": "20141201",
   "label": "boo"
}
```

Or (and, even) to:
```json
{
  "dcterms:date": "20141201",
  "dcterms:title": "boo"
}
```

Could add extra:
- LD context
- `"origin": "http://original/self"`

#### B

From:
```json
{   "name": { "first": "Homer", "last": "Simpson" } }
```

To:
```json
{ "fullName": "Simpson, Homer" }
```

#### C

From:
```json
{  "person": {
      "address": {
          "street": "123 elm str", 
          "city": "raleigh" } } }
```

To:
```json
{ "employee": {
      "name": "",
      "lastAddress": {},
      "startDate": "",
      "dateOfLastReview": "" } } 
```

## Some solution ideas

Explicit mapping option:
```json
{
  "label": {  "@from": "name" },
  "lastModified": { "@from": "date", "@xfrom": "toXSDDate($1)", "@xto": "fromXSDDate($1)" }
}
```

JSON-Template option:
```json
{
  "label" : "{{name}}",
  "lastModified" : "{{toXSDDate(date)}}"
}
```
or like this:
```json
{  "fullName": "{{name.last}}, {{name.first}}" }
```

JSON-LD context option:
```json
{
    "@context": {
      "name": {
         "@id": "http://example/output/label"
      },
      "date": {
         "@id": "http://purl.org/dc/terms/modified",
         "@type": "http://unix.com/#time"
      },
      "@schema": "example.org/input"
   }
}
```
^-- I can't find "@schema" in the json-ld docs (doesn't mean it's not there!)  
What's the intended purpose of it? 

I think we'd need a second context for the target object too ...
```json
{
   "@context": {
      "label" : {
         "@id": “http://example/output/label”
      },
      "date": {
         "@id": "http://purl.org/dc/terms/modified",
         "@type": "http://iso.org/#time-YYYYMMDD"
      }
   }
}
```
