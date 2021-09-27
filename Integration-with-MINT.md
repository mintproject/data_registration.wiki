# Success Criteria

1-3 sentences on what success for the project looks like. Include metrics and qualitative descriptors if relevant. 

# User Stories


- The ensemble manager can call the data registration script. The ensemble is going to pass a list of *path* to the files and *dataset_id*.

```bash
$ python <the_script> --dataset-id <id> [files...]
```
The files are local paths and not URLs. (yet)
**The script can read files**

# Scope

Define what will be done and what will not be done as part of this project.  

- Works with NetCDF files

### Requirements


- Extraction of geospatial and temporal information for NetCDF files
- If the dataset doesn't exist, creation of the dataset and Extraction of svo for NetCDF files.
- Registration of the resources.
