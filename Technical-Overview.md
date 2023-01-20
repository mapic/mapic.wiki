### Amazon AWS
Mapic is built and hosted on Amazon AWS. 

![Mapic Architecture v2](https://user-images.githubusercontent.com/2197944/213594686-af502891-d892-4826-bc96-a35e8db57c57.png)

### Docker

Mapic is essentially built in modules. These modules are hosted in Docker containers on any given server. The whole of a standalone Mapic instance is made up of 9 code modules and 4 data storage modules, in total 13 Docker containers:  

1. [NginX](https://www.nginx.com/) front-loader  
2. [Mapic API & webserver](https://github.com/mapic/mapic) + shared storage  
3. Mapic Tileserver (using Lambda) + shared storage  
4. [PostGIS](http://postgis.net/) database + storage  
5. Four [Redis](http://redis.io/) instances + storage  
9. [MongoDB](https://www.mongodb.com/) + storage containing user/contact data  

![mapic-tech-overview](https://cloud.githubusercontent.com/assets/2197944/17969973/d719efde-6ad4-11e6-85e9-b3af6a2be9e1.png)

The Docker containers are run with [Docker Compose](https://www.docker.com/products/docker-compose), which orchestrates the connections between the respective containers. 


### NginX
Our load-balancer and reverse-proxy. All incoming connections from the web hit the front-loader first, which in turn redirects the request to either our API or for tile requests on the tile-server. Nothing fancy here.

### Mapic API
This is the core of our server-side REST API. All [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) request to the server are done through the API, including creating projects, uploading data, requesting data downloads in other formats, adding of contacts, creating users, etc. 

The server-side language we use is [NodeJS](https://nodejs.org/en/). It's an event-driven and asynchronous language, meaning there is never any blocking in the control-flow, giving immediate responses to all web requests. This is important for web-based services, which makes NodeJS an ideal language for the web. 

We are utilising a lot of external, open-source dependencies as well, none of them particularly significant in themselves. They are listed here, in the [package.json](https://github.com/mapic/mapic/blob/master/package.json#L19) which define all NodeJS projects.


### Mapic Tile Server
Although there are quite a few tile servers out there, like [TileStache](http://tilestache.org/), [Windshaft](https://github.com/CartoDB/Windshaft) and a bunch of others, we found that there are none that fit our needs for a lightweight, fast server with parallell processing capabilites and support for both vector and raster formats. We therefore decided early to implement our own, which supports [CartoCSS](http://wiki.openstreetmap.org/wiki/CartoCSS) and [StyleSpec](https://www.mapbox.com/mapbox-gl-style-spec/), creating raster tiles as well as vector tiles, and which can create vectors from raster formats like GeoTIFF, as well as style rasters based on their data. We call our tile server for Mile - Mapic Tile Server. 

The core library of Mile is [Mapnik](http://mapnik.org/), a very robust, fast and open-source library for creating image tiles based on geographical data, used by OpenStreetMap, Mapbox, Carto, Stamen and other heavyweights in the industry.

The processing of tiles is done in Amazon AWS Lambda functions, for massive parallell processing capabilities.

#### Tile requests
When tile requests are sent from the web-clients, they are routed from the nginx front-loader to the tile server. The tile server then reads the necessary parameters from the `GET` request, ie. https://tiles-txd.systemapic.com/v2/tiles/layer_id-d6d2aaa7-f851-498c-ad9b-557cce31ae1d/14/8711/4600.png?access_token=pk.P5MvQ...ZIpU1fvCFCW71IGFzdU, which would return a 256x256px image like this: 
![tile-example](https://cloud.githubusercontent.com/assets/2197944/17968979/28624a8a-6ad0-11e6-9358-40e2083e7687.png)
 
- The `/v2/tiles/` path lets the server know this is a tile request. 
- The `layer_id` is stored in a database as a `JSON` object and contains all necessary data regarding the layer, including PostGIS database and table, styling and SQL filters. 
- The `/14/8711/4600` path allocates the [tile coordinates](http://www.maptiler.org/google-maps-coordinates-tile-bounds-projection/).
- Finally the `access_token` defines the access restrictions any given user has for a certain piece of data.

#### Rendering
Tiles are created on the server by pulling data from the PostGIS database, rendered with a stylesheet with Mapnik, then optimized and returned to the client. The processing of tiles is done in AWS Lambda. Rasters and polygons are rendered incredibly fast, usually `20-100ms`.

In addition, tiles that have already been rendered, and whose styling has not changed, are cached and served immediately, giving request-times below `20ms`.


### PostGIS
We're using the very robust, fast and open-source PostGIS for all our geodata storage and processing. 

Mapic has co-funded the development of a PostGIS raster plugin for Mapnik, [pgraster](https://github.com/mapnik/mapnik/wiki/PgRaster), along with other [collaborators](https://github.com/mapnik/mapnik/commits/master/plugins/input/pgraster). This is a new feature of Mapnik, the ability to read and render PostGIS raster data. This plugin is heavily used in Mapic, making us able to create strong visualizations of InSAR data, among other things.

The data stored in PostGIS is contained in a separate Docker container, making the data easy to backup and restore, as well as migrate across instances and hardware.


### Redis, MongoDB
We're using Redis to store simple key-value pairs of data, like access tokens, layer descriptions and statistics. For our user database, we're using MongoDB, due to it's increased query capabilites. Both are highly respected open-source projects, with speed and stability as their main features.


### Mapic Client API
The most visible part of Mapic is of course the front-end client library, which is served on the web. 

The core of our front-end mapping library is [Leaflet.js](http://leafletjs.com/), which is _"an open source library for mobile-friendly maps."_ We have implemented Mapic.js on top of Leaflet.js, using all the features available for Leaflet.js, while adding more of our own.

Leaflet is thus one of many components of Mapic.js. The whole list of client-side libraries we're using can be found here. 

The first building block of Mapic.js is the global `app` object, created here in [`app.js`](https://github.com/mapic/mapic.js/blob/master/js/src/core/app.js). From there, the user's `access token` is validated, the user's data (projects, list of data, contact list, etc.) is pulled from the server API, and the portal is built and populated with the user's data.

As another example, you can have a look at the[ `models`](https://github.com/mapic/mapic.js/tree/master/js/src/models) which are used.  There is a generic `layer` model, for example, while all specific kinds of layers have their own implementation which _inherit_ from the generic model.  This modular approach makes it very easy for us to add new types of layers as we go along, supporting any data type as we see fit.


