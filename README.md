# Transportation-Cost-Forecasting-in-Python-and-Power-BI---OM621

## Instructions for Use
After downloading the project files, you will have access to the original business case, transportation dataset, Jupyter notebook, and Microsoft Power BI dashboard. Open the project folder in VSCode to access the Python analysis. To explore the interactive dashboard, open the .pbix file using Microsoft Power BI Desktop.

## Introduction
This project focuses on transforming transportation transaction data into useful budgeting information and forecasting tools. To start, we had to choose a company that would benefit from this type of analysis, so we chose Cost Plus World Market as an example. Having worked for them in the past, I know they rely on third-party transportation companies to ship goods to customers' homes and distribute inventory between locations. In the scenario we were given, we were hired by the director of supply chain to help solve a problem where items are delivered, but invoices are not received until days or weeks later. This makes budgeting and tracking transportation costs across divisions extremely difficult. It is important for the director of supply chain and the managers who work with them to understand how much is being spent, when invoices are expected, and how much should be budgeted for future costs.

## Understanding the Business Problem
Before working with the data, we first had to understand who would be using our analysis, what information they needed, and how we could communicate that information effectively. To do this, I specified the Who, What, and How of this business problem.

| Context | Description |
| --- | --- |
| Who | The director of supply chain at Cost Plus World Market, as well as transportation, finance, procurement, and fulfillment managers. |
| What | A better understanding of transportation costs, invoice delays, and how much should be budgeted across different divisions. |
| How | An interactive transportation cost forecasting dashboard that allows managers to explore historical data and forecasted expenses. |

Understanding our audience is important because each department may utilize transportation data differently. While the finance department may be more interested in budgeting for future expenses, transportation managers may be more interested in identifying which transportation modes have the longest invoice delays.

To practice pitching our proposed solution to the problem, we developed a three-minute pitch and storyboard that outlined what we would develop. The main idea is that although an organization cannot control when a transportation company sends an invoice, it can control what it does with the information it already has. My storyboard helped establish the information I wanted to communicate to the company through our analysis, visualizations, and dashboard. This included historical transportation costs, invoice delay distributions, forecasting, and the ability to break down information by division.

![storyboard](/assets/img/storyboard.png)

## Dataset
The initial dataset provided contained 208,799 rows and eight features representing transportation transactions from 2022 through 2024. The dataset includes the following features:

| Feature | Metadata Description |
| --- | --- |
| `site` | Four character manufacturing site identification code |
| `mode` | Primary mode of transportation |
| `division` | Business division associated with the transportation transaction |
| `region` | Transportation region including AMER, APAC, and EMEA |
| `destination` | Destination city of the shipment |
| `shipping_date` | Date the shipment was sent in Year-Month-Day format |
| `invoice_date` | Date the invoice was received in Year-Month-Day format |
| `usda_invoice_amount` | US dollar adjusted invoice amount |

The `mode` feature contains nine transportation categories:
- Expedited Air
- Standard Air
- Full Container Load
- Less Than Container Load
- Full Truck load
- Less Than Truck Load
- Parcel Ground
- Parcel Air
- Other

When developing the original business case, we identified 13 features that we believed would be useful for this analysis. Although the dataset we received did not include all of these features, it contained the information necessary to explore historical transportation costs and invoice delays. To develop the final dashboard, we were provided with a similar transportation dataset along with two additional datasets containing information about manufacturing sites and business divisions. This allowed us to provide more meaningful breakdowns using site city names and division names instead of identification codes.

## Packages and Software
The Python packages and software used include:
- Pandas: Used for data cleaning, transformation, aggregation, and analysis.
- Plotnine: Used to create and refine visualizations using the grammar of graphics.
- Microsoft Power BI: Used to create an interactive dashboard for information and forecasting.
- Power Query: Used to extract, transform, and load datasets into Power BI.
- DAX: Used to create calculated columns for analysis in Power BI.

## Data Cleaning and Transformation

### Missing Values
Before exploring the transportation data, we first had to evaluate the dataset for any irregularities or missing information. Using the `.isna().sum()` function, we were able to determine which features contained missing values.

| Feature | Missing Values | Percentage Missing |
| --- | --- | --- |
| `site` | 8,250 | 3.95% |
| `mode` | 642 | 0.31% |
| `division` | 22,956 | 10.99% |

The largest concern is the division column, with it missing almost 11% that won't help with forecasting transportation costs across the divisions. Removing all observations with missing values would create significant data loss. Because of this, we decided to leave it empty and filter out the missing data for certain visuals. 

### Cleaning and Formatting
When evaluating the data types of each feature, we could see that both shipping_date and invoice_date were formatted as objects. To perform calculations using these two features, we first had to convert them to datetime using the `pd.to_datetime()` function.

### Calculating Invoice Delay
Since we are analyzing invoice delay and it is not a given feature, we need to create a delay column. We used the calculation below to create the new feature:

