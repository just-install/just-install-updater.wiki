The json-link type traverses a JSON object and returns the values of all properties named `selector` to get the relevant data. Then, the results are passed through the optional regexp `filter`, if provided. If multiple results are found, the one with the highest version number is kept.

##### Example 
```JSON
"x86":{
  "rule_type": "json-link",
  "selector": "browser_download_url"
}
```