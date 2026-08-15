# 📊 Power BI Dashboards Portfolio

Welcome to my **Power BI Dashboards Portfolio**! 🚀
This repository contains a growing collection of interactive dashboards created using **Microsoft Power BI**. Each dashboard is designed to analyze data, identify trends, and present meaningful business insights through clean and interactive visual reports.

---

## 📌 About This Repository

This repository is a collection of Power BI dashboard projects based on different datasets and business use cases.
The goal of this repository is to showcase my skills in **data cleaning, data modeling, DAX, visualization, dashboard design, and business intelligence reporting**.

I will continue adding more Power BI dashboards to this repository as I work on new projects. 📈✨

---

## 📂 Current Dashboards

| No. | Dashboard Name | File Name | Description |
| --- | --------------- | ---------- | ------------ |
| 1 | ✈️ IndiGo Analysis Dashboard | `IndiGo Analysis.pbix` | Airline data analysis dashboard focused on travel and performance insights. |
| 2 | 🎵 Spotify Dashboard | `Spotify DashBoard.pbix` | Music streaming dashboard focused on songs, artists, and listening trends. |
| 3 | 🛒 Store Sales Dashboard | `Store Sales.pbix` | Sales analysis dashboard focused on revenue, product performance, and business trends. |
| 4 | 🌍 Global Sales Analysis Dashboard | `Global_Sales_Analysis.pbix` | Two-page executive sales dashboard analyzing global revenue, profit, and returns across regions, categories, and customer segments. |
| 5 | 🏥 Hospital Analysis Dashboard | `Hospital_Analysis_Dashboard.pbix` | Two-page healthcare analytics dashboard covering patient volume, cost, satisfaction, and clinical quality metrics. |

---

### 🌍 Global Sales Analysis Dashboard — Details

A 2-page executive sales dashboard built for global performance tracking.

**Page 1 — Executive Overview**
- KPI cards: Total Net Sales, Total Net Profit, Total Orders, Total Customers, Total Quantity Sold
- Monthly Net Sales Trend (line chart)
- Sales by Category (bar chart, Top 5)
- Sales by Region (100% stacked bar chart)
- Sales by Sales Channel (donut chart)
- Sales by Customer Segment (clustered column chart)
- Top 10 Products by Net Sales (bar chart)
- Slicers: Year, Region, Category, Customer Segment, Sales Channel, Return Status

**Page 2 — Profit and Returns**
- Profit by Category (bar chart)
- Sales vs. Profit Margin by Product (scatter chart, bubble size = quantity)
- Discount Rate vs. Profit Margin (waterfall chart)
- Return Reasons breakdown (Top 10, bar chart)
- Synced slicers across both pages: Year, Region, Category, Customer Segment, Sales Channel, Return Status

**Data fields used:** Net_Sales, Net_Profit, Quantity, Order_Date, Order_ID, Customer_ID, Category, Region, Sales_Channel, Customer_Segment, Return_Status, Return_Reason, Discount_Rate, Profit_Margin, Product_Name

**Resume bullet:**
> Built a 2-page Global Sales Analysis dashboard in Power BI tracking net sales, profit margin, and returns across regions, categories, and customer segments, using scatter and waterfall charts to surface the relationship between discounting and profitability.

---

### 🏥 Hospital Analysis Dashboard — Details

A 2-page healthcare analytics dashboard covering operational and clinical performance.

**Page 1 — Overview**
- KPI cards: Total Patients, Total Charges, Avg Length of Stay, Avg Satisfaction
- Encounters by Department (bar chart)
- Visit volume by admission type (donut chart)
- Slicers: Region, Year, Department, Insurance Type

**Page 2 — Clinical Quality**
- KPI cards: Mortality Rate, Readmission Rate, Infection Rate, Avg Satisfaction
- Readmission Rate by Diagnosis Category (column chart)
- Satisfaction by Department (clustered bar chart)
- Emergency/Admission Type breakdown (100% stacked column chart)
- Pivot table view of visit-level detail
- Slicers: Severity, Outcome, Region, Year

**Data fields used:** Patient_ID, Visit_ID, Department, Diagnosis, Admission_Type, Severity, Outcome, Length_of_Stay_Days, Treatment_Cost, Lab_Charges, ER_Wait_Minutes, Infection_Flag, Readmission_Flag, Patient_Satisfaction, Insurance_Type, Region, Year

**Resume bullet:**
> Built a 2-page Hospital Analytics dashboard in Power BI tracking patient volume, cost, and length of stay alongside clinical quality KPIs (mortality rate, readmission rate, infection rate), with drill-through slicers by department, severity, and diagnosis category.

---

## 🆕 More Dashboards Coming Soon

This repository will be updated with more Power BI dashboard projects in the future. 🚀

Upcoming dashboard ideas may include:

