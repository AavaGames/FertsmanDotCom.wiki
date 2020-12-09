# FertsmanDotCom Documentation

This git contains scripts that pulls data from various databases onto Google Sheets, and scripts that pull specific columns from Sheets to create charts using Chart.js.

## Scripts

### FertsmanCharts.js 


#### Chart Options

#### Functions

#### FormatLinkWithVectors(spreadSheetID, sheetName, ...vectors)

Formats link to pull VECTORS from specific spreadsheet and sheet.

 Where this function is called:
  - REQUIRED FinishedLink(link) function, place all subsequent code in this function
 
   - var overWriteHeaders;
     Do not include "Date", it is already included.
     This variable overwrites the headers if included.
     Example = ["HeaderOne", "HeaderTwo"]
 * 
 *   - var rowRanges;
 *     This variable add row ranges to all vector columns
 *     Example = [
 *         [1, 1], 
 *         [32, 60],
 *         [80, 100000]
 *      ];
 * 
 * @param {String} spreadSheetID The spreadsheet ID
 * @param {String} sheetName The sheet name
 * @param {Number} vectors Vectors to pull from sheet
 *                        Examples: "v12093102, vå39210901, v231090"

#### FormatLinkWithA1(spreadSheetID, sheetName, ...ranges)

 * Formats link to pull A1 notation from specific spreadsheet and sheet.
 * @param {String} spreadSheetID The spreadsheet ID
 * @param {String} sheetName The sheet name
 * @param {Number} ranges A1 ranges to pull from sheet
 *                        Example: "A:A", "A1:D50", "MV1:ZE800"

#### SortJSONintoHeadersAndValues(json)