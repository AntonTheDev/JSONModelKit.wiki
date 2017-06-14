JSONModelKit supports nested mapping for added flexibility. When mapping against a Dictionary, **dot** notation can be used to reference values in the response. Observe the following response.

**Response Dictionary**

```
{
    "business_uuid"	: 9223123456754776000,
    "business_name"	: "NYC Restaurant",
    "business_ratings"	: [ 5, 4, 5, 4 ],
    "business_location" : {
        "longitude" : 40.7053319,
        "latitude"  : -74.0129945
    },
    "business_open"	: 1
}
```

Although the location in the dictionary is formatted to be handled as custom Location object, assume the need to directly assign the longitude and latitude, as properties of a Business object.

<table>
   <tr>
        <td width=40% ><b>JSON</b>: /Model/Mappings/Business.json</td>
        <td width=40%><b>PLIST</b>: /Mappings/Business.plist</td>
   </tr>
   <tr>
        <td width=40% align="center">
<img align="center"  src="https://github.com/AntonTheDev/JSONModelKit/blob/dev/documentation/readme_assets/image_name.png?raw=true?raw=true" width="300" height="240" />
        </td>
        <td width=40% align="center" style="background-color: #000000">
<img align="center"  src="https://github.com/AntonTheDev/JSONModelKit/blob/dev/documentation/readme_assets/nested_mapping_example.png?raw=true?raw=true?raw=true" />
      </td >
   </tr>
<table> 

Using the **dot** notation per the example above one can map values as needed with ease.
