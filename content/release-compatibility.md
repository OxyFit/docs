## Shared ecosystem releases

OxyFit Core, the Public Website, Documentation and the Legal Site are independently versioned and deployed from four separate repositories. Every coordinated release train has one shared **ecosystem release identifier** so operators can confirm which four project versions are designed to run together.

This page records the verified release history and compatibility matrix. Only releases with genuine dates and metadata in the repositories are listed; historical pre-2.0 workspace releases are not invented into this matrix.

## Release compatibility matrix

| Ecosystem release | Release date | Core | Public website | Docs | Legal site | Legal policy set |
| --- | --- | --- | --- | --- | --- | --- |
| `2027.01.02` (current) | 2027-01-02 | 2.4.2 (2.4.1, 2.4.0, 2.3.0 and 2.2.0 earlier the same day) | 2.1.0 | 2.1.0 | 2.1.0 | 2.1.0 |
| `2026.12.27` | 2026-12-27 | 2.1.0 | 2.1.0 | 2.1.0 | 2.1.0 | 2.1.0 |
| `2026.12.25` | 2026-12-25 | 2.0.0 | 2.0.0 | 2.0.0 | 1.0.0 | 1.0 (independent) |

### What belongs together

- **Ecosystem release `2027.01.02`** — deploy Core `2.4.2` (which supersedes `2.4.1`, `2.4.0`, `2.3.0` and `2.2.0`) with Public Website `2.1.0`, Docs `2.1.0` and Legal Site `2.1.0` (Legal policy set `2.1.0`). Only Core changed in this release; the other three projects are unchanged and stay compatible.
- **Ecosystem release `2026.12.27`** — deploy Core `2.1.0`, Public Website `2.1.0`, Docs `2.1.0` and Legal Site `2.1.0`. All four software versions and the displayed Legal policy set version are aligned at `2.1.0`; legal policies remain drafts pending qualified legal review.
- **Ecosystem release `2026.12.25`** — previous verified release: Core `2.0.0`, Public Website `2.0.0`, Docs `2.0.0`, Legal Site `1.0.0` and Legal policy set `1.0`.
- Each project updates independently; a fix to one project does not force a version bump in the other three. When two projects change together, they share a new ecosystem release identifier documented in this matrix.

## Versioning rules

- **Core** uses semantic versions in `version.txt` and `config/release_metadata.json`; release notes live in `config/release_notes.json` and `CHANGELOG.md`.
- **Public Website**, **Docs** and **Legal Site** each carry their own `VERSION`, `release.json` and `CHANGELOG.md` in their repository roots.
- **Legal policy versions** are versioned separately in `legal/manifest.php` (`version`, `effectiveDate`, `lastUpdated`, `revisions`). The Legal site release (`siteVersion`) never overwrites or implies approval of a policy version.
- **Docs** displays the current documentation version and the verified project versions with the ecosystem release identifier on the documentation home.

## Release history

### Ecosystem `2027.01.02` — 2027-01-02

- **Core 2.4.2** — on localhost only, root and admin sign in without multi-factor and passwords need only 6 characters; LAN addresses, custom hostnames, production and staging keep the full policy and multi-factor; compiled styles, the analytics script and the QR library now change the build identifier so returning browsers no longer keep stale copies.
- **Core 2.4.1** — the Core interface is light-only: no theme switcher, stored appearance cookie, dark stylesheet or OS-preference switching remains, and stale or hostile theme cookies cannot change the rendered light theme; configured deployment origins (`appBaseUrl` or canonical `OXYFIT_SITE_URL` / `APP_URL`) resolve and safely bind a blank default tenant host (including during safe repair) without trusting `HTTP_HOST`, overwriting a non-empty mapping, displacing another tenant or weakening `demo.oxyfit.app` exclusivity; malformed, reserved and unconfigured hosts still return `400 — Unrecognized host`.
- **Core 2.4.0** — the setup wizard no longer asks for a platform ROOT password (ROOT is provisioned from `OXYFIT_ROOT_PASSWORD` or a one-time password and must change it at first sign-in); on MySQL/MariaDB the installer stores a dedicated least-privilege application database account instead of the administrator login; clean reset enforces the full password policy; static files are cached so a returning sign-in transfers about 0.6 MB instead of 11 MB; QR, screenshot and PDF libraries load on demand; parallel sign-ins on SQLite no longer fail with "database is locked"; a compact sidebar rail by default; Light, Dark and System appearance (superseded in 2.4.1).
- **Core 2.3.0** — glass design layer on the official brand tokens, with tables, forms and money kept solid and fallbacks for reduced transparency, reduced motion and forced colours; role home no longer scrolls sideways on phones; 31 tenant and date indexes for audit, finance, payment, ticket and messaging lists; a read-only database integrity report; actions no longer report success when the server refused; no invented `HQ` branch or 100% email success rate; unused helpers removed; branded emails no longer wait on DNS for footer and legal links.
- **Core 2.2.0** — six-step setup wizard; separate application, ecosystem, build and schema versions with recorded upgrades; enquiry to member in one linked, race-safe step; refunds recorded on receipts; branch scope on customer invoice changes; PT bookings cannot overdraw a package; mandatory MFA for ROOT, tenant administrators and global managers; icon rail sidebar, role-specific home pages and aligned headers; user, branch and tenant timezones.
- **Public Website, Docs and Legal Site** — unchanged at `2.1.0`.

