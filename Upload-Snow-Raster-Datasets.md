### Edit dataset JSON file

Create your own `snow-raster.json` file from [`snow-raster.template.json`](https://github.com/mapic/mapic/blob/master/cli/api/snow-raster.template.json):

```javascript
{
    "title" : "Hallingdal Snow Cover - 2016",
    "options" : {
        "type" : "scf",
        "dateformat" : "YYYYMMDD"
    },
    "datasets" : "/home/ftp/snow/datasets/2016/",
    "masks" : [
        {
            "title" : "hallingdal",
            "description" : "Nedbørsfelt: Hallingdalsvassdraget",
            "geojson" : "/home/ftp/snow/masks/hallingdal/hallingdal.geojson",
            "data" : "/home/ftp/snow/masks/hallingdal/hallingdal.scf.json"
        },
        {
            "title" : "rjukan",
            "description" : "Kraftverk",
            "geojson" : "/home/ftp/snow/masks/rjukan/rjukan.union.geojson",
            "data" : "/home/ftp/snow/masks/rjukan/rjukan.scf.json"
        }
    ]
}
```

### Upload datasets  
From the CLI, run the following command:   
`mapic api upload snow snow-raster.json`

This will do the following:  
1. Create a timeseries dataset (cube)
2. Upload all rasters in folder  
3. Add all rasters to timeseries
4. Create a project  
5. Add the layer to project  

