
### Job_Number

- **Longform Name**: `DOB Job Number`
- **Old Name**: `job_number`
- **Description**: The DOB job application number assigned when the applicant begins the application. This is the unique identifier for the application submitted to the Department of Buildings (DOB). It may contain several work types, and more work types may be added as the application review and the work continues. It is a 9-digit number where the first digit indicates the borough where the building is located.
- **How it is created**: These values are mapped from the `dob_jobapplications` field `jobnumber`


### Job_Type

- **Longform Name**: `DOB Job Type`
- **Old Name**: `job_type`
- **Description**: DOB's type category for the job application. More information is available [here](https://www1.nyc.gov/site/buildings/homeowner/permits.page). The following types are included in this database: 
  - New Building (NB): an application to build a new structure. “NB” cannot be selected if any existing building elements are to remain—for example a part of an old foundation, a portion of a façade that will be incorporated into the construction, etc.
  - Alteration Type I (A1): a major alteration that will change the use, egress, or occupancy of the building.
  - Demolition (DM): an application to fully or partially demolish an existing building. Note that many demolition permits are only for partial demolitions and for garages (these are also captured).
- **How it is created**: 
    + Mapped from `dob_jobapplications` field `jobtype` as follows:
        + `A1` to `Alteration`
        + `DM` to `Demolition`
        + `NB` to `New Building`
    + Administrative records are removed based on this field in combination with `job_description`.


### Resid_Flag

- **Longform Name**: `Residential Flag`
- **Old Name**: `occ_category`
- **Description**: This field is used to identify jobs in buildings containing residential uses. A value of "residential" indicates that the job affects residential units in some way through new construction, alteration, or demolition. Only those jobs with a value of "residential" are included in the housing database. Manual research was conducted at DCP to help ensure that all work on buildings with residences receive this flag, though some records may remain misclassified. 
- **How it is created**:
    + This field is dependent on `hotel_init`, `hotel_prop`, `otherb_init`, `otherb_prop`, `classa_init`, and `classa_prop`.
    + If any of the dependent fields are not NULL, then the job is flagged as being residential.
    + Manual research adds/removes this flag as necessary

### Nonresid_Flag

- **Longform Name**: `Non-residential Flag`
- **Old Name**: `*NEW*`
- **Description**: This field is used to identify jobs in buildings containing non-residential uses. A value of "non-residential" indicates that the job affects some use type beyond residential, including commercial, industrial, or community facility uses. Mixed-use buildings will have values in both the Resid_Flag and Nonresid_Flag, since they contain both residential and nonresidential uses.
- **How it is created**:
    + This field is dependent on `job_description`, `occ_initial`, `occ_proposed`, and `resid_flag`
    + `nonresid_flag` is true if: 
       1) `job_description` has one of these [keywords](https://github.com/NYCPlanning/db-developments/blob/74aaf2b1df5f74b2b6383f8158b65312b180f698/developments_build/sql/_function.sql#L284)
OR
       2) `occ_initial` or `occ_proposed` are one of [these](https://github.com/NYCPlanning/db-developments/blob/74aaf2b1df5f74b2b6383f8158b65312b180f698/developments_build/sql/_function.sql#L299) categories.
OR 
       3) `resid_flag` IS NULL


### Job_Inactive

- **Longform Name**: `Job Inactive`
- **Old Name**: `x_inactive`
- **Description**: This field is used to identify job applications that are likely inactive, either because the job is withdrawn, is a duplicate of another job, or the application has stalled for three or more years. Records flagged as inactive should be excluded in most analyses of incomplete jobs since they are extremely unlikely to ever reach completion. Note that this definition is probability based and therefore can not capture all permits that may eventually become inactive.
- **How it is created**: 
    + This field is dependent on `date_complete`, `job_status`, `date_lastupdt` 
    + A job can only be inactive if `date_complete` is NULL
    + A job is set to inactive for:
        1) All jobs with a status of `9. Withdrawn`
        2) Jobs with a status of `Filed Application`, `Approved Application`, OR `Permitted for Construction` AND `date_lastupdt` is 3 or more years before the vintage date.
        3) If a job with a status that is `Filed Application`, `Approved Application`, OR `Permitted for Construction`
