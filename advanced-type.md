The advanced type executes an external js script with the name of the app, which must be placed in the [advanced_rules](https://github.com/guiweber/just-install-updater/tree/master/advanced_rules) folder. Use advanced rules as a last resort only.

```JSON
"x86":{
  "rule_type": "advanced"
}
```

The script must expose the `getlink` function which receives the page data and architecture in argument, and returns a download link.
```javascript
exports.get_link = function(page, arch){}
```