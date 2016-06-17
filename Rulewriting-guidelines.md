A good rule should be resistant to changes in the data and link format. We shouldn't have to rewrite an app's rule every time its download page is modified. The same applies to the download link (if the host changes for example). Try to filter as little as you can, while ensuring you have retrieve the right link.

**Guidelines:**
- Use *link* rule types whenever possible
- Use *advanced* rules only as a last resort
- The extractor should be flexible, and allow different version number formats that won't break too easily if unexpected changes happen (for example, the devs may add a letter at the end of the version number to indicate a hotfix). 
The following base pattern usually works well should be used as a starting point: `([0-9]*(?:\\.[0-9]+)*[a-z]?)`
- Use https urls whenever possible
- Get https download links whenever possible, but make sure the host actually supports downloading the file through https before using ForceHTTPS, since many hosts redirect to http when the download starts.