### Ecosystem `2026.12.27` — 2026-12-27

- **Core 2.1.0** — restored historical public pricing (₹1,799 monthly base; 3-month ₹5,099; 6-month ₹9,699; Yearly ₹17,990), backend-validated branch calculator with configurable branch packages and the 3-branch 10% discount tier, authorised pricing management with version history and audit logging, and immutable subscription pricing snapshots.
- **Public Website 2.1.0** — historical pricing presentation restored, branch calculator and Enterprise enquiry state added, Product/Services mega menus retained, a header Company dropdown with About, FAQ, Contact and Bug Tracker added in that order, and the header CTA renamed to Contact Us, and Product, Features, Services, Demo and FAQ pages restored with `/solutions` redirected to `/services`. Footer rebuilt with approximately 40% larger logo, Documentation link, accurate CONZEX copyright/CIN and legal links in the footer legal section. Mobile app store badges removed from the footer.
- **Docs 2.1.0** — new version history and compatibility topic, Public-matched header/footer and typography, obsolete onboarding-topic references removed, corrected home call-to-action link and button components, and all four project software versions documented at `2.1.0`. Search, breadcrumbs, on-page contents, prev/next navigation and image lightbox remain available.
- **Legal Site 2.1.0 (policy set 2.1.0)** — displayed version aligned with Core, Public and Docs; Public-matched header/footer, all legal policy links removed from the main header, policy navigation retained in the sidebar and Terms/Privacy/Cookies kept only in the footer legal section, duplicate ownership blocks removed and exact copyright/CIN moved to the footer. All separate policy URLs and print support remain active. Policies remain **Draft for legal review**.

### Ecosystem `2026.12.25` — 2026-12-25

- **Core 2.0.0** — strict domain separation, demo data management, module gating, central branding, platform pricing foundation, dynamic forms, Personal Training, lifetime BMI analytics, helpdesk and earlier security hardening.
- **Public Website 2.0.0** — separated public website baseline with enquiry-led pages, Bug Tracker and shared domain configuration.
- **Docs 2.0.0** — 33 topic documentation portal with deployment/tenancy guides, version history, on-page TOC, callouts and search.
- **Legal Site 1.0.0 (policy set 1.0)** — initial OxyFit-specific draft policy set and standalone legal site.

## Upgrade and migration requirements

