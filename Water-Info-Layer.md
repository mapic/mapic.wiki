## Description
Water Info Layer is a layer-type created in order to support simple graphs based on CSV data, with an additional GeoJSON shape displayed on the map. It was created with support from [EDInsights](https://edinsights.no/).

## Formats
### GeoJSON mask
The GeoJSON mask must be in a valid GeoJSON format, with web-standard `EPSG 4326` coordinate system. If the GeoJSON is valid on http://geojson.io, it will work.


### CSV data
The comma-separated values data must be in the following format:

| Date          | Value        | 
| ------------- |---------------| 
| 01/01/18      | 459.30        | 
| 22/01/18      | 300.30        |  
| 29/01/18      | 389.75        |  

- Note that the "Value" column can be named anything, and this name will be present on the graph itself.  
- Also note that the Date format is DD/MM/YY (not D/MM/YY).