# Introduction #

Parameters are used to set the way that plugin works and also to describe and format the chart that will be rendered. The plugin has two types of parameters:

  * Special Parameters - This type of parameters requires special treatments like labels, width, heigh, ... They either set the way that the plugin works or are placed on specific places according to FusionCharts specification.

  * Regular Parameters - This type of parameters are just added to the chart object and thus only have to be known by FusionCharts. On the example below attributes: showLegend, palette, animation and formatNumberScale can be passed on the plugin even if not referenced on the list:

```xml

<chart showLegend="1" palette="2" animation="1" formatNumberScale="0" numberPrefix="$" pieSliceDepth="30" startingAngle="125">
<set label="Leverling" value="100524"/>


Unknown end tag for &lt;/chart&gt;


```
For more regular parameters check the FusionCharts documentation.

If you are using the **XDashFusionChartComponentAsync component** (see the list of supported charts on each component) the parameter usage becomes even more flexible. We still have special parameters that are interpreted by the FusionCharts component for Pentaho but regular parameters can be used beyond the chart properties. In order to do so we have created an object to store each type of parameter, whatever you place in here it is directly sent to the chart and thus you can leverage all FusionCharts functionality. The available configuration objects are:
  * chartProperties
  * dataSetProperties
  * connectorsProperties
  * trendlinesProperties
  * vtrendlinesProperties
  * labelsProperties
  * categoriesProperties
  * colorRangeProperties
  * trendPointProperties
  * linesetProperties
  * tasksProperties (Gantt Chart)
  * processesProperties (Gantt Chart)
  * datatableProperties (Gantt Chart)
  * milestonesProperties (Gantt Chart)

