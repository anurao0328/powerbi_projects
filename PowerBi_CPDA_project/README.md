# Power BI CPDA Project

## Project Overview

This project contains a Power BI report built with AdventureWorks sample sales and customer data. The dataset includes sales, customers, products, territories, returns, and calendar information that can be used to analyze business performance, customer demographics, product categories, and sales trends over time.

## Project Contents

- `Anusha_Bhagvath_CPDA_B11.pbix` - Main Power BI report file for the project.
- `datasets/Sales/AdventureWorks_Day7_WIP.pbix` - Work-in-progress Power BI report file.
- `datasets/Sales/Session References_B11.txt` - Notes and learning resources for Power BI and data analysis.
- `datasets/` - Folder containing the source CSV files used by the report.

## Data Files

The project uses the following AdventureWorks CSV files:

- `datasets/AdventureWorksCalendar-210509-235702.csv`
  - Date dimension table for time-based reporting.
- `datasets/AdventureWorksCustomers-210509-235702.csv`
  - Customer demographic data including income, children, education, occupation, and home ownership.
- `datasets/AdventureWorksProductCategories-210509-235702.csv`
  - Top-level product categories.
- `datasets/AdventureWorksProductSubcategories-210509-235702.csv`
  - Product subcategories linked to categories.
- `datasets/AdventureWorksProducts-210509-235702.csv`
  - Product catalog with SKU, name, cost, price, and product attributes.
- `datasets/AdventureWorksReturns-210509-235702.csv`
  - Product return records by territory and date.
- `datasets/AdventureWorksTerritories-210509-235702.csv`
  - Sales territory definitions by region, country, and continent.
- `datasets/Sales/AdventureWorksSales2015-210509-235702.csv`
- `datasets/Sales/AdventureWorksSales2016-210509-235702.csv`
- `datasets/Sales/AdventureWorksSales2017-210509-235702.csv`
  - Yearly sales transactions with order dates, product keys, customer keys, territory keys, and quantities.

## Data Model Summary

The likely model structure for this project includes:

- Sales tables (`AdventureWorksSales2015`, `AdventureWorksSales2016`, `AdventureWorksSales2017`) joined by `ProductKey`, `CustomerKey`, and `TerritoryKey`.
- Customer table joined by `CustomerKey`.
- Product table joined by `ProductKey`.
- Product subcategory and product category tables joined by `ProductSubcategoryKey` and category key.
- Territory table joined by `TerritoryKey`.
- Calendar/date table joined to order or return dates for time intelligence.
- Returns table joined by `ProductKey` and `TerritoryKey` for return analysis.

## Power BI Installation

To open and run this project, install Power BI Desktop if you do not already have it.

### Install Power BI Desktop

1. Visit the official Power BI Desktop download page:
   - https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-getting-started
2. Choose one of the recommended installation options:
   - Microsoft Store installation for Windows.
   - Download the installer from the Power BI website.
3. Run the downloaded installer and follow the prompts.
4. Launch Power BI Desktop after installation completes.

### Optional: Power BI Service

If you want to publish the report or use online dashboards, sign in to Power BI Service:

- https://powerbi.microsoft.com/

## Run the Project

1. Open Power BI Desktop.
2. Use `File > Open` and select `Anusha_Bhagvath_CPDA_B11.pbix` from the project root.
3. If you want to inspect the working copy, open `datasets/Sales/AdventureWorks_Day7_WIP.pbix`.
4. To refresh the report data, choose `Home > Refresh`.
   - Make sure the CSV files remain in the same relative location under the `datasets` folder.
5. If data sources are not found, open `Transform data` and update the CSV file paths to the correct local folder.

## Rebuild or Customize the Report

If you want to rebuild the report from the CSV files:

1. Open Power BI Desktop.
2. Select `Get data > Text/CSV`.
3. Load each CSV file from the `datasets` folder.
4. Create relationships between tables using these keys:
   - `ProductKey`
   - `CustomerKey`
   - `TerritoryKey`
   - `OrderDate` / `ReturnDate`
5. Use the `AdventureWorksCalendar` date table for time-based visualizations.
6. Create visuals such as sales by year, category, territory, customer segment, and return rates.

## Notes

- The `datasets/Sales/Session References_B11.txt` file contains useful Power BI learning resources, including Microsoft Learn and YouTube links.
- The data is based on AdventureWorks sample datasets, commonly used for practice reporting and analytics.

## Useful Resources

- Microsoft Power BI learning path: https://learn.microsoft.com/en-us/training/browse/?products=power-bi
- Power BI Community: https://community.fabric.microsoft.com/t5/Power-BI-forums/ct-p/powerbi
- Power BI Data Stories Gallery: https://community.fabric.microsoft.com/t5/Data-Stories-Gallery/bd-p/DataStoriesGallery
- Power BI YouTube: https://www.youtube.com/@MicrosoftPowerBI/featured
- Guy in a Cube YouTube: https://www.youtube.com/@GuyInACube
