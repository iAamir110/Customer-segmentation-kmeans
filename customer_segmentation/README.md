# Customer Segmentation using K-Means Clustering

## Project Overview

This project applies **K-Means Clustering** to segment customers based on their demographic and spending behavior.

The goal is to identify distinct customer groups that can help businesses improve marketing strategies, customer retention, and personalized promotions.

---

## Objectives

- Clean and preprocess customer data
- Perform Exploratory Data Analysis (EDA)
- Visualize customer behavior patterns
- Apply K-Means Clustering
- Determine the optimal number of clusters
- Analyze customer segments
- Generate business insights and recommendations

---

## Dataset Information

The dataset contains customer information including:

| Feature | Description |
|----------|-------------|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Customer spending behavior score |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Project Workflow

### Data Loading

- Import dataset
- Inspect structure and data types

### Data Cleaning

- Check missing values
- Remove duplicates
- Handle outliers

### Exploratory Data Analysis

- Age Distribution
- Gender Distribution
- Annual Income Distribution
- Spending Score Distribution
- Correlation Analysis

### Feature Scaling

- Standardize numerical features
- Prepare data for clustering

### Customer Segmentation

- Apply K-Means Clustering
- Use Elbow Method to find optimal K
- Evaluate clusters using Silhouette Score

### Cluster Analysis

- Identify customer groups
- Compare income and spending patterns
- Interpret customer behavior

---

## Visualizations

The project includes:

- Histograms
- Count Plots
- Box Plots
- Correlation Heatmap
- Elbow Method Curve
- Cluster Scatter Plots

---

## Machine Learning Model

### K-Means Clustering

K-Means was used to group customers into similar segments based on their characteristics.

**Evaluation Metrics:**

- Elbow Method
- Silhouette Score

---

## Key Findings

- Customers can be grouped into distinct segments.
- Spending behavior varies significantly across income levels.
- High-income customers are not always high spenders.
- Different customer groups require different marketing strategies.

---

## Business Recommendations

### High-Value Customers

- Loyalty programs
- Exclusive offers
- Premium services

### Potential Customers

- Personalized promotions
- Targeted marketing campaigns

### Low-Spending Customers

- Discount campaigns
- Engagement strategies

---

## Project Structure

```text
Customer-Segmentation/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Customer_Segmentation_Analysis.ipynb
│
├── reports/
│   └── Customer_Segmentation_Report.pdf
│
├── images/
│   ├── elbow_method.png
│   ├── clusters.png
│   └── distributions.png
│
├── requirements.txt
├── README.md
└── LICENSE

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Results

### Elbow Method

![Elbow Method](images/elbow_method.png)

### Customer Segments

![Customer Segments](images/customer_clusters.png)

```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-segmentation-kmeans.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook
```

Open:

```text
Customer_Segmentation_Analysis.ipynb
```

---

## Sample Results

Add screenshots here:

- Elbow Method
- Customer Clusters
- Income vs Spending Visualization

---

## Skills Demonstrated

- Data Cleaning
- Data Visualization
- Exploratory Data Analysis
- Feature Scaling
- Unsupervised Learning
- K-Means Clustering
- Business Insight Generation

---

## Author

**Aamir Wali**

Data Science & Machine Learning Enthusiast

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

---

⭐ If you found this project useful, consider giving it a star.