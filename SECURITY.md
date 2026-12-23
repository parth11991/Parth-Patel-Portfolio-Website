# Security policy and deployment controls

## Verified repository controls

- The application requires PHP `^8.3`; CI uses PHP 8.3. Node 22 is used consistently with the existing workflow and current frontend toolchain.
- Composer and npm lockfiles are present. CI installs from them, audits advisories, runs the repository's automated checks and blocks release creation on failure.
- GitHub Actions permissions are `contents: read`. Checkout credentials are not persisted. Successful pushes to protected `main` deploy through the `production` Environment; manual dry-run and guarded manual-deploy modes are also available.
- Third-party actions are pinned to full commit SHAs.
- Deployment concurrency is serialized and an in-progress production job is not cancelled.
- The release is constructed from an explicit allowlist. It excludes development dependencies/tools, tests, Git metadata, GitHub configuration, Node modules, source assets, local caches and credentials.
- FTPS is forced on port 21 with TLS-protected control/data channels and certificate verification. Failure is fatal; plaintext fallback is not configured.
- Remote deletion, database migration, database reset and production command execution are absent from the workflow.

These controls do not prove the production account itself is fully secure. The remote directory layout, environment values, file permissions, account TLS settings, backup quality and GitHub Environment rules still require owner verification.

## Production Laravel requirements

Verify these in the production `.env` without copying values into tickets, logs or GitHub output:

```text
APP_ENV=production
APP_DEBUG=false
APP_URL=https://patelparth.co.uk
```

`APP_KEY` must be present and must remain unchanged. Rotating it can invalidate encrypted cookies and make encrypted application data unreadable. The workflow neither uploads nor generates `.env` and cannot verify these values remotely.

Use HTTPS-only cookies in production (`SESSION_SECURE_COOKIE=true` where supported), an appropriate session domain, and trusted proxy/header configuration that makes Laravel correctly detect HTTPS. Confirm login, password reset and Filament authentication after deployment.

Laravel configuration caches can embed environment-derived values. The release deletes generated `bootstrap/cache/*.php` files and never uploads local cache files. Because InfinityFree has no SSH/Artisan access, do not rely on remotely running `config:cache`, `route:cache` or `view:cache`.

## Protected data and paths

The following must never be deployed from CI or exposed by HTTP:

- `.env`, `.env.*`, credentials, tokens and local configuration
- `.git/`, `.github/`, tests and development tools
- private keys, certificates and authentication files
- SQL/SQLite dumps and database backups
- debug or application logs
- `node_modules/`, source-only assets and local caches
- production uploads, images, CV files and documents managed outside the release

The deployment intentionally omits `storage/app` content and `public/storage`, and it never deletes remote files. Confirm the actual persistent directories before enabling live mode.

The preferred web root is Laravel's `public/` directory, with `app/`, `config/`, `storage/`, `vendor/` and `.env` outside it. The current repository instead contains a root rewrite into `public/`. On hosting where the account directory itself is publicly addressable, rewrite rules alone are weaker: a server misconfiguration can expose private framework files. Confirm that InfinityFree blocks dotfiles and PHP/config source disclosure, and test that requests for `/.env`, `/composer.json`, `/config/app.php`, `/storage/logs/laravel.log` and `/vendor/` return a denial or not-found response without revealing content. Do not automate requests that print sensitive response bodies.

## Credential handling

Store the four FTPS values only as secrets in the protected GitHub `production` Environment. Do not store them in repository variables, `.env.example`, workflow files, issue comments, artifacts or screenshots. Rotate the FTP password after any suspected exposure and review GitHub deployment logs for unexpected runs.

The working-tree scan found no high-confidence committed token/private-key patterns and only the expected `.env.example` matched sensitive filenames. This was a limited pattern scan, not a complete historical secret audit. Before enabling production deployment, run a maintained history-aware scanner such as Gitleaks in a controlled environment; rotate any discovered credential rather than merely deleting it from the latest commit.

## InfinityFree limitations and residual risk

- No SSH/SFTP or server-side Composer/Artisan means dependencies and assets must be built off-host, and operational inspection is limited.
- No symlink support prevents Laravel's normal `public/storage` link; the application uses `PUBLIC_DISK_ROOT` as a workaround, which must be verified against persistent production storage.
- FTP/FTPS cannot atomically switch releases. A failed transfer can leave mixed application versions.
- The workflow avoids deletion to protect uploads and configuration, so obsolete application files can remain. Remove stale files only after a reviewed inventory and separate approval.
- Free/shared hosting limits file sizes, processes, scheduled work and server configuration. Queue workers, schedulers and long-running processes may be unavailable.
- A GitHub Environment approval gate depends on repository plan and configuration. If required reviewers are unavailable, keep live deployment disabled and perform a documented manual approval/backup check, or use a plan/host that supports enforced approvals.
- CI vulnerability audits depend on advisory-service availability and cannot detect every vulnerability or application-level defect.

For stronger assurance, use hosting that supports a dedicated `public/` document root, SSH, server-side secret management, database backups, staging, atomic releases and monitored rollback.

## Incident response

If credentials or production data may be exposed:

1. Disable automatic deployment by setting `AUTO_DEPLOY_PRODUCTION=false`, and disable manual deployment by removing `ENABLE_PRODUCTION_DEPLOYMENT`.
2. Rotate the affected FTP, database, mail or API credential at its provider and update only the protected production secret/environment.
3. Preserve logs and evidence without publishing secret values.
4. Review Git history and GitHub Actions/deployment activity.
5. Restore from a verified backup if integrity is uncertain.
6. Do not rotate `APP_KEY` casually; first assess encrypted-data impact and plan a controlled rotation.
