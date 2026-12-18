
# OM 621: Transportation Cost Estimation and Forecasting

## Fall 2026 with Majid Karimi

## Link to my repository: [OM-621-Assignments](https://github.com/NatCSMCC/OM-621-Assignments)

__Note:__ If you have trouble seeing the images, right click and select "Open image in new tab"

## Executive Summary:

This project focuses on estimating transportation cost and forecasting. A big challenge companies must contend with is transportation invoices arriving late after shipments have already gone out. These delays make budgeting difficult because transportation expenses may have been incurred before exact cost is known. The project was developed around the hypothetical scenario in which I was a consultant for SEKO Logistics, a global logistics company, with a San Diego location. The goal was to see how historical transportation data could help with visibility into transportation costs and support future budgeting decisions.

I structured this project in three parts based on three assignments that have an overarching connection to the topic and added steps to guide the reader through my choices. 

1. Business Storytelling and The Big Idea: The first part is the business storytelling which uses “Who, What, and How", 3-minute pitch, Big Idea sheets, and a storyboard to create context. This was a written document. It is important to have a clear picture of the problem and map out potential plans before delving into solving it. 
2. Python Data Analysis and Visualization: The next part was using Python in VS Code to do data exploration that focused on creating visualizations that compared and analyzed transportation activity, calculate invoice delays, and check historical transportation spending patterns. 
3. Power BI Dashboard Development: The final part was creating a Power BI dashboard that analyzed transportation expenses, invoice delays, and forecast future costs. 

Overall, this project seeks to show how historical data analysis and visualization can reveal patterns that support informed future budgeting plans.

## Project Background and Goal:

Manufacturing companies rely on third-party transportation providers to move products and materials from facilities to customers. Transportation modes may include trucks, air freight, ocean freight, and parcels. One challenge these companies face is the delay between when shipments happen and when their invoices are available. The companies know the costs eventually, but they might get that information after the budgets need to be prepared. This is an issue for companies that have multiple manufacturing sites and divisions because transportation costs have to be monitored and distributed across different parts. 

__Project Goal:__

Analyze historical transportation and invoice data to:
- Understand transportation activity across manufacturing sites, regions, and modes.
- Measure the time between shipment and invoice dates.
- Investigate historical transportation spending patterns.
- Develop visualizations that communicate useful information.
- Forecast future transportation expenses to support budgeting decisions.

# Part 1: Business Storytelling and Storyboarding 

## Link to my full document [here](https://github.com/NatCSMCC/OM-621-Assignments/tree/main/docs)

## Step 1: Identify the Business Problem and Audience

The project began by developing a _Who, What, and How_ structure to identify the business’s problem and the audience to plan how the information will be communicated. 

###  __Who__ 

The main audience is the Director of Supply Chain at SEKO Logistics. As a consultant, my role is to analyze the transportation cost problem and show information that could help the director make better and more informed budgeting decisions. My audience also includes my supervisor at the firm, who would review my analysis and suggestions before I give them to the client. It is important to understand the audience because analysis needs to focus on information that is relevant to them.

###  __What__
The main problem is estimating transportation costs when invoices are delayed. The company  will know the costs eventually, but the delay is making budgeting planning difficult. Without the exact costs, the company could make decisions that end up costing them more in the long run. My goal is to analyze historical transportation data to find patterns that could help estimate costs before the invoices arrive. 

### __How__

This approach involves analyzing historical shipment and invoice data, transportation cost patterns, and developing visualizations/forecasting tools. Before doing the analysis, more information can be gathered through stakeholder interviews and data requests to have a better understanding of how delayed invoices affect the company’s budgeting plan.

### __Outcome__

This part established the business’s main problem and identified the information needed to begin solving it. An important consideration was to focus on transportation cost estimation instead of just assuming what caused the invoice delays. Without evidence, it would not be appropriate to assume that suppliers, software, or other issues are responsible. 

## Step 2: The 3-Minute Story

The 3-Minute story was created to help communicate the transportation cost problem, why it matters, and how an estimation and forecasting approach could be help.

### __3-Minute Story__

