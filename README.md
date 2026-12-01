<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Salesforce CRM With SOQL Pushdown in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-salesforce/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-salesforce/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-salesforce/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-salesforce?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/salesforce/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-salesforce</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Join Salesforce to the data Salesforce reports cannot reach — product usage, billing,
support tickets in local Parquet — from plain DuckDB SQL. DuckDB filters, projections and
`ORDER BY … LIMIT` become SOQL, so a six-column query against a 900-field object fetches
six fields; large scans move to Bulk API 2.0 jobs whose `Sforce-Locator` is a resumable
cursor; column types come from the org's own describe metadata. Read-only.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/salesforce/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'salesforce' AS salesforce (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-salesforce'
);

-- 15- and 18-character forms of the same id collapse to one join key
SELECT salesforce.main.id18(opportunity_id) AS join_key, count(*) AS rows
FROM (VALUES ('001Dn00000AbCdE'), ('001Dn00000AbCdEIAV')) t(opportunity_id)
GROUP BY join_key;

-- Shorten an API id to its report form
SELECT salesforce.main.id15('001Dn00000AbCdEIAV') AS short_id;

-- Count ids by object-type prefix
SELECT salesforce.main.key_prefix(what_id) AS prefix, count(*) AS tasks
FROM (VALUES ('006Dn000001aBcD'), ('001Dn00000AbCdE')) t(what_id)
GROUP BY prefix
ORDER BY prefix;
```

## Connect an org

**JWT bearer (recommended, no user interaction).** A 30–60 minute admin task:

1. Make a key pair and self-signed certificate:
   `openssl req -x509 -newkey rsa:2048 -nodes -keyout sf.key -out sf.crt -days 730 -subj "/CN=vgi-salesforce"`.
2. Setup → App Manager → **New Connected App** (or External Client App): enable OAuth,
   callback `http://localhost:1717/OauthRedirect`, scopes **api** and
   **refresh_token, offline_access**, tick **Use digital signatures** and upload `sf.crt`.
3. Manage → **Edit Policies**: Permitted Users = *Admin approved users are pre-authorized*;
   then add the integration user's profile or a permission set under **Manage Profiles /
   Permission Sets**.
4. Copy the **Consumer Key** (CLIENT_ID). Use a read-only integration user.
5. `CREATE SECRET (TYPE salesforce, INSTANCE_URL 'https://<domain>.my.salesforce.com', CLIENT_ID '…', USERNAME '<integration user>', PRIVATE_KEY getenv('SF_JWT_KEY'))`.
   Sandboxes add `LOGIN_URL 'https://test.salesforce.com'`.

Salesforce's own error comes back verbatim (`user hasn't approved this consumer` = step 3).
Other flows: client credentials (`CLIENT_ID` + `CLIENT_SECRET`, exchanged at the
instance URL), refresh token (`CLIENT_ID` + `REFRESH_TOKEN` [+ `CLIENT_SECRET`]), or a
pre-issued `ACCESS_TOKEN`. Username + password + security token is not supported.
`API_VERSION` pins the REST version (default `64.0`). Tokens are cached in memory and
never written to scan state or logs; a 401 re-authenticates once.

## Documentation

- **[Orchard: Query Salesforce CRM With SOQL Pushdown](https://query.farm/products/orchard/connectors/salesforce/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/salesforce/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun: ID checksums (property), naming, types, SOQL grammar (fuzz), JWT, CSV
make test-sql                  # test/sql/*.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
