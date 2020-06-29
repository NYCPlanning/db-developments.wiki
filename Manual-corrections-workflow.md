Researched values from the manual corrections table are applied to original data values before dependent fields are calculated.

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
* resid_flag

### _status.sql
* classa_complt
* classa_incmpl
* job_inactive

Manual corrections are used to match and unmatch Housing NY records to DOB jobs.