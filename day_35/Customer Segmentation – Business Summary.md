# Customer Segmentation – Business Summary

## 1. What We Found

We analyzed 1,500 customers using three factors:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How often a customer purchases.
- **Monetary:** How much a customer spends.

We used two methods to understand customer behavior: one grouped customers with similar purchasing patterns, and the other identified unusual customers.

The analysis identified **[number] customer groups** and flagged **[number] unusual customers**. The groups can help the marketing team understand differences in customer purchasing behavior.

## 2. How Confident Are We?

Our confidence is **[low/moderate/high]**.

Evidence supporting this assessment:

- Cluster stability across five random seeds: ARI values ranged from **[minimum] to [maximum]**.
- Real-data silhouette score: **[score]**, compared with randomized-data score of **[score]**.
- Changing the number of clusters or scaling method **[did/did not]** significantly change the results.

These checks help assess whether the discovered groups are stable and meaningful. However, they do not prove that the groups represent true customer types.

## 3. What the Results Do NOT Support

- They do not prove that a customer will make another purchase.
- They do not establish why customers behave differently.
- They do not prove that every flagged customer is fraudulent or problematic.
- They do not guarantee that the same groups will remain valid over time.

## 4. Recommendation

Use the customer groups as a starting point for targeted marketing. For example, test different offers for frequent buyers and customers who have not purchased recently. Compare their responses before expanding the campaigns.

## 5. What to Check Before Deployment
 1. Subgroup Analysis
Compare customer cluster patterns across meaningful customer groups. Identify groups where the segmentation is less clear and report the findings.

 2. Cluster Interpretation
Examine the Recency, Frequency, and Monetary averages of every cluster. Explain what each cluster represents in terms of customer purchasing behaviour.

 3. Preprocessing Consistency
Use the same preprocessing steps for training data, test data, clustering, anomaly detection, and validation. Fit the imputer and scaler only on training data to avoid data leakage. Clearly document whether log transformation is used.

 4. Null Case Validation
Run the clustering method on multiple randomized datasets with no original customer-level relationships. Compare their silhouette scores with the real dataset to check whether the discovered structure is meaningful.




**Final takeaway:** The analysis provides a useful starting point for understanding customer behavior, but the results should be tested with real marketing campaigns before being used for major business decisions.