As a supply chain consultant, my goal is to help SEKO Logistics improve its ability to estimate transportation costs when there are delayed shipment invoices. Transportation activities may happen weeks to months before the company gets the invoices. The exact costs will eventually be received, but the delay causes difficulties when preparing budgets and monitoring transportation spending. For companies managing transportation activities across multiple manufacturing sites and divisions, not having the cost information at the right time hinders financial planning. To address this, I would analyze historical transportation data, shipment dates, invoice arrival times, and transportation costs to find patterns that help with cost estimation. The patterns can be used to develop estimates for transportation expenses before the actual invoices arrive. Then they could be compared with the actual invoice amounts to evaluate estimate accuracy and find opportunities for improvement. A better estimation and forecasting system could help with greater visibility into transportation spending and help the company anticipate expenses rather than waiting for the invoices. In doing this, SEKO Logistics could strengthen its financial planning and make better decisions about its logistics operations. 

 ### __Outcome__
 
The 3-Minute Story established the main goal of the project:

__Using historical transportation data to help improve cost visibility and budgeting when invoices are delayed__

Which guides the data analysis and dashboard development.

## Step 3: Creating the Storyboard

This storyboard was created to organize the proposed analysis visually. It starts with the transportation budgeting problem and then progresses through historical data analysis, comparison of transportation cost, forecasting, and potential solutions.The storyboard outlines the importance of comparing estimated expenses with actual invoice amounts to evaluate the accuracy of the forecasting system. 

<img src="./img/storyboarding.png" alt="" width="500">

__*Note:*__ It is recommended to use paper sticky notes for ease of changing and organizing ideas. Digital is also fine!

### __Outcome__
The storyboard gave an initial plan for approaching and communicating the problem. The analysis then progressed into using Python to create visualizations as well as a Power BI dashboard. Not every proposed analysis could be completed with the available data, but the storyboard helped establish the direction of the project, like an outline. 

# Part 2: Python Data Analysis and Visualization

After defining the business problem, this next part involved examining the transportation data using Python in Jupyter Notebook. I used pandas, NumPy, and Plotnine to explore the transportation activity, look into the invoice delays, and examine historical transportation spending. I created rough visualizations then refined them to improve readability to help myself and the audience understand the information better. 

## Step  4: Examining the Transportation Dataset

### Purpose and Data

The first step was to examine the dataset and determine whether or not it contains the information I identified during the planning stage. The dataset holds transportation data from 2022 to 2024. 

<img src="./img/picofdata.png" alt="" width="500">

