## EDM 

### Overview
From an EDM perspective, the QAQC of the Developments and Housing Database's will focus on whether the code behaves the way we expect it to and whether the each step of the process was successful in generating the full extent of the data. Of particular importance is reviewing the ingestion, build, and exporting steps executed in the [Github Workflow](https://github.com/NYCPlanning/db-developments/actions/workflows/test.yml), the final outputs exported to Digital Ocean edm-publishing space and the [Data Engineering QAQC app](https://edm-data-engineering.nycplanningdigital.com/?page=Home).


Also, there are some smell tests to be performed that the final product is not defected. The accuracy of each individual record is outside the scope of this qaqc process is left to the domain expert. Below the tool used to perform the qaqc is a Jupyter notebook and based on the final csv output or shapefiles. This is chosen because data users mostly uses Excel or ArcGIS suites to interact with the data products. But similar qaqc concepts should be applicable to other tools such as regular Postgres DB. 

### Ingestion
#### Dates
There are few important date fields in the database. One check should be performed consistently, it is whether according to version of database, those date fields reflect the most recent data for the version is properly ingested. e.g. 21Q4 version should include data from entire 2021 should be included.
Three useful fields to check for this are `permit_qrtr`, `date_filed`, and `date_completed` which each corresponding the the DOB Permittance, DOB Job Application Filings, and also issuance of Certificate of Occupancies. 

<img width="984" alt="Screen Shot 2022-04-08 at 11 27 18 AM" src="https://user-images.githubusercontent.com/32075320/162473760-9a32c2c7-c6e0-420a-ae7f-ac94da483279.png">

<img width="985" alt="Screen Shot 2022-04-08 at 11 24 09 AM" src="https://user-images.githubusercontent.com/32075320/162473320-1b231c20-9dc4-4999-869e-919ffd5bab3d.png">
note that the graph showing the accumulate counts on a weekly level not daily level. 


### Build
#### Manual Correction
one crucial step to check in the build step is the correct application of the manual correction sheet which is provided by the housing research team. Since any specific record-level correction is applied at this step, it is import to ensure its success. 

The way we currently check for this is manual spot check in the final output spreadsheet. We would select a number of records from the manual correction sheet and make sure the corrected fields are reflected in the final output sheet. 

### Export

### Smell Test
unique ID
job number should be unique id so 
```python
assert df.shape[0] == len(df.job_number.unique())
```

Job Type
there should be only three job types for the databse `Alteration`, `Demolition`, and `New Building`. 

plotting things geospatially could be another good way to check for the output pass the smell test. Below is a map for the class a units completion by NTA for the year 2021. 

<img width="872" alt="Screen Shot 2022-04-08 at 11 40 11 AM" src="https://user-images.githubusercontent.com/32075320/162476299-ff0344d0-8218-43a7-afb3-8cbe8e555f81.png">

It is reassuring to see the production in Long Island City in Queens and also Downtown Brooklyn is very high compared to the overall level in the city. 


## Housing Team