* 👥 HR Analytics Dashboard
* 💰 Financial Analysis Dashboard
* 🛍️ Ecommerce Dashboard
* 🎓 Student Performance Dashboard
* 📦 Supply Chain Dashboard
* 📊 Marketing Campaign Dashboard

---

## 🧰 Tools & Technologies Used

* 📊 Microsoft Power BI
* 🔄 Power Query
* 🧮 DAX
* 📁 Excel / CSV Data Sources
* 📌 Data Modeling
* 📈 Data Visualization
* 🧹 Data Cleaning & Transformation
* 🎨 Dashboard UI Design

---

## ✨ Key Features

* 📌 Interactive dashboards
* 📊 KPI cards and business metrics
* 📈 Charts, graphs, and trend analysis
* 🔎 Slicers and filters for data exploration
* 🧮 DAX measures and calculated columns
* 🔄 Power Query transformations
* 📁 Multiple dataset-based projects
* 🎨 Clean and user-friendly dashboard design
* 💡 Insightful business reporting

---

## 📸 Dashboard Previews

You can add screenshots of dashboards here:

```md
![Dashboard Preview](images/dashboard-preview.png)
```

For multiple dashboards, you can use:

```md
![IndiGo Dashboard](images/indigo-dashboard.png)

![Spotify Dashboard]([images/spotify-dashboard.png](https://drive.google.com/file/d/1xr7jE1c5THf1Hdr4-cwuJ4HQkEl_N9Dq/view?usp=sharing))

![Store Sales Dashboard]([images/store-sales-dashboard.png](https://drive.google.com/file/d/1rGaUUGOthegbxrWFtatvAkYuAlNImFvH/view?usp=sharing))

![Global Sales Dashboard]([images/global-sales-dashboard.png](https://drive.google.com/file/d/1os5D7KomYZ_g38aD7J4Neirxbp5e9l5F/view?usp=sharing))

![Hospital Analysis Dashboard]([images/hospital-analysis-dashboard.png](https://drive.google.com/file/d/1X64ZV2aoiPqorXIm5E94X3rhMUaI2lY8/view?usp=sharing))
```

Create an `images` folder in this repository and upload dashboard screenshots there.

---

## 📁 Repository Structure

```text
Power-BI-DashBoards/
│
├── IndiGo Analysis.pbix
├── Spotify DashBoard.pbix
├── Store Sales.pbix
├── Global_Sales_Analysis.pbix
├── Hospital_Analysis_Dashboard.pbix
├── README.md
└── images/
    ├── indigo-dashboard.png
    ├── spotify-dashboard.png
    ├── store-sales-dashboard.png
    ├── global-sales-dashboard.png
    └── hospital-analysis-dashboard.png
```

As more dashboards are added, this structure will be updated. 📂✨

---

## 🚀 How to Use

1. Clone this repository:

```bash
git clone https://github.com/Rohan240502/Power-BI-DashBoards.git
```

2. Open the `.pbix` file using **Power BI Desktop**.

3. Explore the dashboard using slicers, filters, charts, and visuals.

4. Analyze the insights and customize the reports as needed.

---

## 🎯 Purpose of This Repository

The main purpose of this repository is to showcase my learning and practical skills in Power BI and Business Intelligence.

Through these dashboards, I demonstrate my ability to:

* 📊 Create interactive Power BI dashboards
* 🧹 Clean and transform raw data
* 📌 Build proper data models
* 🧮 Use DAX for calculations and measures
* 📈 Design meaningful charts and reports
* 💡 Generate useful insights from data
* 🎨 Present data in a professional and easy-to-understand way

---

## 🧠 Skills Demonstrated

* 📊 Power BI Dashboard Development
* 🔄 Power Query Editor
* 🧮 DAX Measures
* 📌 Data Modeling
* 🧹 Data Cleaning
* 📈 Data Visualization
* 🎯 KPI Reporting
* 💡 Business Intelligence
* 📊 Analytical Thinking
* 🎨 Dashboard Design

---

## 📌 Future Improvements

* 📸 Add dashboard screenshots
* 🔗 Add live Power BI report links
* 📄 Add separate README files for each dashboard
* 📊 Add more domain-based dashboard projects
* 🧮 Add advanced DAX calculations
* 📁 Organize dashboards into folders
* 📝 Add datasets and project explanations
* ⭐ Improve dashboard design and storytelling

---

## 🤝 Connect With Me

* 💼 LinkedIn: [Linkedin](https://www.linkedin.com/in/rohan-yadav-9ba514249/)
* 🧑‍💻 GitHub: [Rohan240502](https://github.com/Rohan240502)
* 📧 Email: rohan.yadav.dev@gmail.com

---

## ⭐ Support

If you like this repository, please give it a ⭐ on GitHub.
It motivates me to keep learning, building, and sharing more Power BI dashboard projects! 😊

---

## 📜 License

This project is open-source and available for learning and portfolio purposes.
