The regexp-link type extracts a link from the data using only a regexp filter. If multiple results are found, the one with the highest version number is kept.

```JSON
"x86":{
  "rule_type": "regexp-link",
  "filter": "http.*windows/myapp-.*-x86\\.msi"
}
```