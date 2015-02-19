Welcome to the dataTables.OData wiki!

# Initialisation

1. Add the keyword 'O' in dataTables dom settings
2. Add OData settings to dataTbales initialisation settings
3. Add columns settings 

## Automatic initialisation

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

# Options

## Basic Settings

