Information about the tables used and/or created in the devdb build process. For each, describes generally what it contains and find out where it gets created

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
+ Created in latlong.sql (**BUT SHOULDN'T BE!**)
### qc_millionbinresearch
+ Created in dropmillionbin.sql
+ Contains `job_number`,`job_type`, `dob_bin`, `geo_bin` from developments for records with million bins


### developments_co
+ Created in cotable.sql
+ Contains a subset of fields from dob_cofos where the job numbers exist in developments

## Output tables (exports)