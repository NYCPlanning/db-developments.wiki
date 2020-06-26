## Source data
### `dob_jobapplications`
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/DOB-Job-Application-Filings/ic3t-wcy2)
> This dataset contains all job applications submitted through the Borough Offices, through eFiling, or through the HUB, which have a "Latest Action Date" since January 1, 2000. This dataset does not include jobs submitted through DOB NOW. See the DOB NOW: Build – Job Application Filings dataset for DOB NOW jobs.

### `dob_permitissuance`
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/DOB-Permit-Issuance/ipu4-2q9a)
> The Department of Buildings (DOB) issues permits for construction and demolition activities in the City of New York. The construction industry must submit an application to DOB with details of the construction job they would like to complete. The primary types of application, aka job type, are: New Building, Demolition, and Alterations Type 1, 2, and 3. Each job type can have multiple work types, such as general construction, boiler, elevator, and plumbing. Each work type will receive a separate permit. (See the DOB Job Application Filings dataset for information about each job application.) Each row/record in this dataset represents the life cycle of one permit for one work type. The dataset is updated daily with new records, and each existing record will be updated as the permit application moves through the approval process to reflect the latest status of the application.

### `dob_cofos`
+ received by email from DOB
+ containing historical (from 2000) records as well (dob_cofos_append)
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/DOB-Certificate-Of-Occupancy/bs8b-p36w)

> A Certificate of Occupancy (CO) states a building’s legal use and/or type of permitted occupancy. New buildings must have a CO, and existing buildings must have a current or amended CO when there is a change in use, egress or type of occupancy. No one may legally occupy a building until the Department has issued a Certificate of Occupancy or Temporary Certificate of Occupancy. The Department issues a final Certificate of Occupancy when the completed work matches the submitted plans for new buildings or major alterations. It issues a Letter of Completion for minor alterations to properties. These documents confirm the work complies with all applicable laws, all paperwork has been completed, all fees owed to the Department have been paid, all relevant violations have been resolved and all necessary approvals have been received from other City Agencies.

### `dcp_mappluto`
+ shoreline clipped version here

### `doitt_building_footprints`
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/Building-Footprints/nqwf-w8eh)

> Shapefile of footprint outlines of buildings in New York City. Please see the following [link](https://github.com/CityOfNewYork/nyc-planimetrics/blob/master/Capture_Rules.md). Previously posted versions of the data are retained to comply with Local Law 106 of 2015 and can be provided upon request made to Open Data.

### `doitt_building_footprints_historical`
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/Building-Footprints-Historical-Shape/s5zg-yzea)

