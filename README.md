A Machine Learning project that groups mall customers based on their Annual Income and Spending Score using the K-Means Clustering Algorithm.

Project Overview
Customer Segmentation helps businesses understand customer behavior and divide customers into different groups for targeted marketing strategies.

This project uses:
Unsupervised Machine Learning
K-Means Clustering
Data Scaling
Data Visualization

Features
Upload and analyze mall customer dataset
Perform customer segmentation
Visualize customer groups using scatter plots
Apply feature scaling using StandardScaler
Use Elbow Method to determine optimal clusters
Interactive Streamlit web application

Technologies Used
Python
Streamlit
Pandas
Matplotlib
Scikit-learn
Dataset

Dataset Used:
Mall Customer Segmentation Data

Download Dataset:
Mall Customer Dataset on Kaggle

Machine Learning Concepts Used
K-Means Clustering
K-Means is an unsupervised machine learning algorithm used to group similar data points into clusters.

Feature Scaling
StandardScaler is used to normalize data before clustering.
Elbow Method
Used to find the optimal number of clusters.

Project Structure
customer-segmentation/
│
├── app.py
├── Mall_Customers.csv
├── requirements.txt
└── README.md

Installation
Clone Repository
git clone <your-github-repo-link>
Move to Project Folder
cd customer-segmentation
Install Requirements
pip install -r requirements.txt

Run Application
streamlit run app.py

Output

The application:
Displays dataset preview
Segments customers into clusters
Shows visualization of customer groups
Helps businesses identify customer categories

Business Interpretation
Cluster Type	Meaning
High Income + High Spending	Premium Customers
High Income + Low Spending	Careful Customers
Low Income + High Spending	Impulsive Buyers
Low Income + Low Spending	Low Value Customers

Future Improvements
Add interactive filters
Use 3D visualization
Add customer prediction
Deploy using Streamlit Cloud
Add downloadable reports
Deployment

Deploy easily using:
Streamlit Community Cloud
Render
Hugging Face Spaces

Author
Janhvi Bhurley

License

This project is open-source and available for educational purposes.
