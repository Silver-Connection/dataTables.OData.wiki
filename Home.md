# Settings

DataTabled OData plugin options

## General

General options

### Url

| Setting       | Type          | Default| Requiered | Sample |
| ------------- |:-------------:| ------:| ---------:| ------:|
| url           | string        | emtpy  | **true**  | '/odata/NorthwindModel' |

This is used as base url for every ajax request. This option is requiered

### Order

| Setting       | Type          | Default|
| ------------- |:-------------:| ------:|
| queryOrder    | boolean       | true   |

Whether the odata $order parameter is supported or not

### Select

| Setting       | Type          | Default|
| ------------- |:-------------:| ------:|
| querySelect   | boolean       | true   |

Whether the odata $select parameter is supported or not. Turn on for less overhead.

### OData Operators

| Setting       | Type          | Default|
| ------------- |:-------------:| ------:|
| mapOperators  | string[]      | ODataComparisonOperatorsMap   |

You can set custom compare operator if you like. The array must match the postions of the original map. This use mainly used for column search. 
The default search input would be: "> 16" instead of 'gt 16'

```javascript
// Included maps
var ODataComparisonOperators    = ["eq", "ne", "gt", "ge", "lt", "le", "has"];
var ODataComparisonOperatorsMap = ["==", "!=", ">",  ">=",  "<", "<=", "has"];

```
### Column Search 

| Setting       | Type          | Default| Options|
| ------------- |:-------------:| ------:| ------:|
| searchColumns | boolean       | true   ||
| searchColumnsPlace | string   | `thead`| `thead` / `tfoot`|

Whether column search is enabled or not. If is enabled a input for every column is created.
You can control the place of the input row with the searchColumnsPlace paramter.

## Column

This option are set for every column. 