MATCHES with a job that has a status of either `4. Partially Completed Construction` OR `5. Completed Construction` ON the following fields:
           - `classa_init` (where units are NOT NULL) AND
           - `classa_prop` (where units are NOT NULL) AND
           - `address` AND
           - `job_type` AND 
           - the `date_lastupdt` of the incomplete job is before the `date_lastupdt` of the complete job.


### Job_Status

- **Longform Name**: `DOB Job Status`
- **Old Name**: `status`
- **Description**: DCP recode of DOB's status label. This describes the status of the job at the date of the data vintage. For example, a job marked as "3. Permitted" was at that status as of June 30, 2020 if using version 20Q2 of the Developments Database. More details on each DOB status is available [here](https://www1.nyc.gov/assets/buildings/pdf/bisjobstatus.pdf). Jobs typically move through status A through X over time as they reach certain approval milestones:
  - `1. Filed`: job application is at status A - G at the time of publication. Application submitted by review is not yet in progress. 
  - `2. Plan Examination`: application is at status H - P. Plan examination is in progress but not yet approved. 
  - `3. Permitted`:  application is at status Q and R and may begin construction.
  - `4. Partial Complete`: application at status U and X, and CO issued for NB or A1 job type, and the CO is a Temporary CO AND less than 80% of the units are completed for a building with 20 or more - units.
  - `5. Complete`: For new buildings and alterations, application is at status U and X, or a CO has been issued. For demolitions, the application is at status Q. DCP has decided to mark demolitions as complete when they receive a permit (status Q) because this is likely when the building must be vacated, and it appears that many buildings are physically demolished some time before receiving sign off (status X).
  - `9. Withdrawn`: application is at status 3. The application has been withdrawn by the applicant.
- **How it is created**: 
    + This field is dependent on  on `job_type`, `co_latest_certtype`, `classa_complt_pct`, `classa_complt_diff`, `classa_net`, `x_withdrawal`, and the date fields
 

### Complete_Year

- **Longform Name**: `Completed Year`
- **Old Name**: `*NEW*`
- **Description**: Year the job was completed. For new buildings and alterations, this is defined as the year of the first certificate of occupancy issuance. For demolitions, this is the year that the demolition was permitted (reached status Q).
- **How it is created**: 
     + Dependent on `date_complete`, this field is the year of `date_complete`


### Complete_Qrtr

- **Longform Name**: `Completed Quarter`
- **Old Name**: `*NEW*`
- **Description**: The year and quarter a job was completed. Follows the same logic as Complete_Year
- **How it is created**: 
     + Dependent on `date_complete`, this field is the year-quarter of `date_complete`


### Permit_Year

- **Longform Name**: `Permitted Year`
- **Old Name**: `*NEW*`
- **Description**: Year the job was permitted. For all job types, this is defined as the status Q year. 
- **How it is created**: 
     + Dependent on `date_permittd`, this field is the year of `date_permittd`


### Permit_Qrtr

- **Longform Name**: `Permitted Quarter`
- **Old Name**: `*NEW*`
- **Description**: The year and quarter the job was permitted. For all job types, this is defined as the status Q quarter. 
- **How it is created**: 
     + Dependent on `date_permittd`, this field is the year-quarter of `date_permittd`


### ClassA_Init

