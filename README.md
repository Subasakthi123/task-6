# A/B Test Analysis Using Python

## Project Overview
This project analyzes an A/B testing dataset to compare the conversion performance of two groups: Group A (Control) and Group B (Variation).

The objective is to calculate conversion rates, perform a statistical significance test, and provide a data-driven recommendation.

## Objectives
- Calculate conversion rates for both groups.
- Compare Group A and Group B performance.
- Perform a two-proportion Z-test.
- Interpret the p-value and statistical significance.
- Provide a final business recommendation.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- SciPy
- Statistical Hypothesis Testing

## Dataset Description
A synthetic dataset containing 20,000 users:

- Group A (Control): 10,000 users
- Group B (Variation): 10,000 users
- Conversion: 1 indicates successful conversion; 0 indicates no conversion.

## Conversion Rate Formula

Conversion Rate = (Number of Conversions / Total Users) × 100

## Analysis Results

| Metric | Group A | Group B |
|---|---:|---:|
| Total Users | 10,000 | 10,000 |
| Conversions | 500 | 560 |
| Conversion Rate | 5.00% | 5.60% |

### Statistical Test Results
- Z-score: 1.8938
- P-value: 0.0583
- Significance Level: 0.05
- Relative Lift: 12%

## Conclusion
Group B achieved a higher conversion rate of 5.60%, compared to 5.00% for Group A.

However, the p-value (0.0583) is greater than the significance level (0.05). Therefore, the observed difference is not statistically significant.

## Final Recommendation
Continue the A/B testing experiment with a larger sample size before implementing Variation B.

## Key Learnings
- Understanding A/B Testing
- Conversion Rate Calculation
- Hypothesis Testing
- Statistical Significance
- P-value Interpretation
- Data-Driven Decision Making

## Note
This project uses synthetic data created for educational and practice purposes. It does not represent actual business experiment results.
