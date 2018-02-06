### Upload datasets

Create your own `datacube.json` file from [`datacube.json.template`](https://github.com/mapic/sdk/blob/master/datasets/datacube.template.json):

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

**Then run script:**   
`./upload_datacube.sh datacube.json`.

This will do the following:  
1. Create a cube  
2. Upload all rasters in folder  
3. Add all rasters to cube  
4. Create a project  
5. Add cube layer to project  
