The css-html-version type extracts a version number from the inner html data of the elements matched by the css selector. The versioner filters are used to extract the version number from the match data.

```JSON
"x86":{
  "rule_type": "css-html-version",
  "selector": "[href$='myapp.html']",
  "baselink": "https://downloads.myappserver.net/win32/myapp-{{.version}}/myapp_{{.version}}_setup.exe"
}
```