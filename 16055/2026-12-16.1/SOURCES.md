# Kootenai County, Idaho (16055) — source and validation record

Release 2026-12-16.1; retrieved 2026-12-16. Geographic reference for fictional CAD and offline navigation; not a live public safety system.

## Coverage

| Layer | Records | Source |
|---|---:|---|
| roads | 8,267 | [U.S. Census 2025 TIGER/Line roads, all Kootenai County features](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2025.html) |
| navigation | 17,582 | [TIGER shared exact-source vertices plus conservatively matched OpenStreetMap posted speed/direction tags](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2025.html) |
| addresses | 83,853 | [Kootenai County GIS published structure points without sub-unit designations and OSM contributed base address points. Integer search only.](https://map.kcgov.us/arcgis/rest/services/ASSR_Dynamic_Layers_gisapp2022/MapServer/0) |
| buildings | 19,736 | [OpenStreetMap contributors, Geofabrik Idaho extract; coverage varies](https://download.geofabrik.de/north-america/us/idaho.html) |
| hydrography | 942 | [U.S. Census 2025 TIGER/Line county area/linear water](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2025.html) |
| places | 20 | [Census places and OSM named points corroborated by Kootenai County GIS postal communities](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2025.html) |
| facilities | 61 | [Official agency public addresses matched to county GIS, HIFLD fire station references, FAA/BTS aviation and published Citylink transit facilities](https://map.kcgov.us/arcgis/rest/services/ASSR_Dynamic_Layers_gisapp2022/MapServer/0) |
| schools | 70 | [NCES public and private school GIS reference points](https://services1.arcgis.com/Ua5sjt3LWTPigjyD/ArcGIS/rest/services/Public_School_Locations_Current/FeatureServer/0) |
| railways | 179 | [BTS NTAD active railway centerlines and FRA NTAD public highway at-grade crossings](https://railroads.dot.gov/railroad-safety/divisions/crossing-safety-and-trespass-prevention/crossing-inventory) |
| trafficControls | 4,368 | [OpenStreetMap actual control nodes; shared-source-way membership and conservative TIGER association](https://download.geofabrik.de/north-america/us/idaho.html) |
| incidentSites | 18,698 | [Verified Kootenai County GIS addresses, real Census branching junctions, named OSM public features. Fictional CAD only.](https://map.kcgov.us/arcgis/rest/services/ASSR_Dynamic_Layers_gisapp2022/MapServer/0) |

## Source details

- County address service: [Structure Point](https://map.kcgov.us/arcgis/rest/services/ASSR_Dynamic_Layers_gisapp2022/MapServer/0), all 103,330 source IDs retrieved and reconciled. 19,781 explicitly designated sub-unit records excluded; 17 base points outside county. 83,532 distinct eligible published county address rows, plus 321 OSM points. No estimated house numbers.
- U.S. Census TIGER/Line 2025 official county boundaries, roads, places and hydrography. 98.54% of named source road segments in connected routing graph; disconnected fragments remain visible. Road edges are source geometry, not invented connectors.
- OpenStreetMap data © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright), [Geofabrik Idaho extract](https://download.geofabrik.de/north-america/us/idaho.html), latest retained object 2026-12-15. OSM coverage and actual traffic control operation can vary.
- Traffic controls linked conservatively via source shared-node membership and TIGER roads. Unmatched controls remain visual-only.
- Source-specific public facility locations below. HIFLD is a GIS snapshot, not a current station staffing or response authority. Confirmed current agency addresses override old locations. The former sheriff office, sold Worley Station 2, and closed Northern Idaho Advanced Care Hospital are excluded as active facilities. The published KCFR Station 5 address is marked with opening-status caveat.
- Two transit facilities only: Riverstone Transit Center and the [Seltice Park & Ride (C31)](https://www.kcgov.us/DocumentCenter/View/4609/C-Route-1-PDF), with [published GTFS position](https://www.transit.land/explore/stops/s-c2kzmgpkru-park~ride). Ordinary stops excluded.
- Actual residence-tagged OSM polygons corroborate residential incident entries. All other CAD events are fictional.
- [hospitals](https://services.arcgis.com/XG15cJAlne2vxtgt/ArcGIS/rest/services/Hospitals_hifld/FeatureServer/0): 4 raw spatial-query records (before boundary, status, deduplication and category review).
- [transit](https://services9.arcgis.com/FF3qnCUixr5w9JQi/ArcGIS/rest/services/US_HIFLD_Assets/FeatureServer/10): 0 raw spatial-query records (before boundary, status, deduplication and category review).
- [schools](https://services1.arcgis.com/Ua5sjt3LWTPigjyD/ArcGIS/rest/services/Public_School_Locations_Current/FeatureServer/0): 62 raw spatial-query records (before boundary, status, deduplication and category review).
- [police](https://services9.arcgis.com/FF3qnCUixr5w9JQi/ArcGIS/rest/services/US_HIFLD_Assets/FeatureServer/1): 12 raw spatial-query records (before boundary, status, deduplication and category review).
- [private-schools](https://services1.arcgis.com/Ua5sjt3LWTPigjyD/ArcGIS/rest/services/Private_School_Locations_Current/FeatureServer/0): 17 raw spatial-query records (before boundary, status, deduplication and category review).
- [rail](https://services.arcgis.com/xOi1kZaI0eWDREZv/ArcGIS/rest/services/NTAD_North_American_Rail_Network_Lines/FeatureServer/0): 194 raw spatial-query records (before boundary, status, deduplication and category review).
- [aviation](https://services.arcgis.com/xOi1kZaI0eWDREZv/ArcGIS/rest/services/NTAD_Aviation_Facilities/FeatureServer/0): 18 raw spatial-query records (before boundary, status, deduplication and category review).
- [fire](https://services9.arcgis.com/FF3qnCUixr5w9JQi/ArcGIS/rest/services/US_HIFLD_Assets/FeatureServer/3): 45 raw spatial-query records (before boundary, status, deduplication and category review).
- [crossings](https://services.arcgis.com/xOi1kZaI0eWDREZv/ArcGIS/rest/services/NTAD_Railroad_Grade_Crossings/FeatureServer/0): 85 raw spatial-query records (before boundary, status, deduplication and category review).

## Agency-confirmed addresses

- Kootenai County Sheriff's Office: 2451 W Dakota Ave, Hayden — https://www.kcsheriff.com/318/Contact-Us
- Coeur d'Alene Police Department: 3818 N Schreiber Way, Coeur d'Alene — https://www.cdaid.org/government/departments/police/divisions-units/patrol-division/
- Post Falls Police Department: 1717 E Polston Ave, Post Falls — https://www.postfalls.gov/224/About-Us
- Rathdrum Police Department: 8047 W Main St, Rathdrum — https://www.rathdrum.gov/people
- Spirit Lake Police Department: 6155 W Maine St, Spirit Lake — https://www.spiritlakeid.gov/policedepartment
- Idaho State Police District 1: 615 W Wilbur Ave, Coeur d'Alene — https://isp.idaho.gov/idaho-state-police-to-re-dedicate-corporal-linda-huff-memorial-rose-garden/
- Kootenai County Fire & Rescue Station 1: 404 N Idaho St, Post Falls — https://kootenaifire.com/station-locations/
- Kootenai County Fire & Rescue Station 2: 4320 W Seltice Way, Post Falls — https://kootenaifire.com/station-locations/
- Kootenai County Fire & Rescue Station 3: 4503 N Charleville Rd, Post Falls — https://kootenaifire.com/station-locations/
- Kootenai County Fire & Rescue Station 4: 367 E Kathleen Ave, Coeur d'Alene — https://kootenaifire.com/station-locations/
- Kootenai County Fire & Rescue Station 5: 5349 E Seltice Way, Post Falls — https://kootenaifire.com/station-locations/
- Coeur d'Alene Fire Station 1: 320 E Foster Ave, Coeur d'Alene — https://staging.cdaid.org/government/departments/fire/stations/
- Coeur d'Alene Fire Station 2: 3850 N Ramsey Rd, Coeur d'Alene — https://staging.cdaid.org/government/departments/fire/stations/
- Coeur d'Alene Fire Station 3: 1500 N 15th St, Coeur d'Alene — https://staging.cdaid.org/government/departments/fire/stations/
- Coeur d'Alene Fire Station 4: 6564 N Atlas Rd, Coeur d'Alene — https://staging.cdaid.org/government/departments/fire/stations/
- Northern Lakes Fire District Station 1: 125 W Hayden Ave, Hayden — https://northernlakesfire.com/contact-us/
- Northern Lakes Fire District Station 3: 17763 N Pope Rd, Hayden — https://northernlakesfire.com/contact-us/; https://thefigtree.org/connections/resources/civics/PublicSafety.pdf
- Spirit Lake Fire District Station 1: 32168 N 6th Ave, Spirit Lake — https://www.spiritlakefire.com/firestations
- Kootenai Health: 2003 N Kootenai Health Way, Coeur d'Alene — https://www.kh.org/location/kootenai-health-coeur-dalene
- Northwest Specialty Hospital: 750 N Syringa St, Post Falls — https://northwestspecialtyhospital.com/contact-us/
- Rehabilitation Hospital of the Northwest: 3372 E Jenalan Ave, Post Falls — https://niach.ernesthealth.com/
- Post Falls ER & Hospital: 497 S Beck Rd, Post Falls — https://postfallserhospital.com/contact-us/
- Riverstone Transit Center: 2400 W Riverstone Dr, Coeur d'Alene — https://www.kcgov.us/486/Transit-Services

## Scope and validation

- Complete source datasets retrieved for the specified geographic scope; coverage is not a guarantee of every real-world feature.
- Sub-unit-designated county records were excluded rather than inventing base addresses. Address index supports integer house numbers.
- Only transit centers and park-and-rides, not ordinary bus stops.
- Some source GIS fire station records do not have independently confirmed current operational status; known closures and relocations reconciled.
- No local live feed profile configured.
- Cross-county routes not supported.
- Verified 1.3.4 runtime startup, rendered roads, actual address query, Coeur d'Alene–Post Falls road route, GPS county inclusion, checksum failure, complete install, inactive county loading exclusion, active county switch, lazy addresses and interrupted native transfer/resume. Physical tablet not tested.