- **2.4.2:** no schema or data changes. The relaxed localhost rules never apply off loopback or under `OXYFIT_ENV=production`/`staging`, and are not written to the stored password policy.
- **2.4.1:** no schema or data changes. The interface is light-only. An existing blank default tenant mapping is resolved and bound from the explicitly configured deployment origin (`appBaseUrl` or canonical `OXYFIT_SITE_URL` / `APP_URL`, or safe repair) on the next request; another tenant's mapping is never overwritten, existing non-empty mappings are preserved, and unconfigured hosts still return `400`.
- **2.4.0:** no schema or data changes. Existing installations keep their `config/database.php` account; the least-privilege application account is created only by a new MySQL/MariaDB installation. To move an existing install to a dedicated account, create it with the privileges listed in `includes/db_accounts.php` and update `config/database.php`.
- **2.3.0:** index-only. 31 secondary indexes are added by the normal schema sync on the first request after the upgrade (and by the deployment engine's baseline sync). No table, column or row changes; unchanged accounts keep their `updatedAt`.
- **2.2.0:** additive columns only (`branches.timezone`, `users.timezone`, `financials.refundedAmount`, `financials.refundStatus`); no existing data is rewritten. After the upgrade every ROOT, tenant administrator and global manager without MFA must enrol an authenticator at their next sign-in; warn them beforehand and keep shell access for `scripts/reset_mfa.php` in case a device is lost.
- No destructive database schema migration is required for `2.1.0`. Additive migrations extend invoices/receipts with tax snapshots, students and admissions with referral/salesperson attribution, and add referral bonus settings and records; existing members, subscriptions, invoices and snapshots remain compatible.
- Platform pricing configuration is normalised with branch packages, pricing managers, fixed cycle prices, labels and version history defaults. Existing saved pricing configuration is preserved where present.
- The branch additional-branch rate is not invented during upgrade. An authorised administrator or configured pricing manager must set the approved per-branch rate in **System → Platform Pricing** before multi-branch quotes can be calculated; single-branch base plans work immediately.
- Previously issued subscription snapshots keep their stored pricing version and amounts after later pricing configuration changes.
- Public routes restored in `2.1.0`: `/product`, `/features`, `/services`, `/demo` and `/faq`, alongside Home, Pricing, About, Contact and Bug Tracker. The legacy `/solutions` URL now 301 redirects to `/services`. Duplicate legal pages (`/privacy`, `/terms`, `/cookie`) and unused `/company` and `/support` routes remain removed; legal policies are served from `legal.oxyfit.org`.

## Upgrading Core

Only a ROOT user can start a Core upgrade, from the deployment console. Uploading a release package requires ROOT and a fresh password confirmation; an uploaded package may then be applied automatically, on behalf of the ROOT user who uploaded it, once every check passes. Every upgrade runs the same sequence:

1. **Version check** — the package must be newer than the installed version.
2. **Dependency check** — PHP version, required extensions, database driver, writable directories and free disk space.
3. **Database compatibility** — the migration catalog is validated; destructive migrations are refused and need a separately authorised maintenance operation.
4. **Verified backup** — database, configuration and uploads are backed up and the backup is verified before anything changes.
5. **Maintenance mode** — while the deployment lock is held, only ROOT and sign-in, status and deployment requests are served; everyone else sees a short "being upgraded" notice and scheduled jobs pause.
6. **Database migration** — versioned, additive migrations run and are recorded.
7. **Application upgrade** — release files are switched; customer configuration, secrets, uploads and backups are never overwritten.
8. **Cache handling** — PHP's compiled-code cache is reset; browser assets are versioned per build.
9. **Health checks** — files, schema, migrations, protected configuration and runtime are verified.
10. **Organisation migration status** — each organisation is checked for a branch, an active administrator and its message templates.
11. **Failure reporting** — every step's status and any error are recorded in the run history and the audit log.
12. **Rollback** — if the file switch or health check fails, the previous release code is restored and health-checked automatically.

### If an upgrade fails

- **Stopped before files were switched** (validation, backup or migration failure): the live code is unchanged. Fix the reported error and run the upgrade again.
- **Code rolled back automatically**: the previous release is running and was health-checked. The database is not restored automatically, because customer transactions may have been recorded since the backup; review the migration status in the run history before retrying.
- **Rollback needs review**: the run is marked *requires recovery*. Restore the previous release from the deployment console; restore the verified pre-upgrade backup only after confirming that no newer transactions would be lost.
- **Maintenance mode stuck**: maintenance is tied to the deployment lock and ends on its own when the lock lease expires (30 minutes by default). It also ends whenever the lock is released.

## Compatibility and hosting requirements

- **Core** — PHP 8.0+ (8.1+ recommended) with MySQL 8 / MariaDB 10.4+ or SQLite for local testing; Apache, LiteSpeed or cPanel-compatible hosting. No Node server, Redis or Docker required.
- **Public / Docs / Legal** — static assets plus PHP 8.1+ front controllers for Docs/Legal; Apache/LiteSpeed with the bundled `.htaccess`. They require no database, build step, Node.js, Redis or daemon and do not duplicate Core business logic.
- **Domains** — Public `www.oxyfit.org`, Docs `docs.oxyfit.org`, Legal `legal.oxyfit.org`, SaaS/demo `oxyfit.app` / `demo.oxyfit.app`; host validation and canonical redirects are enforced by the central domain configuration.

## Verification

- Release archives are built by `scripts/package-release.sh`; each archive carries its project's own version and metadata.
- Release tags and commit hashes are recorded in the repositories and in the release delivery report.
