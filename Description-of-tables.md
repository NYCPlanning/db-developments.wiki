Information about the tables used and/or created in the devdb build process. For each, describes generally what it contains and find out where it gets created

## Input tables 
### dob_cofos
### dob_jobapplications

## Intermediate tables
### developments
+ Created in create.sql, but not populated until jobnumber.sql (**these two scripts should be combined**)

### developments_hny
+ Created in dob_hny_create.sql. Initially contains a copy of developments.

## QAQC tables
### dev_qc_water 
+ Created in latlong.sql (** BUT SHOULDN'T BE!**)
### qc_millionbinresearch
+ Created in dropmillionbin.sql
+ Contains `job_number`,`job_type`, `dob_bin`, `geo_bin` from developments for records with million bins


### developments_co
+ Created in cotable.sql
+ Contains a subset of fields from dob_cofos where the job numbers exist in developments

## Output tables (exports)