Each of these sections maps directly with the corresponding attributes section on the FusionCharts library. To check all available properties for each chart type go to [Fusion Charts Properties Documentation](http://www.fusioncharts.com/dev/chart-attributes.html?chart=dragnode)

For more details on how to use check the section XDashFusionChartComponentAsync below.

# XDashFusionChartComponent #

## List of parameters ##

This list contains special parameters and the main regular parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | cdaDataAccessId | int()  | yes  | -  | define which data access to be used in CDA file&nbsp;  | cdaDataAccessId=2;3 | -  |
| Action (deprecated)  | action  | string  | no  | ""  | file of fusion plugin properties to use  | action: "PieChart3D.xfusion" | -  |
| Solution (deprecated)  | solution  | string  | no  | ""  | solution where fusion plugin properties is  | solution: "bi-developers" | -  |
| Path (deprecated)  | path  | string  | no  | ""  | path where fusion plugin properties is |  path: "fusion-charts/Fusion Charts Free"  | -  |
| xFusionPath  | path  | string  | no  | ""  | path where fusion plugin properties is. replaces 3 properties above. |  xFusionPath  : "fusion-charts/Fusion Charts Free/file.xfusion"  | -  |
| Chart Type | chartType | string  | yes  | -  | chart type  |  | see supported charts  |
| Width | width | int  | no  | ?  | chart width | width=200 | -  |
| Height  | height  | int  | no  | ?  | chart height | height=200 | -  |
| Render in Html5 | isHTML5 | string | no  | - | render chart in html5. When is undifined flash is used. | isHTML5=true | true or undefined  |
| Free Version  | free  | boolean  | no  | true  | Renders the chart for free (true) or not free version (false). | free=true | -  |
| CDA File Name  | cdaName  | String  | no  | -  | File Name of CDA  | cdaName=usa-quantity-ordered.cda | -  |
| CDA File Solution  | cdaSolution  | String | no  | 	solution parameter  | Solution of CDA File  | cdaSolution=fusionSolution | -  |
| CDA File Path  | cdaPath  | String | no  | path parameter  | Path of CDA file  | cdaPath=path  | -  |
| CDA Parameters  | cdaParameters | String  | no  | ""  | Parameters to be passed to CDA  | cdaParameters=year;day | -  |
| CDA ID Range Value | rangeValueCdaId | int ()  | no  | -  | Cda ID for the query that will get the color range values. When only one value is set the the range value will multiply with the value of targetValueCdaId query. If is set two values the first value will multiply with the second one.  | rangeValueCdaId=3;5 | -  |
| CDA ID Target Value | targetValueCdaId | int  | no  | -  | Cda ID for the query that will get the target value  | targetValueCdaId=4 | -  |
| CDA output index | outputIndexId| int[.md](.md)  | no  | -  | Cda output indexs   | outputIndexId=4 | -  |
| Color Range  | colorRange | string()  | no  | -  | Array of color codes to use in color range. Used in charts with colorRange XML element (Ex. Gauge)   | colorRange=FF654F;FF654F;F6BD0F;8BBA00 | -  |
| Display Value  | displayValue | string()  | no  | -  | Array of labels to use in color range. Used in charts with colorRange XML element (Ex. Gauge)   | displayValue=Poor;Good;Very Good | -  |
| Dashboard Mode  | dashboard-mode | Boolean  | no  | true  | it's to render the chart into a dashboard  | dashboard-mode=true | - |
| parentYAxis | parentYAxis | string()  | no  | -  | parentYAxis to each serie  | parentYAxis=P;P;S |  |
| seriesTypes | seriesTypes | string() | no  | -  | This attribute defines what the particular data-set will be plotted as | seriesTypes=BAR;AREA | COLUMN, AREA or LINE |
| SeriesName Name  | seriesName | string  | no  | -  | This attribute sets the name of the series if not defined use the name of the column of the meeasures | seriesName=Series1;Series2 |  |
| Series Param Name  | seriesParam | string  | no  | -  | This attribute sets the name of the series parameter in&nbsp; Chart Link Template | seriesParam=series |  |
| Color List for Series| seriesColor | string  | no  | -  | This attribute sets the color for each category acording to the serie index  ONLY on Single Series Charts | seriesColor = FF654F;FF654F;F6BD0F |  |
| Categories Param Name  | categoriesParam | string  | no  | -  | This attribute sets the name of the category parameter in&nbsp; Chart Link Template | categoriesParam=categories |  |
| Color List for Categories  | categoriesColor | string  | no  | -  | sets the color for each categorie acording to de category index. ONLY on Multi Series Charts | categoriesColor = FF654F;FF654F;F6BD0F |  |
| Value Param Name  | valueParam | string  | no  | -  | This attribute sets the name of the parameter with value in&nbsp; Chart Link Template | valueParam=value |  |
| Chart Link Template  | chartLink | string  | no  | -  | The chart link parameter to be called when the user clicks on the chart. | chartLink=JavaScript: drillFunction('{series}','{categories}','{value}') |  |
| Chart XML Mode  | chartXML | boolean  | no  | false  | Defines when should be rendered only the chart xml &nbsp;  | chartXML=true |  |
| Realtime Datastamp Column  | datastampColumn | string  | no  | -  |Defines which dataset column will be used to forward incremental update values back to CDA &nbsp;  | datastampColumn=lastMaxId |  |
|Prevent Cross-site scripting (XSS) | preventXSS| boolean | no  | false  | If set to true a regex is applied preventing the user from sending javascript code. If chart links and other javascript are met to be used they must be defined on server side parameters either through global settings or the xfusion file. Besides that chart properties are limited to characters and digits or single characters.  | preventXSS=true| true / false|
|Regex that verifies XSS scripting | xssRegex| string | no  | false  | This regex is applied to all input parameters that come from the request, if any of them does not match an exception is thrown and the execution stops. The regex is only used if preventXSS is set to true.  If no regex is defined a default is applied. | xssRegex=[\\w;]**|[\\w,]**|[\\w\\&\\[\\]\\.]_|[\\w**]**|[\\w\\-]**|[\\w/]**_|  |

# XDashFusionChartComponentAsync #

## List of parameters ##

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | yes  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | yes | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Connectors Data Access ID  | connectorsDataAccessId | int  | yes (for charts with connectors) | -  | define which data access to be used in Connectors CDA file&nbsp;  | connectorsDataAccessId=2 | -  |
| Connectors CDA File Path  | connectorsPath  | String | no | path parameter  | Path of CDA file for Connectors Data  | connectorsPath=/path/DragNodeChart.cda  | -  |
| CDA Array | cdaArray  | Array | no | -  | Array of Objects with path's and dataAccessId's for charts with multiple datasets | 	cdaArray				:[{path:"/public/plugin-samples/fusion-charts/Fusion Charts/CombinationCharts.cda", dataAccessId: "4"}] | -  |
| CDA Refresh Interval | cdaRefreshInterval | int | no | -  | define the refresh interval for realtime charts | 	cdaRefreshInterval : "5" | -  |
| Width | width | int  | yes  | - | chart width | width=200 | -  |
| Height  | height  | int  | yes  | - | chart height | height=200 | -  |
| Chart Type | chartType | string  | yes  | -  | chart type  | chartType: "DragNode" | see supported charts  |
| Processes CDA Path  | processesPath  | String | no | CDA path parameter  | Path of CDA file for the Processes data of the Gantt Chart | processesPath=/path/Gantt.cda  | -  |
| Processes Data Access ID  | processesDataAccessId | int  | no | -  | define which data access to be used in Processes CDA file&nbsp;  | processesDataAccessId=2 | -  |
| Datatable CDA Path  | datatablePath  | String | no | CDA path parameter  | Path of CDA file for the Datatable data of the Gantt Chart | datatablePath=/path/Gantt.cda  | -  |
| Datatable Data Access ID  | datatableDataAccessId | int  | no | -  | define which data access to be used in Processes CDA file&nbsp;  | datatableDataAccessId=2 | -  |
| Milestones CDA Path  | milestonesPath  | String | no | CDA path parameter  | Path of CDA file for the Milestones data of the Gantt Chart | milestonesPath=/path/Gantt.cda  | -  |
| Milestones Data Access ID  | milestonesDataAccessId | int  | no | -  | define which data access to be used in Milestones CDA file&nbsp;  | milestonesDataAccessId=2 | -  |
| Milestones CDA Path  | milestonesPath  | String | no | CDA path parameter  | Path of CDA file for the Milestones data of the Gantt Chart | milestonesPath=/path/Gantt.cda  | -  |
| Milestones Data Access ID  | milestonesDataAccessId | int  | no | -  | define which data access to be used in Milestones CDA file&nbsp;  | milestonesDataAccessId=2 | -  |
| Chart Properties | chartProperties | Object | no | -  | FusionCharts attributes used in `chart` object | chartProperties: {palette: "2",xaxisminvalue: "0",xaxismaxvalue: "100",...}| see all parameters available for FusionCharts under the category `chart`  |
| Data Set Properties | dataSetProperties | Object | no | -  | FusionCharts attributes used in `dataset` object | dataSetProperties : { plotborderalpha : "1", allowdrag: "1",...}| see all parameters available for FusionCharts under the category `data`  |
| Connectors Properties | connectorsProperties | Object | no  | -  | FusionCharts attributes used in `connectors` object |connectorsProperties : {stdthickness: "5",...}| see all parameters available for FusionCharts under the category `connectors`  |
| Trendlines Properties | trendlinesProperties | Object | no  | -  | cda parameters to extract trendlines or list of trendlines |trendlinesProperties:{path:"/path/DragNodeChart.cda",dataAccessId: "2",vertical:"1",...}| -  |
| Vertical Trendlines Properties | vtrendlinesProperties | Object | no  | -  | cda parameters to extract vtrendlines or list of vtrendlines |vtrendlinesProperties:{path:"/path/DragNodeChart.cda",dataAccessId: "2",...}| -  |
| Labels Properties | labelsProperties | Object | no  | -  | cda parameters to extract labels or list of labels |labelsProperties:{path:"/path/DragNodeChart.cda",dataAccessId: "3",...}| -  |
| Categories Properties | categoriesProperties | Object | no  | -  | cda parameters to extract categories for the chart |categoriesProperties:{path: "/public/plugin-samples/fusion-charts/Fusion Charts/MultiSeriesCharts.cda",dataAccessId: "4"}| -  |
| TrendPoint Properties | trendPointProperties | Object | no  | -  | cda parameters to extract trendpoint for the chart |trendPointProperties:{path: "/public/plugin-samples/fusion-charts/Fusion Charts/MultiSeriesCharts.cda",dataAccessId: "4"}| -  |
| LineSet Properties | linesetProperties| Object | no  | -  | cda parameters to extract Linesets for the chart | linesetProperties:{path: "/public/plugin-samples/fusion-charts/Fusion Charts/MultiSeriesCharts.cda",dataAccessId: "4"}| -  |
| Color Range Properties | colorRangeProperties | Object | no  | -  | cda parameters to extract color Range for the chart | colorRangeProperties:{path: "/public/plugin-samples/fusion-charts/Fusion Charts/MultiSeriesCharts.cda",dataAccessId: "4"}| -  |
| Processes Properties (Gantt Chart) | processesProperties | Object | no  | -  | FusionCharts attributes used in `processes` object | processesProperties:{"headertext": "Task","fontcolor": "#000000","fontsize": "11","isanimated": "1","bgcolor": "#6baa01","headervalign": "bottom"}| see all parameters available for FusionCharts under the category `processes` (used on Gantt Chart)  |
| Datatable Properties (Gantt Chart) | datatableProperties | Object | no  | -  | FusionCharts attributes used in `datatable` object | datatableProperties:{"showprocessname": "1","namealign": "left","fontcolor": "#000000"}| see all parameters available for FusionCharts under the category `datatable` (used on Gantt Chart)  |
| Tasks Properties (Gantt Chart) | tasksProperties | Object | no  | -  | FusionCharts attributes used in `tasks` object | tasksProperties:{"showprocessname": "1","namealign": "left","fontcolor": "#000000"}| see all parameters available for FusionCharts under the category `datatable` (used on Gantt Chart)  |
| Legend Properties | legendProperties | Object | no  | -  | FusionCharts attributes used in `legend` object | legendProperties:{}| see all parameters available for FusionCharts under the category `legend` (used on Gantt Chart)  |

## List of Chart parameters ##
The parameters used in the `chartProperties` will be applied to the chart. To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `chart`.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `chart` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `chart` object  | chartProperties:{is3d: "0",showformbtn: "0",viewmode: "0"} | -  |

## List of Data Set parameters ##
The parameters used in the `dataSetProperties` will be applied to the entire dataset if you want to apply the parameter to a specific data set use the following parameters. To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `dataset` or `data` if you want to use it in the `dataSetCallback` function.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `dataset` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `dataset` object  | dataSetProperties:{plotborderalpha : "1",allowdrag: "1"} | -  |
| Data Set Call back | dataSetCallback | function()  | no  | -  | FusionCharts attributes used in `data` object or `dataset` for charts with series | dataSetCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |
| Data Call back | dataCallback | function()  | no  | -  | FusionCharts attributes used in `data` object for charts with series | dataCallback(seriesname,data){if(seriesname === "Previous Year"){if(data.value < 12000){data.color = "FF0000";}}| -  |

## List of Connectors parameters ##
The parameters used in the `connectorsProperties` will be applied to all connectors if you want to apply the parameter to a specific connector use the following parameters.To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `connectors` or `connector` if you want to use it in the `connectorCallback` function.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `connectors` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `connectors` object  | chartProperties:{stdthickness: "5"} | -  |
| Connector Call back | connectorCallback | function()  | no  | -  | FusionCharts attributes used in `connector` object | connectorCallback: function (data){data.arrowatstart = "0";data.arrowatend = "0";} | -  |

## List of Trendlines parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=5 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Horizontal Trendlines | trendlines | Array  | no  | -  | Draw the horizontal trendlines specified in the array | trendlines:[{line:[{startvalue: "0",endvalue: "30"},...]| - |

If you use trendlines, parameters can't be applied to all of them. If you want to apply parameters to trendlines use the following parameters. To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `line`.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Line Call back | lineCallback | function()  | no  | -  | FusionCharts attributes used in `line` object  | lineCallback: function(data){if(data.endvalue=="30"){data.color = "FF0000"; data.displayvalue = "External Network"};data.alpha = "5";data.istrendzone = "1";} | -  |

## List of Vertical Trendlines parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=5 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Vertical Trendlines | vtrendlines | Array  | no  | -  | Draw the vertical trendlines specified in the array | vtrendlines:[{line:[{startvalue: "0",endvalue: "30"},...]| - |

If you use trendlines, parameters can't be applied to all of them. If you want to apply parameters to trendlines use the following parameters. To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `line`.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Vertical Line Call back | vlineCallback | function()  | no  | -  | FusionCharts attributes used in `line` object  | lineCallback: function(data){if(data.endvalue=="30"){data.color = "FF0000"; data.displayvalue = "External Network"};data.alpha = "5";data.istrendzone = "1";} | -  |

## List of Labels parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Labels | labels | Object | no  | -  | Draw the labels specified in the Object | labels: {label: [{	text: "External Network",x: "12",y: "99",color: "000000",fontsize: "18"},...]}| - |

If you use labels, parameters can't be applied to all labels. If you want to apply parameters to them use the following parameters. To see all the available parameters for your chart go to the FusionCharts [List of Charts](http://www.fusioncharts.com/dev/getting-started/list-of-charts.html) select your chart and you can use all the parameters on the object `label`.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Label Call back | labelCallback | function()  | no  | -  | FusionCharts attributes used in `label` object | labelCallback: function (data){labelCallback: function(data){data.color = "000000";data.fontsize = "18";} | -  |

## List of Categories parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Categories | categories | Object | no  | -  | Draw the categories specified in the Object | categories: {category: [{	text: "External Network",x: "12",y: "99",color: "000000",fontsize: "18"},...]}| - |

 If you want to apply parameters to a specific category object use the following parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Categories Call back | categoriesCallback | function()  | no  | -  | FusionCharts attributes used in `categories` for charts with multiple categories | categoriesCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |
| Category Call back | categoryCallback | function()  | no  | -  | FusionCharts attributes used in `category` | categoryCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |
| Category Call back | categoryCallback | function()  | no  | -  | FusionCharts attributes used in `category` object for charts with multiple categories | categoryCallback(groupName,data){if(seriesname === "Previous Year"){if(data.value < 12000){data.color = "FF0000";}}| -  |

## List of TrendPoints parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| TrendPoint | trendPoint | Object | no  | -  | Draw the categories specified in the Object | trendPoint: {point: [{	text: "External Network"},...]}| - |

 If you want to apply parameters to a specific point object use the following parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Point Call back | pointCallback | function()  | no  | -  | FusionCharts attributes used in `categories` for charts with multiple categories | pointCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |

## List of Color Range parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Color Range | colorRange | Object | no  | -  | Draw the Color Range specified in the Object |  colorRange: {	color: [{"minValue": "0","maxValue": "45",...},...]| - |

 If you want to apply parameters to a specific color object use the following parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Color Call back | colorCallback | function()  | no  | -  | FusionCharts attributes used in `color` | pointCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |

## List of Lineset parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |

 If you want to apply parameters to a specific line object use the following parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Line Set Callback | linesetCallback | function()  | no  | -  | FusionCharts attributes used in `lineset`object | linesetCallback: function(data){data.showValues = "0";} | -  |
| Line Set Data Callback | linesetDataCallback | function()  | no  | -  | FusionCharts attributes used in `data`object inside `lineset` object | linesetCallback: function(seriesname,data){if(seriesname=="Profit %"){data.color = "FF0000";}} | -  |

## List of Legend parameters ##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Data Access ID  | dataAccessId | int | no  | -  | define which data access to be used in CDA file&nbsp;  | dataAccessId=2 | -  |
| CDA File Path  | path  | String | no | path parameter  | Path of CDA file  | path=/path/DragNodeChart.cda  | -  |
| Item | item | Object | no  | -  | Draw the items specified in the Object |  "item": [{"label": "Planned","color": "#008ee4"},{"label": "Actual","color": "#6baa01"},],| - |

 If you want to apply parameters to a specific color object use the following parameters.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| Color Call back | colorCallback | function()  | no  | -  | FusionCharts attributes used in `color` | pointCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |

## List of Tasks parameters (Gantt Chart)##
The Gantt chart does not have a dataset. Instead it has tasks. So like any other chart, to get the task for the gantt chart use use the Path and DataAccessId.

| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `tasks` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `tasks` object  | tasksProperties:{plotborderalpha : "1",allowdrag: "1"} | -  |
| Task Call back | taskCallback | function()  | no  | -  | FusionCharts attributes used in `task` object | taskCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |

## List of Processes parameters (Gantt Chart)##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `processes` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `processes` object  | processesProperties:{plotborderalpha : "1",allowdrag: "1"} | -  |
| Process Call back | processCallback | function()  | no  | -  | FusionCharts attributes used in `process` object | processCallback: function(data) {if(data.id == "pc1"){data.width= "50";data.height = "40";}} | -  |

## List of Datatable parameters (Gantt Chart)##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `datatable` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `datatable` object  | datatableProperties:{plotborderalpha : "1",allowdrag: "1"} | -  |
| Datacolumn Call back | datacolumnCallback | function()  | no  | -  | FusionCharts attributes used in `datacolumn` object | datacolumnCallback:function(data){data.bgcolor = "#eeeeee";data.headertext = data.headertext.replace(/ /g,"{br}");}| -  |
| Text Callback | textCallback | function()  | no  | -  | FusionCharts attributes used in `text`object inside `datacolumn` object | textCallback: function(headertext,data){if(headertext === "Actual Start Date"){if(data.label === "26/4/2014"){data.bgcolor = "E44A00"; data.bgAlpha = "40";};};} | -  |

## List of Milestones parameters (Gantt Chart)##
| **Name**  | **Key**  | **Data Type**  | **Is Mandatory**  | **Default**  | **Description**  | **Example**  | **Available Values**  |
|:----------|:---------|:---------------|:------------------|:-------------|:-----------------|:-------------|:----------------------|
| FusionCharts `milestones` parameters | (paramerter name) | (parameter type) | no  | -  | FusionCharts parameters used in `milestones` object  | milestonesProperties:{plotborderalpha : "1"} | -  |
| Milestone Call back | milestoneCallback | function()  | no  | -  | FusionCharts attributes used in `milestone` object inside the `milestones` object | milestoneCallback:function(data){data.color = "#eeeeee"}| -  |