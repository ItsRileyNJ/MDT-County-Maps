# MDT County Map Catalog

Public, offline-ready geographic packages for the Spokane County MDT simulator. Spokane County (FIPS 53063) is bundled with the application and is not duplicated here. Additional counties are published only after their geographic data has been audited.

Each package uses an immutable county FIPS/revision path with a data-only manifest and numbered JSON parts. The application verifies SHA-256 hashes, coverage and schema before activating a map. Required layers: roads, navigation, published numbered addresses, detailed buildings, hydrography, geographic places, public facilities, schools, railways, traffic controls and grounded incident locations. Counts naturally differ by county. No invented addresses or locations should be published. Each source must be attributed and licensed for redistribution.

No player records, personal session data, GPS histories, signing keys or private application source belong in this public repository.

## Available counties

| County | FIPS | Revision | Source audit |
|---|---|---|---|
| Stevens County, Washington | 53065 | 2026-12-16.1 | [Sources and validation](53065/2026-12-16.1/SOURCES.md) |
| Kootenai County, Idaho | 16055 | 2026-12-16.1 | [Sources and validation](16055/2026-12-16.1/SOURCES.md) |

Use the app's county manager in version 1.3.4 or later. The catalog is published atomically with all verified parts; the app keeps downloaded counties on disk and only the active county in memory.
