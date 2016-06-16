The css-link type uses a css selector to get the relevant data extracts an then extracts the href attribute from the matches. The results are then filtered if the optional regexp filter is provided. If multiple results are found, the one with the highest version number is kept.

```JSON
"x86":{
  "rule_type": "css-link",
  "filter": "^http.*win32.*$",
  "selector": "a[href$='x86.zip']"
}
```