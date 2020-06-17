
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

Is it dependent on units, occ_initial and occ_proposed, or both?

### `nonresid_flag`
How is this assigned?

### `job_inactive`
+ "Flag for job applications that are likely inactive. These records should be excluded in most analyses of incomplete jobs. Note that this definition is probability based and therefore can not capture all permits that may eventually become inactive. 
Jobs are flagged ""inactive"" by DCP in the following cases:
1. If status is ""filed"" or ""in progress"" and the application's status hasn’t changed in 3 years
2. If status is ""In progress (last plan disapproved)"" and the application's status hasn’t changed in 2 years"
+ Assigned based on `date_lastupdt` and `job_status`

### `job_status`
+ Assigned based on `job_type`, `co_latest_certtype`, `classa_net`, and percent of units complete and net number of complete units


### `job_desc`
+ Mapped from dob_jobapplications `jobdescription
+ Administrative records are removed based on this field in combination with `job_type`.
+ Test records are removed based on this field.


