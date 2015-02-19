Welcome to the dataTables.OData wiki!

# Initialisation

1. Add the keyword 'O' in dataTables dom settings
2. Add OData settings to dataTbales initialisation settings
3. Add columns settings 

## Automatic initialization

```javascript
// Settings
var dt_settings = 
{
	dom: "lCtipO",
	columns: [
		{ data: "Name", searchMethod: "contains" },
		{ data: "Age", type: "number" },
		{ data: "Dogs", type: "number" },
	],
	odata: {
		url: "/odata/service",
	},
	processing: true,
	serverSide: true,
	stateSave: true,
};

// DT initialisation
var dt = $("#table").DataTables(dt_settings);

// Get DataTablesOData instance
var dt_odata = dt.odata();

```

## Manual initialization

```javascript
// Settings
var dt_settings = 
{
	dom: "lCtipO",
	columns: [
		{ data: "Name", searchMethod: "contains" },
		{ data: "Age", type: "number" },
		{ data: "Dogs", type: "number" },
	],
	...
};

// DT initialisation
var dt = $("#table").DataTables(dt_settings);

var od_settings = 
{
	url: "/odata/service",
},

// OData initialisation
$.fn.DataTable.OData(dt, od_settings);

```
# Options

## General Options 

```javascript

var od_settings =
{
        /**
        * Base url for ajax query
        */
        url: string;

        /**
        * Use odata $order in ajax get
        */
        queryOrder?: boolean;

        /**
        * Use odata $select in ajax get
        */
        querySelect?: boolean;

        /**
        * OData operator map
        */
        mapOperators?: string[];

        /**
        * Enable column search,
        */
        searchColumns?: boolean;

        /**
        * Where to insert the search inputs: thead / tfoot
        */
        searchColumnsPlace?: string;

        /**
        * Callback function, is triggerd on successfull ajax
        */
        callback(odata: DataTableOData.Init): void;
}

```

## Column Options 

This plugin also expands the dataTables column initialization options. Important and new setting:

```javascript

// Column settings
{
        /**
        * Column name
        */
        name?: string;
        
        /**
        * Column data name
        */
        data?: string;
        
        /**
        * Column data type. ext: number
        */
        type?: string;
        
        /**
        * NEW OData search method. Test ones: contains / endswith / startswith 
        */
        searchMethod?: string;
}

var col_settings = 
[
    { data: "Name", searchMethod: "contains" },
    { data: "Age", type: "number" },
    { data: "Dogs", type: "number" },
];

```

