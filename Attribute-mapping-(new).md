
### `job_number`
+ The DOB job application number assigned when the applicant begins the application.This is the unique identifier for the application submitted to the Department of Buildings (DOB). It may contain several work types, and more work types may be added as the application review and the work continues. It is a 9-digit number where the first digit indicates the borough where the building is located.
+ Mapped from dob_jobapplications `jobnumber`.

### `job_type`
+ DOB's type category for the job application. The following types are included in this database:New Building (NB): an application to build a new structure. “NB” cannot be selected if any existing building elements are to remain—for example a part of an old foundation, a portion of a façade that will be incorporated into the construction, etc.Alteration Type I (A1): a major alteration that will change the use, egress, or occupancy of the building.Demolition (DM): an application to fully or partially demolish an existing building. Note that many demolition permits are only for partial demolitions and for garages (these are also captured).For more information see https://www1.nyc.gov/site/buildings/homeowner/permits.page.
+ Mapped from dob_jobapplications `jobtype`.
+ "A1" gets mapped to "Alteration", "DM" to "Demolition", "NB" to "New Building"
+ Administrative records are removed based on this field in combination with `job_description`.

### `resid_flag`
+ This field should be treated as a residential flag. A value of "residential" indicates that the job affects residential units in some way through new construction, alteration, or demolition. The only occupancy category included in the housing database is "residential."  Mixed-use buildings containing residential units may have been filed as residential or under another occupancy type. Those filed under another occupancy type are not necessarily captured in this database. Note that certain records have been reclassified by DCP. For instance, if DCP had knowledge of a residential permit application actually being a hotel permit application, the occupancy category was changed. There may however still be misclassified records.  If initial occupancy or proposed occupancy from DOB is residential, occ_category is coded as "residential." Manual research was conducted at DCP to identify jobs where neither the initial or proposed occupancy was listed by DOB as residential, but the job description indicates the presence of residential uses. 


### `nonresid_flag`
+ Dependent on `job_description`, `occ_init`, and `occ_prop`
+ `nonresid_flag` is true if 
1) `job_description` has one of these [keywords](https://github.com/NYCPlanning/db-developments/blob/74aaf2b1df5f74b2b6383f8158b65312b180f698/developments_build/sql/_function.sql#L284)
OR
2) `occ_init` or `occ_prop` are one of [these](https://github.com/NYCPlanning/db-developments/blob/74aaf2b1df5f74b2b6383f8158b65312b180f698/developments_build/sql/_function.sql#L299) categories.

### `job_inactive`
+ Dependent on `date_complete`, `job_status`, `date_lastupdt` 
+ A job can only be inactive if date_complete is NULL
+ A job is set to inactive for:
1) `2. Plan Examination` jobs if the `date_lastupdt` is 2 or more years in the past
2) `1. Filed` jobs where `date_lastupdt` is 3 or more years in the past
3) All jobs where the status is `9. Withdrawn`
4) If a job with a status that is not `5. Complete` matches with another job that has more that 0 classa_net units and a status of `5. Complete` on address and job_type and the `date_lastupdt` of the non complete job is before the `date_lastupdt` of the complete job.

### `job_status`
+ Dependent on  on `job_type`, `co_latest_certtype`, `classa_complt_pct`, `classa_complt_diff`, `classa_net`, `x_withdrawal`, and date fields
#### Logic for populating the status field:
1) populate `date_complete`
- first CO date for NBs and Alts
- Status Q (`date_permitted`) for DM IF status X date IS NOT NULL

2) compute status value
- if the withdrawn flag as a value of `W`, `C` THEN `9. Withdrawn`
- when it's a NB and the CO is a Temporary CO AND (less than 80% of the units are completed for a building with 20 or more - units OR 5 or more units have been completed for a building with between 5 and 19 proposed units) THEN `4. Partially - Completed Construction`
- `date_complete` IS NOT NULL THEN `5. Completed Construction`
- `date_statusr` IS NOT NULL THEN `3. Permitted for Construction`
- `date_permittd` IS NOT NULL THEN `3. Permitted for Construction`
- `date_statusp` IS NOT NULL THEN `2. Approved Application`
- `assigned` IS NOT NULL THEN `1. Filed Application`
- `date_statusd` IS NOT NULL THEN `1. Filed Application`
- `paid` IS NOT NULL THEN `1. Filed Application`
- ` date_filed` IS NOT NULL THEN `1. Filed Application`


### `job_desc`
+ Mapped from dob_jobapplications `jobdescription
+ Administrative records are removed based on this field in combination with `job_type`.
+ Test records are removed based on this field.


