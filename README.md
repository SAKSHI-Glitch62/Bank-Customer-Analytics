
📊 Bank Customer Analytics – Exploratory Data Analysis & Dashboard
This project performs an in-depth Exploratory Data Analysis (EDA) on banking customer data and visualizes key insights through a Power BI dashboard.
The aim is to understand customer behavior, assess financial activity, and support data-driven decision-making in banking and lending operations.
________________________________________
🧾 Project Overview
Banks rely heavily on customer analytics to minimize risk and improve financial decision-making.
This project:
•	Analyzes raw customer banking data
•	Identifies key patterns in deposits, loans, savings, and financial behavior
•	Builds meaningful KPIs
•	Creates a visual dashboard for clear interpretation
•	Helps understand which customers are likely to repay loans, sustain savings, or hold multiple banking relationships
________________________________________
🧰 Technologies Used
Python Libraries
•	Pandas – Data cleaning & manipulation
•	NumPy – Numerical operations
•	Matplotlib/Seaborn – Data visualization
•	Jupyter Notebook – EDA workflow
Dashboard Tool
•	Power BI – Interactive data visualization dashboard
________________________________________
📑 Dataset Description
The dataset includes multiple tables:
•	Client-Banking
•	Banking Relationship
•	Gender
•	Investment Advisor
•	Period
Key fields analyzed:
•	Age
•	Estimated Income
•	Bank Deposits
•	Savings Account
•	Checking Account
•	Foreign Currency Account
•	Business Lending
•	Bank Loans
•	Credit Card Balance
New calculated columns created during cleaning:
•	Engagement Timeframe
•	Engagement Days
•	Income Band
•	Processing Fees
________________________________________
🔍 Exploratory Data Analysis Highlights
### 1️⃣ Deposits & Savings Behavior
•	Strong positive correlation between Bank Deposits & Savings Accounts
•	Customers with stable savings habits tend to make higher deposits.
2️⃣ Age & Income Trends
•	Older and higher-income customers hold greater loan, deposit, and investment amounts.
•	Financial accumulation increases over lifecycle stages.
3️⃣ Checking Accounts Insight
•	Weaker correlation with other metrics.
•	Indicates checking accounts are used mainly for day-to-day transactions rather than long-term savings.
4️⃣ Portfolio Distribution
•	Middle-aged customers show more consistent use of multiple bank products.
•	Younger clients have lower deposits and fewer investment products.
________________________________________

📌 Key Power BI Measures (DAX Functions)
Some important DAX functions used in the dashboard:
•	SUM() – e.g.,
Bank Deposit = SUM('Clients - Banking'[Bank Deposits])
•	DISTINCTCOUNT() – e.g.,
Total Clients = DISTINCTCOUNT('Clients - Banking'[Client ID])
•	SUMX() – e.g.,
Total Fees = SUMX('Clients - Banking', [Total Loan] * 'Clients - Banking'[Processing Fees])
•	DATEDIFF() – e.g.,
Engagement Days = DATEDIFF('Clients - Banking'[Joined Bank], TODAY(), DAY)
•	SWITCH() – For binning income and fee categories
________________________________________
📈 Dashboard Highlights
KPIs Displayed
•	Total Clients
•	Total Loan
•	Total Deposit
•	Business Lending
•	Checking Account Amount
•	Credit Card Balance
•	Foreign Currency Amount
•	Savings Account Amount
•	Total Fees
•	Engagement Length
Dashboard Pages
•	Home Page Overview
•	Loan Analysis
•	Deposit Analysis
•	Summary Dashboard
These visuals help identify:
•	Top customers
•	Loan repayment risks
•	High deposit holders
•	Financial engagement levels
________________________________________
🧪 How to Run the EDA Notebook
1.	Install required dependencies:
2.	pip install pandas numpy matplotlib seaborn jupyter
3.	Start Jupyter Notebook:
4.	jupyter notebook
5.	Open:
6.	notebooks/BankEDA.ipynb
________________________________________
🏁 Conclusion
This project provides a complete workflow from raw data → EDA → KPIs → Dashboard.
It helps banks:
•	Analyze client financial behavior
•	Identify risk in lending
•	Understand deposits & savings patterns
•	Improve business decisions through visual insights
Future enhancements may include predictive modeling (loan default prediction), clustering (customer segmentation), and time-series analysis.
________________________________________

