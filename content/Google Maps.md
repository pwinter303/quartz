---
title: Google Maps
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Key Learnings

- Javascript API CAN render the results of the WebService call BUT the results of the WS call need to be manipulated to get it into the format that the API expects
- WebService call can handle 23 Waypoints\... BUT you must use the API key (only allows 8 without it)
- Originally thought the js would only RENDER 8 waypoints (even though the WS would return \> 8).. but now that doesnt seem to be the case. I was able to pass 12 waypoints into WS and then have JS render the results

## Sources of Data

- Calc distance between two points: [Web Calc](https://www.geodatasource.com/distance-calculator)
- [Federal Government ZipCodes with Lat/Lon](http://federalgovernmentzipcodes.us/) - This looks GOOD! Doesnt have the same duplicates as the other files. Created from IRS sources
- Defunct in 2022-11: [Online Lookup of Lat/Lon using Zip](http://www.zip-info.com/cgi-local/zipsrch.exe?ll=ll&zip=02332&Go=Go) - Could write PERL script to pull all of these. They sell the data
- Defunct in 2022-11: [Download ZipCode Lat/Lon](https://boutell.com/zipcodes/) This is as of 2004 but the data looks better than the GeoNames data\... ON SECOND THOUGHT.. This is VERY similar (maybe identical to GeoNamse)
- Defunct in 2022-11: [ZipCode to Lat/LON](https://www.zipinfo.com/products/products.htm) - \$39 updated in 2016
- [Zip Code Database](http://www.nber.org/data/zip-code-distance-database.html) - Has several different options (eg: 25 mile, 50 mile, 500 mile). If you choose the 25 mile version it will show every zip code and for each zip code show all the other zip codes that are within 25 miles, and it shows the actual distance. The destination zip codes could be limited to only those that include a college!
- [Zip Codes within Radius API](https://www.zipcodeapi.com/API#radius) Given zip code and radius, it'll return all the zip codes within that radius
- [GeoNames](http://www.geonames.org/) - Free info on 8 million postal codes around the world.
- [GeoNames](http://download.geonames.org/export/dump/US.zip) - US Places Download 2.2M places (eg: Duxbury Beach)
  - Column descriptions/layout: [HERE](http://download.geonames.org/export/dump/readme.txt)
  - SQL to create table and steps to load it: [HERE](http://forum.geonames.org/gforum/posts/list/732.page)
  - Add Index: CREATE INDEX geoname_fcode ON geoname (fcode);
  - Load (@ignore for the elevation field to skip that field because not all records have it & IGNORE causes load to skip errors instead of dieing):

<!-- -->

     LOAD DATA INFILE 'c:/tmp/US_PLACES.txt' IGNORE INTO TABLE geoname (geonameid,name,asciiname,alternatenames,latitude,longitude,fclass,fcode,country,cc2, admin1,admin2,admin3,admin4,population,@ignore,gtopo30,timezone,moddate);

- MYSQL get locations X miles away from a set of LAT/LON:

<!-- -->

    SET @lat=40.2701500, @long=-74.7781500;
    select name,  alternatenames,  
       (((acos(sin((@lat*pi()/180)) * sin((`latitude`*pi()/180))+cos((@lat*pi()/180)) 
        * cos((`latitude`*pi()/180)) * cos(((@long- `longitude`)*pi()/180))))*180/pi())*60*1.1515) 
        AS distance
        from geoname where (fcode = 'UNIV' or fcode like 'SCH%') having distance<15;

- [GeoNames ZIPS](http://download.geonames.org/export/zip/) - database of ZIP CODES. 43k Has LAT/LON

<!-- -->

    drop table zip_codes;

    CREATE TABLE `zip_codes` ( 
    `country_code` VARCHAR( 2 ) NOT NULL , 
    `postal_code` VARCHAR( 10 ) NOT NULL , 
    `place_name` VARCHAR( 180 ) NULL , 
    `state_name` VARCHAR( 100 ) NULL , 
    `state_cd` VARCHAR( 10 ) NULL , 
    `county` VARCHAR( 100 ) NULL , 
    `county_cd` VARCHAR( 20 ) NULL , 
    `junk1` VARCHAR( 1 ) NULL , 
    `junk2` VARCHAR( 1 ) NULL , 
    latitude decimal(10,7), 
    longitude decimal(10,7)
    ) ENGINE = MYISAM ; 

- - LOAD: LOAD DATA INFILE 'c:/tmp/US_ZIPCODE_LATLON2.txt' IGNORE INTO TABLE zip_codes (country_code,postal_code,place_name,state_name,state_cd,county,county_cd,junk1,junk2,latitude,longitude,@ignore);
- Code to get zip code to supplied LAT/LON.. BUT\... there are multiple zip codes with the same LAT/LON.. So the data isn't that great

<!-- -->

    SELECT
        postal_code,
        (CASE WHEN (`latitude` - '41.9705') > 0 THEN `latitude` - '41.9705' ELSE (`latitude` - '41.9705') * -1 END) +
        (CASE WHEN (`longitude` - '-70.7014') > 0 THEN `longitude` - '-70.7014' ELSE (`longitude` - '-70.7014') * -1 END) AS latlondiff
    FROM zip_codes
    ORDER BY latlondiff ASC
    LIMIT 0,1

- - SEE THIS CODE TO FIND CLOSEST ZIP CODE GIVEN LAT/LONG: [HowTo](http://www.joetech.com/how-to-get-a-zip-code-from-latitude-and-longitude-on-a-mobile-phone/)
- More GeoDatabases: [MaxMind](http://dev.maxmind.com/geoip/geoip2/geolite2/) Free download

<!-- -->

    load data local infile 'c:/tmp/hd2014.csv' into table institutions fields terminated by ','
      enclosed by '"' lines terminated by '\n' IGNORE 1 LINES;

## Good Demo Tutorial Sites

- [W3Schools](https://www.w3schools.com/graphics/google_maps_intro.asp)
- [Google Maps API Main Page](https://developers.google.com/maps/)
- [Google Maps Directions API](https://developers.google.com/maps/documentation/directions/)
- [Google Map API Picker](https://developers.google.com/maps/documentation/api-picker) which API to use
- [Google Directions](https://developers.google.com/maps/documentation/javascript/directions#DirectionsRequests) Simpler version of directions. Point A to Point B. but still pretty powerful
- [Google WebService Maps Directions API](https://developers.google.com/maps/documentation/directions/) This handles the routes with up to 23 waypoints. Pricing: First 2500 requests free. \$5 for next 10,000 requests (per day)
- Web vs WebServices
  - Web API allows basics: Show map, Show Route between 2 addresses
  - WebServices seems more powerful (eg: do a route with up to 23 waypoints)
- This looks like it has potential\... maybe: [Example](https://www.codeofaninja.com/2014/06/google-maps-geocoding-example-php.html)
- Check this one out.. Calls PHP\... gets results renders on map\....[Cornell](http://people.cornellcollege.edu/tdelaubenfels/webdemo/web2/GoogleAPI/Tutorial.html) This just uses jquery and parses the json and pulls out directions. No map
- Marker Labels: [Example](http://google-maps-utility-library-v3.googlecode.com/svn/tags/markerwithlabel/1.0.1/docs/examples.html)
- Web Service - Google Maps Direction - DOCUMENTATION! [Full Documentation](https://developers.google.com/maps/documentation/directions/intro#DirectionsResponseElements)
- Getting Google Maps without a Key. This appears to be calling the web service: [Link](http://stackoverflow.com/questions/18130568/how-to-use-google-maps-without-a-key-from-static-to-dynamic-with-url)
- [Multiple Routes on one map - Nice Code](http://clokey2k.com/demos/multiple-routes-on-google-maps/)

## My Code Tests

- Cornell.html is calling the web service and parsing the response. BUT it's not rendering a map.
- collegetrip.html is using javascript api. It renders the map, has waypoints. BUT it's subject to the javascript limitations (8 wapypoints max)
- index.html - shows map, creates route, BUT it's using the javascript API
- test2.php - calls web service and dumps the results
- plw2.html - WORKING call to WEBSERVICES and RENDERING ROUTE ON THE MAP!!!
- collegetrip2.html - Based on plw2.html but cleaned up code

## Utilities

- [polylineutility](https://developers.google.com/maps/documentation/utilities/polylineutility)

## Amazing

- Great explanation: [Taxi Tech](http://chriswhong.com/data-visualization/taxitechblog1/)
- [Converting Polyline](http://zevross.com/blog/2014/09/23/convert-google-directions-to-geojson-points-or-polylines/)
- [This may be the ONE](http://stackoverflow.com/questions/16180104/get-a-polyline-from-google-maps-directions-v3)
- READ THIS ONE ON CONVERTING WEBSERVICE RESPONSE into something that can be rendered: [READ IT](http://gis.stackexchange.com/questions/15197/google-maps-v3-in-javascript-api-render-route-obtained-with-web-api)
- Geolocation WebServices. Search for Anything! [GeoNames WebServices](http://www.geonames.org/export/ws-overview.html)

## Roll Your Own

- [Mapping PolyLines](http://stackoverflow.com/questions/16505731/display-a-route-without-directionsrenderer-in-google-map-v3) This parses the responses and lays down the route using the polylines

## API Key

- View it [HERE](https://console.developers.google.com/apis/credentials?project=evocative-tube-138213&authuser=0)

## Alternatives

- NY Taxi Guy (Chris Whong) used this for his NY stuff [Pelias](http://pelias.io/install.html)
- MapZen shut down their services and recommended these alternatives
  - [<https://www.graphhopper.com/>](https://www.graphhopper.com/)
  - [<https://www.mapbox.com>](https://www.mapbox.com/about/)
  - [Project OSRM](http://project-osrm.org/)
