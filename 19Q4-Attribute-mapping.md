Working notes on each attribute in the developments database. 
For each, describe where it first comes from (data source and script that does the mapping), which scripts alter the values, and a high-level description of the logic used to alter it. Also describe the dependencies between attributes.

### `job_number`
+ Mapped from dob_jobapplications `jobnumber` in jobnumber.sql.

### `job_type`
+ Mapped from dob_jobapplications `jobtype` in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_description`.
+ In jobtype.sql, "A1" gets mapped to "Alteration", "DM" to "Demolition", "NB" to "New Building".

### `job_description`
+ Mapped from dob_jobapplications `jobdescription` in jobnumber.sql
+ In adminjobs.sql, records are removed based on this field in combination with `job_type`.
+ In housing_input_research.sql, records with descriptions that indicate a test get removed.

### `occ_init`
+ Mapped from dob_jobapplications `existingoccupancy` in jobnumber.sql
+ Formatted in clean.sql
+ In occ_.sql, this field gets overwritten by the table [housing_input_lookup_occupancy](https://github.com/NYCPlanning/db-developments/blob/master/developments_build/data/housing_input_lookup_occupancy.csv), in different steps depending on whether the date is before or after 2008
+ In occ_.sql, new buildings and demolitions have this field set to "Empty Lot". Alterations or demolitions containing the phrase "GARAGE" in their `job_description` have this field set to "Garage/Miscellaneous."
+ Gets overwritten by input research table in dcpattributes.sql 
+ **For some records, this field depends on `job_description` and `job_type`**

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
+ **For some records, this field depends on `job_description` and `job_type`**

### `occ_category`
+ This gets set in occ_.sql. Cases where occ_init or occ_proposed is similar to the word "RESIDENTIAL" or "ASSISTED LIVING" get the value "Residential." All others get the value "Other."
+ Gets overwritten by input research table in dcpattributes.sql 
+ **This field depends on `occ_init` and `occ_proposed`**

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
+ **This field depends on `job_type`, `occ_init`, `occ_prop`**

### `units_prop`
+ Mapped from dob_jobapplications  `proposeddwellingunits` in jobnumber.sql
+ In units_.sql, this gets set to 0 where the `job_type` indicates a demolition and `units_prop` is NULL
+ In units_.sql, this gets set to 0 when multiple dwelling units are converted to hotels (identified by `occ_init` that are like "Residential" or "assisted" and `occ_prop` that are like "Hotel," excluding records with a `x_mixeduse` flag).
+ As a final step in units_.sql, this field is formatted as numeric
+ Gets overwritten by input research table in dcpattributes.sql. Note that the current workflow uses `field=units_prop_res` to match the research table with the developments table, then also uses `field=units_prop`. In cases where both are included in the research table for a single record, the  `field= units_prop` change will get applied.
+ **This field depends on `job_type`, `occ_init`, `occ_prop`**

### `units_net` 
+ Gets calculated in units_net.sql, using formulas that depend on job type
+ This calculation will not get applied if `units_init` and `units_prop` do not contain numbers
+ **This field is directly dependent on `units_init`, `units_prop`, and `job_type`**

### `units_complete`
+ Gets overwritten by input research table in dcpattributes.sql (this happens prior to it getting populated -- why?) 
+ In unitscomplete.sql, this field is calculated as `units_net` in cases where the `status` is "Complete", `co_latest_units` in cases where `status` is "Partial complete"
+ This field again gets overwritten by input research table in unitscomplete.sql, after being initially populated by the above logic

### `units_incomplete`
+ Gets overwritten by input research table in dcpattributes.sql (this happens prior to it getting populated -- why?) 
+ In unitscomplete.sql, this field is set to NULL in cases where the `status` is "Complete", and `units_net - co_latest_units` in cases where `status` is "Partial complete"
+ This field again gets overwritten by input research table in unitscomplete.sql, after being initially populated by the above logic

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
+ If there is a value in the `status_q` field the status is set to 'Permit Issued' as long as the status is not already assigned as being 'Complete' or 'Withdrawn'
+ The status is set to 'Complete' if a Certificate of Occupancy has been issued.
+ The status is set to to 'Partial complete' for new buildings where 1) units_net >= 20 and 2) units_net >=5 and < 20
+ **This field depends on `job_type`, `x_withdrawal`, `status_p`, `status_q`, `units_net`, as well as the values in [housing_input_lookup_status](https://github.com/NYCPlanning/db-developments/blob/master/developments_build/data/housing_input_lookup_status.csv)**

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
+ **This field depends on `minissuancedate`**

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
+ Later, this field gets overwritten to NULL for `job_type = 'Demolition'` or `status = 'Withdrawn'` in year_complete.sql
+ **This field is directly dependent on `status_q`, `status` and `job_type`**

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
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used.**

### `geo_address_street`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used.**

### `geo_address`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ The results coming from GeoSupport get reformatted in geo_address.sql to remove extra white space
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used.**

### `geo_zipcode`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with doitt_zipcodeboundaries where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_bin`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with doitt_buildingfootprints where the field is NULL or a million BIN
+ If still a million BIN, these records get dropped in dropmillionbin.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `bbl`**

