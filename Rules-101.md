An update rule is a set of urls and filters that allow retrieving the latest download link for an app. It is written in JSON format and located in the update-rules.json file. A rule is composed of several items:

1. **updater:** contains the instructions to update the download link.
1. **versioner:** containts the instructions to update the version number.
1. **url:** Points to the url where the data needed by the updater can be retrived. The URL should only be defined there if all architectures (x86/x64) can be updated from a single URL. If not, the architecture specific urls are defined within the updater.
1. **forceHTTPS:** define as true if the download links should be changed to HTTPS after being retrieved.

Note that the entry name must match that of the entry in the just-install registry for the same app.


```
"myapp": {
  "url": "https://myapp.com/download/",
  "forceHTTPS": true
  "updater": {...},
  "versioner": {...}
}
```

#### Updater
The updater element contains one entry for each architecture, and must reflect those present in the just-install registry file (just-install.json) for each app.
```
"x86":{...},
"x86_64":{...}
```

Each entry may contain the following elements, depending on the rule type:

1. **rule_type:** the type of the rule
1. **url:** optional architecture specific url
1. **selector:** css selector used selecct the relevant items on the pages
1. **filter:** regexp filter used to filter the results
1. **baselink:** universal download url in which the version number can be inserted

There are two main rule types: the link rules and the version rules.
**The link rules should be used whenever possible**, as they retrieve a new link from the data at the provided url and are less prone to failure. The version rules update a base link (hardcoded in the rule) with a new version number, and should only be used when a new link cannot be retrieved reliably.