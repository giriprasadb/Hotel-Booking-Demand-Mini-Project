# Hotel-Booking-Demand-Mini-Project
Data Analytics Mini Project using Excel, Power Query and Power BI.

## 1. Project Overview

- This mini project focuses on analyzing hotel booking data using Microsoft Excel, Power Query and Power BI.
- The objective is to explore booking patterns, customer behaviour, hotel performance and cancellation trends.
- Data preprocessing was performed using Excel Power Query, followed by data analysis and dashboard development in Power BI.

## 2. Dataset Selection

- Dataset Name: Hotel Booking Demand
- Domain: Hospitality and Tourism
- Raw Dataset:`hotel_bookings.csv`
- Cleaned Dataset:`hotel_bookings_cleaned.xlsx`
- Final Cleaned Records:87,396
- Number of Features:32
- Data Types: Numerical, categorical and date fields.

## 3. Tools and Technologies Used

- Microsoft Excel
- Power Query
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- GitHub

## 4. Data Preprocessing and Cleaning

The dataset was cleaned and prepared using Excel Power Query.

### Key Activities

- Explored and examined the raw hotel booking dataset.
- Identified duplicate records, missing values and data inconsistencies.
- Replaced errors in the children column with 0.
- Replaced NULL values in company, agent and country columns with "Not Provided".
- Removed duplicate records.
- Standardized text using Trim and Proper Case transformations.
- Converted reservation status date into the appropriate date format.
- Reviewed and validated column data types.
- Prepared the final cleaned dataset for Power BI analysis.

### Final Dataset

- Total records after cleaning: 87,396.
- Total columns: 32.
- The cleaned dataset was imported into Power BI Desktop for further analysis.

## 5. Power BI Dashboard Development

An interactive Power BI report was developed using the cleaned dataset.

### Report Pages

- **Booking Overview:** Overall booking performance, KPIs, monthly booking trends, hotel types and booking status distribution.
- **Customer & Market Analysis:** Customer types, market segments, distribution channels and country-wise booking analysis.
- **Stay & Revenue Analysis:** Average Daily Rate (ADR), booking lead time, length of stay and average guests per booking.
- **Cancellation Analysis:** Cancellation patterns by hotel type, customer type and market segment.
- **Cancellation Drivers:** Analysis using Key Influencers and Decomposition Tree visuals.
- **Booking Details:** Detailed booking records with drill-through functionality.
- **Executive Insights:** Key business findings, performance indicators and business recommendations.

## 6. Key Performance Indicators

- Total Bookings
- Canceled Bookings
- Cancellation Rate
- Average ADR
- Repeated Guests
- Total Guests
- Average Stay

## 7. Advanced Power BI Features

- Interactive page navigation.
- DAX measures for business calculations.
- Key Influencers visual.
- Decomposition Tree analysis.
- Drill-through functionality.
- Back navigation button.
- Interactive slicers and filters.
- Conditional formatting in booking details.

## 8. Key Business Findings

- The dataset contains 87,396 cleaned booking records.
- The overall cancellation rate is approximately 27.49%.
- City Hotels account for the higher absolute number of cancellations.
- Check-Out bookings represent the majority of reservations.
- Deposit type and other booking characteristics are associated with cancellation patterns.

## 9. Business Recommendations

- Review cancellation policies, particularly for non-refundable bookings.
- Monitor cancellation trends separately for City and Resort Hotels.
- Evaluate online and offline booking channel performance.
- Develop customer retention strategies to encourage repeat bookings.

## 10. Project Deliverables

- `hotel_bookings.csv` – Original raw dataset.
- `hotel_bookings_cleaned.xlsx` – Cleaned and preprocessed dataset.
- `Hotel_Booking_Demand_Analysis_Final.pbix` – Final interactive Power BI report.
- `README.md` – Project overview, preprocessing documentation and analysis details.

## 11. Conclusion

- This project demonstrates the use of Excel and Power Query for data preprocessing and Power BI for data analysis and visualization.
- The interactive dashboard provides insights into hotel booking trends, customer behaviour and cancellation patterns.
- The analysis helps identify important business patterns and supports data-driven decision-making.

## 12. Data Source

- Dataset: Hotel Booking Demand.
- Original dataset source:https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand.