**Invoice Delay = Shipping Date - Invoice Date**

Now that we have a calculated feature, we can see its distribution across transportation modes, manufacturing sites, and regions. 

## Exploratory Data Analysis in Python
Before getting started on the dashboard, we first wanted to understand the data and see which features would be most useful for forecasting. Using Plotnine, we created a base layer for the visualizations with the information needed, then applied refinements to reduce clutter, make information clear, and draw attention to important data. 

### Transportation Tasks by Site and Mode
We started our analysis by looking at which manufacturing sites and transportation modes are being used the most. Using bar charts, we were able to compare the number of transportation tasks associated with each manufacturing site by region to determine if there is any differences in transportation activity.

![region_site_count](/assets/img/region_site_count.png)

From this chart we can see that the manufacturing site US77 had the highest number of tasks. Then we looked at transportation tasks by mode they are transported.

![mode_count](/assets/img/mode_count.png)

Less than truck load was the most utilized transportation mode while truck load was a close second. For these visualizations, we flipped the coordinates to make categorical labels easier to read, utilized the minimal theme to reduce unnecessary clutter, and sorted transportation modes by their frequency.

### Distribution of Invoice Delay
After creating the delay feature, we wanted to understand if there were differences in how long it took to receive invoices across different regions and manufacturing sites. To do this, we created histograms to compare the frequency of invoice delays.

![delay_region](/assets/img/delay_region.png)

From the histogram you can see that the Americas have the highest count of invoices, but not necessarily the longest delays. All three regions have similar distribution of delay.

![delay_site_count](/assets/img/delay_site_count.png)

Delay by site shows that almost all divisions experience the same delay. This tells us that no matter where the packages are going, there is a delay in the receipt of an invoice.

### Relationship Between Invoice Delay and Cost
Another important question for this analysis was whether more expensive transportation invoices were associated with longer invoice delays. Using scatterplots, we explored the relationship between invoice delay and invoice amount. With over 200,000 observations in the original dataset, it was difficult to identify any patterns without making refinements to the visualization. We also utilized faceting to break down the relationship by manufacturing site and region.

![delay_dollar_site_region](/assets/img/delay_dollar_site_region.png)

Although the visualization suggested that more expensive invoices could be associated with longer delays, the large amount of variation made it difficult to determine the strength of this relationship from the chart alone.

### Invoice Delay by Transportation Mode
To better understand which transportation modes were contributing to the invoice delay problem, we created a boxplot comparing the distribution of delays across each transportation mode.

![delay_by_site](/assets/img/delay_by_site.png)

Looking at the boxplots, we were able to see that Parcel Ground and Parcel Air had relatively little variation in their invoice delays, while container transportation had much longer and more variable delays. Less Than Container Load was particularly important because of the large range of time it could take to receive an invoice. These findings helped us determine that transportation mode was an important feature to include in our final dashboard, as managers could benefit from understanding which modes have the longest and most unpredictable invoice delays.

### Transportation Costs by Mode
With a better understanding of invoice delays, we were able to focus on historical transportation costs to see how useful it will be for forecasting. We first created a line chart using the shipping date and invoice amount for each observation. Although line charts are generally useful for looking at data over time, the large number of transportation transactions made it difficult to identify any meaningful patterns. To improve this visualization, we created a new dataframe that aggregated transportation costs by month and mode using this code snippet:

![mode_agg](/assets/img/mode_agg.png)

Using small multiples, we were able to create an individual time-series visualization for each transportation mode. This made it easier to compare the historical costs and identify which transportation modes were contributing the most to the overall patterns.

![invoice_by_mode](/assets/img/invoice_by_mode.png)

From this visualization we were able to tell:
- Full Container Load and Less than Container Load contributed the most to monthly transportation costs.
- Seasonal decreases in transportation cost are noticeable in container transportation.
- Transportation modes with longer invoice delays were the largest contributors to overall transportation costs.
- Not all transportation modes have the same spending patterns.

These findings will help with the development of our interactive dashboard and forecast since it tells us we should be budgeting by transportation mode and which modes will have the longest delays for invoices. 

## Power BI Dashboard
After exploring the transportation data and identifying the features that were most important for our analysis, we were able to bring everything together into an interactive Microsoft Power BI dashboard. The purpose of this dashboard was to provide a solution to the original business problem by allowing the director of supply chain and other managers to explore transportation costs, understand invoice delays, and forecast future transportation expenses.

### ETL and Data Modeling
Before we can create the dashboard, we first had to extract, transform, and load the three datasets given to us. Unlike the single previous dataset we had, we now have:

| Dataset | Purpose |
| --- | --- |
| Transportation Data | Contains all original features from the analysis |
| Site Data | Provides additional information about manufacturing sites, including their city name. |
| Division Data | Provides the division name |

