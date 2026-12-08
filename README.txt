# Pickora v1.1 - launch guide

Change in v1.1: inspiration suggestions moved to the top of the homepage, immediately above the wheel.

This is a complete static website: no npm, backend, database, or API keys needed.

## Test
Open index.html in a browser. Add choices, spin, save and reload.

## Deploy to Cloudflare Pages
1. Create a free Cloudflare account.
2. Go to Workers & Pages > Create > Pages > Upload assets / Direct Upload.
3. Upload the contents of this ZIP (index.html at the site root), or upload the ZIP if the interface accepts it.
4. Choose a project name, e.g. pickora-wheel if available.
5. Deploy. Cloudflare provides a pages.dev URL.

## Analytics and revenue
In the Pages project, enable Web Analytics under Metrics. For spin-event counts, add privacy-aware custom analytics later. This release has no ad scripts and earns no money until an ad provider approves it and ads are added.

## Notes
- Saved wheels use localStorage on the same browser/device.
- No sign-in, server or visitor tracking included.
- Name/domain availability and trademark clearance have NOT been verified.
- Before monetization, add privacy/contact pages and check ad-network requirements.

## Updating to v2 after publishing
1. Keep the website source in a Git repository and create a v2 branch.
2. Make and test changes locally, including mobile and saved-wheel compatibility.
3. Deploy to a preview/staging URL and check functionality.
4. Deploy the new version to the same Cloudflare Pages project. The existing public URL remains the same.
5. Check analytics and errors; roll back to the previous deployment if needed.
6. If you add a database later, plan data migrations and backups before release.

Note: Direct Upload projects can be updated by uploading a new build; Git-connected projects can deploy automatically on push.
