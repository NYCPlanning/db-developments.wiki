## EDM 

### Overview
the EDM perspective of qaqc the database will focus on whether the code behavior the way we expect it to and whether the each step of the processing indeed was successful in the full data generation cycle, namely the ingestion, build, and then exporting step. Also, there are some smell tests to be performed that the final product is not defected. Below the tool used to perform the qaqc is a Jupyter notebook and based on the final csv output or shapefiles. This is chosen because data users mostly uses Excel or ArcGIS suites to interact with the data products. But similar qaqc concepts should be applicable to other tools such as regular Postgres DB. 

### Ingestion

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