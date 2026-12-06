# Sites

A live directory for pages across Ludden.uk, LudMath.com, and Crackpacks.org.

- `index.html` is the directory UI.
- `sites.json` is the editable page registry. Add one object per page with its domain, route, public URL, GitHub repository, and tracked path(s).
- The directory queries public GitHub commit history to calculate independent patch-style versions (`v01`, `v02`, …) and last-update dates.
- New domains and pages can be added by extending `sites.json`.

The live page is published at https://ludden.uk/sites/ from the matching `/sites` folder in `cedarparkjacob/cedarparkjacob.github.io`.
