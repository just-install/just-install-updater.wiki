An update rule is a set of urls, settings and filters that allow retrieving the latest download link for an app. It is written in JSON format and located in the [update-rules.json](https://github.com/guiweber/just-install-updater/blob/master/update-rules.json) file. A rule is composed of several items:

1. **updater:** contains the instructions to update the download link.
1. **versioner:** contains the instructions to update the version number.
1. **url:** Points to the url where the data needed by the updater can be retrieved. The URL should only be defined there if all architectures (x86/x64) can be updated from a single URL. If not, the architecture specific urls are defined within the updater.
1. **forceHTTPS:** define as true if the download links should be changed to HTTPS after being retrieved.

Note that the entry name must match that of the entry in the just-install registry for the same app.


```JSON
"myapp": {
  "url": "https://myapp.com/download/",
  "forceHTTPS": true,
  "updater": {...},
  "versioner": {...}
}
```

#### Updater
The updater dictates how to get and process the data needed to update the registry. It contains one entry for each architecture, and must reflect the architectures present in the just-install registry file [(just-install.json)](https://github.com/lvillani/just-install/blob/master/just-install.json) for each app.
```JSON
"x86":{...},
"x86_64":{...}
```

Each entry contains some of the following elements, depending on the [rule type](https://github.com/guiweber/just-install-updater/wiki/Rule-types):

1. **rule_type:** the type of the rule
1. **url:** optional architecture specific url
1. **selector:** css selector used to select the relevant items on the pages
1. **link_attribute:** the attribute from which to retrieve the link (default: "href")
1. **filter:** regexp filter used to filter the results
1. **baselink:** universal download url in which the version number can be inserted

#### Versioner
The versioner is what allows extracting the version number from the data. It contains the following items:

1. **rule type:** Use "from-link" for link type rules, and "from-data" for version type rules. 
1. **extractor:** Regexp filter used to extract the version number from the data. In general, only one set of capturing parenthesis is needed to capture the whole version number. 

```JSON
"versioner": {
  "rule_type": "from-link",
  "extractor": "myapp-v([0-9]*(?:\\.[0-9]*)*).{4}\\.msi$"
}
```

If more than one set of capturing parenthesis are used, they will be concatenated together separated by coma. This can be useful if the version number is not formatted properly in the data from which it is retrieved.
```JSON
"versioner": {
  "rule_type": "from-link",
  "extractor": "myapp([0-9]{2})([0-9]{2}).{0,4}\\.msi$"
}
```