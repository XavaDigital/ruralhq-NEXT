# Changes to the live WordPress site

This is a record of changes made directly to the live ruralhq.co.nz WordPress site, not to the Next.js rebuild in this repo. Add an entry for every change to live content or settings, with the newest at the bottom.

**Why this matters for the rebuild:** the migration imports from a database dump (`pbyacgvpat.sql`, which is gitignored). Any change logged here after the date of that dump is missing from it. Before the next import, take a fresh dump (see `MIGRATION.md`, section 5).

## Working on the live site

- **Ask David first** before changing anything on the live site.
- **Where it is:** WordPress with the My Listing theme on Cloudways server Australia 1, system user `pbyacgvpat`. Login and server details are in `../cloudways-script/SERVERS.md`.
- **WP-CLI:** run `wp` inside `/home/master/applications/pbyacgvpat/public_html`. The table prefix is `wpnd_`.
- **Listing fields:** each listing is a `job_listing` post. Its fields are post meta:
  - `_job_title`
  - `_job_description` (a copy of the post content)
  - `_job_location`
  - `_job_email`
  - `_job_phone`
  - `_job_website`
  - `geolocation_lat` and `geolocation_long` (the map pin)
- **Back up before changing.** Save the post, its meta and its terms as JSON in the site's `private_html/` folder, named `backup-listing-<post ID>-<short name>-<UTC time>-{post,meta,terms}.json`.
- **Caching:** the site has no page cache, so changes show on the live page immediately.

## Entry format

```
### YYYY-MM-DD · Short title
- When: NZ time, with UTC in brackets
- Listing or setting: post ID and URL, or the setting's name
- Requested by / approved by
- Changed: one line per field
- Not changed: anything asked for that wasn't done, and why
- Backup: file names in private_html/
```

Don't put customer phone numbers, email addresses or street addresses in this file. The old values are in the backup files on the server.

## Log

### 2026-12-07 · Wheels Plus Ltd listing renamed to Wheels+Castors

- **When:** 7 Dec 2026, 2:14 am NZDT (6 Dec 2026, 13:14 UTC).
- **Listing:** post 12427, https://ruralhq.co.nz/businesses/wheels-plus-ltd-hastings/
- **Requested by:** the business owner, by email. The business's new website showed the same name, phone and email as the request, which confirmed it. David approved the change.
- **Changed:**
  - **Title:** `Wheels Plus Ltd - Hastings` became `Wheels+Castors - Hastings`, in both the post title and `_job_title`. The URL slug is unchanged.
  - **Description:** the first mention of the business now reads "Wheels+Castors (formerly Wheels Plus Ltd)" and the later ones read "Wheels+Castors". This applies to the post content and `_job_description`. The rest of the wording is unchanged.
  - **Address (`_job_location`):** the street address was removed and the field now reads `Hastings, Hawke's Bay, New Zealand`. At the owner's request it is a service-area business with no public street address.
  - **Map pin:** moved to central Hastings (-39.6395, 176.8440).
  - **Email and website:** changed to the new wheelspluscastors.co.nz domain.
  - **Unchanged:** the phone, which was already correct, and the region and categories.
- **Not changed:** the request also asked us to remove a second old street address, an old landline and a fax number. None of these were on the site.
- **Backup:** `private_html/backup-listing-12427-wheels-plus-20261206T131451Z-{post,meta,terms}.json`
- **Method:** WP-CLI `wp eval-file`, using `wp_update_post` and `update_post_meta`. The result was checked in the database and on the live page.
