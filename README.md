# OM-621-Assignments
This repository holds the assignments and projects created in "OM 621 Advanced Visual Analytics." In this class, we used Python and Power BI to create visuals for analyzing and communicating data.

Link to my OM 621 repository: https://github.com/NatCSMCC/OM-621-Assignments

### *Note:*
#### If you have trouble seeing the images, right click on one and select "Open image in new tab"

## Executive Summary:
This ...

## Assignment 1:
this assignment was a writing prompt. Even if the project revolves around technical elements like coding, it is important to put your ideas into a way that’s easy to understand and track before getting into the actual programming. That’s where the 3 minute story and big idea come in. Story boarding is a great way to map out and plan your logic. I like to write down in plain English what my plan is for each goal before actually attempting it to remind myself why it’s important and what I’m really aiming to do
   
## Assignment 2: 
In this assignment, I used ... to make visualizations that... Each question ultimately had the goal of answering...Number 4 I didn’t finish. This is ok! It’s a work in progress. You can go back and keep brainstorming problems you weren’t able to solve in the past. What is important is that you keep learning and growing from your mistakes! I’m still working on this and when I can, I will update this problem! Deadlines are important to keep in mind but if a deadline is missed, we can still learn from what we missed and that will make us better analysts and critical thinkers. The overall goal of number when i complete it will be to....

Prioritizing certain details in a visualization can help us identify patterns in the data.

----
Due to time constraints, Question 4 was not completed as part of the original analysis. The primary focus of the project remained the delay distribution analysis and transportation cost forecasting components developed in Questions 3 and 5. Future work could extend the analysis by examining delay distributions across transportation modes and identifying potential differences between transportation methods
----

## Assignment 3:
This was a PowerBI focused task. PowerBI, like python, can be used to demonstrate data analysis through visuals. PowerBI is a drag and drop format versus exclusibely writing code. Both have their uses and it is important to be able to use both depending on your goal. For what I analyzed and created in this task, PowerBI was necessary. This dashboard uses historical invoice amounts to forecast future transportation cost.

-----------
## Executive Summary

The project began by defining the transportation cost estimation problem and identifying stakeholder needs.

After establishing the business context, transportation shipment and invoice data were analyzed using Python to explore transportation activity, quantify invoice delays, and investigate forecasting patterns.

The final phase of the project transformed these findings into an interactive Power BI dashboard that allows stakeholders to explore transportation costs, delays, and forecasts.

#Steps for 

## Step 1: Business Understanding and Storytelling

Corresponds to: Assignment 1

Include:

3-minute story

Revise your original story using the professor's feedback.
Focus on transportation cost estimation rather than assuming suppliers or software caused the delays.

Storyboard

Include an image of your original storyboard.
Briefly explain what it illustrates.

Data Requirements

Explain what information you initially expected to need to address the problem.

This is an important section because Milestone IV explicitly emphasizes the 3-minute story and storyboard.


# Power BI Dashboard Development
The final stage of the Transportation Cost Estimation and Forecasting project involved creating an interactive dashboard in Microsoft Power BI. This assignment used three related datasets containing transportation transactions, manufacturing site information, and division information. Although similar to the dataset used for the Python analysis, the transportation data was not identical.
The dashboard was developed through data preparation, data modeling, and visualization to help stakeholders understand transportation spending, invoice delays, and forecasting patterns.
1. Data Preparation and Modeling
The three datasets were imported into Power BI and transformed using Power Query. Transportation mode descriptions were reformatted to make them easier to understand in charts and legends.
Relationships were created between the transportation transactions, manufacturing sites, and divisions. These relationships allowed transportation costs and delays to be analyzed using additional information, such as manufacturing city and division name.
A new Delay column was also created using DAX to calculate the number of days between the shipping date and invoice date.
2. Transportation Cost Overview
This page provides a general overview of transportation expenses and average invoice delays.
The cost and delay summaries are organized by manufacturing city, allowing users to compare different locations. A clustered bar chart displays transportation costs by mode and region, making it easier to compare spending across transportation categories.
A year slicer allows users to examine the information for different time periods.
3. Delay Analysis
This page focuses on understanding how invoice delays differ across transportation modes.
The bar chart compares average delays by transportation mode, while standard deviation error bars indicate how much delays vary. Histograms provide another perspective by showing the distribution of invoice delays rather than only their averages.
Filters for manufacturing city, division, and year allow users to explore delay patterns for specific parts of the company.
4. Forecasting by Mode
This page addresses the original business challenge of estimating transportation costs when invoices are received late.
A time-series line chart displays historical monthly transportation costs alongside a 12-month forecast. The forecast incorporates 12-month seasonality to account for possible recurring patterns in transportation spending.
A 95% confidence interval illustrates the uncertainty associated with the forecast. Filters allow users to examine transportation cost patterns across different manufacturing cities, divisions, and transportation modes.
5. Data, Terms, and Definitions
The final page provides background information about the project, data sources, and terminology used throughout the dashboard. An information button on the analytical pages allows users to access these explanations.
Overall Purpose
Together, the dashboard pages allow users to examine transportation spending, understand invoice delay patterns, and explore forecasts of future transportation costs. This supports the project's overall objective of improving cost visibility and helping stakeholders make more informed budgeting decisions.


<img src="./img/overview.png" alt="" width="500">

<img src="./img/forecasting.png" alt="" width="500">

<img src="./img/delay.png" alt="" width="500">

<img src="./img/definitions.png" alt="" width="500">

<img src="./img/modelview.png" alt="" width="500">

Power BI
ETL
data model
dashboard
forecast page
delay page

Key Findings

conclusion

----
This project demonstrated how transportation and invoice data can be analyzed to understand delay patterns and support transportation cost forecasting. Through Python and Power BI, historical transportation records were transformed into visualizations and dashboards that provide greater visibility into transportation spending.
----