> Building Footprints Historical Shape
Shapefile of historical footprint outlines of buildings in New York City. 
Please see the following [link](https://github.com/CityOfNewYork/nyc-planimetrics/blob/master/Capture_Rules.md) for additional documentation. Previously posted versions of the data are retained to comply with Local Law 106 of 2015 and can be provided upon request made to Open Data.

### `hpd_hny_units_by_building`
+ [NYC Opendata](https://data.cityofnewyork.us/Housing-Development/Housing-New-York-Units-by-Building/hg8x-zxpr/data)

> **Housing New York Units by Building**
The Department of Housing Preservation and Development (HPD) reports on buildings, units, and projects that began after January 1, 2014 and are counted towards the Housing New York plan. The Housing New York Units by Building file presents this data by building, and includes building-level data, such as house number, street name, BBL, and BIN for each building in a project. The unit counts are provided by building. For additional documentation, including a data dictionary, review the attachments in the “About this Dataset” section of the Primer landing page.

### `census_units10`
+ provided by PopDiv
+ block level

### `census_units10_adj`
+ provided by PopDiv
+ tract level


## Lookups
### `LOOKUP_occ`
+ maps occupancy from DOB codes to descriptive names
+ maintained in a [csv](https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_occ.csv)
### `LOOKUP_ownership`
+ maps ownership from three DOB fields (cityowned, ownertype, nonprofit) to a single descriptive ownership field
+ maintained in a [csv](https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_ownership.csv)
### `LOOKUP_geo`
+ maps census tracts to the larger administrative units they nest into -- puma, nta, borough
+ mainteined in a [csv](https://github.com/NYCPlanning/db-developments/blob/dev/developments_build/data/lookup_geo.csv)
### `council_members`
+ maps council district to the name of the current council member
+ from [NYC Open Data](https://data.cityofnewyork.us/City-Government/Council-Members/uvw5-9znb)

## Spatial boundary data
### `dco_boroboundaries_wi`
+ borough boundaries including water
### `dcp_cd_boundaries`
+ community district boundaries
### `dcp_census_blocks`
+ census block boundaries (2010)
### `dcp_census_tracts`
+ census tract boundaries (2010)
### `dcp_councildistricts`
+ council district boundaries
### `dcp_firecompanies`
+ fire company boundaries
### `dcp_policeprecincts`
+ police precinct boundaries
### `dcp_school_districts`
+ school district boundaries
### `doe_eszones`
+ elementary school zone boundaries
### `doe_mszones`
+ middle school zone boundaries
### `doe_school_subdistricts`
+ school sub-districts
### `doitt_zipcodeboundaries`
+ zip code boundaries
### `dof_shoreline`
+ DOF's shoreline file
### `dof_shoreline_subdivide`
+ created in _function.sql
+ a simplified version of `dof_shoreline`


## Initial attribute mapping
### `_INIT_devdb`
+ created in `_init.sql`
+ It creates an initial field mapping from `dob_jobapplications` to `devdb`
+ fields columns that are 1-to-1 mapping and temporary fields noted with `_` (such as `_occ_prop`) for upcoming calculation

### `INIT_devdb`
+ created in `init.sql`
+ `_INIT_devdb + SPATIAL_devdb = INIT_devdb`
+ The idea is that `INIT_devdb` is `_INIT_devdb` with spatial columns (geo_bbl, geo_bin ...)

## Geocoding and spatial joins
### `_GEO_devdb`
+ created in running `geocode.py`
+ this is generated by geosupport, taking address info and uid from `_INIT_devdb`

### `GEO_devdb`
+ created in running `_geo.sql`
+ Since we have logic assigning `geom`, this table contains all the spatial columns from `_GEO_devdb` but with geom coming from centroid based on hierarchy (building foot print centroid using bin ->  building foot print centroid using geo_bin -> geosupport lot centroid -> mappluto lot centroid & etc)
+ So this table is basically the same as `_GEO_devdb` but different `geom` and `latlon`
+ this table contains all the spatial attributes extracted through **geosupport**


### `_SPATIAL_devdb`
+ created in `_spatial.sql`
+ Taking newly assigned geom from `GEO_devdb`, we do spatial joins to extract spatial boundaries (cd, nta, zipcode & etc)
+ this table contains all the spatial attributes extracted through **spatial join**

### `SPATIAL_devdb`
+ created in `spatial.sql`
+ this table is creating a consolidated spatial attribute table from _SPATIAL_devdb and GEO_devdb. Depends on the scenario, there's logic to pick spatial attributes from either _SPATIAL_devdb or GEO_devdb.
+ it has the same schema as GEO_devdb, _SPATIAL_devdb

## Occupancy and units
### `OCC_lookup`
+ created in `_lookup.sql`
+ containing `dob_occ` and their translation to devdb `occ`

### `_OCC_devdb`
+ created in  `_occ.sql`
+ this table translates `dob_occ` to devdb `occ` using `OCC_lookup`
+ `occ_prop` and `occ_init` are assigned and corrected

### `OCC_devdb`
+ created in  `_occ.sql`
+ this table assigns `occ_category` and makes corrections on `occ_category`
+ this table contains `occ_prop`, `occ_init`, and `occ_category`

### `_UNITS_devdb`
+ created in  `_units.sql`
+ `units_prop` and `units_init` are assigned and corrected

### `UNITS_devdb`
+ created in  `_units.sql`
+ assigning `units_net` using finalized `units_prop` and `units_init` 
+ contains `units_prop`, `units_init` and `units_net`

## Assigning status
### `CO_devdb`
+ created in `_co.sql`
+ assigns co related columns

### `_MID_devdb`
+ created in `_mid.sql`
+ A temporary table that consolidates fields from `UNITS_devdb`, `OCC_devdb`, `CO_devdb`, `STATUS_Q_devdb` for the purpose of computing the `status` field

### `MID_devdb`
+ created in `mid.sql`
+ `_MID_devdb + STATUS_devdb -> MID_devdb`

### `STATUS_devdb`
+ created in `_status.sql`
+ computed from `_MID_devdb`

## Merging with Non-DOB attributes
### `HNY_geocode_results`
+ contains results of running `hpd_hny_units_by_building` through Geosupport 1B
+ created in geocode_hny.py

### `HNY_geo`
+ contains relevant columns from `hpd_hny_units_by_building`, joined with spatial information from `HNY_geocode_results`

### `HNY_matches`
+ created in `_hny.sql`
+ contains matches between hny building-level records and dob jobs, where the match_priority is the lowest number of
     + 1: Residential new building matched on both BIN & BBL
     + 2: Residential new building matched only on BBL
     + 3: Residential new building matched spatially
     + 4: Alteration or non-residential non-demolition matched on both BIN & BBL
     + 5: Alteration or non-residential non-demolition matched only on BBL
     + 6: Alteration or non-residential non-demolition matched spatially

### `HNY_no_match`
+ created `_hny.sql`
+ contains the subset of `HNY_geo` that did not match with a DOB job using any of the above methods. This is the opposite subset to `HNY_matches`

### `CORR_hny_matches`
+ contains corrections to `HNY_matches`. This file is populated by manual review. Matches are either added or removed.
+ applied in `_hny.sql`

### `HNY_devdb`
+ created in `_hny.sql`
+ contains fields from `MID_devdb`, along with hny fields
+ join method includes logic to handle one-to-many, many-to-one, and many-to-many cases

### `PLUTO_devdb`
+ created in `_pluto.sql`
+ contains all the pluto fields

## Converting to final schema for export
### `FINAL_devdb`
+ created in `final.sql`
+ takes columns for final output from `MID_devdb`, `PLUTO_devdb`, `HNY_devdb` and puts them in desired order.
+ for `boro`, `bin`, `bbl`, `address_numbr`, `address_st`, and `address`, data comes from the geosupport fields (`geo_` prefixed) where possible, otherwise from source data.

### `EXPORT_devdb`

### `EXPORT_housing`

## QAQC tables
### `_INIT_qaqc`
### `_INIT_qaqc`
### `GEO_qaqc`
### `STATUS_qaqc`
### `UNITS_qaqc`
### `MID_qaqc`
### `FINAL_qaqc`
### `MATCH_dem_nb`

## Aggregation tables
### `YEARLY_devdb`
### `_AGGREGATE_block`
### `_AGGREGATE_tract`
### `AGGREGATE_block`
### `AGGREGATE_tract`
### `AGGREGATE_nta`
### `AGGREGATE_puma`
### `AGGREGATE_comunitydist`
### `AGGREGATE_councildist`

## Logs
### `CORR_devdb`

built with [mermaid](https://mermaid-js.github.io/mermaid-live-editor)
[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBkb2Jfam9iYXBwbGljYXRpb25zW2RvYl9qb2JhcHBsaWNhdGlvbnNdXG4gICAgX0lOSVRfZGV2ZGIoX0lOSVRfZGV2ZGIpXG4gICAgSU5JVF9kZXZkYntJTklUX2RldmRifVxuICAgIF9HRU9fZGV2ZGIoX0dFT19kZXZkYilcbiAgICBHRU9fZGV2ZGJbR0VPX2RldmRiXVxuICAgIF9TUEFUSUFMX2RldmRiKF9TUEFUSUFMX2RldmRiKVxuICAgIFNQQVRJQUxfZGV2ZGJbU1BBVElBTF9kZXZkYl1cbiAgICBfT0NDX2RldmRiKF9PQ0NfZGV2ZGIpXG4gICAgT0NDX2RldmRiW09DQ19kZXZkYl1cbiAgICBfVU5JVFNfZGV2ZGIoX1VOSVRTX2RldmRiKVxuICAgIFVOSVRTX2RldmRiW1VOSVRTX2RldmRiXVxuICAgIG9jY19sb29rdXBbT0NDX2xvb2t1cF1cbiAgICBzdGF0dXNfbG9va3VwW1NUQVRVU19sb29rdXBdXG4gICAgQ09fZGV2ZGJbQ09fZGV2ZGJdXG4gICAgU1RBVFVTX1FfZGV2ZGJbU1RBVFVTX1FfZGV2ZGJdXG4gICAgZG9iX3Blcm1pdGlzc3VhbmNlW2RvYl9wZXJtaXRpc3N1YW5jZV1cbiAgICBkb2JfY29mb3NbZG9iX2NvZm9zXVxuICAgIF9NSURfZGV2ZGIoX01JRF9kZXZkYilcbiAgICBNSURfZGV2ZGJ7TUlEX2RldmRifVxuICAgIFNUQVRVU19kZXZkYltTVEFUVVNfZGV2ZGJdXG4gICAgSE5ZX2RldmRiW0hOWV9kZXZkYl1cbiAgICBkb2Jfam9iYXBwbGljYXRpb25zIC0tPiBfSU5JVF9kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPnxnZW9jb2Rpbmd8IF9HRU9fZGV2ZGJcbiAgICBvY2NfbG9va3VwIC0tPiBfT0NDX2RldmRiXG4gICAgc3RhdHVzX2xvb2t1cCAtLT4gX09DQ19kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPiBJTklUX2RldmRiXG4gICAgSU5JVF9kZXZkYiAtLT4gfHJlY29kZSB3aXRoIG9jY19sb29rdXB8IF9PQ0NfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfR0VPX2RldmRiIC0tPiBHRU9fZGV2ZGJcbiAgICBHRU9fZGV2ZGIgLS0-IHxzcGF0aWFsIGpvaW5zfCBfU1BBVElBTF9kZXZkYlxuICAgIF9TUEFUSUFMX2RldmRiIC0tPiBTUEFUSUFMX2RldmRiXG4gICAgU1BBVElBTF9kZXZkYiAtLT4gSU5JVF9kZXZkYlxuICAgIF9PQ0NfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIG9jY19jYXRlZ29yeXwgT0NDX2RldmRiXG4gICAgT0NDX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfVU5JVFNfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIHVuaXRzX25ldHwgVU5JVFNfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBDT19kZXZkYlxuICAgIGRvYl9jb2ZvcyAtLT4gQ09fZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBTVEFUVVNfUV9kZXZkYlxuICAgIGRvYl9wZXJtaXRpc3N1YW5jZSAtLT4gU1RBVFVTX1FfZGV2ZGJcblxuICAgIElOSVRfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBTVEFUVVNfUV9kZXZkYiAtLT4gX01JRF9kZXZkYlxuICAgIENPX2RldmRiIC0tPiBfTUlEX2RldmRiXG4gICAgVU5JVFNfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBPQ0NfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcblxuICAgIF9NSURfZGV2ZGIgLS0-IFNUQVRVU19kZXZkYlxuICAgIFNUQVRVU19kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgX01JRF9kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgTUlEX2RldmRiIC0tPiB8IGZpbmQgaG55IG1hdGNoZXN8IEhOWV9tYXRjaGVzXG4gICAgaHBkX2hueV91bml0c19ieV9idWlsZGluZyAtLT4gfCBmaW5kIGRvYiBtYXRjaGVzfCBITllfbWF0Y2hlc1xuICAgIEhOWV9tYXRjaGVzIC0tPiAgfCBobnlfaWQgKyBhbGxfaG55X3VuaXRzICsgYWZmb3JkYWJsZV91bml0c3xITllfZGV2ZGJcbiAgICBNSURfZGV2ZGIgLS0-ICBITllfZGV2ZGIiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBkb2Jfam9iYXBwbGljYXRpb25zW2RvYl9qb2JhcHBsaWNhdGlvbnNdXG4gICAgX0lOSVRfZGV2ZGIoX0lOSVRfZGV2ZGIpXG4gICAgSU5JVF9kZXZkYntJTklUX2RldmRifVxuICAgIF9HRU9fZGV2ZGIoX0dFT19kZXZkYilcbiAgICBHRU9fZGV2ZGJbR0VPX2RldmRiXVxuICAgIF9TUEFUSUFMX2RldmRiKF9TUEFUSUFMX2RldmRiKVxuICAgIFNQQVRJQUxfZGV2ZGJbU1BBVElBTF9kZXZkYl1cbiAgICBfT0NDX2RldmRiKF9PQ0NfZGV2ZGIpXG4gICAgT0NDX2RldmRiW09DQ19kZXZkYl1cbiAgICBfVU5JVFNfZGV2ZGIoX1VOSVRTX2RldmRiKVxuICAgIFVOSVRTX2RldmRiW1VOSVRTX2RldmRiXVxuICAgIG9jY19sb29rdXBbT0NDX2xvb2t1cF1cbiAgICBzdGF0dXNfbG9va3VwW1NUQVRVU19sb29rdXBdXG4gICAgQ09fZGV2ZGJbQ09fZGV2ZGJdXG4gICAgU1RBVFVTX1FfZGV2ZGJbU1RBVFVTX1FfZGV2ZGJdXG4gICAgZG9iX3Blcm1pdGlzc3VhbmNlW2RvYl9wZXJtaXRpc3N1YW5jZV1cbiAgICBkb2JfY29mb3NbZG9iX2NvZm9zXVxuICAgIF9NSURfZGV2ZGIoX01JRF9kZXZkYilcbiAgICBNSURfZGV2ZGJ7TUlEX2RldmRifVxuICAgIFNUQVRVU19kZXZkYltTVEFUVVNfZGV2ZGJdXG4gICAgSE5ZX2RldmRiW0hOWV9kZXZkYl1cbiAgICBkb2Jfam9iYXBwbGljYXRpb25zIC0tPiBfSU5JVF9kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPnxnZW9jb2Rpbmd8IF9HRU9fZGV2ZGJcbiAgICBvY2NfbG9va3VwIC0tPiBfT0NDX2RldmRiXG4gICAgc3RhdHVzX2xvb2t1cCAtLT4gX09DQ19kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPiBJTklUX2RldmRiXG4gICAgSU5JVF9kZXZkYiAtLT4gfHJlY29kZSB3aXRoIG9jY19sb29rdXB8IF9PQ0NfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfR0VPX2RldmRiIC0tPiBHRU9fZGV2ZGJcbiAgICBHRU9fZGV2ZGIgLS0-IHxzcGF0aWFsIGpvaW5zfCBfU1BBVElBTF9kZXZkYlxuICAgIF9TUEFUSUFMX2RldmRiIC0tPiBTUEFUSUFMX2RldmRiXG4gICAgU1BBVElBTF9kZXZkYiAtLT4gSU5JVF9kZXZkYlxuICAgIF9PQ0NfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIG9jY19jYXRlZ29yeXwgT0NDX2RldmRiXG4gICAgT0NDX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfVU5JVFNfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIHVuaXRzX25ldHwgVU5JVFNfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBDT19kZXZkYlxuICAgIGRvYl9jb2ZvcyAtLT4gQ09fZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBTVEFUVVNfUV9kZXZkYlxuICAgIGRvYl9wZXJtaXRpc3N1YW5jZSAtLT4gU1RBVFVTX1FfZGV2ZGJcblxuICAgIElOSVRfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBTVEFUVVNfUV9kZXZkYiAtLT4gX01JRF9kZXZkYlxuICAgIENPX2RldmRiIC0tPiBfTUlEX2RldmRiXG4gICAgVU5JVFNfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBPQ0NfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcblxuICAgIF9NSURfZGV2ZGIgLS0-IFNUQVRVU19kZXZkYlxuICAgIFNUQVRVU19kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgX01JRF9kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgTUlEX2RldmRiIC0tPiB8IGZpbmQgaG55IG1hdGNoZXN8IEhOWV9tYXRjaGVzXG4gICAgaHBkX2hueV91bml0c19ieV9idWlsZGluZyAtLT4gfCBmaW5kIGRvYiBtYXRjaGVzfCBITllfbWF0Y2hlc1xuICAgIEhOWV9tYXRjaGVzIC0tPiAgfCBobnlfaWQgKyBhbGxfaG55X3VuaXRzICsgYWZmb3JkYWJsZV91bml0c3xITllfZGV2ZGJcbiAgICBNSURfZGV2ZGIgLS0-ICBITllfZGV2ZGIiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

<details> <summary> Mermaid Markdown </summary>

```mermaid
graph TD
    dob_jobapplications[dob_jobapplications]
    _INIT_devdb(_INIT_devdb)
    INIT_devdb{INIT_devdb}
    _GEO_devdb(_GEO_devdb)
    GEO_devdb[GEO_devdb]
    _SPATIAL_devdb(_SPATIAL_devdb)
    SPATIAL_devdb[SPATIAL_devdb]
    _OCC_devdb(_OCC_devdb)
    OCC_devdb[OCC_devdb]
    _UNITS_devdb(_UNITS_devdb)
    UNITS_devdb[UNITS_devdb]
    occ_lookup[OCC_lookup]
    status_lookup[STATUS_lookup]
    CO_devdb[CO_devdb]
    STATUS_Q_devdb[STATUS_Q_devdb]
    dob_permitissuance[dob_permitissuance]
    dob_cofos[dob_cofos]
    _MID_devdb(_MID_devdb)
    MID_devdb{MID_devdb}
    STATUS_devdb[STATUS_devdb]
    HNY_devdb[HNY_devdb]
    dob_jobapplications --> _INIT_devdb
    _INIT_devdb -->|geocoding| _GEO_devdb
    occ_lookup --> _OCC_devdb
    status_lookup --> _OCC_devdb
    _INIT_devdb --> INIT_devdb
    INIT_devdb --> |recode with occ_lookup| _OCC_devdb
    INIT_devdb --> _UNITS_devdb
    _GEO_devdb --> GEO_devdb
    GEO_devdb --> |spatial joins| _SPATIAL_devdb
    _SPATIAL_devdb --> SPATIAL_devdb
    SPATIAL_devdb --> INIT_devdb
    _OCC_devdb --> |corrections + occ_category| OCC_devdb
    OCC_devdb --> _UNITS_devdb
    _UNITS_devdb --> |corrections + units_net| UNITS_devdb
    INIT_devdb --> CO_devdb
    dob_cofos --> CO_devdb
    INIT_devdb --> STATUS_Q_devdb
    dob_permitissuance --> STATUS_Q_devdb

    INIT_devdb --> _MID_devdb
    STATUS_Q_devdb --> _MID_devdb
    CO_devdb --> _MID_devdb
    UNITS_devdb --> _MID_devdb
    OCC_devdb --> _MID_devdb

    _MID_devdb --> STATUS_devdb
    STATUS_devdb --> MID_devdb
    _MID_devdb --> MID_devdb
    MID_devdb --> | find hny matches| HNY_matches
    hpd_hny_units_by_building --> | find dob matches| HNY_matches
    HNY_matches -->  | hny_id + all_hny_units + affordable_units|HNY_devdb
    MID_devdb -->  HNY_devdb
```
</details>

<details>
<summary> Before Refactor </summary> 

## Input tables 
### dob_cofos
### dob_jobapplications
### hpd_hny_units_by_building

## Intermediate tables
### developments
+ Created in create.sql, but not populated until jobnumber.sql (**these two scripts should be combined**)

### developments_hny
+ Created in dob_hny_create.sql. Initially contains a copy of developments.

### hny
+ Created in hny_create.sql
+ Initially contains content from hpd_hny_units_by_building merged with geocoded records from hpd_hny_units_by_building which aren't flagged as confidential, and where `reporting_construction_type` is "New Construction". Also merged with geocoded records from housing_input_hny_job_manual.

### hny_job_lookup
+ Created as an empty table in hny_job_lookup.sql (**CHANGE THIS**)
+ Contains `hny_id` (a hash) from hny, and `job_number`, `job_type` from developments_hny NB records where they are merged on:
    + `geo_bbl`, `geo_bin`, having `total_units` within 5 of `units_prop`: match_method = 'BINandBBL'
    + `geo_bbl`, having `total_units` within 5 of `units_prop`: match_method = 'BBLONLY'
    + hny `geom` within developments `geom`: match_method = 'Spatial'
+ Also populated in hny_manual_match.sql, w

### hny_geocode_results
+ Created in geocode_hny.py
+ Contains geocoded records from hpd_hny_units_by_building which aren't flagged as confidential, and where `reporting_construction_type` is "New Construction".

### hny_manual_geocode_results
+ Created in geocode_hny.py
+ Contains geocoded records from housing_input_hny_job_manual

### hny_manual
+ Created in hny_manual_geomerge.sql
+ Contains housing_input_hny_job_manual fields merged with hny_manual_geocode_results, along with a hash hny_id

## QAQC tables
### dev_qc_water 
+ Created in latlong.sql
### qc_millionbinresearch
+ Created in dropmillionbin.sql
+ Contains `job_number`,`job_type`, `dob_bin`, `geo_bin` from developments for records with million bins


### developments_co
+ Created in cotable.sql
+ Contains a subset of fields from dob_cofos where the job numbers exist in developments

## Output tables (exports)
### developments_export
+ Created in export.sql
+ The only purpose of this table, as distinct from developments_hny, is to rename and reorder columns. This was a last-step way of changing schema and should be built in to the process upstream.
+ Other last-step fixes update developments_export in export.sql, including 
    + Forcing `occ_category` to be residential for records where corrections resulted in non-null unit fields, or there are keyword matches in `occ_category`, `occ_proposed`, `occ_initial`, excluding HNY hotels or dorms that are not mixed-use. Every other record has the `occ_category` forced to "Other." This should move upstream.
    + Overwriting `units_initial`, `units_net`, and `units_prop` to zero for non-residential rows (after the forced correction above). This should be moved upstream.

### devdb_export
+ Created in export.sql
+ This is a cut of developments_export where dates are in the desired range and the outlier flag is FALSE (this logic isn't relevant anymore)

### housing_export
+ Created in export.sql
+ Same time cut as devdb_export, but only includes records where `occ_category` is "Other." Currently, the time filter logic gets repeated, rather than extracting housing_export as a subset of devdb_export.
</details>
