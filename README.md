# HR Attrition Analysis | Power BI

A Power BI report that looks at which employee factors are associated with higher attrition (employees leaving) in an HR dataset.

## Important note about the data

This is the IBM HR Analytics Employee Attrition dataset from Kaggle. It is **fictional data created by IBM data scientists for training**. It is not real IBM employee data.

The results below show **associations in this dataset**. They do not show that overtime, travel or pay *cause* people to leave. Results could be different in another company's data.

## Dataset

- Source: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset
- Size: 1,470 employee records
- Columns used include: Age, Department, MonthlyIncome, BusinessTravel, OverTime, Attrition

## Tools and skills

- Power BI Desktop
- Power Query (loading and checking data)
- Stacked column and 100% stacked column charts
- Pie chart
- Count vs. Average aggregation

## What I did

1. Loaded the CSV with Get Data and checked it in Power Query, then Close & Apply.
2. Built a stacked column chart of attrition by department.
3. Noticed that raw counts mislead (R&D has more leavers simply because it has more people). I converted the chart to **100% stacked** to compare rates fairly.
4. Compared attrition against travel frequency and overtime, and compared average monthly income for leavers vs. stayers.
5. Added a pie chart for the overall split.

## Key results (training data)

1. **Overall attrition: 16.12%** of the 1,470 records are labeled Attrition = Yes.
2. **Department:** Sales has the highest attrition rate of the three departments.
3. **Business travel:** attrition is about 25% for frequent travelers, about 15% for rare travelers, and under 8% for non-travelers.
4. **Monthly income:** employees who left have a lower average income (about 4.7K) than those who stayed (about 6.8K).
5. **Overtime (strongest association):** about 30% attrition for people working overtime vs. about 10% for those who don't, roughly 3 times higher.

## What I learned

- Percentages (100% stacked) are fairer than counts when groups have different sizes.
- Two of my own hypotheses turned out to be wrong when I tested them, so testing beats guessing.
- Say what the data shows: association, not cause, and in training data, not a real company.


## Author

Tarig Siddig | Computer Science graduate, aspiring data analyst


![HR Attrition Dashboard](hr-dashboard.png)
