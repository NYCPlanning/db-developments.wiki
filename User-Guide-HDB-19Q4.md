# Housing Database Version 2019Q4 User Guide

## 1.Overview
The NYC Department of City Planning’s (DCP) 2019Q4 Housing Database contains all NYC Department of Buildings (DOB)-approved housing construction and demolition jobs filed or completed in NYC between January 1, 2010 and December 31, 2019.  It includes all three construction job types that add or remove residential units: new buildings, major alterations, and demolitions, and can be used to determine the change in legal housing units across time and space.  Records in the Housing Database are geocoded to tax lots, subject to numerous quality assurance and control checks, and joined to other housing data sources relevant to city planners and analysts. 

## 2. How to source the database
DCP Housing Database 2019Q4, compilation of NYC DOB Applications and Certificates of Occupancy data.

## 3. Data vintages and update frequency
The Housing Database is updated twice per year, following the second quarter and fourth quarter of the year.  Each biannual release of the Housing Database is built from data that was accessed on the last day of that version date. For example, version 2019Q2 represents job data as it existed on June 30, 2019, and contains jobs that were active or completed anytime between January 1, 2010 and June 30 2019. Version 2019Q4 represents job data as it existed on December 31, 2019, and contains job records that were active or completed anytime between January 1, 2010 and December 31, 2019. 
Each new version of the database completely overwrites older versions, and historic data may not be comparable from one vintage to the next due to data quality improvements at DOB or DCP. 

## 4. Data sources
The following public data sources are combined to create the Housing Database.
### 4.1. DOB Job Application Filings
https://data.cityofnewyork.us/Housing-Development/DOB-Job-Application-Filings/ic3t-wcy2
DOB Job Application Filings Open Data provides a comprehensive list of development projects, including projects where an application has been filed, but no permit has yet been issued, or a permit has been issued but construction has not yet been completed. 
For each project, the jobs data captures the type of development, the initial number of existing residential units on the site, the number of proposed residential units on the site, among other characteristics of the application. 
### 4.2. DOB Certificate Of Occupancy
https://data.cityofnewyork.us/Housing-Development/DOB-Certificate-Of-Occupancy/bs8b-p36w
These data are requested from DOB <– unsure if this is still true. The public version is missing the number of dwelling units that each Certificate of Occupancy (CO) certifies. The CO data captures the legal number of existing units at a given point in time. Since a job may have multiple temporary COs before the final CO is given, there may be multiple rows per job ID. Information on the COs enables the calculation of the incremental change in housing units per year. Buildings, particularly large ones, may have construction periods spanning several years.
DCP Compilation DCP combines the two datasets, because the jobs data does not capture change in number of housing units over time, and the COs data lacks context for determining the net change in units. COs do not account for how many units already existed or how many outstanding units are still planned to be built. Furthermore, DCP adds some value add and quality checks to the data.

### 4.3. DOB Permit Issuance
https://data.cityofnewyork.us/Housing-Development/DOB-Permit-Issuance/ipu4-2q9a
DOB issues permits for construction and demolition activities in the City of New York. The construction industry must submit an application to DOB with details of the construction job they would like to complete. Each work type will receive a separate permit. 
DOB Permit Issuance data provide estimate project completion date and issued date of construction permit for the development database.

### 4.4 HNY by Building 

The Department of Housing Preservation and Development (HPD) reports on buildings, units, and projects began after January 1, 2014 and are counted towards the Housing New York plan. The Housing New York Units by Building file presents this data by building, and includes building-level data. The units counts are also provided by building.  

Development database uses the project ID assigned by HPD and number of affordable units from this dataset. 

### 4.5 MapPLUTO 

MapPLUTO data has the extensive land use and geographic data at the tax level and those features are merged with the Department of Finance’s Digital Tax Map (DTM). MapPLUTO data is available in ESRI shapefile and File Geodatabase formats.  

The housing database brings in tax lot information from the MapPLUTO dataset that include building area, commercial use area, office use area, retail use area, residential use area, the year of construction completion, the years of the recent alternations, building class, land use type, owner name, ownership type, condominium numbers, number of buildings, number of floors, PLUTO version number for each of the project. 


## 5. Database compilation process 

The data sources came together following the procedures below to generate the development database.  

### 5.1. DOB Job Applications, DOB Permits 

