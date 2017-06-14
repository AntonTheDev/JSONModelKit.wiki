When there is need to fallback to a default value for optional or non-optional properties, define a default value by appending **default** to the property definition in the model mapping. In the example below, if the response dictionary does not have a value for the **open** property while mapping, it will default to false.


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
<img align="center"  src="https://github.com/AntonTheDev/JSONModelKit/blob/dev/documentation/readme_assets/default_value_example.png?raw=true?raw=true?raw=true" />
      </td >
   </tr>
<table>