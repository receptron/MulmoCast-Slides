# Declare the imported packages (#199)

`@mulmocast/slide` imports `zod`, `unzipper` and `xml2js` when it runs, and a type of `graphai`, but `package.json` declares none of them. They arrive only through other packages.

They are declared in the ranges that the lockfile already resolves, so no installed version changes here. `graphai` is for development only: the published files do not name it.