First download from DOB open data for job applications, permits and certificates of occupancy data and load them into a Postgres database as tables (big_dataloading.py). Note those DOB data are large and should only be updated or redownload when situation demands it. On the other hand, datasets are downloaded each time the development database compiled include manual edits table by planners boundaries files, Housing New York units datasets (small_dataloading.py). Then data is then preprocessed by a SQL script that will drop unnecessary columns and adjust columns names.(preprocessing.sql). The developments table, which will hold the final output , is created in the Postgres database (will be referred to as the “working table” or “developments table” below) and the table is immediately populated with job application data (create.sql & jobnumber.sql). Administrative jobs are removed from the developments database (adminjobs.sql). Set the existing stories, total zoning floor area, proposed total zoning floor area, proposed units are set to null if value is either zero or invalid and capitalize borough code(clean.sql). Then records that are indicated as for testing by DOB are marked and removed from the development database. Those records are also going to be stored the changed in housing_input_research table, where a record of manual edits is kept (housing_input_research.sql). Then, address for each job is formatted for later feeding into the geocoding process (address.sql). Job types values are updated from DOB type codes to DCP preferred values (jobtype.sql).  Occupancy types are formatted (clean.sql) and the occupancy manual edits table (housing_input_lookup_occupancy) is consulted to see if any additional occupancy type change is required (occ_.sql). 

Calculate number of existing units before the job and number of proposed units the job depending on the project type. Number of existing units for projects converting hotel into multiple dwellings is set as zero units.  Number of proposed units for any demolition project or projects converting multiple dwelling units to hotels is also set as zero units (units_.sql). Then calculate the net change in units based on proposed number of units and also according to the type of job (demolition, new building or alternation) (units_net.sql). Any manual edits made by reviewing planners, which are recorded in housing_research_input table, are then incorporated into the working table (dcpattributes.sql). Set the date permitted for a job, also known as status Q for a job, as the year of oldest permit issuance date (statusq.sql).  

### 5.2. DOB Certificate of Occupancy 

Create a certificate of occupancy table from the with job number, effective date, certificate units. (cotable.sql). Get the earliest date and latest date for effective dates for a project’s COs. Update the project’s  certificate type and number of units associated with to the latest CO (co_.sql). Assign DOB and DCP status of projects by cross referencing the permit issue dates, units completed, new building development and certificate type (status.sql). Assign null values to any projects do not been completed (doe not have a year complete), not a demolition project, and project is neither a demolition or withdrawned (year_complete.sql). Calculate the united complete and not yet completed by looking at total added units, the project completion status, and additional units from most recent CO (unitscomplete.sql). Add tags to projects have been inactive for more than two years and screen for duplicate records (x_inactive.sql) and to projects that the job description have multiple use type (x_mixeduse.sql).  

### 5.3. Geocoding  

The geocoding process starts with using a Python script and Geosupport to geocode all job addresses in the development table and load the results into a temporary Postgres table(geocode.py).Then the temporary table holding the geocoding results will be merged onto the development table and addresses will be cleaned and formatted (geo_merge.sql & geo_address.sql). Then, create geometries for the development table first from the latitude and longitude fields if available. If the latitude and longitude pairs are not available for a job, then a merge based on BBL will be performed with MapPLUTO data , DOB MapPLUTO, or DOB Digital Tax Map BBL geometry and the centroid for the BBL geometry will serve as the geometry for a job (gembbl.sql). If geometries still don’t exist or the geometries fall into water, then manual correction table (housing_input_research) will be consulted for   (latlong.sql).  After the geometries are successfully created for each individual job, geometries are used to spatial join with interested boundaries dataset to add identifications field to the developments table (spatialjoin.sql). If job number and BBL are identical for more than one project, then only the most recent record will be kept and BIN number with extra padded digits are dropped (dedupe_job_number.sql & dropmillionbin.sql). Then MapPLUTO fields (refer to section 4.5) are added to each project based on BBL (pluto_merge.sql).  

## 6. Data validity and accuracy
The source of this data is administrative and therefore cannot capture changes in housing units that are illegally constructed without filing through the DOB.  Illegal construction may be sizeable in some NYC neighborhoods where non-permitted alterations or subdivisions of units is prevalent, but has yet to be estimated by DCP.  
There are known data inconsistencies in CO records over time.  All dwelling unit counts in the DOB jobs data are self-reported by the applicant, as are occupancy codes.  Errors in unit counts may exist, as well as miscategorizations.  Mixed-use buildings in particular are not treated consistently.
For alterations permits, this database only includes A1 type permits.  These are major alterations that will change use, egress or occupancy.  Alterations applications records are typically less reliable.  They may have missing data or the reported building classification does not reflect the actual occupancy of the entire building.
For alterations, there are several cases where DOB job records do not provide the initial number of units or proposed number of units.  Though DCP has filled in hundreds of missing values, there are still records where the proposed net change in units cannot be calculated.
For Demolitions, this database captures all demolitions (partial and full). Interpretation of Demolitions should be made with caution.
 
## 7. Limitations and disclaimers
DCP Housing Database is being provided by DCP)for informational purposes only. DCP does not warranty the completeness, accuracy, content, or fitness for any particular purpose or use of DCP Housing Database, nor are any such warranties to be implied or inferred with respect to DCP Housing Database. DCP and the City are not liable for any deficiencies in the completeness, accuracy, content, or fitness for any particular purpose or use of DCP Housing Database, or applications utilizing DCP Housing Database, provided by any third party.
