# Insurance Claims Fraud Detection – Model Report

**To:** Claims Investigation Team\
**Subject:** Fraud Detection Model – Findings and Recommendations

### 1. What the Model Does and How Well It Works

The model analyzes insurance claim information and identifies claims that may have a higher risk of fraud. It considers claim amount, customer age, previous claims, reporting delays, customer tenure, policy type, region and submission channel.

The model helps investigators prioritize suspicious claims instead of manually checking every claim. Its actual business performance should be confirmed through testing and historical claim reviews before production use.

### 2. Recommended Prediction Threshold

I recommend starting with a **0.50 probability threshold** as a baseline.

- Claims with a fraud probability of 50% or higher are flagged for investigation.
- Claims below 50% are treated as lower priority, not automatically declared legitimate.

The team should review the number of flagged claims and adjust the threshold according to investigation capacity. A lower threshold catches more suspicious claims but increases the workload.

### 3. What Drives the Predictions?

The model considers several factors:

- **Previous claims:** Customers with repeated claims may receive higher risk scores.
- **Claim amount:** Unusually large claims may require additional checks.
- **Reporting delay:** Delayed claim reporting may increase suspicion.
- **Customer tenure:** Newer customers may need additional review.
- **Policy type, region and channel:** Certain patterns may influence the prediction.

These factors indicate risk, not proof of fraud.

### 4. Two Important Limitations

1. **False positives:** Some genuine customers may be flagged as suspicious, resulting in unnecessary investigations.
2. **Data limitations:** The model learns from historical claims and may miss new fraud patterns or reflect biases in past investigation decisions.

### 5. What I Would Do Next With Another Week

- Review flagged claims with experienced fraud investigators.
- Adjust the prediction threshold based on investigation capacity.
- Check whether the model uses only information available when a claim is received.
- Test performance on newer, unseen claims.
- Improve the model using investigator feedback and newly identified fraud patterns.

### Final Recommendation

Use this model as a decision-support tool to prioritize investigations, not as an automatic fraud-declaration system. Final decisions should always involve human review.

**Important for your assessment:** The 0.50 threshold is a starting recommendation, not a proven optimal threshold. Your actual model results and investigation capacity should determine the final threshold.