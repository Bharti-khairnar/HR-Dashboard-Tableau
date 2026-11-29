# HR-Dashboard-Tableau | Overview

An interactive **Tableau HR Analytics Dashboard** designed to provide leadership and HR teams with a comprehensive view of workforce headcount, demographics, employee performance, and compensation structures.

## 📊 Key Metrics & Insights

Based on the current dataset overview:
* **Total Active Employees:** 7,984
* **Total Hired:** 8,950
* **Total Terminated:** 966
* **Gender Split:** 54% Male | 46% Female
* **Workforce Distribution:** 70% Headquarters (HQ) vs. 30% Branches
* **Largest Department:** Operations (2,719 employees), followed by Sales (1,831) and Customer Service (1,489)


![Dashboard Screenshot](Images/Final_Dashboard.png )

## 🧩 Dashboard Architecture

The dashboard is divided into three primary analytical sections, all connected via interactive cross-filtering:

### 1. Overview (Left Panel)
* **Headcount KPIs & Trends:** Tracks Active Employees alongside sparkline area charts showing historical trends for Hires (teal) and Terminations (pink).
* **Department Breakdown:** Horizontal stacked bar chart ranking the 7 core departments (*Operations, Sales, Customer Service, IT, Marketing, Finance, HR*) by active vs. terminated headcount.
* **Geographic Distribution:** Filled map highlighting employee concentration across US states (including Michigan, New York, Pennsylvania, Illinois, North Carolina, etc.) paired with an **HQ vs. Branch** ratio bar.

### 2. Demographics & Performance (Top-Right Panel)
* **Gender Donut Charts:** Visualizes the male-to-female ratio across active and terminated statuses.
* **Education & Age Matrix:** Combines a summary bar chart of education levels (*High School, Bachelor, Master, PhD*) with a proportional circle grid breaking down age brackets (`<25`, `25–34`, `35–44`, `45–54`, `55+`).
* **Education & Performance Heatmap:** Cross-tabulates education levels against performance ratings (*Excellent, Good, Satisfactory, Needs Improvement*) to highlight talent distribution.

### 3. Income & Compensation (Bottom-Right Panel)
* **Education & Gender Dumbbell Chart:** Compares average salary gaps between male and female employees across different educational backgrounds (e.g., ~$63K for High School up to ~$86K+ for Master's/PhD).
* **Age & Salary Scatter Plot:** Maps job titles (such as *Finance Manager, IT Manager, HR Manager, Operations Analyst*) by average age and salary to identify pay bands and seniority trends.

## 🎛️ Interactive Features

* **Global Filters (Top Bar):** Filter the entire dashboard dynamically by **Gender**, **Status** (Active/Terminated), **Location**, and **Hiredate**.
* **Click-to-Filter Actions:** Clicking on any department bar, state on the map, gender ring, or demographic matrix cell automatically filters the rest of the dashboard to isolate specific workforce segments.

## 🛠️ Tools & Design Choices

* **Platform:** Tableau Desktop / Tableau Public
* **Chart Types Used:** KPI Cards, Area Sparklines, Stacked Bar Charts, Filled Maps, Donut Charts, Highlight Tables, Dumbbell Charts, and Scatter Plots.

## Contributing

Contributions are welcome! If you have any suggestions for improving the analysis or adding new features, feel free to fork this repository, make your changes, and submit a pull request.


## Acknowledgments

- Inspiration: "This analysis was inspired by the need for a better understanding of workforce productivity trends and talent performance."
- Data Source: 

## Feedback

If you have any feedback, questions, or concerns, please feel free to open an issue in this repository or contact ME at bhartisonawane30@gmail.com.

Thank you for using HR Analysis Tableau! Enjoy analyzing your sales data and discovering insights to improve your business.