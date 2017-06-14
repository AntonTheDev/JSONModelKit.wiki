If a property is non-optional, such as the **uuid** property for the Business model object, a **nonoptional** can be added to the property definition in the model mapping. Let's take a quick peak at the `Business.plist`.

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
<img align="center"  src="https://github.com/AntonTheDev/JSONModelKit/blob/dev/documentation/readme_assets/non_optional_business.png?raw=true?raw=true?raw=true" />
      </td >
   </tr>
 
<table>

Once the model mapping has been updated, perform a build **(⌘-B)**, and the changes should be reflected accordingly in the internal `_Business.swift` class.

**Business.swift**
<br/>

```
import Foundation
import JSONModelKit

class _Business {

	var rating : Int?
	var longitude : Float?
	var latitude : Float?
	var open : Bool?
	var name : String?

	var uuid : Double

 	required init(_uuid : Double) {...}

 	convenience init?(_ dictionary: Dictionary<String, AnyObject>) {...}
}
```

Once the script has updated the internal file, the uuid property should be a non-optional property, and been added to the required initializer as an input parameter. In the case that the response dictionary does not contain a value for the uuid, the fail-able initializer will return nil.