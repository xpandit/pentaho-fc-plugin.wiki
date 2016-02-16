# Summary #
The Fusion Chart Plugin provides CDF components that can be used like any other CDF component. There are 2 type of components:

* XDashFusionChartsComponent - The first component that was created which uses the synchronous version of CDF and has more built in functionality such as the fusioncharts.properties settiings and works mostly server side.
* XPFusionChartComponent - The component created afterwards that uses CDF asynchronous version and has less built functionality but works on the client side and enables taking full advantage of FusionCharts features.

# XDashFusionChartsComponent

## How to use ##
To use this component you have to create a CDF component with the following type: "XDashFusionChartComponent".

When defining a chart in the context of a dashboard you can define the chart parameters in a .xFusion file (local properties) or define them in the metalayer (instance properties). These two ways of defining the chart parameters can be associated to the FusionChart components by setting the _path_ property with the .xFusion file path and by setting the _chartDefinition_ property with the metalayer, respectively. You can see a chart definition below and find some examples in the path _bi-developers/fusion-samples/Dashboards_, or _public/plugin-samples/fusion-samples/Dashboards_ (Pentaho 5.0+).
The global properties file stored on the plugin's root folder is still loaded at the beginning as in a standalone chart.

### Example ###
```
var msColumnChart = {
    name: "columnChart",
    solution: "bi-developers",
    path: "fusion-charts/Fusion Charts Free",
    action: "MSColumnChart3D.xfusion",
    executeAtStart: true,
    htmlObject: "msColumnChart",
    chartDefinition: MetaLayerCharts.msColumnChartDef,
    type: "XDashFusionChartComponent",
    postExecution: function(){
    }
}

var MetaLayerFusionCharts={
    msColumnChartDef: {
        width: "400",
        height: "150",
        chartType: "MSColumn3D",
        cdaDataAccessId:"2"
    }
}
```

# XPFusionChartComponent

## How to use ##

