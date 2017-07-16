JSONModelKit supports mapping basic data types including `String`, `Int`, `Double`, `Float` and `Bool`. Let's look at a simple example for mapping basic datatypes for a `Dictionary<String, AnyObject>` response for a basic business case

**Response Dictionary**

```
{
    "business_uuid"  	: 9223123456754775807,
    "business_name"  	: 'NYC Restaurant',
    "business_rating" 	: 5,
    "business_longitude": 40.7053319,
    "business_latitude" : -74.0129945,
    "business_open"    	: 1
}
```

After receiving the data dictionary, the next step is to model the response into a class and map it accordingly. Unlike other mapping frameworks, where the developer needs to model the object first prior to mapping the response, JSONModelKit takes care of generating the model by creating a plist mapping for a given model object. Let's go ahead and create a mapping for our `Business` model object, and add it to the mapping folder configured during installation.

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
<img align="center"  src="https://github.com/AntonTheDev/JSONModelKit/blob/dev/documentation/readme_assets/basic data_types_business.png?raw=true?raw=true?raw=true" />
      </td >
   </tr>
 
<table> 

For each property that JSONModelKit will generate in the final model object, define a dictionary within the mapping file to represent each property. At minimum, you must define at least a **key** and a **type** entry. The **key** maps to the value of the response dictionary, and **type** defines the Swift datatype for that property. .  

```
{
    "uuid" : {
        "key" : "business_uuid",
        "type" : "Double",
        "nonoptional" : "true"
    },
    "name" : {
        "key" : "business_name",
        "type" : "String"
    },
    "rating" : {
        "key" : "business_rating",
        "subtype" : "Double"
    },
    "longitude" : {
        "key" : "business_longitude",
        "type" : "Float"
    },
    "latitude" : {
        "key" : "business_latitude",
        "type" : "Float"
    },
    "open" : {
        "key" : "open",
        "type" : "Bool"
    }
}

```
Now that the Model Mapping is defined and within our configured mapping folder, perform a build **(⌘-B)**. Next, navigate to the configured model output folder, and add the generated files to the project. NOTE: This only has to be done once, unless the name of the Model object changes. As a developer, one should not have to add the created files again, and they should change accordingly when the build script is run.

From this example we'll find there has been created an internal `_Business.swift` file, an external `Business.swift` class that extends from the latter, and a `JMInstantiator.swift`. Lets take a take a high-level look at the output.


**_Business.swift**
<br/>

```
import Foundation
import JSONModelKit

class _Business {

	var rating : Int?
	var uuid : Double?
	var longitude : Float?
	var latitude : Float?
	var open : Bool?
	var name : String?

 	required init() {...}

 	convenience init?(_ dictionary: Dictionary<String, AnyObject>) {...}
}
```

The internal file is where all the magic happens. At a high level, it provides a required initializer, and a [Fail-able Initializer](https://developer.apple.com/swift/blog/?id=17) which takes in a `Dictionary<String, AnyObject>` to be parsed. 

Observe the use of a **nonoptional** property being set to true in the mapping. Once the script has updated the internal file, the uuid property will be a non-optional property, and been added to the required initializer as an input parameter. In the case that the response dictionary does not contain a value for the uuid, the fail-able initializer will return nil.

**Business.swift**
<br/>

```
import Foundation

class Business : _Business {
	// Add Custom Logic Here
}
```

The external file is for custom logic, and is only generated once, and will go unchanged if there is an update to the mapping. As a developer, one can add properties, methods, and implement any protocol as needed. The internal class is only there to hold reference to the values from the response dictionary is is being passed.