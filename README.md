# Customer-Behavior-Analysis
An end-to-end analysis of 3,900 retail records using SQL (PostgreSQL), Python, and Machine Learning. Features data engineering, RFM-based segmentation (K-Means), and predictive modeling (Logistic Regression &amp; ANN) to identify high-value customers and optimize marketing strategies. Includes SQL queries and actionable business insights.

🛒 Consumer Shopping Behavior Analysis
📌 Project Overview
In a competitive retail landscape, data-driven decision-making is the difference between growth and stagnation. This project analyzes 3,900 customer transaction records to uncover behavioral trends, segment users, and predict high-value customers using a combination of SQL, Statistical Analysis, and Deep Learning.

🎯 Business Objectives:
•	Identify high-value and loyal customer segments.
•	Analyze the impact of discounts on purchase behavior.
•	Optimize marketing spend by identifying high-performing product categories (e.g., Clothing).
•	Predict customer value to drive personalized retention strategies.

🛠️ Tech Stack
•	Data Engineering: Python (Pandas, NumPy), SQLAlchemy
•	Database: PostgreSQL (Advanced SQL queries for business metrics)
•	Visualization: Matplotlib, Seaborn, Power BI
•	Machine Learning: Scikit-Learn (Logistic Regression, K-Means Clustering)
•	Deep Learning: TensorFlow (Artificial Neural Networks)

📊 Key Insights & Analytics
1. SQL Deep Dive
The project utilizes complex SQL queries to extract business intelligence:
•	Revenue by Gender: Identifying core demographic contributors.
•	Discount Effectiveness: Analysis showed that discounts did not significantly increase the average purchase value ($59.27 vs. $60.13), suggesting a need for a strategy pivot.
2. Customer Segmentation (K-Means)
Using K-Means clustering, we identified 4 distinct personas:
•	Cluster 0 (VIP): High-spending, regular frequency.
•	Cluster 1 (Budget): Lower spenders, annual cycle.
•	Cluster 2 (Seasonal): Quarterly buyers.
•	Cluster 3 (Low Engagement): One-off shoppers.

🤖 Predictive Modeling
We built a binary classifier to identify High-Value Customers.
Model	Accuracy	Key Advantage
Logistic Regression	78%	Highly interpretable features.
Neural Network (ANN)	80%	Better at capturing non-linear relationships.

🚀 Business Recommendations
•	Personalization: Target Cluster 0 with a premium "VIP" loyalty program.
•	Inventory Management: Increase stock and marketing for the Clothing category during the Fall season.
•	Payment Optimization: Since digital payments (Credit Card/PayPal) dominate, optimize the checkout UX for these methods.

📈 Future Roadmap
•	Implement a Recommendation System (Collaborative Filtering).
• Conduct Market Basket Analysis to find product associations.
•	Deploy the model as a Streamlit Web App for real-time predictions.