To use the Async Component you have to create a CDF component with the type: "XPFusionChartComponent". You need to bear in mind that the list of supported charts is separate so please check the page [SupportedCharts](https://github.com/xpandit/pentaho-fc-plugin/wiki/SupportedCharts) on the correct section.

In terms of parameters this component no longer supports the .xfusion files but instead allows you to leverage all FusionCharts functionality including themes. For more information on how to use the configuration check the correct section on [SupportedParameters](https://github.com/xpandit/pentaho-fc-plugin/wiki/SupportedParameters)

### Example ###
```javascript
var DragNode = {
        name            : "DragNode",
        htmlObject      : "DragNode",
        chartDefinition : MetaLayerCharts_xt.DragNode,
        executeAtStart  : true,
        type            : "XPhFusionChartComponent",
    }
...

var MetaLayerFusionCharts={
  DragNode: {
  	height       : "600",
  	width        : "900",
  	chartType    : "DragNode",
  	path         : "/public/plugin-samples/fusion-charts/Fusion Charts/DragNodeChart.cda",
  	dataAccessId : "1",
  	connectorsDataAccessId: "2",
  	chartProperties: {
  		palette: "2",
  		xaxisminvalue: "0",
  		xaxismaxvalue: "100",
  		yaxisminvalue: "0",
  		yaxismaxvalue: "100",
  		is3d: "0",
  		showformbtn: "0",
  		viewmode: "0",
  	},
  	dataSetProperties : {...},
  	connectorsProperties: {...},
      ...
    }
}
```

## Add properties to your data ##
This can be done in two ways. 

**1. Through the CDA query**
you can get all the properties you want from your CDA query. The only thing you need to do is give the column the name of the property (whether by using labels or giving the column the name of the property) and it will mapped as a property and added to your data.

### Examples ###
| **label**  | **value**  |
|:----------:|:---------:|
| 2013 | 2521051 |
| 2014 | 3524782 |
| 2015 | 3045214 |
| .. | .. |


| **x**  | **y**  | **id**  | **shape** | **radius** |**imageurl**|
|:----------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| 5 | 20 | "pc1" | "circle" | 40 | null |
| 10 | 20 | "pc2" | "circle" | 20 | null |
| 5 | 40 | "pc3" | null | null | "/explore/Resources/desktop.png" |
| .. | .. | .. | .. | .. | 

**2. Through the Call back functions.**
Simple define the function and you are able to add properties to a specific chunk of data or to all of them.
```javascript
dataSetCallback: function(data) {
				if(data.id == "null" || data.id == "null2" || data.id == "null3"){
					data.width= "50";
					data.height = "40";
					data.alpha = "0";
					data.allowdrag = "0";
				}else{
					if(data.id == "pc1"){
						data.width = "110";
						data.height = "90";
						data.imagenode = "1";
						data.imageurl = "http://www.fusioncharts.com/explore/Resources/desktop.png";
						data.tooltext = "Name: PC1 <br> IP: 202.11.32.123 <br> Owner: Harry Mac";
						// apply a Javascript link to node with the data as a argument
						data.link = "JavaScript:nodelink("+JSON.stringify(data)+")";
						data.color="FE3233";
						data.alpha = "0"
						data.labelalign = "top";
						data.imagealign = "middle";
						data.imagewidth = "107";
						data.imageheight = "67";
						data.allowdrag = "1"
					}else{
						// apply a webpage link to a node
						if(data.name == "Internet"){data.link = "n-http://www.fusioncharts.com/charts/drag-node-charts/";}
						data.shape= "circle";
						data.radius = "40";
					}
				}
			}
```

## How are the properties in the CDA changed to your chart ##

For most of the charts the properties that you give us through CDA are mapped directly to the properties.

#### Example ####

If you give us the following columns for the dataset:

| **label**  | **value**  |
|:----------:|:---------:|
| 2013 | 2521051 |
| 2014 | 3524782 |
| 2015 | 3045214 |
| .. | .. |

It will be converted as a JSON Object and used in the Dataset:

```javascript
...
dataset : {
  ...
  data:[
    {
      label: "2013",
      value: "2521051"
    },
    {
      label: "2014",
      value: "3524782"
    },
    {
      label: "2015",
      value: "3045214"
    }
  ]
}
...
```

### Charts with series ###

For charts with series we needed to separate the parameters for the series and the parameters for the data. So in the CDA you specify all the parameters for the data plus the seriesname column.

#### Example ####

If you give us the following columns for the dataset:

| **seriesname**  | **x**  | **y**  | **z**  |
|:----------:|:---------:|:---------:|:---------:|
| Adidas | 60 | 18500| 26 |
| Fila | 65 | 10500 | 8 |
| Lotto | 43 | 8750 | 5 |
| .. | .. | .. | .. |

It will be converted as a JSON Object and used in the Dataset:

```javascript
...
dataset :[
  {
    seriesname: "Adidas",
    data:[
      {
        x: "60",
        y: "18500",
        z: "26"
      }
    ]
  },
  {
    seriesname: "Fila",
    data:[
      {
        x: "65",
        y: "10500",
        z: "8"
      }
    ]
  },
  {
    seriesname: "Lotto",
    data:[
      {
        x: "43",
        y: "8750",
        z: "5"
      }
    ]
  },
  ...
]
...
```

But this does not apply to all charts.
**Why?**
This charts are in most cases used to compare one measure in one dimension (seriesname).
Other charts are better to compare different measures so we defined a different procedure for those charts data. In those charts the columns names will be the chart seriesname and the values will be the values for those series.

#### Example ####

If you give us the following columns for the dataset:

| **Revenues**  | **Profits**  | **Profit %**  |
|:----------:|:---------:|:---------:|
| 15000 | 1000 | 6.66 |
| 16000 | 4000 | 25 |
| 16000 | 1000 | 6.25 |
| 19000 | 4000 | 21.06 |
| .. | .. | .. |

It will be converted as a JSON Object and used in the Dataset:

```javascript
dataset :[
  {
    seriesname: "Revenues",
    data:[
      {
        value: "15000"
      },
      {
        value: "16000"
      },
      {
        value: "16000"
      },
      ...
    ]
  },
  {
    seriesname: "Profits",
    data:[
      {
        value: "1000"
      },
      {
        value: "4000"
      },
      {
        value: "1000"
      },
      ...
    ]
  },
  {
    seriesname: "Profit %",
    data:[
      [
        {
          value: "6.66"
        },
        {
          value: "25"
        },
        {
          value: "6.25"
        },
        ...
      ]
    ]
  },
  ...
]

```

The charts where this rule is applied are:
* [Multi-series 2D Single Y Combination Chart (Column + Line + Area)](http://www.fusioncharts.com/dev/chart-attributes.html?chart=mscombi2d)
* [Multi-series 3D Single Y Combination Chart (Column + Line + Area)](http://www.fusioncharts.com/dev/chart-attributes.html?chart=mscombi3d)
* [Multi-series Column 3D + Line - Single Y Axis](http://www.fusioncharts.com/dev/chart-attributes.html?chart=mscolumnline3d)
* [Stacked Column2D + Line single Y Axis](http://www.fusioncharts.com/dev/chart-attributes.html?chart=stackedcolumn2dline)
* [Stacked Column3D + Line single Y Axis](http://www.fusioncharts.com/dev/chart-attributes.html?chart=stackedcolumn3dline)
* [Multi-series 2D Dual Y Combination Chart (Column + Line + Area)](http://www.fusioncharts.com/dev/chart-attributes.html?chart=mscombidy2d)
* [Multi-series Column 3D + Line - Dual Y Axis](http://www.fusioncharts.com/dev/chart-attributes.html?chart=mscolumn3dlinedy)
* [Stacked Column 3D + Line Dual Y Axis](http://www.fusioncharts.com/dev/chart-attributes.html?chart=stackedcolumn3dlinedy)
* [Scroll Combination 2D (Single Y)](http://www.fusioncharts.com/dev/chart-attributes.html?chart=scrollcombi2d)
* [Scroll Combination 2D (Dual Y)](http://www.fusioncharts.com/dev/chart-attributes.html?chart=scrollcombidy2d)
* [Drag-able Column 2D Chart](http://www.fusioncharts.com/dev/chart-attributes.html?chart=dragcolumn2d)
* [Drag-able Line 2D Chart](http://www.fusioncharts.com/dev/chart-attributes.html?chart=dragline)
* [Drag-able Area 2D Chart](http://www.fusioncharts.com/dev/chart-attributes.html?chart=dragarea)
* [Radar Chart](http://www.fusioncharts.com/dev/chart-attributes.html?chart=radar)
* [Step Line Chart](http://www.fusioncharts.com/dev/chart-attributes.html?chart=msstepline)

__Want to use one of this chart the other way or vice-versa?__

You can. Just open the XPCharts.js file and change the type of your chart from "series" to "seriesColumn" if you want to specify the chart seriesname as the columns name or "seriesColumn" to "series" to use them the other way.

__Example__
Original:

```javascript
var XPCharts = {
...
  inversemsarea           : "series",  
  inversemscolumn2d       : "series",  
  inversemsline           : "series",  
  selectscatter           : "series",  
  mscombi2d               : "seriesColumn",  
  mscombi3d               : "seriesColumn",  
  mscolumnline3d          : "seriesColumn",  
  stackedcolumn2dline     : "seriesColumn",  
  stackedcolumn3dline     : "seriesColumn",  
...
}
```

Use Multi-series 3D Single Y Combination Chart (mscombi3d) with the column names has parameters:

```javascript
var XPCharts = {
...
  inversemsarea           : "series",  
  inversemscolumn2d       : "series",  
  inversemsline           : "series",  
  selectscatter           : "series",  
  mscombi2d               : "seriesColumn",  
  mscombi3d               : "series",  
  mscolumnline3d          : "seriesColumn",  
  stackedcolumn2dline     : "seriesColumn",  
  stackedcolumn3dline     : "seriesColumn",  
...
}
```