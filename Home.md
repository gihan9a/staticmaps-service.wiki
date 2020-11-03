# StaticMap Service
![Logo](./images/logo-96.png)

StaticMap Service enables you to create you own static map image generation service using openstreetmap.org maps.

This API provides an alternative API service to the "Google Maps Static API". Hence, the parameters behave close to the Google Maps Static API

## Parameters
Parameters are provided as HTTP `GET` query parameters.  

`<your base url>?parameters`

### Location Parameters

- `center` (required if markers or path not present) defines the center of the map. This parameter takes a location as either a comma-separated {latitude,longitude} pair (e.g. "40.714728,-73.998672") identifying a unique location on the face of the earth.
- `zoom` (required if markers or path not present) defines the zoom level of the map, which determines the magnification level of the map. This parameter takes a numerical value corresponding to the zoom level of the region desired.

### Map Parameters

- `size` (required) defines the rectangular dimensions of the map image. This parameter takes a string of the form {width}x{height}. Eg, 500x400 defines a map 500 pixels wide by 400 pixels high.
- `format` (optional) defines the format of the resulting image. There are several possible formats including JPEG, PNG, and WEBP types. Which format you use depends on how you intend to present the image. WEBP typically provides greater compression, while PNG provides greater detail. For more information, see Image Formats.

### Feature Parameters
- `markers` (optional) define one or more markers to attach to the image at specified locations. This parameter takes a single marker definition with parameters separated by the pipe character (`|`). Note that if you supply markers for a map, you do not need to specify the (normally required) center and zoom parameters.
- `path` (optional) defines a single path of two or more connected points to overlay on the image at specified locations. This parameter takes a string of point definitions separated by the pipe character (`|`). Note that if you supply a path for a map, you do not need to specify the (normally required) center and zoom parameters.

### URL Size Restriction
@TODO

## Specifying Locations
The API must be able to precisely identify locations on the map, both to focus the map at the correct location (using the `center` parameter) and/or to place any optional placemarks (using the `markers` parameter) at locations on the map. The API uses numbers (latitude and longitude values) to specify these locations. These values identify a geocoded location.

Several parameters (such as the `markers` and `path` parameters) take multiple locations. In those cases, the locations are separated by the pipe (|) character.

## Map with center location

Maps of same center location with different zoom sizes(11, 12).  
`?center=40.714728,-73.998672&zoom=11&size=400x300`  
`?center=40.714728,-73.998672&zoom=12&size=400x300`

![Simple center zoom 11](./images/simple-center-zoom-11.jpeg)
![Simple center zoom 12](./images/simple-center-zoom-12.jpeg)

Maps of same center location with different image sizes(200x100, 100x100).  
`?center=40.714728,-73.998672&zoom=11size=200x100`  
`?center=40.714728,-73.998672&zoom=11&size=100x100`  

![Simple center 200](./images/simple-center-size-200.jpeg)
![Simple center 100](./images/simple-center-size-100.jpeg)

Maps of same center location with different image formats.   
`?center=40.714728,-73.998672&zoom=11&size=200x100&format=jpg`  
`?center=40.714728,-73.998672&zoom=11&size=200x100&format=png`  

![Simple center jpeg](./images/simple-center-size-200.jpeg)
![Simple center png](./images/simple-center-size-200.png)

## Map with markers

### Single marker
`?markers=40.714728,-73.998672&size=200x200`  

![Simple marker](./images/markers-200.jpeg)

### Multiple markers

`?markers=40.714728,-73.998672|63.259591,-144.667969&size=200x200`  
`?markers=40.714728,-73.998672|40.714728,-73.798672&size=200x200`  

![Multiple markers](./images/multiple-markers-200.jpeg)
![Multiple markers](./images/multiple-markers-200-1.jpeg)
