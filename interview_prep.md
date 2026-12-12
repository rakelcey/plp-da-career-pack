# **Junior Data Analyst – Interview Preparation**

**Candidate:** Nancy Kibunga  
**Target Role:** Junior Data Analyst

## **PART 1: TECHNICAL INTERVIEW QUESTIONS AND ANSWERS**

### **1\. How do you clean and prepare a dataset before conducting analysis?**

I start by understanding the dataset, its structure, columns and data types. I then check for missing values, duplicate records, inconsistent formats and unusual values.

Using tools such as Python with Pandas, Excel or SQL, I investigate these issues and determine the appropriate way to handle them. For example, I may remove confirmed duplicate records, standardise date formats and investigate missing values before deciding whether to retain, replace or exclude them.

Finally, I validate the cleaned dataset by checking record counts, data types, ranges and consistency to ensure it is reliable for analysis.

### **2\. What is the difference between INNER JOIN and LEFT JOIN in SQL?**

An INNER JOIN returns only records that have matching values in both tables, while a LEFT JOIN returns all records from the left table and matching records from the right table.

For example, if I have Customers and Orders tables and want to retrieve all customers, including those who have never placed an order, I would use a LEFT JOIN. Customers without matching orders would still appear, with NULL values in the order columns.

Example:

```
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id
FROM Customers c
LEFT JOIN Orders o
    ON c.customer_id = o.customer_id;
```

### **3\. How do you choose the right data visualisation for a business problem?**

I first identify the question the business wants to answer and the type of data available.

For example:

* **Line charts:** To show trends over time, such as monthly sales.  
* **Bar or column charts:** To compare categories, such as product or regional sales performance.  
* **Pie or donut charts:** To show simple proportions when there are only a few categories.  
* **Maps:** To show geographical patterns, such as sales distribution across regions.

When developing a dashboard, I prioritise relevant KPIs, clear titles, appropriate chart types, consistent formatting and useful filters. The objective is to make the findings easy to understand and support decision-making without overwhelming the user.

### **4\. Tell me about a data analysis project where you used Python.**

One project I worked on was my PLP capstone, which examined climate variability and agricultural productivity across Africa between 2000 and 2022\.

The objective was to explore relationships between climate variables, particularly temperature and rainfall, and crop yields.

I used Python, particularly Pandas, to clean, combine and explore the datasets. I conducted exploratory data analysis to understand distributions, identify missing information and examine relationships between the variables.

The integrated dataset covered 54 African countries, 142 crops and approximately 50,505 records. I also used Looker Studio to present the findings in a dashboard.

The analysis showed weak negative correlations between crop yield and temperature, and between crop yield and rainfall. These results helped demonstrate that the relationships were not straightforward and that correlation alone could not establish causation.

### **5\. What is the difference between correlation and causation?**

Correlation describes a statistical relationship between two variables, meaning they tend to change in relation to each other.

Causation means that a change in one variable directly produces a change in another.

For example, in my agricultural productivity capstone, I examined the relationship between temperature, rainfall and crop yields. Although I observed negative correlations, this did not prove that changes in temperature or rainfall caused changes in crop yields.

Other factors, such as soil conditions, farming practices, crop varieties and agricultural inputs, may also influence productivity.

## **PART 2: BEHAVIOURAL INTERVIEW QUESTIONS – STAR METHOD**

### **STAR Story 1: Using data to improve training participation at Ajira Digital**

**Question:** Tell me about a time you used data to solve a problem or improve a process.

**Situation:**

As Centre Manager at the Ajira Digital training centre in Kagwe, I noticed that trainee attendance was inconsistent. Some learners attended regularly, while others dropped off after a few sessions. There were also differences in the modules learners were interested in and where they travelled from.

**Task:**

I wanted to understand learner attendance patterns, training preferences and geographical distribution so I could improve outreach, plan training activities and increase participation.

**Action:**

I used Excel to analyse attendance records across different training modules. I examined module preferences, male and female participation and the geographical distribution of learners.

I used these findings to identify areas with existing demand and potential catchment areas for outreach. I then engaged institutions and communities to reach more young people and improve awareness of the training opportunities.

**Result:**

The analysis helped me make more informed decisions about training schedules and outreach activities. It also helped diversify our reach and improve participation, supporting the centre in meeting its monthly targets.

### **STAR Story 2: Improving reporting efficiency at Learnovate Technologies**

**Question:** Tell me about a time you identified an inefficient process and improved it.

**Situation:** At Learnovate Technologies, operational and financial information was being tracked through manual reporting processes, making it time-consuming to consolidate information and monitor performance.

**Task:** I needed to improve how information was organised, tracked and presented to support operational reporting and decision-making.

**Action:** I used Excel and Power BI to organise operational data, automate parts of the reporting process and develop dashboards and visualisations that made key information easier to monitor and interpret.

**Result:** The improved reporting process reduced manual reporting time by approximately 30%, making information more accessible and supporting more efficient operational monitoring.

## **PART 3: ADDITIONAL QUESTIONS TO PRACTICE**

These are useful follow-up questions that may come up in a Junior Data Analyst interview.

### **1\. How do you handle missing data?**

I first determine how much data is missing and identify which columns are affected. I then investigate why the values are missing and whether they can be recovered from a reliable source.

Depending on the context, I may retain the records, replace missing values using an appropriate method or exclude records where necessary. I document the decision because handling missing data can affect the results of an analysis.

### **2\. What is the difference between WHERE and HAVING in SQL?**

WHERE filters individual rows before aggregation, while HAVING filters grouped results after a GROUP BY operation.

For example:

```
SELECT
    region,
    SUM(sales) AS total_sales
FROM Orders
WHERE order_status = 'Completed'
GROUP BY region
HAVING SUM(sales) > 100000;
```

Here, WHERE filters completed orders before aggregation, while HAVING selects regions whose total sales exceed 100,000.

### **3\. How would you investigate a sudden drop in sales?**

I would first confirm that the reported drop is genuine and not caused by missing or incomplete data.

I would compare sales across relevant periods and segment the results by product, region, customer group or sales channel to identify where the decline occurred.

I would then investigate possible contributing factors, such as changes in demand, pricing, stock availability or customer behaviour. Finally, I would communicate the findings and recommend areas for further investigation or action.

### **4\. What is a KPI, and why is it important?**

A Key Performance Indicator is a measurable value used to track progress towards a specific business objective.

For example, a training centre may monitor learner attendance, completion rates and employment outcomes. KPIs help management assess performance, identify gaps and make informed decisions.

### **5\. How do you communicate technical findings to non-technical stakeholders?**

I focus on the business question rather than the technical process. I use clear language, relevant visualisations and a few important metrics to explain what the data shows.

I also explain why the findings matter, what limitations exist and what actions the business could consider.

## **PART 4: INTERVIEW PREPARATION CHECKLIST**

Before an interview, I will ensure that I can:

* Explain my professional background and transition into data analysis.  
* Discuss my climate and agricultural productivity capstone from data collection through to dashboard presentation.  
* Explain SQL joins, filtering, grouping and aggregation.  
* Demonstrate practical understanding of Excel and Python with Pandas.  
* Explain how I clean, validate and analyse datasets.  
* Discuss two practical examples using the STAR method.  
* Communicate findings clearly to technical and non-technical audiences.  
* Explain the limitations of my analysis without overstating conclusions.

