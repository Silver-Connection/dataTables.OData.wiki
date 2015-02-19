# Settings

DataTabled OData plugin options. You can load a object with the default settings

```javascript
// Default settings
var default  = new DataTableOData.Settings();
var default  = new DataTableOData.Settings('url');
```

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
Exsample:
```javascript
// Colum names 
{ data: "Name" },
or
{ name: "Name" },

// samples
{ data: "Name", type: "number", searchMethod: "contains" },
{ data: "Age", type: "number" },
{ data: "Dogs", type: "number" },

```

### Search Mathod

| Setting       | Type          | Default| Options|
| ------------- |:-------------:| ------:| ------:|
| searchMethod  | string        | empty  | contains / endswith / startswith |

If this is set the input value is placed inside this function. So no other operators are allowed in the search string.

### Name / Data

You can use the name and / or data option in the column settings. The difference is that dataTables uses internaly a array for the columns if the data paramter is missing.
This means that the result from a OData request must exact match the order and the count of the columns in the table. This only wokrs if the OData $select method is supported. Best is you set both, then you can alway choose this via a flag.

If the OData method $select is not supported then you have to use the data paramter, as the resault set may not match the column order and count of your table.

| Setting       | Type          | Default| Info |
| ------------- |:-------------:| ------:| ------:|
| name          | string        | empty  | If only name is passed than it has to match the OData property name |
| data          | string        | empty  | OData property name |

This settings are build in DataTables options

### Type

| Setting       | Type          | Default|
| ------------- |:-------------:| ------:|
| type          | string        | empty  |

Type of the column data. If this is not a numeric/number type than on a column search the value will be escaped