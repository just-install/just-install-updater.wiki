A good rule should be resistant to changes in the data and link format. We shouldn't have to rewrite an app's rule every time its download page is modified. The same applies to the download link (if the host changes for example).

**Guidelines:**
- Use *link* rule types whenever possible
- Use *advanced* rules only as a last resort
- The extractor should be flexible, and allow different version number formats that won't break too easily if unexpected changes happen (for example, the devs may add a letter at the end of the version number to indicate a hotfix). 
The following base pattern usually works well should be used as a starting point: `([0-9]*(?:\\.[0-9]+)*[a-z]?)`
- Keep filters as generic as possible. E.g. `*-win32\\.exe$` is less likely to break than `^https://myapp.com/download/windows/myapp-release-v.*-win32\\.exe$` if the URL pattern changes.
- Avoid structural css-selectors when possible. E.g. `#download-button` or `a[href$='-x64.msi']` are less likely to break than `div:nth-child(2) > div:nth-child(2) > a:nth-child(5)` if the structure of the page changes.
- Use secure (https) urls whenever possible
- Get secure (https) download links whenever possible, but make sure the host actually supports downloading the file through https before using ForceHTTPS, since many hosts redirect to http when the download starts.

**Testing your new rule:**

The fastest way to test a rule is to run the following command: `node jiup *path_to_just_install_dev_folder* *rule_name* -ns -v`.

If you don't have just-install on your machine, you can also run `npm test` from the just-install updater folder, but this will take more time because all the rules will be tested.