When editing the transportation data, we had to change the formatting of the transportation mode descriptions. Many of the original values contained underscores or abbreviated words that would not be helpful when presenting our findings to managers. For example, `less_truck_load` was changed to Less Than Truck Load. This made the categories easier to understand when used in visualizations throughout the dashboard. Both the site data and transportation datasets had missing values that we replaced with `Unknown` to help with visualizations. 

![data_model](/assets/img/data_model.png)

Lastly, we connected the transportation data to the site and division datasets through their identification codes. Because of this we were able to utilize more descriptive information throughout our dashboard.

### Overview Page

![overview](/assets/img/overview.png)

The overview page was created to provide managers with a general understanding of transportation costs and invoice delays without having to explore the more detailed sections of the dashboard. The information on this page includes:
- Total transportation cost by manufacturing site.
- Invoice delay by manufacturing site.
- Total transportation cost by transportation mode and region.
- A year slicer to look at data from 2022-2024.

The main visualization on this page is a clustered bar chart that compares transportation costs across transportation modes and regions. Using the year slicer, managers can also explore how transportation expenses have changed over time and identify which transportation modes or regions are contributing the most to overall expenses.

### Delay Analysis

![delay_analysis](/assets/img/delay_analysis.png)

The delay analysis page was created to provide a more detailed understanding of how long it takes to receive transportation invoices. During our exploratory analysis, we found that invoice delays varied across transportation modes. To communicate this information through our dashboard, we included a bar chart of invoice delays by transportation mode and a series of histograms using small multiples. The histograms were created by grouping invoice delays into bins and separating the visualizations by transportation mode. This allows managers to compare the shape and variation of each distribution without having to interpret multiple overlapping categories.

To make the dashboard more interactive, we included slicers for manufacturing site, business division, and year. These slicers allow managers to explore the invoice delays associated with specific areas of the organization. Understanding both the typical delay and the variation in invoice delays is important because some transportation modes may have relatively predictable invoicing times, while others may be more difficult to account for when budgeting.

### Forecasting by Mode

![forecasting_by_mode](/assets/img/forecasting_by_mode.png)

The forecasting page was created to address one of the main objectives of our original business case, forecasting future transportation costs. The main visualization on this page is the total transportation cost by month line chart with a seasonal forecast. The forecast settings used include:

| Setting | Value |
| --- | --- |
| Forecast Length | 12 Months |
| Seasonality | 12 Months |
| Confidence Interval | 95% |
| Forecast Line | Dashed |

The forecast line was formatted differently from the historical transportation cost line to make it easier for managers to differentiate between actual and predicted expenses. We also included slicers for manufacturing site, business division, and transportation mode. This allows managers to adjust the forecast based on the information that is most relevant to their department rather than having to rely on a single forecast for the entire organization. A table was also included to provide a more detailed breakdown of historical transportation costs by year, month, transportation mode, manufacturing site, business division, and region.

### Data, Terms, and Definitions

![data_terms_definitions](/assets/img/data_terms_definitions.png)

The final page of our dashboard was created to provide additional context for anyone utilizing it. This page includes an overview of the project, information about the data sources, a glossary of important terms, and contact information. Since the dashboard is intended to be utilized by multiple departments, it is important that everyone has the same understanding of the information being presented. An information button was included throughout the dashboard so users can easily access these definitions without having to search for them.

## Results
Throughout this project, we were able to transform a large dataset of transportation transactions into meaningful information that can be used to support budgeting and forecasting decisions. Using what we found in the exploratory analysis, we were able to create a tool that provides managers with access to historical transportation expenses, delay distributions, and a 12-month forecast. Although the dashboard provides a better understanding, there is still limitations to the information we want to use. The original dataset did not include individual shipment identification numbers, invoice payment dates, transportation companies, or the products being shipped. Having access to this information would allow us to further break down transportation expenses and potentially identify more specific reasons for invoice delays.

Some future improvements could be:
- Tracking shipments that have not yet received an invoice.
- Estimating the expected invoice amount for individual outstanding shipments.
- Comparing estimated transportation costs to the actual amount.
- Incorporating additional information about what is being shipped.

This information could allow organizations to start estimating the financial impact of individual shipments before their invoices are received.

The purpose of this project was to take everything we learned about storytelling with data, visual analytics, data transformation, and business intelligence and bring it together to solve a realistic business problem. Although we cannot control when a third-party transportation company sends an invoice, we can control how we utilize the information we already have.

## References
- pandas development team. (n.d.). pandas.Grouper. pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.Grouper.html
- Ta, L. (2012, October 8). How do you specifically order ggplot2 x axis instead of alphabetical order? Stack Overflow. https://stackoverflow.com/questions/12774210/how-do-you-specifically-order-ggplot2-x-axis-instead-of-alphabetical-order
- mikebmassey. (2012, July 31). Formatting dates on X axis in ggplot2. Stack Overflow. https://stackoverflow.com/questions/11748384/formatting-dates-on-x-axis-in-ggplot2