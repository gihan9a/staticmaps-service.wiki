![Logo](./images/logo-96.png)

StaticMap Service enables you to create you own static map image generation service using openstreetmap.org maps.

This API provides an alternative API service to the "Google Maps Static API". The URL parameters behave close to the Google Maps Static API.

## Parameters
Parameters provide as HTTP `GET` query parameters to the web service API.  

`<your base url>?parameters`

### Location Parameters

- `center` (required if markers or path not present) defines the center of the map. This parameter takes a location as either a comma-separated {latitude,longitude} pair (e.g. "40.714728,-73.998672") identifying a unique location on the face of the earth.
- `zoom` (required if markers or path not present) defines the zoom level of the map, which determines the magnification level of the map. This parameter takes a numerical value corresponding to the zoom level of the region desired.  
The following list shows the approximate level of detail you can expect to see at each zoom level:  
`1`: World  
`5`: Landmass/continent  
`10`: City  
`15`: Streets  
`20`: Buildings

### Map Parameters

- `size` (required) defines the rectangular dimensions of the map image. This parameter takes a string of the form `{width}x{height}`. Eg, 500x400 defines a map 500 pixels wide by 400 pixels high image output.
- `format` (optional) defines the format of the resulting image. There are several possible formats including JPEG, PNG, and WEBP types. Which format you use depends on how you intend to present the image. WEBP typically provides greater compression, while PNG provides greater detail. For more information, see Image Formats.

### Feature Parameters
- `markers` (optional) define one or more markers to attach to the image at specified locations. This parameter takes a single marker definition with parameters separated by the pipe character (`|`). Note that if you supply markers for a map, you do not need to specify the (normally required) center and zoom parameters.
- `path` (optional) defines a single path of two or more connected points to overlay on the image at specified locations. This parameter takes a string of point definitions separated by the pipe character (`|`). Note that if you supply a path for a map, you do not need to specify the (normally required) center and zoom parameters.

### URL Size Restriction
@TODO

### Errors
If validation fails for a particular API, it sends `application/json` response with error details.

Eg.

```json
{
    "data": "error",
    "error": "Invalid zoom value. zoom value should be a integer eg. 10"
}
```

## Specifying Locations
The API must be able to precisely identify locations on the map, both to focus the map at the correct location (using the `center` parameter) and/or to place any optional placemarks (using the `markers` parameter) at locations on the map. The API uses numbers (latitude and longitude values) to specify these locations. These values identify a geocoded location.

Several parameters (such as the `markers` and `path` parameters) take multiple locations. In those cases, the locations are separated by the pipe (`|`) character.

## Map With Center Location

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

## Map With Markers

The `markers` parameter defines a set of one or more markers (map pins) at a set of locations.

The `markers` parameter takes set of value assignments (marker descriptors) of the following format:

`markers=markerStyles|markerLocation1| markerLocation2|...` etc.

The set of markerStyles is declared at the beginning of the markers declaration and consists of zero or more style descriptors separated by the pipe character (`|`), followed by a set of one or more locations also separated by the pipe character (`|`).

Because both style information and location information is delimited via the pipe character, style information must appear first in any marker descriptor.

### Examples

#### Single Marker
`?markers=40.714728,-73.998672&size=200x200`  

![Simple marker](./images/markers-200.jpeg)

#### Multiple Markers

`?markers=40.714728,-73.998672|63.259591,-144.667969&size=200x200`  
`?markers=40.714728,-73.998672|40.714728,-73.798672&size=200x200`  

![Multiple markers](./images/multiple-markers-200.jpeg)
![Multiple markers](./images/multiple-markers-200-1.jpeg)

## Map With Path

The `path` parameter defines a set of one or more locations connected by a path to overlay on the map image. The path parameter takes set of value assignments (path descriptors) of the following format:  

`path=pathStyles|pathLocation1|pathLocation2|...`

Note that both path points are separated from each other using the pipe character (`|`). Because both style information and point information is delimited via the pipe character, style information must appear first in any path descriptor.

### Path Styles

The set of path style descriptors is a series of value assignments separated by the pipe (`|`) character. This style descriptor defines the visual attributes to use when displaying the path. These style descriptors contain the following key/value assignments:

- `weight`: (optional) specifies the thickness of the path in pixels. If no weight parameter is set, the path will appear in its default thickness (5 pixels).
- `color`: (optional) specifies a color 32-bit hexadecimal value (example: `color=FFFFCCFF`), or from the set {`black`, `brown`, `green`, `purple`, `yellow`, `blue`, `gray`, `orange`, `red`, `white`}.  
When a 32-bit hex value is specified, the last two characters specify the 8-bit alpha transparency value. This value varies between `00` (completely transparent) and `FF` (completely opaque). Note that transparencies are supported in paths, though they are not supported for markers.

In order to draw a path, the path parameter must also be passed two or more points. The API will then connect the path along those points, in the specified order. Each pathPoint is denoted in the pathDescriptor separated by the `|` (pipe) character.

### Examples

#### Simple path
`?path=40.714728,-73.998672|40.714728,-73.598672&size=200x200`  