### `geo_bbl`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_mappluto where the field is NULL or '^0' in spatialjoins.sql
+ If still missing, gets filled with `bbl`
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_boro`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_boroboundaries_wi where the field is NULL or 0 or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_cd`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_cdboundaries where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_ntacode2010`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_ntaboundaries where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_censustract2010`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_censustracts where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ In spatialjoins.sql, this field gets overwritten by the right six digits of the full boro-censustract-censusblock code in dcp_censustracts where: `geo_censustract2010` matches `ct2010` in dcp_censustracts, and the borough fields match.
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_censusblock2010`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_censusblocks where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ In spatialjoins.sql, this field gets overwritten by the right four digits of the full boro-censustract-censusblock code in dcp_censusblocks where: a four-digit left-padded version matches the `cb2010` in dcp_censusblocks, `geo_censustract2010` matches `ct2010` in dcp_censusblocks, and the borough fields match.
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_csd`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_school_districts where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_council`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ Gets backfilled by spatial join with dcp_councildistricts where the field is NULL or `x_geomsource` is "Lat/Long DCP" in spatialjoins.sql
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used. In some cases depends on `x_geomsource`**

### `geo_policeprct`
+ This field is populated in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used.**

### `x_dcpedited`

### `x_mixeduse`
+ In x_mixeduse.sql mixeduse flag to TRUE if the `job_description` contains "MIX," or "RESID" and "COMM," "HOTEL," or "RETAIL."
+ Gets overwritten by input research table in dcpattributes.sql 
+ **This field is directly dependent on `job_description`**

### `x_inactive`
+ Gets overwritten by input research table in dcpattributes.sql (prior to being initially populated -- why?)
+ In dcpattributes.sql, every record that has a non-NULL `x_mixeduse` flag has `x_inactive` set to "Inactive" (**IS THIS A TYPO?**)
+ In x_inactive.sql:
    + Set to TRUE in cases where the `status` is 'In progress (last plan disapproved)' and the `status_date` is more than two years ago.
    + Set to TRUE in cases where the `status` is 'Filed' and the `status_date` is more than three years ago.
    + Set to TRUE in cases where the `status` is 'In progress' and the `status_date` is more than three years ago.
    + Set to TRUE in cases where the `status` is 'Withdrawn.'
    + Set to TRUE in cases where there is another records that shares the same `address` and `job_type` that has a later `status_date` with a "Complete" `status`. This only applies to records where `status` is not "Withdrawn" and the `occ_prop` is not "Garage/Miscellaneous"
+ **This field depends on `x_mixeduse`(probably in error), `status`, `status_date`, `address`, `job_type`, `occ_prop`, and the current date.**

### `x_outlier`

### `x_withdrawal`
+ Mapped from dob_jobapplications `specialactionstatus` in jobnumber.sql

### `x_geomsource`

### `x_dcpedited`
+ Gets set first to TRUE to "Edited" by applying input research table in dcpattributes.sql 
+ Gets set first to TRUE then to "Edited" by applying input research table in latlong.sql 

### `x_reason`
+ Gets set to value in input research table in dcpattributes.sql 
+ Gets set to value in input research table in latlong.sql 

### `latitude`
+ Mapped from dob_jobapplications `latitude` in jobnumber.sql
+ This field gets overwritten in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ This field is again modified in latlon.sql:
    + It is set as the x-coordinate of the spatial object in `geom`, as long as `geom_source` is not "Lat/Long geosupport"
    + It is overwritten by housing_input_research corrections, if exists
+ **This field depends on `address_house`, `address_street`, `boro`, `geom`, `geom_source`, and the version of GeoSupport used.**

### `longitude`
+ Mapped from dob_jobapplications `longitude` in jobnumber.sql
+ This field gets overwritten in geo_merge.sql, where it comes from a call to GeoSupport happening in geocode.py
+ This field is again modified in latlon.sql:
    + It is set as the y-coordinate of the spatial object in `geom`, as long as `geom_source` is not "Lat/Long geosupport"
    + It is overwritten by housing_input_research corrections, if exists
+ **This field depends on `address_house`, `address_street`, `boro`, and the version of GeoSupport used.**

### `geom`
+ This field is populated in geombbl.sql
    + In cases where `latitude` and `longitude` aren't NULL, this field is a point using those coordinates
    + In cases where the `geom` is still NULL, this is populated by the centroid of mappluto lot geometry if it can successfully merge based on `geo_bbl`
    + In cases where the `geom` is still NULL, this is populated by the centroid of mappluto lot geometry if it can successfully merge based on `bbl`
    + In cases where the `geom` is still NULL, this is populated by the centroid of a dof DTM lot geometry if it can successfully merge based on `bbl`
+ It is again modified in latlon.sql. 
    + If `geom` is empty, then it is set to a point created by the values in `latitude` and `longitude`
    + If `latitude` and `longitude` get overwritten by housing_input_research, this field gets set to a point created from the edited coordinates
+ **This field depends on `latitude`, `longitude`, `geo_bbl`, `bbl`**

### `x_geomsource`
+ This field is populated in geombbl.sql
    + In cases where `latitude` and `longitude` aren't NULL, this is set to "Lat/Long geosupport"
    + In cases where the `geom` is still NULL and a merge with mappluto on `geo_bbl` is successful, this is populated by "BBL geosupport MapPLUTO"
    + In cases where the `geom` is still NULL and a merge with mappluto on `bbl` is successful, this is populated by "BBL DOB MapPLUTO"
    + In cases where the `geom` is still NULL and a merge with dof_dtm on `bbl` is successful, this is populated by "BBL DOB DTM"
+ This field is modified in latlon.sql. 
    + If `geom` is empty at this point, then it is set to "Lat/Long DOB"
    + If `latitude` and `longitude` get overwritten by housing_input_research, this field gets set to "Lat/Long DCP"
+ **This field depends on `latitude`, `longitude`, `geo_bbl`, `bbl`**

### `pluto_version`
+ Gets mapped from dcp_mappluto `v` in pluto_merge.sql

### `mpluto_bbl`
+ Gets mapped from dcp_mappluto `bbl` in pluto_merge.sql

### `unitsres`
+ Gets mapped from dcp_mappluto `unitsres` in pluto_merge.sql

### `bldgarea`
+ Gets mapped from dcp_mappluto `bldgarea` in pluto_merge.sql

### `comarea`
+ Gets mapped from dcp_mappluto `comarea` in pluto_merge.sql

### `officearea`
+ Gets mapped from dcp_mappluto `officearea` in pluto_merge.sql

### `resarea`
+ Gets mapped from dcp_mappluto `resarea` in pluto_merge.sql

### `yearbuilt`
+ Gets mapped from dcp_mappluto `yearbuilt` in pluto_merge.sql

### `yearalter1`
+ Gets mapped from dcp_mappluto `yearalter1` in pluto_merge.sql

### `yearalter2`
+ Gets mapped from dcp_mappluto `yearalter2` in pluto_merge.sql

### `bldgclass`
+ Gets mapped from dcp_mappluto `blgdclass` in pluto_merge.sql

### `landuse`
+ Gets mapped from dcp_mappluto `landuse` in pluto_merge.sql

### `ownertype`
+ Gets mapped from dcp_mappluto `ownertype` in pluto_merge.sql

### `ownername`
+ Gets mapped from dcp_mappluto `ownername` in pluto_merge.sql

### `condono`
+ Gets mapped from dcp_mappluto `condono` in pluto_merge.sql

### `numbldgs`
+ Gets mapped from dcp_mappluto `numbldgs` in pluto_merge.sql

### `numfloors`
+ Gets mapped from dcp_mappluto `numfloors` in pluto_merge.sql

### `firm07_flag`
+ Gets mapped from dcp_mappluto `firm07_fla` in pluto_merge.sql

### `pfirm15_flag`
+ Gets mapped from dcp_mappluto `pfirm15_fl` in pluto_merge.sql

### `hny_id`

### `hny_to_job_relate`

### `all_hny_units`

### `affordable_units`