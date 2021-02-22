Sometimes source data will be incorrect or incomplete.  Before publishing DevDB, research teams conduct an extensive manual research effort to review, verify, and correct data.

# Table of Content

+ [Corrections Table](#correction-table)
  + [Corrections Table Schema](#table-schema)
  + [Type of Corrections](#types-of-corrections)
    + [Updating Existing Record](#update-the-value-of-an-existing-record)
    + [Removing a Record](#remove-a-record)
    + [Correcting Geometries](#correcting-geometries)
  + [Dependent Variables](#dependent-variables)
+ [HNY Corrections](#HNY-corrections)

# Correction table

Records are added to the Correction table to edit an attribute of an existing record.  The Correction table is also used exclude records.  By capturing the old attribute value, it is easy to keep track of the original, pre-edited data.  Additionally, a value is only overwritten if the `old value` matches the current value for the specified field. Therefore, if the source data is updated between versions, erroneous corrections won't be applied.

## Table schema

| job_number               | field                                     | old_value                      | new_value | editor                           | date                   | Notes                 |
|--------------------------|-------------------------------------------|--------------------------------|-----------|----------------------------------|------------------------|-----------------------|
| Unique ID of the project | Field where the value needs to be updated | Value that needs to be changed | New value | Name of person who made the edit | Date the edit was made | Notes from the editor |


It is important that the editor input the `job_number`, `field`, and `old value` values **exactly** as they appear in DevDB, including any capitalization and special characters.  Additionally, `job_number` + `field` must be unique within the Correction table.  If there are instances where `job_number` + `field` are not unique, we will not ingest the data.

## Types of Corrections

Below describes what types of corrections can be made via the Correction table, and gives an example of how to make each correction.  If you'd like to make a correction that is not described, please reach out to Data Engineering.

### Update the value of an existing record

A value is incorrect or missing and you know the correct information, so you'd like it to be reflected in the final output. 

| job_number | field       | old_value | new_value | editor | date      | Notes         |
|------------|-------------|-----------|-----------|--------|-----------|---------------|
| 520360101  | classa_init | 200       | 180       | baiyue | 6/20/2020 | some comments |
| 520360207  | classa_init |           | 180       | baiyue | 6/20/2020 | filling in missing unit count |

### Remove a record

You do not want the record to be included in DevDB

job_number | field | old_value | new_value | editor | date | Notes
-- | -- | -- | -- | -- | -- | --
520360207| remove | | | baiyue| 6/20/2020| some comments

### Correcting geometries

If the spatial data for a record is incorrect or missing, you can correct or create the geometry by updating the latitude and longitude information for a record. Latitude and longitude values will only be applied from the Correction table is the initial point falls outside of a tax lot or within water.

job_number | field | old_value | new_value | editor | date | Notes
-- | -- | -- | -- | -- | -- | --
520360207| latitude | | 40.6257 | baiyue| 6/20/2020| filling in missing latitude
520360207| longitude | -75.0149 | -74.0114 | baiyue| 6/20/2020| correcting latitude

!> Note: Please make sure for each geometry correction, you record both longitude and latitude in the corrections table. If only latitude or longitude is recorded, the correction will be discarded

## Dependent variables

Sometimes the value in one field is dependent on another value.  It's important to keep these dependencies in mind as you're updating values.  If you update a value that has a dependency, be mindful of it's downstream implications because researched values from the manual corrections table are applied to original data values before dependent fields are calculated.  See how variables relate to each other in the Attribute Mapping [documentation](https://github.com/NYCPlanning/db-developments/wiki/20Q2-Attribute-mapping).

Manual corrections are applied to the following fields in the following order:

### _init.sql

* stories_prop
* bin
* bbl
* date_lastupdt
* date_filed
* date_statusd
* date_statusp
* date_statusr
* date_statusx

### _geo.sql

* longitude
* latitude
* geom

### init.sql

* Remove records based on job_number
* Remove bbl values

### _occ.sql

* occ_initial
* occ_proposed

### _units.sql

* classa_init
* classa_prop
* hotel_init
* hotel_prop
* otherb_init
* otherb_prop

### _mid.sql

* date_permittd (added 2021/02/22)
* resid_flag

### _status.sql

* classa_complt
* classa_incmpl
* job_inactive

Manual corrections are used to match and unmatch Housing NY records to DOB jobs.

# HNY Corrections
Making manual corrections to the HNY and DOB records matchings is a seperate manual corrections process, that is described [here](https://github.com/NYCPlanning/db-developments/wiki/Housing-New-York-workflow#what-is-the-roll-of-manual-research)
