# Repository guidelines: easuys-retaining-tools-web

Public GitHub Pages repository of `https://retaining.easuys.com/`. Everything in it can be read by anyone.

## Fixed rules

1. **No calculation code here.** The page collects inputs, sends them to the private API and shows the results it
   gets back, or it only informs. Do not add formulas, design checks, engine code or anything that reproduces them,
   also not for a quick preview in the browser.
2. **No internal material.** No verification files, project data, client documents, internal paths or names of
   persons. Public text names no third-party program used for internal checks.
3. **Publishing is the owner's.** A merge into `main` publishes the site. Work on a branch and open a pull request.
   Merging, pushing to `main` and changes to the domain settings are done by the owner.
4. **Keep the languages in step.** A text shown to visitors is changed in every language the page offers.

## Build and test

```bash
npm ci
npm test   # compiles app.ts to app.js first
```

`app.js` is the compiled `app.ts` and is committed, because GitHub Pages serves the repository as it is. Edit
`app.ts`, run the build and commit both.
