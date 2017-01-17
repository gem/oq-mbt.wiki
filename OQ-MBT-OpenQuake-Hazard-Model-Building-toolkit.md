The OQ-MBT is a comprehensive software specifically designed for the construction of PSHA Earthquake Occurrence Models (EOMs). The OQ_MBT relies on methods implemented in two libraries being part of the OpenQuake suite: 
- The OpenQuake Hazard Modeller's Toolkit (oq-hmtk - see https://github.com/GEMScienceTools/hmtk) 
- The OpenQuake Hazard Library (oq-hazardlib - see https://github.com/gem/oq-hazardlib)

One of the primary goals of this software is to render the process adopted for building EOMs transparent and reproducible). This tool is developed in collaboration with Y. Rong and H. Magistrale from FMGlobal (http://www.fmglobal.com/). 

## Resources

### Project parameters
| Key  | Description |
|------|-------------|
| catalogue_cutoff_depth | The maximum depth of earthquakes selected from the imported catalogue |
| catalogue_cutoff_magnitude | The minimum magnitude of earthquakes selected from the imported catalogue |
| mfd_binwidth | The width of the magnitude intervals used to discretise the magnitude-frequency distribution |

### Project external resources
| Key  | Description |
|------|-------------|
| shallow_fault_source_shapefile | A shapefile containing a set of lines (each one corresponding to the trace of a shallow fault source) |
| area_source_shapefile | A shapefile containing a set of polygons (each one corresponding to an area source) |
| earthquake_catalogue | A catalogue of earthquakes used for the characterisation of earthquake occurrence |

