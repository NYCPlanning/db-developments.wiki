## EDM 

### Overview
the EDM perspective of qaqc the database will focus on whether the code behavior the way we expect it to and whether the each step of the processing indeed was successful in the full data generation cycle, namely the ingestion, build, and then exporting step. Also, there are some smell tests to be performed that the final product is not defected. The accuracy of each individual record is outside the scope of this qaqc process is left to the domain expert. Below the tool used to perform the qaqc is a Jupyter notebook and based on the final csv output or shapefiles. This is chosen because data users mostly uses Excel or ArcGIS suites to interact with the data products. But similar qaqc concepts should be applicable to other tools such as regular Postgres DB. 

### Ingestion
#### Dates
There are few important date fields in the database. One check should be performed consistently, it is whether according to version of database, those date fields reflect the most recent data for the version is properly ingested. e.g. 21Q4 version should include data from entire 2021 should be included.
Three useful fields to check for this are `permit_qrtr`, `date_filed`, and `date_completed` which each corresponding the the DOB Permittance, DOB Job Application Filings, and also issuance of Certificate of Occupancies. 




### Build

### Export

### Smell Test
unique ID
job number should be unique id so 
```python
assert df.shape[0] == len(df.job_number.unique())
```

Job Type
there should be only three job types for the databse `Alteration`, `Demolition`, and `New Building`. 


## Housing Team