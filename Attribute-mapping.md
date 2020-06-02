Working notes on each attribute in the developments database. 
For each, describe where it first comes from (data source and script that does the mapping), which scripts alter the values, and a high-level description of the logic used to alter it. Also describe the dependencies between attributes.

### `job_number`
+ Mapped from dob_jobapplications `jobnumber` in jobnumber.sql.

### `job_type`
+ Mapped from dob_jobapplications `jobtype` in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_description`.
+ In housing_input_research.sql, records with descriptions that indicate a test get removed
+ In jobtype.sql, "A1" gets mapped to "Alteration", "DM" to "Demolition", "NB" to "New Building"

### `job_description`
+ Mapped from dob_jobapplications `jobdescription` in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_type`.

### `occ_init`
+ Mapped from dob_jobapplications `existingoccupancy` in jobnumber.sql
+ Formatted in clean.sql
+ In occ_.sql, this field gets overwritten by the table [housing_input_lookup_occupancy](https://github.com/NYCPlanning/db-developments/blob/master/developments_build/data/housing_input_lookup_occupancy.csv), in different steps depending on whether the date is before or after 2008
+ In occ_.sql, new buildings and demolitions have this field set to "Empty Lot". Alterations or demolitions containing the phrase "GARAGE" in their `job_description` have this field set to "Garage/Miscellaneous."
+ Gets overwritten by input research table in dcpattributes.sql 

### `occ_prop`
+ Mapped from dob_jobapplications `proposedoccupancy` in jobnumber.sql
+ Formatted in clean.sql
+ In occ_.sql, this field gets overwritten by the table [housing_input_lookup_occupancy](https://github.com/NYCPlanning/db-developments/blob/master/developments_build/data/housing_input_lookup_occupancy.csv), in different steps depending on whether the date is before or after 2008
+ In occ_.sql, new buildings and demolitions have this field set to "Empty Lot." 
+ occ_.sql contains logic for garages:
    + Alterations or demolitions containing the phrase "GARAGE" in their `job_description` have this field set to "Garage/Miscellaneous." 
    + This happens for New Buildings, only if there aren't other key words indicating a new residence. 
    + If multiple new building jobs share the same address and `units_prop`, see if one of these records does not contain the phrase "GARAGE." If so, the others are assumed to be the garages. For these records, `occ_prop` to "Garage/Miscellaneous."
+ Gets overwritten by input research table in dcpattributes.sql 

### `occ_category`
+ This gets set in occ_.sql. Cases where occ_init or occ_proposed is similar to the word "RESIDENTIAL" or "ASSISTED LIVING" get the value "Residential." All others get the value "Other."
+ Gets overwritten by input research table in dcpattributes.sql 

### `stories_init`
+ Mapped from dob_jobapplications `existingnumstories` in jobnumber.sql, NULLs are formatted in clean.sql

### `stories_prop`
+ Mapped from dob_jobapplications `proposednumstories` in jobnumber.sql
+ Gets overwritten by input research table in dcpattributes.sql 

### `zoningsft_init`
+ Mapped from dob_jobapplications `existingzoningsqft` in jobnumber.sql, NULLs are formatted in clean.sql

### `zoningsft_prop`
+ Mapped from dob_jobapplications `proposedzoningsqft` in jobnumber.sql, NULLs are formatted in clean.sql

### `units_init`
+ Mapped from dob_jobapplications `existingdwellingunits` in jobnumber.sql
+ In units_.sql, this gets set to 0 where the `job_type` indicates a new building and `units_init` is NULL
+ In units_.sql, this gets set to 0 when a hotel is converted into multiple dwelling units (identified by `occ_init` that are like "Hotel" and `occ_prop` that are like "Residential" or "Assisted," excluding records with a `x_mixeduse` flag).
+ As a final step in units_.sql, this field is formatted as numeric
+ Gets overwritten by input research table in dcpattributes.sql 

### `units_prop`
+ Mapped from dob_jobapplications  `proposeddwellingunits` in jobnumber.sql
+ In units_.sql, this gets set to 0 where the `job_type` indicates a demolition and `units_prop` is NULL
+ In units_.sql, this gets set to 0 when multiple dwelling units are converted to hotels (identified by `occ_init` that are like "Residential" or "assisted" and `occ_prop` that are like "Hotel," excluding records with a `x_mixeduse` flag).
+ As a final step in units_.sql, this field is formatted as numeric
+ Gets overwritten by input research table in dcpattributes.sql. Note that the current workflow uses `field=units_prop_res` to match the research table with the developments table, then also uses `field=units_prop`. In cases where both are included in the research table for a single record, the  `field= units_prop` change will get applied.

### `units_net` 
+ Gets calculated in units_net.sql, using formulas that depend on job type
+ This calculation will not get applied if `units_init` and `units_prop` do not contain numbers
+ **This field is directly dependent on `units_init`, `units_prop`, and `job_type`**

### `units_complete`
+ Gets overwritten by input research table in dcpattributes.sql 

### `units_incomplete`
+ Gets overwritten by input research table in dcpattributes.sql 

### `co_earliest_effectivedate`
+ Gets populated in co_.sql. It is the minimum `effectivedate` in the table developments_co for each job_number. The table developments_co is created in cotable.sql. These two tables are joined on `job_number`.

### `co_latest_effectivedate`
+ Gets populated in co_.sql. It is the maximum `effectivedate` in the table developments_co for each job_number. The table developments_co is created in cotable.sql. These two tables are joined on `job_number`.

### `co_latest_certtype`
+ Gets populated in co_.sql with data from developments_co. This table is created in cotable.sql. These two tables are joined on `job_number` and `co_latest_effectivedate`
+ If a single job is associated with multiple COs on the same date, the COs with C-CO as `certype='C-CO'` gets merged with developments, as long as another record has`certtype = 'T-CO'` for the same job number.
+ **Depends on `co_latest_effectivedate` and several fields in developments_co**

### `co_latest_units`
+ Gets populated in co_.sql with data from developments_co. This table is created in cotable.sql. These two tables are joined on `job_number` and `co_latest_effectivedate`
+ If a single job is associated with multiple COs on the same date, the COs with C-CO as `certype='C-CO'` gets merged with developments, as long as another record has`certtype = 'T-CO'` for the same job number.
+ **Depends on `co_latest_effectivedate` and several fields in developments_co**

### `status`
+ Mapped from dob_jobapplications `jobstatusdesc` in jobnumber.sql
+ In status.sql values are assigned using the [housing_input_lookup_status](https://github.com/NYCPlanning/db-developments/blob/master/developments_build/data/housing_input_lookup_status.csv)
+ Status is set to 'Complete (demolition)' where for Demolition job types and if the status is 'Complete' or 'Permit issued.'
+ If `x_withdrawal` is True then the status is set to 'Withdrawn'
+ If there is a value in the `status_p` field the status is set to 'In Progress' as long as the status is not already assigned as being 'Complete' or 'Withdrawn'
+ If there is a value in the `status_p` field the status is set to 'Permit Issued' as long as the status is not already assigned as being 'Complete' or 'Withdrawn'
+ The status is set to 'Complete' if a Certificate of Occupancy has been issued.
+ The status is set to to 'Partial complete' for new buildings where 1) units_net >= 20 and 2) units_net >=5 and < 20

### `status_date`
+ Mapped from dob_jobapplications `latestactiondate` in jobnumber.sql

### `status_a`
+ Mapped from dob_jobapplications `prefilingdate` in jobnumber.sql

### `status_d`
+ Mapped from dob_jobapplications `fullypaid` in jobnumber.sql

### `status_p`
+ Mapped from dob_jobapplications `approved` in jobnumber.sql

### `status_q`
+ Gets populated in statusq.sql. In this script, the minimum of all `minissuancedate` values for a single `jobnum` gets applied to the records in the developments table by joining on `job_number = jobnum`

### `status_r`
+ Mapped from dob_jobapplications `fullypermitted` in jobnumber.sql

### `status_x`
+ Mapped from dob_jobapplications `signoffdate` in jobnumber.sql

### `year_permit`
+ Gets populated in statusq.sql for records. It is the left 4 digits of `status_q`
+ **This field is directly dependent on `status_q`**

### `year_complete`
+ Gets partially populated in statusq.sql. It is the left 4 digits of `status_q` for records where `job_type = 'Demolition'`
+ Gets populated in co_.sql. It is left four digits of the minimum `effectivedate` in the table developments_co for each job_number. The table developments_co is created in cotable.sql. These two tables are joined on `job_number`.
+ There is currently no check to only populate using the method in co_.sql if the field is still NULL from statusq.sql, so these values might get overwritten.
+ **This field is directly dependent on `status_q` and `job_type`**

### `ZoningDist1`
+ Mapped from dob_jobapplications `zoningdist1` in jobnumber.sql

### `ZoningDist2`
+ Mapped from dob_jobapplications `zoningdist2` in jobnumber.sql

### `ZoningDist3`
+ Mapped from dob_jobapplications in `zoningdist3` jobnumber.sql

### `SpecialDist1`
+ Mapped from dob_jobapplications in `specialdistrict1` jobnumber.sql

### `SpecialDist2`
+ Mapped from dob_jobapplications in `specialdistrict2` jobnumber.sql

### `Landmark`
+ Mapped from dob_jobapplications in `landmarked` jobnumber.sql

### `CityOwned`
+ Mapped from dob_jobapplications in `cityowned` jobnumber.sql

### `Owner_Type`
+ Mapped from dob_jobapplications in `ownertype` jobnumber.sql

### `Owner_NonProf`
+ Mapped from dob_jobapplications in `nonprofit` jobnumber.sql

### `Owner_FirstNm`
+ Mapped from dob_jobapplications in `ownerfirstname` jobnumber.sql

### `Owner_LastNm`
+ Mapped from dob_jobapplications in `ownerlastname` jobnumber.sql

### Owner_BizNm
Mapped from dob_jobapplications in `ownerbusinessname` jobnumber.sql

### `Owner_Address`
+ Mapped from dob_jobapplications in `ownerhousestreetname` jobnumber.sql

### `Owner_ZipCode`
+ Mapped from dob_jobapplications `zip` in jobnumber.sql

### `Owner_Phone`
+ Mapped from dob_jobapplications `ownerphone` in jobnumber.sql

### `Height_Init`
+ Mapped from dob_jobapplications `existingheight` in jobnumber.sql

### `Height_Prop`
+ Mapped from dob_jobapplications `proposedheight` in jobnumber.sql

### `ConstructnSF`
+ Mapped from dob_jobapplications `totalconstructionfloorarea` in jobnumber.sql

### `Enlrg_Horiz`
+ Mapped from dob_jobapplications `horizontalenlrgmt` in jobnumber.sql

### `Enlrg_Vert`
+ Mapped from dob_jobapplications `verticalenlrgmt` in jobnumber.sql

### `EnlargementSF`
+ Mapped from dob_jobapplications `enlargementsqfootage` in jobnumber.sql

### `CostEstimate`
+ Mapped from dob_jobapplications `initialcost` in jobnumber.sql

### `LoftBoardCert`
+ Mapped from dob_jobapplications `loftboard` in jobnumber.sql

### `eDesignation`
+ Mapped from dob_jobapplications `littlee` in jobnumber.sql

### `CurbCut`
+ Mapped from dob_jobapplications `curbcut` in jobnumber.sql

### `TractHomes`
+ Mapped from dob_jobapplications `cluster` in jobnumber.sql

### `address_house`
+ Mapped from dob_jobapplications `housenumber` in jobnumber.sql
+ Formatted in address.sql

### `address_street`
+ Mapped from dob_jobapplications `streetname` in jobnumber.sql
+ Formatted in address.sql

### `address`

### `bin`
+ Mapped from dob_jobapplications `bin` in jobnumber.sql
+ Gets overwritten by input research table in dcpattributes.sql 

### `bbl`
+ Mapped (reformatted) from dob_jobapplications `bin`, `block`, and `lot` in jobnumber.sql
+ Gets overwritten by input research table in dcpattributes.sql 

### `boro`
+ Mapped from dob_jobapplications `borough` in jobnumber.sql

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
+ In x_mixeduse.sql mixeduse flag to TRUE if the `job_description` contains "MIX," or "RESID" and "COMM," "HOTEL," or "RETAIL."
+ Gets overwritten by input research table in dcpattributes.sql 
+ **This field is directly dependent on `job_description`**

### `x_inactive`
+ Gets overwritten by input research table in dcpattributes.sql 
+ In dcpattributes, every record that has a non-NULL `x_mixeduse` flag has `x_inactive` set to "Inactive"

### `x_outlier`

### `x_withdrawal`
+ Mapped from dob_jobapplications `specialactionstatus` in jobnumber.sql

### `x_geomsource`

### `x_dcpedited`
+ Gets set to "Edited" by input research table in dcpattributes.sql 

### `x_reason`

### `latitude`
+ Mapped from dob_jobapplications `latitude` in jobnumber.sql

### `longitude`
+ Mapped from dob_jobapplications `longitude` in jobnumber.sql

### `geom`