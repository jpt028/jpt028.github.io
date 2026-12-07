# Staff Forms Portal

A single admin entry point for:

- Explanation Letter: https://jpt028.github.io/explanation-letter/
- Return to Work Form: https://jpt028.github.io/return-to-work-form/
- Error Report Form: https://jpt028.github.io/error-report-form/

Live portal: https://jpt028.github.io/

Enter the admin password once, then open any admin page without typing it
again. The password is stored in the browser tab's `sessionStorage` under the key
`staffFormsAdminPassword`. It is cleared when the tab is closed or when **Log
out** is clicked.

## Requirement

Set the same `ADMIN_PASSWORD` in all three Google Apps Script backends:

- Explanation Letter Apps Script project
- Return to Work Form Apps Script project
- Error Report Form Apps Script project

The portal is only a convenience layer. Each admin page still sends the password
to its own Apps Script backend and remains protected by that backend.

## Files

- `index.html` - the portal page (HTML, CSS and JavaScript in one file).
- `assets/logo.png` - logo used on the portal.
- `assets/favicon.png` - browser tab icon.
- `.nojekyll` - disables Jekyll processing on GitHub Pages.

## Deploy

This folder is published from the `jpt028/jpt028.github.io` repository on the
`main` branch at the repository root. GitHub Pages serves it automatically at
https://jpt028.github.io/.

## Update flow

1. Edit `index.html`.
2. Commit and push to `main`.
3. Open https://jpt028.github.io/ with a cache-busting query such as `?v=20261207a`.

## Notes

- The portal does not verify the password itself. If the password is wrong, the
  selected admin page shows an error and you can correct it there.
- Use the same password in all backends so one login works everywhere.
- Staff should not use this portal. They should open the personal link sent by
  the admin.
