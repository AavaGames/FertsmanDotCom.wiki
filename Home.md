# FertsmanDotCom Documentation

This git contains scripts that pulls data from various databases onto Google Sheets, and scripts that pull specific columns from Sheets to create charts using Chart.js.

## [HTML Templates](https://github.com/AavaGames/FertsmanDotCom/wiki/HTML-Templates)

## Scripts

### FertsmanCharts.js 

#### Chart Options

***

#### Functions

***

#### FormatLinkWithVectors(spreadSheetID, sheetName, ...vectors)

> * Formats link to pull VECTORS from specific spreadsheet and sheet.

> * Where this function is called:

> * REQUIRED FinishedLink(link) function, place all subsequent code in this function

> * var overWriteHeaders;
> * Do not include "Date", it is already included.
> * This variable overwrites the headers if included.
> * Example = ["HeaderOne", "HeaderTwo"]

> * var rowRanges;
> * This variable add row ranges to all vector columns
> * Example = [
>      [1, 1], 
>      [32, 60],
>      [80, 100000]
>  ];

> * @param {String} spreadSheetID The spreadsheet ID
> * @param {String} sheetName The sheet name
> * @param {Number} vectors Vectors to pull from sheet
> * Examples: "v12093102, vå39210901, v231090"

#### FormatLinkWithA1(spreadSheetID, sheetName, ...ranges)

> * Formats link to pull A1 notation from specific spreadsheet and sheet.
> * @param {String} spreadSheetID The spreadsheet ID
> * @param {String} sheetName The sheet name
> * @param {Number} ranges A1 ranges to pull from sheet
> * Example: "A:A", "A1:D50", "MV1:ZE800"

#### SortJSONintoHeadersAndValues(json)

>  * Sorts Google Sheets v4 API json into headers and values that can be utilized by Chart.js
>  * @param {2D Array} json JSON to be sorted


### LineChart.js

#### SetupLineChart(chartName, link, ...rightAxis) 

>  * Creates a Line Chart using the Chart.js library
>  * @param {String} chartName Chart ID name to be called by html <canvas>
>  * @param {String} link The link/URL to the JSON
>  * @param {Number} rightAxis Rest syntax for all columns put on the right axis, count from 1.
>  * Leave EMPTY if no right axis is desired.



### SingleScatterChart.js

#### SetupScatterChart(chartName, link, swapDataAxis = false) 

> * Creates a Scatter Chart using the Chart.js library
> * @param {String} chartName Chart ID name to be called by html <canvas>
> * @param {String} link The link/URL to the JSON
> * @param {Boolean} swapDataAxis Swaps the axis of the data


### ScatterChart.js

#### SetupScatterChart(chartName, link, xAxis = 1, swapYAxisData = false)

>  * Creates a Line Chart using the Chart.js library
>  * @param {String} chartName Chart ID name to be called by html <canvas>
>  * @param {String} link The link/URL to the JSON
>  * @param {Number} xAxis Choose which dataset should be places on the x axis, do NOT count from 0
>  * @param {Boolean} swapYAxisData Swap Y axis if two Y axes are present