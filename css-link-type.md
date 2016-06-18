The css-link type uses a css `selector` to get the relevant elements on the page. If the optional regexp `filter` is provided. links are then extracted from a specific attribute of the remaining elements. By default, the *href* attribute is used, but it can be specified by providing the optional `link_attribute` setting. If multiple results are found, the one with the highest version number is kept.

 then extracts the href attribute from the matches. 

##### Example 1
```JSON
"x86":{
  "rule_type": "css-link",
  "selector": "#downloadButton2"
}
```
##### Example 2
```JSON
"x86":{
  "rule_type": "css-link",
  "selector": "option[value*='win32'][value$='.exe']",
  "link_attribute": "value"
}
```
##### Example 3
```JSON
"x86":{
  "rule_type": "css-link",
  "selector": "[href$='.exe']",
  "filter": "^.*rubyinstaller-(?:[0-9]*(?:\\.[0-9]+)*[a-z]?)\\.exe"
}
```