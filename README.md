# Bank Customer Segmentation

I used K-Means clustering to sort 10,000 bank customers into five groups, based on how they use the bank. One group stood out: 32% of inactive cardholders had left, against 20% of all customers.

[View the project page](https://gambal2.github.io/bank-customer-segmentation/)

![Bank Customer Segmentation](Bank_Customer_Segmentation_Thumbnail.png)

## The project

The bank has customers in France, Germany and Spain, and about one in five has left. The goal was to group them into segments, compare how often each segment leaves, and suggest how to serve each one.

The first model wasn't much use. With every field included, K-Means split the customers into France, Germany and Spain, which the bank already knew. So I took the country fields out and ran it again.

The second model found five segments:

| Segment | Customers | Churn |
|---|---|---|
| Inactive cardholders | 2,021 | **32.3%** |
| New customers | 2,053 | 20.4% |
| No credit card | 2,247 | 20.3% |
| Active cardholders | 1,990 | 15.5% |
| Low balance, multiple products | 1,689 | 12.0% |

**Tools:** Python, pandas, scikit-learn, seaborn, Matplotlib

## Objectives and how I solved them

### Objective 1: Prepare the data for modeling

- Read the file: 10,000 rows, no missing values and no duplicate customers.
- Dropped `CustomerId` and `Surname`, and set `Exited` aside so the clusters were built without knowing who left.
- Turned gender into 0 or 1, and gave each country its own 0/1 column.
- Checked the distributions. Balance stood out, with 36% of customers at exactly zero.
- Created `ProductsPerYear` by dividing products by years of tenure. The 413 customers with zero years keep their product count.

### Objective 2: Cluster the customers (round 1)

- Standardized every column so large numbers like balance didn't take over.
- Tried 2 to 15 clusters. The clearest bend in the inertia plot was at 3.
- The three clusters matched the three countries exactly.

### Objective 3: Cluster the customers (round 2)

- Compared the countries first. They look alike except for balance, because no German customer has a zero balance.
- Removed the country fields and tried 2 to 15 clusters again.
- Chose 5. This curve bends gently, so it was a judgement call, but all five groups are easy to describe.

### Objective 4: Explore the clusters and make recommendations

- **Inactive cardholders:** contact them first, starting with customers aged 45 and over and those in Germany.
- **New customers:** focus on onboarding and check-ins during the first two years.
- **No credit card:** don't rely on selling a card. Churn is almost the same with one or without.
- **Active cardholders:** keep them active with loyalty rewards and better savings rates.
- **Low balance, multiple products:** they leave least, so low-cost digital service is enough.

Two patterns cut across every segment. Customers aged 45 and over leave far more often, and 86% of the 326 customers with three or four products left.

## Final project question

**The cluster with the highest churn rate had an Exited % of what?** 32 (32.26%, or 652 of 2,021 customers)

## Limits

- Five clusters is a judgement call. Someone else could reasonably pick 4 or 6.
- K-Means results shift a little with the setup. I used 10 random starts. With 50, the top churn rate comes out at 33%.
- These are patterns, not proof of cause, so any offer should be tested on a small group first.

## Files

- `Bank_Customer_Segmentation.ipynb`: the full analysis
- `index.html`: the project page
- `Bank_Churn.csv`: the dataset, with 10,000 customers
- `Bank_Churn_Data_Dictionary.csv`: what each column means

## Run it yourself

1. Download this repository.
2. Install the libraries with `pip install jupyter pandas scikit-learn seaborn matplotlib`.
3. Open `Bank_Customer_Segmentation.ipynb` and run the cells. Keep `Bank_Churn.csv` in the same folder.