Link to the dataset [here](https://github.com/NatCSMCC/OM-621-Assignments/tree/main/data)

 to the notebook [here](https://github.com/NatCSMCC/OM-621-Assignments/tree/main/notebooks)

The data includes the following key features:

| Column | Description |
|---|---|
| `site` | a four-character code for the manufacturing site |
| `mode` | the primary mode of transportation, including the following levels |
| `exp_air` | Expedited Air |
| `std_air` | Standard Air  |
| `full_container_load` | Full Container Load  |
| `less_container_load` | Less Than Container Load |
| `truck_load` | Full Truck Load |
| `less_truck_load` | Less Than Truck Load |
| `parcel_ground` | Parcel Ground |
| `parcel_air` | Parcel Air |
| `other` | other |
| `region` | the big transportation regions, including the following levels |
| `AMER` | North, Central, and South America |
| `APAC` | Asia Pacific region |
| `EMEA` | Europe, the Middle East, and Africa |
| `destination` | the destination city |
| `shipping_date` | The YYYY-MM-DD date of shipment |
| `invoice_date` | The YYYY-MM-DD date of the invoice received |
| `usda_invoice_amount` | US Dollar adjusted invoice |
| `destination` | the division code |

### Data Expectations

In Part 1 (planning stage), I expected to need information about invoices, suppliers, shipment quantities, transportation origins/destinations, and shipping dates. 

The dataset holds some of the information I expected, but not all. It also holds information about manufacturing sites, transportation modes, and regions, which gave me opportunities to compare. Some potential challenges could include missing values, duplicate records, incorrect entries, and managing a large dataset. Python was used to inspect the data before doing the visual analysis. 

### Outcome

The dataset provided information that could be used to look at transportation activity, invoice timing, and historical spending. However, the absence of some variables meant that some of the questions I proposed in Part 1 could not be explored then resolved. 

## Step 5: Analyzing Transportation Activities

### Purpose

This step focused on understanding how transportation activity was distributed across manufacturing sites, regions, and modes. Bar charts were used to compare transportation task counts across the different categories.

### Transportation Tasks by Manufacturing Site and Region

The first analysis counted how many transportation records were associated with each manufacturing site. Then it was separated by region to see how transportation activity was distributed. 

The three regions were:

- __AMER:__ North, Central, and South America 
- __APAC:__ Asia Pacific region
- __EMEA:__ Europe, the Middle East, and Africa

Small multiples were used to show the regional comparisons in separate panels.

<img src="./img/transportation_by_site.png" alt="" width="500">

### Findings

- US77 had the highest amount of transportation tasks
- Breaking the transportation activity down by region gave more context
- Small multiples to make comparison easier to understand
  
### Transportation Tasks by Mode

The dataset was examined to see which transportation methods were used most frequently. The original bar chart was difficult to read because of the long transportation mode labels. I created a horizontal bar chat using coord_flip() to make it easier to read.

<img src="./img/transportation_by_mode.png" alt="" width="500">

### Findings

- Less than Truck Load (less_truck_load) had the highest count
- Changing the chart orientation made the transportation mode labels easier to understand
  
### Why it Matters

Understanding transportation activity provides context for the later cost and delay analyses. It can help identify which locations and transportation modes have more transportation tasks. However, the number of transportation tasks does not necessarily indicate total transportation spending because shipment costs may be different.

## Step 6: Creating and Analyzing the Invoice Delay Feature

### Purpose

The business problem revolves around delayed transportation invoices. The next step is to calculate the time between shipment and invoice dates.

### Creating the Delay Column

The dataset holds shipping and invoice dates but not a delay column. The two date columns were converted into datetime format using pd.to_datetime().

I created a new delay column:

```js
tr_data['delay'] = tr_data['invoice_date'] - tr_data['shipping_date']
```

This measures the time between shipping and invoice date for each record.

### Delay Distributions

I created Histograms and density plots to find the invoice delay distributions across manufacturing sites and regions. __Histograms__ show how often different delay ranges occurred and ___Density Plots__ show where values are concentrated Several of the unrefined charts had overlapping information, which made them hard to understand. Small multiples made using facet_wrap() helped separate region and site distributions. 

<img src="./img/delay_hist_region.png" alt="" width="500">

<img src="./img/delay_hist_site.png" alt="" width="500">

### Findings

- Created a delay column using shipping and invoice dates
- Created histograms and density plots to look at delay distributions
- Small multiples reduced overlapping information to help make comparisons easier to understand
- More analysis is needed to find specific differences in invoice timing across sites and regions
  
### Note

The final refinements for the delay distribution visualizations and analysis of invoice delays across transportation modes were not completed. I will update them in the future and hopefully this will give more context.

### Why it Matters

Invoice delay analysis helps find the time between shipments and invoices. Understanding the distribution of delays gives more context beyond examining an average delay.This is important to the original business problem because invoice timing affects when transportation cost information becomes available for budgeting.

## Step 7: Analyzing Transportation Costs Over Time

### Purpose

After analyzing transportation activity and invoice delays, I shifted toward historical transportation costs.

### Initial Visualization

The first visualization showed individual invoice amounts by shipping date, but the large number of transportation records made the chart cluttered and difficult to understand.

<img src="./img/invoice_before.png" alt="" width="500">

### Quarterly Transportation Costs

To improve the visualization, invoice amounts were aggregated into quarterly totals using pd.Grouper(). This combined individual invoice amounts into quarterly spending totals.I  then used a line chart to show changes in transportation expenses over time.

<img src="./img/quarterly_invoice.png" alt="" width="500">

### Transportation Costs by Mode

The quarterly analysis was also separated by transportation mode. Small multiples were used to show each transportation mode in a separate panel, which made it easier to examine historical spending patterns for individual transportation modes.

<img src="./img/invoice_by_mode.png" alt="" width="500">

### Findings

- The original shipment visualization contained too many observations to communicate spending trends clearly
- Quarterly aggregation made historical transportation expenses easier to examine.
- Line charts helped display changes in spending over time
- Small multiples allowed transportation modes to be examined separately
  
### Why It Matters

Historical transportation spending can give information that is useful for future forecasting.This part focused on examining historical patterns instead of generating future predictions, which will be discussed in Part 3 with Power BI.

# Part 3: Developing the Power BI Dashboard

The final part focused on developing an interactive Transportation Cost Estimation and Forecasting dashboard using Microsoft Power BI. This part used a transportation dataset that added division_data.csv and site_data.csv, rather than just the tr_data_22_24.csv used in Part 2, and these were provided to support the dashboard. The goal was to make transportation cost and invoice delay information easier for stakeholders to compare and interact with.

## Step 8: Preparing and Modeling the Data

### Purpose

Before creating the dashboard, the datasets needed to be extracted, loaded, and transformed. 

### Data Preparation

Three datasets were imported:
- Transportation transaction data (tr_data_22_24.csv)
- Manufacturing site data (site_data.csv)
- Division data (division_data.csv)

Power Query was used to prepare the datasets for analysis. Transportation mode descriptions were changed from the abbreviated values containing underscores into more readable labels.This made the categories easier to understand in charts and legends.

### Data Modeling

I created a star schema model by connecting the transportation transaction table to the manufacturing site and division tables using many-to-one relationships. The transaction table contains transportation records and invoice amounts, while the other tables give additional information about manufacturing sites and divisions.This structure allows transportation costs and invoice delays to be analyzed by manufacturing city and division. For example, displaying city names instead of site codes makes the dashboard easier to understand.

<img src="./img/modelview.png" alt="" width="500">

### Creating the Delay Column

A Delay column was created using DAX to calculate the number of days between shipping dates and invoice dates, which allowed invoice delays to be analyzed across transportation modes, manufacturing sites, and divisions.

```dax
Delay = INT([Invoice Date] - [Shipping Date])
```

### Outcome

The three datasets were prepared and connected in Power BI.The resulting data model allowed transportation spending and invoice timing to be analyzed using manufacturing city, division, region, and transportation mode information.

## Step 9: Create the Transportation Cost Overview

### Purpose

I created the overview page to provide a general summary of transportation expenses and invoice delays.

### Visualizations

The page includes:
- Transportation costs by manufacturing city
- Average invoice delays by manufacturing city
- A clustered bar chart comparing transportation costs by mode and region
- A year slicer

<img src="./img/Overview.png" alt="" width="500">

### Why These Visualizations Were Used

The transportation cost and delay summaries provide an overview of spending and invoice timing across manufacturing locations.The clustered bar chart allows transportation costs to be compared across modes and regions.The year slicer allows users to narrow the information to specific periods rather than viewing all years together.

### Outcome

This page provides a general overview of transportation expenses and average invoice timing across the company's operations. It allows stakeholders to compare transportation spending across locations, modes, and regions.

## Step 10: Analyzing Invoice Delays in Power BI

### Purpose

The Delay Analysis page focuses on understanding invoice timing across different transportation modes.

### Visualizations

The page includes:
- Average delay by transportation mode
- Standard deviation error bars
- Histograms showing delay distributions
- Slicers for manufacturing city, division, and year

<img src="./img/delay.png" alt="" width="500">

### Why These Visualizations Were Used

A bar chart allows average invoice delays to be compared across transportation modes, but averages alone do not explain how much individual delays can vary. Standard deviation error bars give more information about the spread of delays around their averages. Histograms show the distribution of the delay values instead of only their average. Small multiples were used to separate the delay distributions by transportation mode. The slicers allow users to focus on particular manufacturing cities, divisions, and years.

### Outcome

This page lets users look at both average invoice delays and how delays across transportation modes vary. It gives more detailed information about invoice timing than just using a company wide average.

## Step 11: Forecasting Transportation Costs

### Purpose

I created the Forecasting by Mode page to estimate future transportation expenses using historical invoice amounts.This connects to the original business problem because historical spending patterns can help stakeholders anticipate future transportation costs.

### Visualizations

The page includes:
- Historical monthly transportation costs
- A 12 month transportation cost forecast
- A 12 month seasonality setting
- A 95% confidence interval
- Slicers for manufacturing city, division, and transportation mode

<img src="./img/forecasting.png" alt="" width="500">

### Why These Visualizations Were Used

A line chart was used because it allows changes in transportation expenses to be examined over time. Power BI's forecasting feature was used to estimate transportation expenses for the following 12 months. The forecast was configured with 12 month seasonality to account for possible recurring annual spending patterns. The 95% confidence interval shows uncertainty around the estimates instead of showing the forecast as guaranteed future spending. The slicers let users look at historical expenses and forecasts for different manufacturing cities, divisions, and transportation modes.

### Outcome

A 12 month transportation cost forecast was incorporated into the dashboard, which lets stakeholders see possible future expenses based on historical invoice amounts. However, the forecast does not determine the exact costs of shipments that have not been invoiced or guarantee future spending amounts.

## Step 12: Adding Data, Terms, and Definitions

### Purpose

The final dashboard page was created to give additional background information and help users understand the terminology used throughout the report.

### Contents

The page includes:
- An overview of the Transportation Cost Estimation and Forecasting project
- Information about the datasets and sources.
- Definitions of transportation terms and abbreviations.
- Contact information.
- Information buttons were included on the analytical pages to make it easier to navigate back and forth between the pages and the definitions.

<img src="./img/definitions.png" alt="" width="500">

### Outcome

This page gives more context for interpreting the dashboard and helps users understand the information presented in the visualizations.

# Overall Findings and Accomplishments

The Transportation Cost Estimation and Forecasting project went from defining a business problem to exploring transportation data then creating an interactive dashboard.

### Findings

- Transportation activity varied by manufacturing site with US77 having the highest transportation count in the Python dataset
- Less Than Truck Load was the most frequently recorded transportation mode, as was identified through the transportation activity analysis
- Invoice delays could be calculated using shipping and invoice dates, which allowed invoice timing to be explored across regions and manufacturing sites
- Visual refinements improved readability. For example, small multiples reduced overlapping information and horizontal bar charts made transportation mode labels easier to read
- Quarterly aggregation made historical transportation spending easier to examine. This provided a clearer view of spending patterns rather than just showing individual shipment records

### Project Accomplishments

- Developed a business storyboard
- Identified transportation data requirements
- Used Python to analyze transportation activity across sites, regions, and modes
- Created an invoice delay variable
- Developed histograms, density plots, and time-series visualizations
- Aggregated invoice amounts into quarterly totals
- Built a Power BI data model connecting transportation transactions with manufacturing site and division data
- Built an interactive dashboard for transportation to analyze cost and delay
- Used a 12 month transportation cost forecast

## Conclusion

This project showed how business understanding, exploratory data analysis, and interactive visualization can be combined to analyze transportation cost estimation and do forecasting. The first part established the business problem and developed a plan through storytelling and storyboarding. The second part used Python to analyze transportation activity, calculate invoice delays, and find historical transportation spending patterns. The third part used Power BI to create an interactive dashboard that allows users to look at transportation expenses, analyze invoice timing, and predict future cost estimates. Although the project does not get rid of invoice delays or estimate the exact cost of every delayed shipment, it shows how historical transportation data can be analyzed and presented to support more informed budgeting decisions.

# How to View the Project

## Python Notebook

1. Download or clone the repository
2. Open the notebook in VS Code or Jupyter Notebook
3. Make sure the necessary Python packages are installed
4. Run all

The project uses:
- pandas
- NumPy
- Plotnine
- Jupyter Notebook

## Power BI Dashboard

Open the Power BI file in the Power BI Desktop app to view the interactive dashboard 

# References
- The project used OM 621 datasets and course materials
- The python analysis drew from the pandas.Grouper documentation website [pandas.Grouper documentation](https://pandas.pydata.org/docs/reference/api/pandas.Grouper.html)
- I also referenced the SEKO “About” page for the storyboarding part [SEKO About page](https://www.sekologistics.com/en/about/)
