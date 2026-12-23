# Production deployment

This repository builds a tested production release for `https://patelparth.co.uk`. A successful push to protected `main` automatically uploads it over explicit-TLS FTPS. Manual dry-run and approved manual-deploy modes remain available.

## Hosting assumptions that require confirmation

The checked-in root `.htaccess` rewrites requests to `public/`, while `public/index.php` loads the application from its parent directory. The workflow therefore treats `FTP_REMOTE_DIR` as the Laravel application root and preserves this layout. Before enabling deployment, use FileZilla with explicit FTP over TLS and record directory names only (never credentials or `.env` contents):

1. The directory listing at FTP login.
2. The directory containing the current root `.htaccess`, `artisan`, `app/`, `public/`, and `vendor/`.
3. The location of the production `.env`.
4. Every persistent upload location, including images, documents and CV files.
5. Whether `https://patelparth.co.uk/up` returns a successful response.

These assumptions must match production before relying on automatic deployment. A safer hosting layout uses a real document root pointing to Laravel's `public/` directory. If InfinityFree cannot configure that document root, consider managed Laravel hosting or a VPS with SSH, atomic releases and server-side process control.

## GitHub configuration

Create a GitHub Environment named `production`. If the repository plan supports it, add required reviewers, restrict deployment branches to `main`, and prevent administrators from bypassing protection.

Add these Environment secrets—not repository variables and never workflow text:

| Secret | Value |
| --- | --- |
| `FTP_SERVER` | `ftpupload.net` unless InfinityFree explicitly provides another certificate-valid hostname |
| `FTP_USERNAME` | InfinityFree FTP username |
| `FTP_PASSWORD` | InfinityFree FTP password |
| `FTP_REMOTE_DIR` | Confirmed absolute Laravel application directory, commonly `/htdocs` for the existing layout |

`ENABLE_PRODUCTION_DEPLOYMENT=true` is required only for a manual run using mode `deploy`. Automatic deployment follows successful pushes to `main`. To stop automatic uploads during an incident, set the repository or `production` Environment variable `AUTO_DEPLOY_PRODUCTION=false`.

Protect `main`: require pull requests, require the existing `tests` workflow, dismiss stale approvals, block force pushes and restrict who can push. Production credentials are never made available to pull-request jobs.

## Build and dry run

Pushes to `main` use PHP 8.3 and Node 22, install locked dependencies, audit Composer and npm packages, run linting/types/tests, build Vite assets, install Composer production dependencies and create an allowlisted release artifact. Only after every gate succeeds does the FTPS job upload the artifact and run the HTTPS health check.

For the mandatory first dry run:

1. Open **Actions → Production deployment → Run workflow** on `main`.
2. Select `dry-run` and leave the backup reference empty.
3. Approve the `production` Environment if prompted.
4. Review **Show FTPS dry-run changes**. It must show uploads/overwrites only and no deletion.
5. Verify the paths are the intended Laravel root and do not include `.env`, `storage/app`, `public/storage`, logs or user uploads.

The workflow requires explicit TLS, encrypts the data channel, verifies the server certificate and exits if TLS or authentication fails. It never falls back to plaintext FTP.

## Backup before live deployment

InfinityFree FTP cannot provide an atomic release or reliable server-side snapshot. Before every live deployment:

1. Download the complete current site with FileZilla using **Require explicit FTP over TLS** and certificate verification. Store it in a dated, access-controlled backup outside the repository.
2. Confirm the backup includes the production `.env` and all persistent uploads. Protect this backup as a secret.
3. Export the production database from InfinityFree phpMyAdmin. Store the SQL export encrypted and outside the repository.
4. Record a non-secret reference such as `2026-12-23-files-and-db`.
5. Test that the backup can be opened and identify the previous application files needed for rollback.

Never upload either backup to Git or a public GitHub artifact.

## Automatic and manual live deployment

For automatic deployment, create and verify the backup, then push the reviewed commit to protected `main`. The workflow deploys only if all build, audit and test gates pass. `AUTO_DEPLOY_PRODUCTION=false` acts as an emergency stop.

For an exceptional manual deployment after the layout, dry run and backup are verified:

1. Set `ENABLE_PRODUCTION_DEPLOYMENT=true` in the protected `production` Environment.
2. Run the workflow manually from `main` with mode `deploy`.
3. Enter the dated, non-secret backup reference.
4. Approve the Environment deployment.
5. Watch the dry-run step that always precedes upload.

The upload deliberately has no delete option. It does not upload `.env`, database files, persistent storage or logs; it runs no migration and no remote command. The final step checks `https://patelparth.co.uk/up` over HTTPS.

Because FTP updates files one at a time, visitors can see a partially updated release if a transfer is interrupted. Deploy during low traffic and keep the backup immediately available. A host with SSH and atomic symlink-based releases is the safer alternative.

## Rollback

1. Disable automatic CI deployment by setting `AUTO_DEPLOY_PRODUCTION=false`. Also remove or set `ENABLE_PRODUCTION_DEPLOYMENT=false` to disable manual live runs.
2. Connect with certificate-verified explicit FTPS.
3. Restore the previous application files from the dated backup without replacing the current production `.env` or persistent upload directories.
4. Restore the database only if the incident requires it and only after explicit approval. This workflow never runs migrations, so an application-only rollback should normally leave the database unchanged.
5. Check `/up`, the home page, authentication and Filament admin manually.

Rollback is also non-atomic on InfinityFree. If a reliable maintenance page is available, enable it manually before restoring and disable it only after verification.

## Troubleshooting

- **TLS/certificate failure:** use `ftpupload.net`, port 21 and explicit TLS. Do not switch to an IP address, plaintext FTP or disabled verification.
- **Authentication failure:** rotate the FTP password in InfinityFree, update the GitHub Environment secret and rerun a dry run. Never print the credential.
- **Permission or missing-directory error:** re-confirm `FTP_REMOTE_DIR`; do not guess or broaden it.
- **Assets missing:** verify `public/build/manifest.json` exists in the artifact and clear only browser/CDN caches. Do not generate assets on the server.
- **Writable-directory error:** check InfinityFree permissions for `bootstrap/cache` and `storage/framework/*`; do not make the whole application world-writable.
- **Uploads missing:** verify `PUBLIC_DISK_ROOT` in the unchanged production `.env` points to the persistent real directory. InfinityFree does not support Laravel's normal storage symlink.
- **Health check fails after upload:** stop, do not rerun repeatedly, inspect InfinityFree/PHP logs without exposing them publicly, and roll back the application files.
