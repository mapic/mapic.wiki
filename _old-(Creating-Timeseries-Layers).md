## Using API to upload datasets

Same procedure as before, except the `dataset.json` file is used without the mask key. The mask GeoJSON and data are added in the GUI after upload is done.

This is the before and after format of the `.json`:

Before:
```json
{
    "title" : "Test",
    "options" : {
        "type" : "scf",
        "dateformat" : "YYYYMMDD"
    },
    "datasets" : "/home/ubuntu/datasets/2018/",
    "masks" : [
        {
            "title" : "Test",
            "description" : "Test",
            "geojson" : "/home/ubuntu/test/test.geojson",
            "data" : "/home/ubuntu/test/test.data.json",
            "meta" : {
                "scfdata" : "SCF_Statistics.json",
                "title" : "Test"
            }
        }
    ]
}
```

**After (the new json):**
```json
{
    "title" : "Timeseries Layer 2018/9",
    "options" : {
        "type" : "scf",
        "dateformat" : "YYYYMMDD"
    },
    "datasets" : "/home/ubuntu/datasets/" 
}

```

### Using CLI
If you're uploading datasets using the CLI, you can use this command:  `mapic api upload snow /your-folder/dataset.json`, where `dataset.json` is the above file.

## Add mask in GUI
1. When you have created the layer using the API and the datasets have been uploaded and a new project created, you go to that project.
2. You then click on the Settings Wheel on the layer, and `Edit Layer...`
3. Under the `Mask` header, you can add mask title, and the URL for the external API endpoints for yearly and backdrop data respectively. 
4. You can also paste the GeoJSON into the GeoJSON box. 
5. Click `Save`, and your mask has been added to the layer.


![create-mask](https://user-images.githubusercontent.com/2197944/53240180-50369d80-369e-11e9-90ab-6e0cf893cf87.gif)


