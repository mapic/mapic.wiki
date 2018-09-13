### Edit dataset JSON file

Create your own `snow-raster.json` file from [`snow-raster.template.json`](https://github.com/mapic/mapic/blob/master/cli/api/snow-raster.template.json):

```javascript
{
    "title" : "Hallingdal Snow Cover - 2016",
    "options" : {
        "type" : "scf",
        "dateformat" : "YYYYMMDD"
    },
    "datasets" : "/tmp/snow/datasets/2016_01/",
    "masks" : [
        {
            "title" : "hallingdal",
            "description" : "Nedbørsfelt: Hallingdalsvassdraget",
            "geojson" : "/tmp/snow/masks/hallingdal/hallingdal.geojson",
            "data" : "/tmp/snow/masks/hallingdal/hallingdal.scf.json",
            "meta" : {
                "title" : "hallingdal",
                "description" : "description",
                "område" : "hallingdal",
                "kraftverk" : "mår",
                "feltnavn" : "aka title",
                "areal" : "338.45 km2",
                "årlig tilsig" : "323 mm"
            }
        },
        {
            "title" : "rjukan",
            "description" : "Kraftverk",
            "geojson" : "/tmp/snow/masks/rjukan/rjukan.union.geojson",
            "data" : "/tmp/snow/masks/rjukan/rjukan.scf.json",
            "meta" : {
                "title" : "rjukan"
            }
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

