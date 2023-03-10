# Troubleshooting missing tiles


## Layer 1: Akersvatn
- Type: Points
- Status: Working OK

### OGR info
```bash
ogrinfo -al -so akersvatn.shp

# -->

INFO: Open of `akersvatn.shp'
      using driver `ESRI Shapefile' successful.

Layer name: akersvatn
Geometry: Point
Feature Count: 14874
Extent: (14.286375, 66.199294) - (14.308432, 66.209643)
Layer SRS WKT:
GEOGCRS["WGS 84",
    DATUM["World Geodetic System 1984",
        ELLIPSOID["WGS 84",6378137,298.257223563,
            LENGTHUNIT["metre",1]]],
    PRIMEM["Greenwich",0,
        ANGLEUNIT["degree",0.0174532925199433]],
    CS[ellipsoidal,2],
        AXIS["latitude",north,
            ORDER[1],
            ANGLEUNIT["degree",0.0174532925199433]],
        AXIS["longitude",east,
            ORDER[2],
            ANGLEUNIT["degree",0.0174532925199433]],
    ID["EPSG",4326]]
Data axis to CRS axis mapping: 2,1
CODE: String (25.0)
LON: Real (32.10)
LAT: Real (32.10)
HEIGHT: Real (32.10)
DEMERROR: Real (32.10)
R: Real (32.10)
G: Real (32.10)
B: Real (32.10)
COHERENCE: Real (32.10)
MVEL: Real (32.10)
ADISP: Real (32.10)
DTOTAL: Real (32.10)
D12MND: Real (32.10)
D3MND: Real (32.10)
D1MND: Real (32.10)
20130611: Real (32.10)
20130622: Real (32.10)
20130703: Real (32.10)
20130714: Real (32.10)
20130725: Real (32.10)
20130805: Real (32.10)
20130816: Real (32.10)
20130827: Real (32.10)
20130907: Real (32.10)
20130918: Real (32.10)
20130929: Real (32.10)
20131010: Real (32.10)
20131021: Real (32.10)
20131101: Real (32.10)
20140620: Real (32.10)
20140701: Real (32.10)
20140712: Real (32.10)
20140723: Real (32.10)
20140803: Real (32.10)
20140814: Real (32.10)
20140825: Real (32.10)
20140905: Real (32.10)
20141008: Real (32.10)
20141019: Real (32.10)
THE_GEOM_3: String (50.0)
THE_GEOM_4: String (50.0)
```

### PostGIS dump (3 rows):
```csv
"gid","code","lon","lat","height","demerror","r","g","b","coherence","mvel","adisp","dtotal","d12mnd","d3mnd","d1mnd","20130611","20130622","20130703","20130714","20130725","20130805","20130816","20130827","20130907","20130918","20130929","20131010","20131021","20131101","20140620","20140701","20140712","20140723","20140803","20140814","20140825","20140905","20141008","20141019","geom","the_geom_3857","the_geom_4326"
1,"0",14.307135,66.208432,591.86,2.0,0.576,1.0,0.42,0.835,0.6,0.416,0.774,0.383,-0.075,-0.808,0.0,0.168,0.356,0.487,0.534,0.515,0.469,0.429,0.407,0.391,0.359,0.29,0.181,0.049,-0.789,-0.374,0.208,0.85,1.349,1.59,1.583,1.396,0.766,0.774,"0101000020E610000008B99FD3409D2C40CFD9DCF4568D5040","0101000020110F0000E5EFB201574D38413F03A6C2A5F26241","0101000020E610000008B99FD3409D2C40CFD9DCF4568D5040"
2,"1",14.306138,66.208523,587.91,-1.0,0.624,1.0,0.373,0.871,0.8,0.29,1.138,1.093,1.031,0.016,0.0,-0.068,-0.081,-0.034,0.065,0.188,0.292,0.329,0.259,0.046,-0.339,-0.893,-1.537,-2.122,-0.924,-0.64,-0.29,0.108,0.508,0.859,1.123,1.285,1.241,1.138,"0101000020E6100000D10E6B1EBE9C2C40EBA2DC71588D5040","0101000020110F0000BD2016FFE74C3841D172C4E4A8F26241","0101000020E6100000D10E6B1EBE9C2C40EBA2DC71588D5040"
3,"2",14.306105,66.208526,587.91,-1.0,0.702,1.0,0.294,0.829,1.2,0.314,1.649,1.619,0.774,0.149,0.0,-0.014,-0.016,0.013,0.083,0.183,0.28,0.327,0.266,0.03,-0.466,-1.262,-2.159,-2.834,-0.163,0.184,0.541,0.874,1.153,1.361,1.499,1.582,1.655,1.649,"0101000020E610000084DDD1D6B99C2C405D2A547E588D5040","0101000020110F00003F28985CE44C3841359903FFA8F26241","0101000020E610000084DDD1D6B99C2C405D2A547E588D5040"

```

### Lambda logs (Cloudwatch)
```
INIT_START Runtime Version: provided:alami.v14 Runtime Version ARN: arn:aws:lambda:eu-north-1::runtime:e00b0899d7b3530d084118c375fddf40d7d3c90df464469456d99ff9939df939
START RequestId: 011f492e-228f-415f-ae70-ffb432323e87 Version: $LATEST
Mapnik version: 4.5.6
data.postgis_settings {
user: 'REDACTED',
password: 'REDACTED',
host: 'REDACTED',
srid: 3857,
dbname: 'ystlkpbero',
extent: '1590352.0361099734 7369271.740781106,1609626.0665557343 9934460.166114667',
type: 'postgis',
table: '(SELECT * FROM file_ausamxussugdmiuhznul) as sub',
geometry_field: 'the_geom_3857',
asynchronous_request: false
}
data.proj +proj=merc +a=6378137 +b=6378137 +lat_ts=0.0 +lon_0=0.0 +x_0=0.0 +y_0=0 +k=1.0 +units=m +nadgrids=@null +wktext +no_defs +over
data.bufferSize 128
data.bbox [
1592336.1732367915,
9930698.714810098,
1593559.1656893543,
9931921.707262663
]
data.params {
layerUuid: 'layer_id-838b52c7-1413-4d7c-bcda-c625098c1c52',
z: 15,
x: 17686,
y: 8263,
type: 'png',
force_render: false,
access_token: 'pk.G0aGBiTR8hwtjCEFBOrGoauA8HJb8FegHbLJhDLi'
}
rendered raster in 178 ms
Bucket: mapic-ngi-s3.insarkart.ngi.no
Key: raster_tile:layer_id-838b52c7-1413-4d7c-bcda-c625098c1c52:15:17686:8263.png
Buffer size: 1220
END RequestId: 011f492e-228f-415f-ae70-ffb432323e87
```