- **Longform Name**: `Units Class A Initial`
- **Old Name**: `units_init`
- **Description**: Number of units that initially existed in building at time of job application, as reported by the applicant. This field is edited by DCP to only count Class A units, which are units in houses or apartment buildings that are occupied for permanent residence purposes, and typically do not require the use of shared kitchens and bathrooms. The definition of Class A and other unit types is available [here](https://www1.nyc.gov/assets/buildings/pdf/MultipleDwellingLaw.pdf).
- **How it is created**: 
    + Mapped from the `dob_jobapplications` field `existingdwellingunits`
    + Set to 0 for New Buildings

### ClassA_Prop

- **Longform Name**: `Units Class A Proposed`
- **Old Name**: `units_prop`
- **Description**: Number of final units proposed in job application after the proposed work has been completed, as reported by the applicant and edited by DCP to count only Class A units.
- **How it is created**: 
    + Mapped from the `dob_jobapplications` field `proposeddwellingunits`
    + Set to 0 for Demolitions


### ClassA_Net

- **Longform Name**: `Units Class A Net Change`
- **Old Name**: `units_net`
- **Description**: Net change in Class A unit count between the number of units existing at the time of application and the number of units proposed.
- **How it is created**:
    + Dependent on `classa_init` and `classa_prop`
    + The difference between `classa_init` and `classa_prop`


### Units_CO

- **Longform Name**: `Units on CO`
- **Old Name**: `units_complete`
- **Description**: Number of dwelling units provided on the temporary or final certificates of occupancy. This unit count may include Class A units in addition to Class B units and hotel units. 
- **How it is created**:
    + Mapped from `dob_cofos` field `numofdwellingunits`


### ClassA_HNYAff

- **Longform Name**: `Units Affordable in Housing NY`
- **Old Name**: `affordable_units`
- **Description**: The total number of affordable units that are in the proposed building, counted towards the Housing New York plan.
- **How it is created**:
    + Mapped from `hpd_hny_units_by_building` field `all_counted_units`
    + This is sum of `all_counted_units` for HNY records associated with the job

### Hotel_Init

- **Longform Name**: `Units Hotel Initial`
- **Old Name**: `*NEW*`
- **Description**: Number of hotel units that initially existed in building at time of job application, as determined through DCP research. Note that hotel units are a subtype of Class B units which are typically occupied as for-profit businesses for short-term, full-service lodging.
- **How it is created**:
     + This field is not populated programatically. All values are directly from the manual research table.


### Hotel_Prop

- **Longform Name**: `Units Hotel Proposed`
- **Old Name**: `*NEW*`
- **Description**: Number of final hotel units proposed in job application after the proposed work has been completed, as determined through DCP research.
- **How it is created**:
     + This field is not populated programatically. All values are directly from the manual research table.



### OtherB_Init

- **Longform Name**: `Units Other B Initial`
- **Old Name**: `*NEW*`
- **Description**: Number of Class B units (excluding hotel units) that initially existed in building at time of job application, as determined through DCP research. Other Class B units include all dwellings that are not Class A units or hotels, and may include single room occupancy units, dormitories, certain kinds of supportive housing and assisted living, homeless shelters, convents and monasteries, among many other forms of temporary lodging or lodging with communal kitchens or bathrooms. The definition of Class B and other unit types is available [here](https://www1.nyc.gov/assets/buildings/pdf/MultipleDwellingLaw.pdf).
- **How it is created**:
     + This field is not populated programatically. All values are directly from the manual research table.



### OtherB_Prop

- **Longform Name**: `Units Other B Proposed`
- **Old Name**: `*NEW*`
- **Description**: Number of final Class B units (excluding hotel units) proposed in job application after the proposed work has been completed, as determined through DCP research.
- **How it is created**:
     + This field is not populated programatically. All values are directly from the manual research table.



### Boro

- **Longform Name**: `Borough`
- **Old Name**: `boro`
- **Description**: The NYC borough where the proposed work will take place.



### BIN

- **Longform Name**: `BIN`
- **Old Name**: `bin`
- **Description**: Building Identification Number (BIN) supplied by Geosupport.



### BBL

- **Longform Name**: `BBL`
- **Old Name**: `bbl`
- **Description**: Borough-Block-Lot tax ID number of the parcel where the proposed work will take place.



### Address_Numbr

- **Longform Name**: `Street Number`
- **Old Name**: `address_house`
- **Description**: The house number for the building where the proposed work will take place.



### Address_St

- **Longform Name**: `Street Name`
- **Old Name**: `address_street`
- **Description**: The street name for the building where the proposed work will take place.



### Address

- **Longform Name**: `Address`
- **Old Name**: `address`
- **Description**: Concatenated street number and street name for the building where the proposed work will take place.



### Occ_Initial

- **Longform Name**: `Occupancy Initial`
- **Old Name**: `occ_init`
- **Description**: DCP categorization of existing occupancy type at time of job application. This indicates what a site was used for before the proposed job. It is a simplified recode of DOB's initial occupancy type of the building. Note that the applicant may only choose one occupancy code, even in a building containing multiple uses, so this code is only able to describe one of many possible uses.


### Occ_Proposed

- **Longform Name**: `Occupancy Proposed`
- **Old Name**: `occ_prop`
- **Description**: DCP categorization of proposed occupancy type at time of job application. This indicates what the site will be used for after the proposed job is complete. Note that the applicant may only choose one occupancy code, even in a building containing multiple uses, so this code is only able to describe one of many possible uses.



### Job_Desc

- **Longform Name**: `DOB Job Description`
- **Old Name**: `job_description`
- **Description**: The general description of the work being applied for. This field is free text, and is filled out by the applicant.



### Date_Filed

- **Longform Name**: `Date Filed (Status A)`
- **Old Name**: `status_a`
- **Description**: Date of job status A (pre-filing application). This is the first step in the process for all job applications. The job application # is assigned at this status. This occurs when the applicant submits any part of the application (even a single form), in person or electronically.



### Date_StatusD

- **Longform Name**: `Status D`
- **Old Name**: `status_d`
- **Description**: Date of job status D (completed application on file). This is when all data entry is complete and payments have been made.



### Date_StatusP

- **Longform Name**: `Status P`
- **Old Name**: `status_p`
- **Description**: Date of job status P (plan examination approval). This is when the entire job has been approved by the plan examiner. The applicant can now apply for a permit.



### Date_Permittd

- **Longform Name**: `Date Permitted (Status Q)`
- **Old Name**: `status_q`
- **Description**: Date of job status Q (first partial permit issuance). This is when construction work may begin. This field should be used for identifying the number of permits approved in a given year.



### Date_StatusR

- **Longform Name**: `Status R`
- **Old Name**: `status_r`
- **Description**: Date of job status R (full permit issuance). This is when all necessary permits have been approved for a job.



### Date_StatusX

- **Longform Name**: `Status X`
- **Old Name**: `status_x`
- **Description**: Date of job status X (job completion). For new buildings and alterations, date of earliest certificate of occupancy issuance (date_complete) is more reliable in determining completion date.



### Date_LastUpdt

- **Longform Name**: `Date Last Status`
- **Old Name**: `status_date`
- **Description**: The date of the last update to the DOB record for the job filing. 



### Date_Complete

- **Longform Name**: `Date Completed (First CO)`
- **Old Name**: `co_earliest_effectivedate`
- **Description**: DCP's best estimate of completion date, for all jobs. For new buildings and alterations, date complete is equal to the date of the earliest certificate of occupancy. For demolitions, date complete is equal to status Q (permit issued), since demolitions do not receive certificates of occupancy. Blank indicates no certificate of occupancy has been issued. Typically, a building can be considered complete at this stage. Large buildings with many units may have units receiving certificates of occupancy over a longer period of time. 



### ZoningDist1

- **Longform Name**: `Zoning District 1`
- **Old Name**: `*NEW*`
- **Description**: The primary zoning district of the tax lot per the applicant at time of application. For more information see http://www1.nyc.gov/site/planning/zoning/about-zoning.page.



### ZoningDist2

- **Longform Name**: `Zoning District 2`
- **Old Name**: `*NEW*`
- **Description**: The secondary zoning district of the tax lot per the applicant at time of application.



### ZoningDist3

- **Longform Name**: `Zoning District 3`
- **Old Name**: `*NEW*`
- **Description**: The tertiary zoning district of the tax lot per the applicant at time of application.



### SpecialDist1

- **Longform Name**: `Special District 1`
- **Old Name**: `*NEW*`
- **Description**: The primary special zoning district of the tax lot per the applicant at time of application. Other zoning designations may appear in this field, such as industrial business zones (IBZ), mandatory inclusionary housing (MIH) areas, or other zoning designations. This is field is provided by the applicant, and is likely inconsistent. 



### SpecialDist2

- **Longform Name**: `Special District 2`
- **Old Name**: `*NEW*`
- **Description**: The secondary special zoning district of the tax lot per the applicant at time of application.



### Landmark

- **Longform Name**: `Landmark`
- **Old Name**: `*NEW*`
- **Description**: Indicates that the building has been designated as a landmark building by the Landmarks Preservation Commission.



### Stories_Init

- **Longform Name**: `Floors Initial`
- **Old Name**: `stories_init`
- **Description**: The existing number of floors in the building, as reported by the applicant.



### Stories_Prop

- **Longform Name**: `Floors Proposed`
- **Old Name**: `stories_prop`
- **Description**: The number of stories/floors in the building after the work is done, as reported by the applicant.



### Height_Init

- **Longform Name**: `Height Initial`
- **Old Name**: `*NEW*`
- **Description**: The height of the existing building in feet, as reported by the applicant.



### Height_Prop

- **Longform Name**: `Height Proposed`
- **Old Name**: `*NEW*`
- **Description**: The proposed height of the building in feet after the proposed work has been completed, as reported by the applicant.



### ZoningSF_Init

- **Longform Name**: `Zoning SqFt Initial`
- **Old Name**: `zoningsft_init`
- **Description**: The total zoning floor area for the existing building, if any, as reported by the applicant.



### ZoningSF_Prop

- **Longform Name**: `Zoning SqFt Proposed`
- **Old Name**: `zoningsft_prop`
- **Description**: The total zoning floor area for the building after the proposed work is completed, as reported by the applicant. 


### ConstructnSF

- **Longform Name**: `Total Construction SqFt`
- **Old Name**: `*NEW*`
- **Description**: The square footage of the floor area of the construction, as reported by the applicant.



### Enlargement

- **Longform Name**: `Enlargement Type`
- **Old Name**: `*NEW*`
- **Description**: This indicates if the work to be done under the application will result in a horizontal and/or vertical enlargement, as reported by the applicant. Values include: Horizontal, Vertical, Horizontal and Vertical, [blank].



### EnlargementSF

- **Longform Name**: `Enlargement SqFt`
- **Old Name**: `*NEW*`
- **Description**: The additional square footage added by the construction enlargement, if any, as reported by the applicant.



### CostEstimate

- **Longform Name**: `Cost Estimate`
- **Old Name**: `*NEW*`
- **Description**: Dollar amount that indicates the applicant's estimate for how much the job will cost.



### LoftBoardCert

- **Longform Name**: `Loft Board Certification`
- **Old Name**: `*NEW*`
- **Description**: Indicates that the job application involves a interim multiple dwelling (IMD) building. A loft board certificate is required for alteration of a registered IMD building. Check the Loft Board website for a list of IMD buildings or the BIS property Profile for LOFT designation.



### eDesignation

- **Longform Name**: `e-Designation`
- **Old Name**: `*NEW*`
- **Description**: Indicates whether or not the lot is designated with an “E” on the Zoning Maps of the City of New York for potential hazardous material contamination, air and/or noise quality impacts. Little “E” or RD Site: Anytime there is an environmental cleanup in the City of New York, the location is identified as “E” on DCP zoning maps. The Department of Environmental Protection must approve proposed work to ensure that the work satisfies environmental requirements.



### CurbCut

- **Longform Name**: `Curb Cut`
- **Old Name**: `*NEW*`
- **Description**: Indicates that the job application includes curb cut work. An angled drop cut to the curb in the roadway, street, public right of way, or similar, which provides access to the zoning or tax lot.



### TractHomes

- **Longform Name**: `Tract Homes`
- **Old Name**: `*NEW*`
- **Description**: This indicates that a job filing is part of a housing development where all of the buildings will be built exactly the same way. There is a main job folder with all of the paperwork and plans. This was a common practice when there was a development boom, but is not common anymore.



### Ownership

- **Longform Name**: `Ownership Type`
- **Old Name**: `*NEW*`
- **Description**: This indicates whether the property is government owned, the ownership structure, and non-profit status, as reported by the applicant and recoded by DCP.



### Owner_FirstNm

- **Longform Name**: `Owner First Name`
- **Old Name**: `*NEW*`
- **Description**: The first name of the building owner, as reported by the applicant.



### Owner_LastNm

- **Longform Name**: `Owner Last Name`
- **Old Name**: `*NEW*`
- **Description**: The last name of the building owner, as reported by the applicant.



### Owner_BizNm

- **Longform Name**: `Owner Business Name`
- **Old Name**: `*NEW*`
- **Description**: The business name of the building owner, as reported by the applicant.



### Owner_Address

- **Longform Name**: `Owner Address`
- **Old Name**: `*NEW*`
- **Description**: The house number and street for the building owner's address, as reported by the applicant.



### Owner_ZipCode

- **Longform Name**: `Owner Zip Code`
- **Old Name**: `*NEW*`
- **Description**: The zip code for the building owner's address, as reported by the applicant.



### Owner_Phone

- **Longform Name**: `Owner Phone Number`
- **Old Name**: `*NEW*`
- **Description**: The phone number for the building owner, as reported by the applicant.



### PLUTO_UnitRes

- **Longform Name**: `PLUTO Units Residential`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the sum of residential units in all buildings on the tax lot. If there are no residential units in the tax lot the field is zero.Hotels/motels, nursing homes and SROs do not have residential units, but boarding houses do. Basement units for building superintendents are counted as a residential unit. Update of residential units triggered when a DOB permit is issued. Field Name: TOTALUNITS.



### PLUTO_BldgSF

- **Longform Name**: `PLUTO Building SqFt`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the total gross area in square feet, except for condominium measurements, which come from the Condo Declaration and are net square footage not gross.



### PLUTO_ComSF

- **Longform Name**: `PLUTO Commercial SqFt`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, an estimate of the exterior dimensions of the portion of the structure(s) allocated for commercial use.



### PLUTO_OffcSF

- **Longform Name**: `PLUTO Office SqFt`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, an estimate of the exterior dimensions of the portion of the structure(s) allocated for office use.



### PLUTO_RetlSF

- **Longform Name**: `PLUTO Retail SqFt`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, an estimate of the exterior dimensions of the portion of the structure(s) allocated for retail use.



### PLUTO_ResSF

- **Longform Name**: `PLUTO Residential SqFt`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, an estimate of the exterior dimensions of the portion of the structure(s) allocated for residential use.



### PLUTO_YrBuilt

- **Longform Name**: `PLUTO Year Built`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the year construction of the building was completed. **Note the DCP HED has found this to be untrue.**



### PLUTO_YrAlt1

- **Longform Name**: `PLUTO Most Recent Alteration Year`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, if a building has only been altered once, YEAR ALTERED 1 is the date that alteration began.



### PLUTO_YrAlt2

- **Longform Name**: `PLUTO Second Most Recent Alteration Year`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, if a building has only been altered once, this field is blank.



### PLUTO_BldgCls

- **Longform Name**: `PLUTO Building Class`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, a code describing the major use of structures on the tax lot.



### PLUTO_LandUse

- **Longform Name**: `PLUTO Land Use`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, a code for the tax lot's land use category. The Department of City Planning has created 11 land use categories and assigns each BUILDING CLASS to the most appropriate land use category.



### PLUTO_Owner

- **Longform Name**: `PLUTO Owner Name`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the name of the tax lot owner.



### PLUTO_OwnType

- **Longform Name**: `PLUTO Ownership Type`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, a code indicating type of ownership for the tax lot.



### PLUTO_Condo

- **Longform Name**: `PLUTO Condominium Number`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the condominium number assigned to the complex. Condominium numbers are unique within a borough.



### PLUTO_Bldgs

- **Longform Name**: `PLUTO Number of Buildings`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the number of buildings on the tax lot. Extensions are not counted as separate buildings.



### PLUTO_Floors

- **Longform Name**: `PLUTO Number of Floors`
- **Old Name**: `*NEW*`
- **Description**: Per MapPLUTO, the number of full and partial stories starting from the ground floor, for the tallest building on the tax lot.



### PLUTO_Version

- **Longform Name**: `Version of PLUTO`
- **Old Name**: `*NEW*`
- **Description**: The version number of MapPLUTO joined to the Developments Database.



### CenBlock2010

- **Longform Name**: `FIPS Census Block 2010`
- **Old Name**: `*NEW*`
- **Description**: Census Block FIPS code.



### BCTCB2010

- **Longform Name**: `BCTCB 2010`
- **Old Name**: `*NEW*`
- **Description**: The Borough - Census Tract - Census Block code.



### BCT2010

- **Longform Name**: `BCT 2010`
- **Old Name**: `*NEW*`
- **Description**: The Borough - Census Tract code.



### NTA2010

- **Longform Name**: `NTA 2010`
- **Old Name**: `*NEW*`
- **Description**: Neighborhood Tabulation Area (NTA) code.



### NTAName2010

- **Longform Name**: `NTA Name 2010`
- **Old Name**: `*NEW*`
- **Description**: Neighborhood Tabulation Area (NTA) descriptive name.



### PUMA2010

- **Longform Name**: `PUMA 2010`
- **Old Name**: `*NEW*`
- **Description**: Public Use Microdata Area (PUMA) code.



### ComunityDist

- **Longform Name**: `Community District`
- **Old Name**: `*NEW*`
- **Description**: NYC Community District code.



### CouncilDist

- **Longform Name**: `Council District`
- **Old Name**: `*NEW*`
- **Description**: NYC Council District code.



### SchoolSubDist

- **Longform Name**: `School Subdistrict`
- **Old Name**: `*NEW*`
- **Description**: NYC School Subdistrict code.



### SchoolCommnty

- **Longform Name**: `Community School District`
- **Old Name**: `*NEW*`
- **Description**: NYC Community School District code.



### SchoolElmntry

- **Longform Name**: `Elementary School Zone`
- **Old Name**: `*NEW*`
- **Description**: NYC Elementary School Zone code.



### SchoolMiddle

- **Longform Name**: `Middle School Zone`
- **Old Name**: `*NEW*`
- **Description**: NYC Middle School Zone code.



### FireCompany

- **Longform Name**: `Fire Company`
- **Old Name**: `*NEW*`
- **Description**: NYC Fire Company code.



### FireBattalion

- **Longform Name**: `Fire Battalion`
- **Old Name**: `*NEW*`
- **Description**: NYC Fire Battalion code.



### FireDivision

- **Longform Name**: `Fire Division`
- **Old Name**: `*NEW*`
- **Description**: NYC Fire Division code.



### PolicePrecnct

- **Longform Name**: `Police Precinct`
- **Old Name**: `*NEW*`
- **Description**: NYC Police Precinct code.



### DEPDrainArea

- **Longform Name**: `DEP Drainage Planning Area`
- **Old Name**: `*NEW*`
- **Description**: NYC Dept. of Environmental Protection (DEP) Drainage Planning Area code.



### DEPPumpStatn

- **Longform Name**: `DEP Pump Station`
- **Old Name**: `*NEW*`
- **Description**: NYC Dept. of Environmental Protection (DEP) Pump Station code.



### PLUTO_FIRM07

- **Longform Name**: `PLUTO FIRM 2007`
- **Old Name**: `*NEW*`
- **Description**: A value of 1 means that some portion of the tax lot falls within the 1% annual chance floodplain as determined by FEMA’s 2007 Flood Insurance Rate Map. Note that buildings on the tax lot may or may not be in the portion of the tax lot that is within the 1% annual chance floodplain.



### PLUTO_PFIRM15

- **Longform Name**: `PLUTO PFIRM 2015`
- **Old Name**: `*NEW*`
- **Description**: A value of 1 means that some portion of the tax lot falls within the 1% annual chance floodplain as determined by FEMA’s 2015 Preliminary Flood Insurance Rate Map. Note that buildings on the tax lot may or may not be in the portion of the tax lot that is within the 1% annual chance floodplain.



### Latitude

- **Longform Name**: `Latitude`
- **Old Name**: `latitude`
- **Description**: Latitude in WGS84 / SRID:4326



### Longitude

- **Longform Name**: `Longitude`
- **Old Name**: `longitude`
- **Description**: Longitude in WGS84 / SRID:4326



### GeomSource

- **Longform Name**: `Geography Source`
- **Old Name**: `x_geomsource`
- **Description**: Source of the geographic coordinates for the record. Key:



### DCPEditFields

- **Longform Name**: `DCP Edit Fields`
- **Old Name**: `x_reason`
- **Description**: List of fields that were edited by DCP. This only lists fields where original DOB source data was overwritten by DCP, and doesn't include fields where DCP recodes data as part of the standard methodology. 



### HNY_ID

- **Longform Name**: `Housing New York ID`
- **Old Name**: `hny_id`
- **Description**: nan



### HNY_JobRelate

- **Longform Name**: `Housing NY to Job Join Relationship`
- **Old Name**: `hny_to_job_relat`
- **Description**: nan



### Version

- **Longform Name**: `Version`
- **Old Name**: `*NEW*`
- **Description**: Version of the Developments Database.

