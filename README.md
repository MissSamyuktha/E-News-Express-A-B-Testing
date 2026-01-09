# 📊 E-News Express A/B Testing

## Objective
Evaluate whether the **new landing page** design improves user engagement and conversion rates compared to the old page, and assess the role of language preference in user behavior.

---

## Data Description
- **Source:** Simulated A/B test dataset (100 users, split equally into control and treatment groups).  
- **Variables:**
  - `user_id`: Unique identifier  
  - `group`: Control (old page) / Treatment (new page)  
  - `landing_page`: Old vs New  
  - `time_spent_on_the_page`: Minutes spent on page  
  - `converted`: Subscription status (yes/no)  
  - `language_preferred`: User’s chosen language  

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- **Univariate analysis:** Distribution of time spent, conversion counts, language preferences.  
- **Bivariate analysis:** Group vs time, group vs conversion, language vs conversion, language vs time.  
- **Visuals:** Histograms, boxplots, barplots with confidence intervals.

### 2. Hypothesis Testing
- **Q1:** Do users spend more time on the new page?  
  - Test: 2-Sample Independent t-test (one-sided)  
- **Q2:** Is conversion rate higher for the new page?  
  - Test: Two-proportion z-test (one-sided)  
- **Q3:** Does conversion depend on language?  
  - Test: Chi-square test of independence  
- **Q4:** Is mean time on new page same across languages?  
  - Test: One-way ANOVA  

---

## Results Summary

| Question | Test Used | p-value | Inference |
|----------|-----------|---------|-----------|
| Q1: Time spent (new vs old) | Independent t-test | p < 0.05 |  Reject H0 → Users spend more time on new page |
| Q2: Conversion rate (new vs old) | Two-proportion z-test | p < 0.05 |  Reject H0 → New page converts better |
| Q3: Conversion vs language | Chi-square test | p > 0.05 |  Fail to reject H0 → Conversion independent of language |
| Q4: Time on new page vs language | ANOVA | p > 0.05 |  Fail to reject H0 → Average time same across languages |

---

## Inferences
-  New landing page drives **higher engagement** (time spent).  
-  New landing page achieves **higher conversion rates**.  
-  Conversion is **not influenced by language preference**.  
-  Average time spent on new page is **consistent across languages**.  

---

## Final Conclusion
- The **new landing page is more effective** overall.  
- Conversion and engagement improvements are **language-agnostic**, simplifying rollout.  
- No need for language-specific customization in page design.  

---

## Business Recommendations
- **Roll out the new landing page** universally to maximize subscriber acquisition.  
- **Leverage content modules** that drive longer engagement for replication across site.  
- **Maintain unified conversion funnel** across languages—no localization required for subscription flow.  
- **Future A/B tests:** Optimize CTA wording, placement, and microcopy to further boost conversions.  
- **Track secondary metrics:** Bounce rate, scroll depth, and CTA clicks for deeper insights.  

---

## Tools & Languages Used
- **Languages:** Python (Pandas, NumPy, SciPy, Statsmodels, Seaborn, Matplotlib)  
- **Environment:** Jupyter/Google Colab  
- **Techniques:** EDA, hypothesis testing (t-test, z-test, chi-square, ANOVA), visualization  

---

## Author
**Samyuktha Kalivemula**  
For any queries, collaboration opportunities, or if you’d like to discuss **data science job roles**, feel free to connect with me on my [LinkedIn](https://www.linkedin.com/in/samyuktha-kalivemula/).

