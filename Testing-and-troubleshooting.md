### Testing your new rule

The fastest way to test a rule is to run the following command: `node jiup *path_to_just_install_registry_folder* *rule_name* -ns -v`.

If you don't have the just-install registry on your machine, you can also run `npm test` from the just-install updater folder, but this will take more time because all the rules will be tested.

### Troubleshooting

Most issues can be easily resolved by checking the debug info that is displayed when running the updater with verbose `-v`. If your rule doesn't work, start by testing your RegExp filters using an online tool and your CSS selectors in your browser's dev tools.

Some webpages will not send the same data to the updater as to your browser. Keep in mind that the user agent is not the same and that JavaScript is disabled in the updater. If need be, you can use these two extensions to see in Firefox what the updater sees: [NoScript](https://addons.mozilla.org/en-US/firefox/addon/noscript/), [User Agent Overrider](https://addons.mozilla.org/en-US/firefox/addon/user-agent-overrider/) 