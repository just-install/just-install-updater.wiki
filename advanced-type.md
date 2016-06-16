The advanced type executes an external js script with the name of the app, which must be placed in the [advanced_rules](https://github.com/guiweber/just-install-updater/tree/master/advanced_rules) folder. The script must return a download link. Use advanced rules as a last resort only.

```JSON
"x86":{
  "rule_type": "advanced"
}
```