![Path](./images/path-200-1.jpeg)

#### Path with multiple locations and styles
`?path=weight:7|color:green|40.748689,-73.985133|40.749771,-73.987734|40.752928,-73.985472|40.754116,-73.988323|40.757951,-73.985572&size=200x200`  

![Path with styles](./images/path-styles-multiple-200.jpeg)

#### Path with markers
`?path=weight:5|color:black|40.711148,-74.003352|40.700720,-73.990098&markers=color:black|40.711148,-74.003352|40.700720,-73.990098&size=200x200`  

![Path with markers](./images/path-with-markers-200.jpeg)

## Map With Polygon

Adds a polygon to the map. Polygon is the same as a `path` but first and last coordinate are equal. See [Map With Path](#map-with-path) for detailed description.  
Note to draw a polygon, 3 or more locations must be specified.

`path=pathStyles|pathLocation1|pathLocation2|...|pathLocation1`

### Polygon Styles

In addition to the [Path Styles](#path-styles) following extra styles available for polygon.

- `fillcolor`: (optional) indicates both that the path marks off a polygonal area and specifies the fill color to use as an overlay within that area. You can skip adding the last location the same as the first location by providing `fillcolor` style configuration to the `path`. It will automatically connect the first and last locations.  
Note, however, that any stroke on the exterior of the filled area will not be closed unless you specifically provide the same beginning and end location.  
`fillcolor` accepts same values as `color` parameter. `fillcolor` specifies a color 32-bit hexadecimal value (example: `color=FFFFCCFF`), or from the set {`black`, `brown`, `green`, `purple`, `yellow`, `blue`, `gray`, `orange`, `red`, `white`}.  
When a 32-bit hex value is specified, the last two characters specify the 8-bit alpha transparency value. This value varies between `00` (completely transparent) and `FF` (completely opaque).

### Examples

#### Simple polygon

`?path=40.757956,-73.985536|40.748462,-73.985645|40.751604,-73.975606|40.757956,-73.985536&size=200x200`  

![Polygon default](./images/polygon-default-200.jpeg)  

#### With Custom Styles
`?path=weight:3|color:red|fillcolor:ffffff88|40.757956,-73.985536|40.748462,-73.985645|40.751604,-73.975606|40.757956,-73.985536&size=200x200`  

![Polygon](./images/polygon-200.jpeg)

#### Polygon without adding start location as end location

`?path=fillcolor:ffffff88|40.757956,-73.985536|40.748462,-73.985645|40.751604,-73.975606&size=200x200`  

![Polygon open](./images/polygon-open-200.jpeg)

#### With Markers
`?path=fillcolor:ffffff88|40.757956,-73.985536|40.748462,-73.985645|40.751604,-73.975606|40.757956,-73.985536&markers=color:black|40.757956,-73.985536|40.748462,-73.985645|40.751604,-73.975606&size=200x200`  

![Polygon with markers](./images/polygon-with-markers-200.jpeg)  


## Map With Text

The `text` parameter defines a text overlay on the map image. The `text` parameter takes set of value assignments (text descriptors) of the following format:  

`text=textStyles|textLocation`

Note that both path points are separated from each other using the pipe character (`|`). Because both style information and point information is delimited via the pipe character, style information must appear first in any path descriptor.

### Text Styles

The set of text style descriptors is a series of value assignments separated by the pipe (`|`) character. This style descriptor defines the visual attributes to use when displaying the text. These style descriptors contain the following key/value assignments

- `value`: (required) The text you want to deploy on the map. Only alpha numeric chracters are supported for `text` parameter
- `color`: (optional) specifies a color 32-bit hexadecimal value (example: `color=FFFFCCFF`), or from the set {`black`, `brown`, `green`, `purple`, `yellow`, `blue`, `gray`, `orange`, `red`, `white`}.  
- `weight`: (optional) specifies the thickness of the text in pixels. If no weight parameter is set, the text will appear in its default thickness (1 pixel).
- `fillcolor`: (optional) indicates the fill color of the text
- `font`: (optional) Font family you want use for the text. Only supports following font families. `Arial`, `Times New Roman`, `Courier New`.
- `size`: (optional) Font size. Default to 12.
- `anchor`: (optional) Anchor of the text where location should glue to. `start`, `middle`, `end` are the supported values

### Examples

#### Simple map

`?text=content:Hello%20World|40.714728,-73.998672&size=200x200`  

![Simple text](./images/text-simple-200.jpeg)

#### Text with styles

`?text=content:Hello%20World|color:red|weight:2|font:Times%20New%20Roman|fontsize:30|fillcolor:yellow|40.714728,-73.998672&size=200x200`  

![Text with styles](./images/text-with-styles-200.jpeg)

#### Text with marker

`?text=content:Hello%20World|color:red|weight:2|font:Times%20New%20Roman|fontsize:15|anchor:start|40.714728,-73.998672&markers=color:red|40.714828,-73.998672&size=200x200`

![Text and marker](./images/text-and-marker-200.jpeg)