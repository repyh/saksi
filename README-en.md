<div align="center">

<img src="https://raw.githubusercontent.com/repyh/saksi/dc29118/docs/assets/brand/saksi-logo-horizontal.svg" alt="SAKSI Logo" width="280">

**Infrastructure Accountability & Spatial Comparison System**

Explore public roadwork procurement packages in Kota Tangerang, understand the administrative areas referenced in the data, and compare them against road condition reports from residents.

<a href="https://saksi.repyh.my.id"><strong>Open SAKSI</strong></a> · <a href="https://saksi.repyh.my.id/peta-pekerjaan">Work Map</a> · <a href="#user-guide">User Guide</a> · <a href="README.md">Bahasa Indonesia</a>

![Next.js 16](https://img.shields.io/badge/Next.js-16-111111?logo=next.js&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Coverage](https://img.shields.io/badge/Coverage-Kota%20Tangerang-075da8)

</div>

> **Multimedia in Action 2026: Web in Action — Top 10 Finalists.** Built for the *Web in Action* (WIA) competition of the national digital creative and technology competition organized by UPN Veteran Jakarta ([mia2026.com](https://www.mia2026.com)).

## Table of Contents

- [Table of Contents](#table-of-contents)
- [About SAKSI](#about-saksi)
- [Application Screenshots](#application-screenshots)
- [Features](#features)
- [User Guide](#user-guide)
  - [Exploring work packages](#exploring-work-packages)
  - [Reading project details](#reading-project-details)
  - [Exploring providers and contracts](#exploring-providers-and-contracts)
  - [Submitting a road report](#submitting-a-road-report)
  - [Using the dashboard](#using-the-dashboard)
    - [Demo Admin account](#demo-admin-account)
    - [Dashboard sections](#dashboard-sections)
    - [Reviewing reports](#reviewing-reports)
    - [Managing accounts](#managing-accounts)
- [Data and Interpretation Limits](#data-and-interpretation-limits)
- [Running Locally](#running-locally)
  - [Prerequisites](#prerequisites)
  - [Snapshot mode](#snapshot-mode)
  - [Enabling the database and reporting features](#enabling-the-database-and-reporting-features)
  - [Checks](#checks)
- [Backend Architecture](#backend-architecture)
- [Security](#security)
- [Tech Stack](#tech-stack)
- [Privacy and Data Licensing](#privacy-and-data-licensing)
- [Documentation](#documentation)

## About SAKSI

SAKSI helps residents explore planned roadwork packages and public contract records in Kota Tangerang. The map links General Procurement Plan (RUP) packages to district (*kecamatan*), urban village (*kelurahan*), and neighborhood (*RW*) boundaries identifiable from the location descriptions in each package. Residents can also submit road condition reports with photos and locations for review.

This platform focuses on roads, bridges, drainage/channels, sidewalks, and retaining walls (*turap*). Current package coverage spans Kota Tangerang for fiscal years 2025–2026. Package counts, budget allocations, area coverage, and provider records change as datasets are updated; live figures are intentionally not hardcoded into this README.

## Application Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/repyh/saksi/c398020/docs/assets/readme/beranda.png" alt="SAKSI home page with roadwork package search and data summary" width="100%">
  <br><em>Home — find packages via search or continue to the work map.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/repyh/saksi/c398020/docs/assets/readme/peta-pekerjaan.png" alt="SAKSI map with filters, package list, and administrative boundary polygons" width="100%">
  <br><em>Work map — filters, package register, and administrative choropleth. Polygons represent referenced boundaries, not exact work coordinates.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/repyh/saksi/c398020/docs/assets/readme/laporan-jalan.png" alt="Multi-step form for reporting road conditions" width="100%">
  <br><em>Road reporting — guided multi-step form with a report summary.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/repyh/saksi/c398020/docs/assets/readme/penyedia-kontrak.png" alt="Provider directory and roadwork contract records" width="100%">
  <br><em>Providers &amp; contracts — browse public records by provider name.</em>
</p>

The hero background photo in the screenshot is by David Kristianto on Unsplash.
Screenshots reflect data at the time of capture; counts and package lists may change after data updates.

## Features

- **Work map** with filters for fiscal year, district, *kelurahan*, work type, contract record status, and package search.
- **Choropleth area map** to compare package counts or budget value at the district, *kelurahan*, or *RW* level. The map uses administrative boundaries; no per-package pins are shown to imply exact coordinates.
- **Package list and details** to inspect package names, RUP codes, budget ceilings (*pagu*), recognized areas, and related procurement details.
- **Provider and contract directory** combining LPSE/SPSE and Data INAPROC records. Pages display contract facts without composite performance scores.
- **Budget analysis** to compare spending distribution patterns and open matching package cohorts directly on the map.
- **Road condition reporting** with reporter-selected damage categories, location, photos, and optional reference package links.
- **Account dashboard** to view submitted reports, update profile details, review incoming reports, and manage accounts according to permissions.
- **PWA support** with an offline page when connectivity drops. Map tiles and API responses are not cached by the service worker.

## User Guide

### Exploring work packages

1. Open [Work Map](https://saksi.repyh.my.id/peta-pekerjaan) from the navigation bar or the home page search.
2. Use the **TA** (year), **Wilayah** (district), **Kelurahan**, **Jenis** (work type), **Kontrak**, and **Tampilan** (view mode) filters to narrow the register. Select a district before choosing *kelurahan*.
3. Use the **Kecamatan / Kelurahan / RW** segmented control above the map to switch polygon granularity. Map levels do not change automatically on zoom.
4. Search by street name, *kelurahan*, or RUP code in the search box. The sidebar register lists matching packages.
5. Click a polygon to inspect area totals, or click a package row to open its summary drawer and contract details.
6. Toggle **Jaringan Jalan** to show the road network reference layer and tooltips. This layer does not link road segments to packages or alter package locations.

Keep **Hanya paket berlokasi** checked to filter packages with administrative location references. City-wide packages without sub-district anchors remain accessible in the list as general locations when this toggle is turned off.

### Reading project details

Open [Road Packages](https://saksi.repyh.my.id/project) to search and compare packages in table view. Select a package name or RUP code to open its dedicated detail page—useful when inspecting a single package without navigating the map first.

### Exploring providers and contracts

Open [Providers](https://saksi.repyh.my.id/penyedia), search by provider name, and sort results as needed. Open a provider page to inspect linked packages and contract records.

SAKSI uses LPSE/SPSE for tender and direct-procurement records, and Data INAPROC for e-purchasing/e-catalog transactions. Some packages still lack public provider records that can be matched; missing records do not prove that no provider exists.

### Submitting a road report

1. Select **Laporkan Jalan** in the navigation bar or open the [report form](https://saksi.repyh.my.id/laporan).
2. Attach damage photos. The app normalizes images and strips camera location metadata (EXIF); ensure no faces or license plates are visible before submitting.
3. Choose the damage category and add helpful details.
4. Set the location using a map pin, GPS, address search, or manual administrative selection. Road segments and work package links are optional—add them only when identifiable.
5. Review the summary and submit. Submitted reports enter a moderation queue and do not appear publicly right away.

> Damage category, observed cause, and rough size estimates are provided by the reporter. SAKSI does not use computer vision to classify or measure damage.

### Using the dashboard

The dashboard requires an account. Select **Masuk** in the navigation bar, sign in with an authorized account, and open **Dashboard**.

#### Demo Admin account

Use the following credentials on the [sign-in page](https://saksi.repyh.my.id/login?returnTo=%2Fdashboard):

| Field | Value |
|---|---|
| Email | `admin@admin.com` |
| Password | `adminadminadmin` |

This account is shared for demonstration purposes. Saved changes—including profile edits, moderation decisions, and account updates—affect what other demo users see. During evaluation, browse features first and avoid deleting accounts or changing permissions unnecessarily.

#### Dashboard sections

| Section | Purpose |
|---|---|
| **Telusuri** | Shortcuts to the work map, provider directory, and report form. |
| **Laporan Saya** | View reports submitted by your account and their current status. |
| **Akun Saya** | Update name or email and view assigned permissions (email changes require verification). |
| **Review Laporan** | Moderation queue. Open details to inspect summaries; access to evidence photos, publishing, or rejection depends on permissions. Rejection requires a reason. |
| **Manajemen akun** | Invite accounts, configure permissions, update users, or deactivate/remove accounts according to permissions. |

The **Review Laporan** and **Manajemen akun** tabs appear only when the signed-in account holds matching permissions. Tab URLs can be bookmarked or shared directly (for example `/dashboard?tab=report-moderation` and `/dashboard?tab=account-management`), while access is always enforced on the server.

#### Reviewing reports

1. Open the **Review Laporan** tab, then filter by status and sort order.
2. Select **Detail** to read the summary, region, and referenced package (if any). Photo evidence is visible only to accounts granted sensitive-evidence access.
3. If permitted to change status, publish or reject the report. Rejections require a moderation reason. Double-check details before saving.

#### Managing accounts

1. Open the **Manajemen akun** tab and search by name or email.
2. Use **Undang akun** to generate an invitation link with the required permissions.
3. Use row actions to edit names or permissions, deactivate accounts, or delete them if permitted.
4. Deactivating or deleting an account requires a reason. Deleting an account does not remove existing resident reports.

Use the sign-out button in the **Aksi cepat** panel when finished.

## Data and Interpretation Limits

- Package records originate from RUP on Data INAPROC and are refreshed via scheduled ingestion. Contract and provider details come from LPSE/SPSE and Data INAPROC realization exports.
- Location references are derived from available package text (*RW*, *kelurahan*, *kecamatan*, or general city scope). Precision varies across packages.
- Shaded polygons indicate package counts or aggregate budgets within administrative boundaries—not exact work points, road segments, or construction extents.
- The road network layer serves only as a visual reference. Highlighting a street does not automatically link it to a procurement package.
- Missing provider records do not prove the absence of a contract or vendor.
- Resident reports represent submitted observations pending verification and do not by themselves establish project status or fault.
- Analytical indicators use neutral phrasing such as **Diduga Tidak Sesuai** (*Presumed Non-Compliant*) and are never allegations.

> Avoid comparing package budgets without accounting for fiscal year, work type, region, and contract source. Read the [Methodology](https://saksi.repyh.my.id/metode) page for full source documentation and analytical limits.

This README does not store dataset figures. For up-to-date metrics, check `data/regions/kota-tangerang/manifest.json` or run `bun run db:verify -- --region kota-tangerang` in a database-connected environment.

## Running Locally

### Prerequisites

- Node.js **24** (see `.nvmrc`).
- Bun **1.4.2** to install dependencies from `bun.lock`.
- No database is required to explore the map and read snapshot package data.

### Snapshot mode

```bash
git clone https://github.com/repyh/saksi.git
cd saksi
bun install --frozen-lockfile
bun run dev
```

Open [http://localhost:3000](http://localhost:3000). This mode uses the repository's package snapshot. Authentication, report storage, and live database catalog features require configuring the corresponding services.

### Enabling the database and reporting features

Copy `.env.example` to `.env.local`, then fill in your Supabase and Better Auth credentials. Never hardcode secrets or commit them to the repository.

```bash
# macOS / Linux / Git Bash
cp .env.example .env.local

# Windows PowerShell
Copy-Item .env.example .env.local
```

Configure environment variables as needed, including `DATABASE_URL`, `DIRECT_URL`, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, `SUPABASE_URL`, and `SUPABASE_SERVICE_ROLE_KEY` (server-only). Set `SITE_URL` to your public origin for deployments, and set `CATALOG_REVALIDATE_TOKEN` so ingestion workers can refresh catalog caches via `POST /api/internal/catalog/revalidate`.

`DATABASE_URL` controls whether database-backed features (authentication, reports, database catalog) are active; `DIRECT_URL` is used only by Prisma CLI for migrations. If the Supavisor pooler causes issues during local development, point `DATABASE_URL` to the same session-mode connection string as `DIRECT_URL` rather than leaving it empty.

Apply migrations and prepare private storage only on database environments you manage:

```bash
bun run db:deploy
bun run storage:reports:ensure
```

### Checks

```bash
bun run lint
bun run build
bun run test:e2e
```

`next build` generates the Prisma Client during `prebuild` and runs without `DATABASE_URL`. End-to-end tests run the local app in snapshot mode across mobile and desktop browser targets.

## Backend Architecture

Next.js handles pages, authentication, and Route Handlers acting as the backend-for-frontend (BFF) between the browser and application services. Search and reporting logic stays strictly server-side; the browser never accesses Prisma or the database directly.

When `DATABASE_URL` is configured, repositories read from the Supabase catalog; otherwise, they fall back to local snapshots so the map and builds continue working without a database. Ingestion workers run separately from page requests to keep the catalog updated.

## Security

- The dashboard uses Better Auth. Accounts are invite-only, and staff/admin features are gated by per-account permissions.
- Authorization is enforced on the server for every protected operation; hiding UI tabs is never relied on as an access control.
- Reporter identities are never exposed publicly. Precise report coordinates appear publicly only with explicit opt-in consent, and evidence photos remain private. Staff access to precise locations and evidence requires dedicated permissions and is audit-logged.
- Uploaded photos are validated and re-encoded server-side into a private storage bucket with EXIF metadata stripped; reporters remain responsible for ensuring faces and license plates are not visible.
- Database, Better Auth, and Supabase service-role secrets remain server-only via environment variables. Never reuse demo credentials in production deployments.

Demo credentials in the [dashboard guide](#demo-admin-account) are intended solely for exploring the shared demonstration environment, not for personal or production deployments.

## Tech Stack

- **Application:** Next.js App Router, React, TypeScript
- **UI:** Tailwind CSS, shadcn/ui, Base UI, React Icons
- **Maps:** MapLibre GL JS and OpenFreeMap Positron
- **Server & Data:** Route Handlers, Prisma, Supabase PostgreSQL/PostGIS, Supabase Private Storage
- **Authentication & Access:** Better Auth with per-account permissions
- **PWA:** Progressive Web App with manifest, service worker, and offline fallback page
- **Runtime:** Node.js 24 and Bun 1.4.2

## Privacy and Data Licensing

- Report photos are sanitized before storage; reporters remain responsible for hiding faces and license plates.
- Evidence photos live in a private bucket with permission-gated access.
- Precise report location data can only be read by authorized staff accounts, with every access logged.
- Road network layers use Overture Maps and OpenStreetMap under the ODbL-1.0 license. Attribution shown on the map: **© OpenStreetMap contributors, Overture Maps Foundation (ODbL)**.
- Package, contract, and boundary datasets remain subject to their respective source terms. See [Data License](docs/DATA-LICENSE.md) and [Privacy Policy](src/content/legal/privacy.md).

## Documentation

- [Application architecture](docs/ARCHITECTURE.md)
- [Project status and decisions](docs/STATE.md)
- [Methodology and product boundaries](docs/PRODUCT.md)
- [UI design system](docs/DESIGN.md)
- [Reporting model](docs/REPORTS.md)
- [Security](docs/SECURITY.md)
- [Data licensing](docs/DATA-LICENSE.md)
- [Privacy policy](src/content/legal/privacy.md)
- [Terms and conditions](src/content/legal/terms.md)
