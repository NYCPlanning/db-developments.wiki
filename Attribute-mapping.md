Working notes on each attribute in the developments database. 
For each, describe where it first comes from (data source and script that does the mapping), which scripts alter the values, and a high-level description of the logic used to alter it. Also describe the dependencies between attributes.

### `job_number`
+ Mapped from dob_jobapplications in jobnumber.sql.

### `job_type`
+ Mapped from dob_jobapplications in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_description`.
+ In housing_input_research.sql, records with descriptions that indicate a test get removed
+ In jobtype.sql, "A1" gets mapped to "Alteration", "DM" to "Demolition", "NB" to "New Building"

### `job_description`
+ Mapped from dob_jobapplications in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_type`.

### `occ_init`
+ Mapped from dob_jobapplications in jobnumber.sql
+ Formatted in clean.sql
+ In occ_.sql, this field gets overwritten by the table housing_input_lookup_occupancy, in different steps depending on whether the date is before or after 2008
+ In occ_.sql, new buildings and demolitions have this field set to "Empty Lot". Alterations or demolitions containing the phrase "GARAGE" in their `job_description` have this field set to "Garage/Miscellaneous." 

### `occ_prop`
+ Mapped from dob_jobapplications in jobnumber.sql
+ Formatted in clean.sql
+ In occ_.sql, this field gets overwritten by the table housing_input_lookup_occupancy, in different steps depending on whether the date is before or after 2008
+ In occ_.sql, new buildings and demolitions have this field set to "Empty Lot." 
+ occ_.sql contains logic for garages:
    + Alterations or demolitions containing the phrase "GARAGE" in their `job_description` have this field set to "Garage/Miscellaneous." 
    + This happens for New Buildings, only if there aren't other key words indicating a new residence. 
    + If multiple new building jobs share the same address and `units_prop`, see if one of these records does not contain the phrase "GARAGE." If so, the others are assumed to be the garages. For these records, `occ_prop` to "Garage/Miscellaneous."

### `occ_category`
+ This gets set in occ_.sql. Cases where occ_init or occ_proposed is similar to the word "RESIDENTIAL" or "ASSISTED LIVING" get the value "Residential." All others get the value "Other."

### `stories_init`
+ Mapped from dob_jobapplications in jobnumber.sql, NULLs are formatted in clean.sql

### `stories_prop`
Mapped from dob_jobapplications in jobnumber.sql

### `zoningsft_init`
+ Mapped from dob_jobapplications in jobnumber.sql, NULLs are formatted in clean.sql

### `zoningsft_prop`
+ Mapped from dob_jobapplications in jobnumber.sql, NULLs are formatted in clean.sql

### `units_init`
+ Mapped from dob_jobapplications in jobnumber.sql
+ In units_.sql, this gets set to 0 where the `job_type` indicates a new building and `units_init` is NULL
+ In units_.sql, this gets set to 0 when a hotel is converted into multiple dwelling units (identified by `occ_init` that are like "Hotel" and `occ_prop` that are like "Residential" or "Assisted," excluding records with a `x_mixeduse` flag).
+ As a final step in units_.sql, this field is formatted as numeric

### `units_prop`
+ Mapped from dob_jobapplications in jobnumber.sql
+ In units_.sql, this gets set to 0 where the `job_type` indicates a demolition and `units_prop` is NULL
+ In units_.sql, this gets set to 0 when multiple dwelling units are converted to hotels (identified by `occ_init` that are like "Residential" or "assisted" and `occ_prop` that are like "Hotel," excluding records with a `x_mixeduse` flag).
+ As a final step in units_.sql, this field is formatted as numeric

### `units_net` 

### `units_complete`
### `units_incomplete`
### `co_earliest_effectivedate`
### `co_latest_effectivedate`
### `co_latest_certtype`
### `co_latest_units`
### `status`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_date`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_a`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_d`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_p`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_q`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_r`
+ Mapped from dob_jobapplications in jobnumber.sql
### `status_x`
+ Mapped from dob_jobapplications in jobnumber.sql
### `year_permit`
### `year_complete`
### `ZoningDist1`
+ Mapped from dob_jobapplications in jobnumber.sql
### `ZoningDist2`
+ Mapped from dob_jobapplications in jobnumber.sql
### `ZoningDist3`
+ Mapped from dob_jobapplications in jobnumber.sql
### `SpecialDist1`
+ Mapped from dob_jobapplications in jobnumber.sql
### `SpecialDist2`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Landmark`
+ Mapped from dob_jobapplications in jobnumber.sql
### `CityOwned`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_Type`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_NonProf`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_FirstNm`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_LastNm`
+ Mapped from dob_jobapplications in jobnumber.sql
### Owner_BizNm
Mapped from dob_jobapplications in jobnumber.sql
### `Owner_Address`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_ZipCode`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Owner_Phone`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Height_Init`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Height_Prop`
+ Mapped from dob_jobapplications in jobnumber.sql
### `ConstructnSF`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Enlrg_Horiz`
+ Mapped from dob_jobapplications in jobnumber.sql
### `Enlrg_Vert`
+ Mapped from dob_jobapplications in jobnumber.sql
### `EnlargementSF`
+ Mapped from dob_jobapplications in jobnumber.sql
### `CostEstimate`
+ Mapped from dob_jobapplications in jobnumber.sql
### `LoftBoardCert`
+ Mapped from dob_jobapplications in jobnumber.sql
### `eDesignation`
+ Mapped from dob_jobapplications in jobnumber.sql
### `CurbCut`
+ Mapped from dob_jobapplications in jobnumber.sql
### `TractHomes`
+ Mapped from dob_jobapplications in jobnumber.sql
### `address_house`
+ Mapped from dob_jobapplications in jobnumber.sql
+ Formatted in address.sql

### `address_street`
+ Mapped from dob_jobapplications in jobnumber.sql
+ Formatted in address.sql

### `address`
+ Mapped from dob_jobapplications in jobnumber.sql

### `bin`
+ Mapped from dob_jobapplications in jobnumber.sql

### `bbl`
+ Mapped from dob_jobapplications in jobnumber.sql

### `boro`
+ Mapped from dob_jobapplications in jobnumber.sql

### `geo_address_house`
### `geo_address_street`
### `geo_address`
### `geo_zipcode`
### `geo_bin`
### `geo_bbl`
### `geo_boro`
### `geo_cd`
### `geo_ntacode2010`
### `geo_censustract2010`
### `geo_censusblock2010`
### `geo_csd`
### `geo_council`
### `geo_policeprct`
### `x_dcpedited`
### `x_mixeduse`
### `x_inactive`
### `x_outlier`
### `x_withdrawal`
+ Mapped from dob_jobapplications in jobnumber.sql
### `x_geomsource`
### `x_reason`
### `latitude`
+ Mapped from dob_jobapplications in jobnumber.sql
### `longitude`
+ Mapped from dob_jobapplications in jobnumber.sql
### `geom`