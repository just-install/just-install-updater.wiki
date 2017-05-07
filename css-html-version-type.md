The css-html-version type extracts a version number from the inner html data of the elements matched by the css selector. The version extraction filters are used to extract the version number from the data. If more than one result is found, the one with the highest version number is kept.

```JSON
"x86":{
  "rule_type": "css-html-version",
  "selector": "[href$='myapp.html']",
  "baselink": "https://myappserver.net/{{.version}}/myapp_{{.version_}}_setup.exe"
}
```