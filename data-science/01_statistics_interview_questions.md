# 📊 Statistics for Data Science Interviews — Complete Guide

> [!abstract] Overview A comprehensive, interview-ready guide to statistics for Data Science roles. Covers everything from descriptive stats to advanced hypothesis testing, regression, and real-world case studies — with Python implementations throughout.

## 🗂️ Table of Contents

- [[#1. Descriptive Statistics]]
- [[#2. Measures of Dispersion]]
- [[#3. Skewness & Kurtosis]]
- [[#4. Correlation & Covariance]]
- [[#5. Probability & Distributions]]
- [[#6. Inferential Statistics]]
- [[#7. Hypothesis Testing]]
- [[#8. Statistical Tests]]
- [[#9. Regression & Correlation]]
- [[#10. Feature Transformations]]
- [[#11. Outlier Detection]]
- [[#12. Resampling Methods]]
- [[#13. Industry Use Cases — A/B Testing]]
- [[#14. Python Implementations]]
- [[#15. Advanced Interview Questions]]
- [[#16. Common Interview Traps]]
- [[#17. Quick Revision Sheet]]

---

# 1. Descriptive Statistics

> [!info] Definition Descriptive statistics **summarizes and organizes** data to understand its main characteristics — without making inferences beyond the data at hand.

## 1.1 Measures of Central Tendency

### Mean (Arithmetic Average)

$$\mu = \frac{\sum_{i=1}^{n} x_i}{n}$$

> [!question]- **Interview Q: When is mean NOT a good metric?** **Answer:**
> 
> - When the distribution is **skewed** (e.g., income, house prices)
> - When **outliers** are present (a billionaire in a salary dataset)
> - When the data is **categorical** or **ordinal**
> 
> **Example:** If 9 people earn ₹50,000 and 1 person earns ₹10,000,000, the mean gives a misleading picture. The **median** is preferred here.

**Types of Mean:**

|Type|Formula|Use Case|
|---|---|---|
|Arithmetic|$\frac{\sum x_i}{n}$|General average|
|Geometric|$\left(\prod x_i\right)^{1/n}$|Growth rates, ratios|
|Harmonic|$\frac{n}{\sum 1/x_i}$|Rates (speed, P/E ratios)|
|Weighted|$\frac{\sum w_i x_i}{\sum w_i}$|Weighted scoring, GPA|

---

### Median

The **middle value** after sorting the dataset.

- If $n$ is odd → middle element
- If $n$ is even → average of two middle elements

> [!tip] When to Use Median
> 
> - Salary datasets (right-skewed)
> - House prices
> - Any distribution with significant outliers
> - Rule of thumb: if mean ≠ median significantly, prefer median

---

### Mode

The **most frequently occurring** value.

> [!tip] When to Use Mode
> 
> - Categorical variables (most popular product)
> - Identifying peaks in multimodal distributions
> - Customer preference / survey analysis

> [!question]- **Interview Q: Can a dataset have more than one mode?** **Answer:** Yes.
> 
> - **Unimodal**: one peak
> - **Bimodal**: two peaks (e.g., heights of a mixed male/female group)
> - **Multimodal**: multiple peaks
> 
> This is important in clustering — multimodal distributions may suggest natural subgroups in data.

---

### Mean vs Median vs Mode — Decision Tree

```
Is data categorical? 
  → YES → Use MODE
  → NO → Is data skewed or has outliers?
             → YES → Use MEDIAN
             → NO  → Use MEAN
```

---

## 1.2 5-Number Summary

A robust description of any distribution:

|Statistic|Description|
|---|---|
|Min|Smallest value|
|Q1 (25th percentile)|Lower quartile|
|Median (Q2)|Middle value|
|Q3 (75th percentile)|Upper quartile|
|Max|Largest value|

> [!note] Box plots visualize the 5-number summary and are excellent for spotting outliers and skewness at a glance.

---

# 2. Measures of Dispersion

> [!info] Definition Dispersion measures describe how **spread out** the data is around the central tendency.

## 2.1 Variance

$$\sigma^2 = \frac{\sum_{i=1}^{n}(x_i - \mu)^2}{n} \quad \text{(population)}$$

$$s^2 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})^2}{n-1} \quad \text{(sample — Bessel's correction)}$$

> [!question]- **Interview Q: Why do we divide by n−1 for sample variance?** **Answer:** Dividing by $n$ gives a **biased** estimator — it systematically underestimates the true population variance. Dividing by $n-1$ (Bessel's correction) gives an **unbiased** estimator.
> 
> Intuition: a sample tends to cluster around its own mean rather than the true population mean, so the deviations are smaller. We correct by reducing the denominator.

---

## 2.2 Standard Deviation

$$\sigma = \sqrt{\sigma^2}$$

> [!tip] Key Insight Standard deviation is in the **same units** as the data, making it more interpretable than variance (which is in squared units).

**Empirical Rule (for Normal Distributions):**

|Range|% of Data|
|---|---|
|$\mu \pm 1\sigma$|~68%|
|$\mu \pm 2\sigma$|~95%|
|$\mu \pm 3\sigma$|~99.7%|

---

## 2.3 Range

$$\text{Range} = X_{\max} - X_{\min}$$

> [!warning] Limitation Highly sensitive to outliers. A single extreme value completely changes the range.

---

## 2.4 Interquartile Range (IQR)

$$IQR = Q_3 - Q_1$$

> [!tip] Why IQR is Robust IQR ignores the top and bottom 25% of data, making it resistant to outliers. Always pair with median for robust analysis.

---

## 2.5 Coefficient of Variation (CV)

$$CV = \frac{\sigma}{\mu} \times 100%$$

> [!question]- **Interview Q: When would you use CV instead of standard deviation?** **Answer:** Use CV when **comparing variability across datasets with different units or scales**.
> 
> Example: Comparing volatility of a ₹100 stock vs a ₹10,000 stock. A standard deviation of ₹5 means very different things for each. CV normalizes by the mean for fair comparison.

---

# 3. Skewness & Kurtosis

## 3.1 Skewness

Measures **asymmetry** of the distribution.

$$\text{Skewness} = \frac{\frac{1}{n}\sum(x_i-\bar{x})^3}{\sigma^3}$$

|Type|Value|Description|Mean vs Median|
|---|---|---|---|
|Right (Positive) Skew|> 0|Long right tail|Mean > Median|
|Left (Negative) Skew|< 0|Long left tail|Mean < Median|
|Symmetric|≈ 0|Balanced|Mean ≈ Median|

> [!example] Real-World Examples
> 
> - **Right-skewed**: Income, house prices, website session durations
> - **Left-skewed**: Age at retirement, exam scores in easy tests

> [!question]- **Interview Q: How do you handle skewed data in ML?** **Answer:**
> 
> - Apply **log transformation** for right-skewed data
> - Apply **square root** or **Box-Cox transformation**
> - Use **quantile-based** normalization
> - For tree-based models (RF, XGBoost) — often no transformation needed

---

## 3.2 Kurtosis

Measures **tail heaviness** relative to a normal distribution.

$$\text{Excess Kurtosis} = \frac{\frac{1}{n}\sum(x_i-\bar{x})^4}{\sigma^4} - 3$$

|Type|Excess Kurtosis|Tails|Example|
|---|---|---|---|
|Leptokurtic|> 0|Heavy (fat tails)|Financial returns, crashes|
|Mesokurtic|= 0|Normal|Normal distribution|
|Platykurtic|< 0|Light (thin tails)|Uniform distribution|

> [!question]- **Interview Q: Why does kurtosis matter in finance/risk?** **Answer:** High (leptokurtic) kurtosis means **extreme events are more likely** than a normal distribution predicts. This is critical in risk models — the 2008 financial crisis was partly caused by models that assumed normally distributed returns and underestimated tail risk (black swan events).

---

# 4. Correlation & Covariance

## 4.1 Covariance

$$Cov(X,Y) = \frac{\sum(X_i - \bar{X})(Y_i - \bar{Y})}{n-1}$$

|Covariance Value|Interpretation|
|---|---|
|Positive|Variables move together|
|Negative|Variables move opposite|
|Near zero|Little linear relationship|

> [!warning] Limitation of Covariance The magnitude depends on the **units** of X and Y — making it hard to compare across different pairs of variables.

---

## 4.2 Pearson Correlation

$$r = \frac{Cov(X,Y)}{\sigma_X \cdot \sigma_Y}, \quad -1 \leq r \leq 1$$

|r value|Interpretation|
|---|---|
|1.0|Perfect positive correlation|
|0.7–0.9|Strong positive|
|0.4–0.6|Moderate positive|
|0.1–0.3|Weak positive|
|0|No linear correlation|
|Negative|Inverse relationship|

> [!warning] Pearson Assumption Pearson correlation only captures **linear** relationships. Two variables can have a strong non-linear relationship with r ≈ 0.

---

## 4.3 Spearman Rank Correlation

Uses **ranks** instead of raw values.

$$r_s = 1 - \frac{6\sum d_i^2}{n(n^2-1)}$$

where $d_i$ = difference in ranks.

> [!tip] When to Use Spearman
> 
> - Non-normal distributions
> - Ordinal data
> - When outliers are present
> - Non-linear but monotonic relationships

---

## 4.4 Correlation vs Causation

> [!question]- **Interview Q: Explain correlation vs causation with an example.** **Answer:** **Correlation** means two variables move together statistically. **Causation** means one variable _directly causes_ change in the other.
> 
> **Classic Example:** Ice cream sales and drowning deaths are positively correlated. But ice cream doesn't cause drownings — **temperature** (a confounding variable) causes both.
> 
> **Ways causation is established:**
> 
> - Randomized Controlled Trials (RCTs) — gold standard
> - Granger causality
> - Instrumental variables
> - Difference-in-differences
> 
> **Other traps:**
> 
> - **Reverse causality**: Hospital visits ↑ with illness (do hospitals cause illness?)
> - **Spurious correlations**: Nicolas Cage films released vs pool drownings

---

# 5. Probability & Distributions

## 5.1 PMF vs PDF vs CDF

|Concept|Used For|Property|
|---|---|---|
|PMF (Probability Mass Function)|Discrete variables|$\sum P(x) = 1$|
|PDF (Probability Density Function)|Continuous variables|$\int f(x)dx = 1$; $P(X=x)=0$|
|CDF (Cumulative Distribution Function)|Both|$F(x) = P(X \leq x)$|

> [!question]- **Interview Q: Why is P(X = x) = 0 for continuous distributions?** **Answer:** For continuous variables, there are infinitely many possible values. The probability of hitting any _exact_ value is $\frac{1}{\infty} = 0$. Instead, we compute probability over an **interval**: $P(a \leq X \leq b) = \int_a^b f(x),dx$.

---

## 5.2 Normal Distribution

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$

**Properties:**

- Bell-shaped, symmetric
- Mean = Median = Mode
- Fully described by $\mu$ and $\sigma$
- Empirical rule: 68-95-99.7

> [!question]- **Interview Q: Why is the normal distribution so important in statistics?** **Answer:**
> 
> 1. **Central Limit Theorem (CLT):** The sampling distribution of the sample mean approaches normal regardless of the population distribution (as $n \to \infty$).
> 2. Many natural phenomena are approximately normal (heights, IQ, measurement errors).
> 3. Many statistical tests assume normality.

---

## 5.3 Central Limit Theorem (CLT)

> [!abstract] CLT Statement If you take sufficiently large random samples ($n \geq 30$ as rule of thumb) from **any** population with mean $\mu$ and finite variance $\sigma^2$, the distribution of sample means will be approximately **normal**: $$\bar{X} \sim N\left(\mu, \frac{\sigma^2}{n}\right)$$

> [!question]- **Interview Q: Why is CLT fundamental to data science?** **Answer:**
> 
> - Justifies using Z-tests and T-tests even when population isn't normal
> - Foundation for confidence intervals
> - Enables hypothesis testing at scale
> - Powers A/B testing frameworks at companies like Google and Airbnb

---

## 5.4 Binomial Distribution

Models number of successes in $n$ independent Bernoulli trials.

$$P(X=k) = \binom{n}{k}p^k(1-p)^{n-k}$$

- Mean: $\mu = np$
- Variance: $\sigma^2 = np(1-p)$

> [!example] Use Cases
> 
> - Conversion rate testing (clicked / not clicked)
> - Quality control (defective / not defective)
> - Clinical trials (responded / not responded)

---

## 5.5 Poisson Distribution

Models the number of events in a fixed interval when events occur at a constant average rate.

$$P(X=k) = \frac{e^{-\lambda}\lambda^k}{k!}$$

- Mean = Variance = $\lambda$

> [!example] Use Cases
> 
> - Number of customer support tickets per hour
> - Number of server errors per day
> - Website visits per minute

> [!question]- **Interview Q: When does Binomial approximate Poisson?** **Answer:** When $n$ is large and $p$ is small (rare events), Binomial $\approx$ Poisson with $\lambda = np$. Rule of thumb: $n \geq 20$, $p \leq 0.05$.

---

## 5.6 Exponential Distribution

Models **waiting time** between events in a Poisson process.

$$f(x) = \lambda e^{-\lambda x}, \quad x \geq 0$$

- Mean: $\frac{1}{\lambda}$
- **Memoryless property**: $P(X > s+t | X > s) = P(X > t)$

> [!example] Use Cases
> 
> - Time between customer arrivals
> - Time until next server failure
> - Session duration modeling

---

## 5.7 Other Important Distributions

|Distribution|Use Case|Key Parameter|
|---|---|---|
|Beta|Modeling probabilities (CTR, conversion)|$\alpha, \beta$|
|Gamma|Waiting times, insurance claims|$k, \theta$|
|Log-Normal|Right-skewed positive data (income, prices)|$\mu, \sigma$|
|Uniform|Equal probability, random sampling|$a, b$|
|Chi-Squared|Goodness-of-fit, independence tests|degrees of freedom|
|Student's t|Small sample inference|degrees of freedom|
|F-distribution|ANOVA, comparing variances|$d_1, d_2$|

---

# 6. Inferential Statistics

> [!info] Definition Inferential statistics uses **sample data** to make conclusions about a larger **population**.

## 6.1 Key Concepts

|Concept|Symbol|Description|
|---|---|---|
|Population mean|$\mu$|True mean of entire population|
|Sample mean|$\bar{x}$|Mean computed from sample|
|Population std dev|$\sigma$|True std dev of population|
|Sample std dev|$s$|Computed from sample|
|Standard Error|$SE = \frac{s}{\sqrt{n}}$|Std dev of sampling distribution|

---

## 6.2 Confidence Intervals

$$CI = \bar{x} \pm z_{\alpha/2} \cdot \frac{\sigma}{\sqrt{n}}$$

Common confidence levels:

|Confidence Level|z-value|
|---|---|
|90%|1.645|
|95%|1.96|
|99%|2.576|

> [!question]- **Interview Q: What does a 95% confidence interval mean?** **Answer:** It does **NOT** mean "there is a 95% probability the true parameter is in this interval."
> 
> Correct interpretation: If we repeated the sampling process 100 times and computed a CI each time, **approximately 95 of those intervals** would contain the true population parameter.
> 
> The true parameter is fixed — it either is or isn't in any given interval.

---

# 7. Hypothesis Testing

## 7.1 Framework

```
1. State H₀ (null) and Hₐ (alternative)
2. Choose significance level α (typically 0.05)
3. Compute test statistic
4. Find p-value or compare to critical value
5. Decision: reject or fail to reject H₀
```

|Hypothesis|Meaning|
|---|---|
|$H_0$|No effect / no difference (status quo)|
|$H_a$|There is an effect / difference|

---

## 7.2 P-value

> [!abstract] P-value Definition The probability of observing results **at least as extreme** as those in your sample, **assuming the null hypothesis is true**.

|p-value|Decision (at α = 0.05)|
|---|---|
|p < 0.05|Reject $H_0$ — statistically significant|
|p ≥ 0.05|Fail to reject $H_0$|

> [!question]- **Interview Q: Common misconceptions about p-values?** **Answer:** ❌ "p = 0.03 means there's a 3% chance H₀ is true" — WRONG ❌ "p > 0.05 proves H₀" — WRONG (absence of evidence ≠ evidence of absence) ❌ "Statistical significance = practical significance" — WRONG
> 
> ✅ p-value = probability of data given H₀ is true, not probability H₀ is true given data ✅ Low p-value means the data is unlikely under H₀ ✅ Always consider effect size alongside p-value

---

## 7.3 Type I and Type II Errors

||$H_0$ is True|$H_0$ is False|
|---|---|---|
|Reject $H_0$|**Type I Error** (False Positive)|✅ Correct (Power)|
|Fail to reject $H_0$|✅ Correct|**Type II Error** (False Negative)|

- **Type I Error rate** = $\alpha$ (significance level)
- **Type II Error rate** = $\beta$
- **Power** = $1 - \beta$ = probability of correctly rejecting a false H₀

> [!question]- **Interview Q: How do you reduce Type II error?** **Answer:**
> 
> - Increase **sample size** (most effective)
> - Increase significance level $\alpha$ (but this increases Type I error)
> - Reduce measurement noise
> - Use a more sensitive test
> - Increase the effect size (practical domain knowledge)

> [!question]- **Interview Q: In a medical test, which error is more dangerous — Type I or Type II?** **Answer:** It depends on the context:
> 
> - **Cancer screening**: Type II (missing a cancer) is more dangerous → prefer low $\beta$
> - **Drug side effects**: Type I (approving ineffective drug) may be costly → prefer low $\alpha$
> 
> In data science fraud detection: Type II (missing fraud) is usually more costly.

---

## 7.4 Statistical Power

$$\text{Power} = 1 - \beta = P(\text{reject } H_0 | H_0 \text{ is false})$$

**Factors increasing power:**

- Larger sample size
- Larger effect size
- Higher significance level
- Lower variance in data
- One-tailed test (if justified)

> [!tip] Power Analysis Always run a power analysis **before** conducting an experiment to determine required sample size. Target power ≥ 0.80 (80%) is standard.

---

## 7.5 One-Tailed vs Two-Tailed Tests

|Test|Hypothesis|Use When|
|---|---|---|
|Two-tailed|$H_a: \mu \neq \mu_0$|You don't know direction of effect|
|Right-tailed|$H_a: \mu > \mu_0$|You expect increase|
|Left-tailed|$H_a: \mu < \mu_0$|You expect decrease|

> [!warning] Don't switch from two-tailed to one-tailed after seeing results — this is **p-hacking**.

---

# 8. Statistical Tests

## 8.1 Z-Test

**When to use:**

- Large sample ($n \geq 30$)
- Population variance $\sigma^2$ is known

$$z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}}$$

### Worked Example

> **Problem:** Population mean = 52, Sample mean = 54, $\sigma$ = 10, $n$ = 100. Test at 5% significance.

**Step 1 — Hypotheses:** $$H_0: \mu = 52 \qquad H_a: \mu \neq 52$$

**Step 2 — Compute Z:** $$z = \frac{54 - 52}{10/\sqrt{100}} = \frac{2}{1} = 2.0$$

**Step 3 — Critical Value (two-tailed, α=0.05):** $$z_{critical} = \pm 1.96$$

**Step 4 — Decision:** Since $|2.0| > 1.96$ → **Reject $H_0$**. The sample mean is significantly different from 52.

---

## 8.2 T-Test

**When to use:**

- Small sample ($n < 30$) or unknown population variance
- Uses t-distribution with $n-1$ degrees of freedom

### Types of T-Tests

|Type|Formula|Use Case|
|---|---|---|
|One-sample|$t = \frac{\bar{X} - \mu_0}{s/\sqrt{n}}$|Compare sample mean to known value|
|Independent (two-sample)|$t = \frac{\bar{X}_1 - \bar{X}_2}{\sqrt{s_1^2/n_1 + s_2^2/n_2}}$|Compare two independent groups|
|Paired|$t = \frac{\bar{d}}{s_d/\sqrt{n}}$|Before/after, matched pairs|

> [!question]- **Interview Q: When do you use a paired vs independent t-test?** **Answer:**
> 
> - **Paired**: Same subjects measured twice (before/after treatment, same person under two conditions)
> - **Independent**: Different subjects in each group (control vs treatment with different people)
> 
> Paired tests are **more powerful** because they control for individual differences.

---

## 8.3 ANOVA (Analysis of Variance)

**Purpose:** Compare means across **3 or more groups** simultaneously.

$$H_0: \mu_1 = \mu_2 = \mu_3 = \ldots = \mu_k$$ $$H_a: \text{At least one mean differs}$$

$$F = \frac{\text{Variance Between Groups (MSB)}}{\text{Variance Within Groups (MSW)}}$$

- Large F → differences between groups are larger than expected by chance → reject $H_0$

> [!question]- **Interview Q: Why use ANOVA instead of multiple t-tests?** **Answer:** Running $k$ groups pairwise requires $\binom{k}{2}$ t-tests. Each test has α = 0.05 chance of a Type I error. With 3 groups, the **familywise error rate** = $1-(0.95)^3 \approx 14%$ instead of 5%.
> 
> ANOVA keeps the overall Type I error at α. After ANOVA rejects $H_0$, use **post-hoc tests** (Tukey HSD, Bonferroni) to find which groups differ.

---

## 8.4 Chi-Square Test

**Purpose:** Tests association between **two categorical variables**.

$$\chi^2 = \sum \frac{(O - E)^2}{E}$$

Where $E = \frac{\text{Row Total} \times \text{Column Total}}{\text{Grand Total}}$

> [!example] Use Case Testing if gender (Male/Female) is associated with product preference (A/B/C).

> [!question]- **Interview Q: What are the assumptions of the Chi-Square test?** **Answer:**
> 
> 1. Observations are **independent**
> 2. Categories are **mutually exclusive**
> 3. Expected frequency in each cell ≥ 5 (if not, use Fisher's Exact Test)
> 4. Random sampling

---

## 8.5 Mann-Whitney U Test (Non-Parametric)

Non-parametric alternative to the independent t-test. Uses **ranks** instead of actual values.

> [!tip] When to Use
> 
> - Data is not normally distributed
> - Ordinal data
> - Small samples with non-normal distributions
> - Outliers that can't be removed

---

## 8.6 Shapiro-Wilk Test (Normality Test)

Tests whether data is normally distributed.

- $H_0$: Data comes from a normal distribution
- Small p-value → reject normality

> [!tip] Normality Testing Toolkit
> 
> 1. **Visual:** Q-Q plot, histogram
> 2. **Statistical:** Shapiro-Wilk (small $n$), Kolmogorov-Smirnov, Anderson-Darling

---

## 8.7 Choosing the Right Test

```
What type of data?
│
├── Continuous (numerical)
│   ├── 1 group vs known value → One-sample t-test or Z-test
│   ├── 2 independent groups → Independent t-test (or Mann-Whitney)
│   ├── 2 paired groups → Paired t-test (or Wilcoxon)
│   └── 3+ groups → ANOVA (or Kruskal-Wallis)
│
└── Categorical
    ├── 2 variables, association → Chi-Square (or Fisher's Exact)
    └── Proportion vs known → Z-test for proportions
```

---

# 9. Regression & Correlation

## 9.1 Simple Linear Regression

$$y = \beta_0 + \beta_1 x + \epsilon$$

- $\beta_0$ = intercept
- $\beta_1$ = slope (effect of 1-unit increase in $x$ on $y$)
- $\epsilon$ = error term

**OLS (Ordinary Least Squares) minimizes:** $$\text{RSS} = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2$$

---

## 9.2 R-Squared (Coefficient of Determination)

$$R^2 = 1 - \frac{SS_{res}}{SS_{tot}} = 1 - \frac{\sum(y_i - \hat{y}_i)^2}{\sum(y_i - \bar{y})^2}$$

- Range: 0 to 1 (or negative for very bad models)
- Interpretation: % of variance in $y$ explained by the model

> [!question]- **Interview Q: Can a high R² be misleading?** **Answer:** Yes:
> 
> - **Adding more predictors always increases R²** even if they're noise (use Adjusted R²)
> - High R² doesn't mean the model is correct or that causation exists
> - **Overfitting**: R² on training data may be high while test R² is low
> - R² can be high even when the model violates linearity assumptions

---

## 9.3 Adjusted R-Squared

$$\bar{R}^2 = 1 - \left(1-R^2\right)\frac{n-1}{n-p-1}$$

where $p$ = number of predictors. Penalizes for adding irrelevant variables.

---

## 9.4 Assumptions of Linear Regression (LINE)

|Assumption|Description|How to Check|
|---|---|---|
|**L**inearity|Linear relationship between X and y|Scatter plot, residual vs fitted|
|**I**ndependence|Observations are independent|Study design, Durbin-Watson test|
|**N**ormality|Residuals are normally distributed|Q-Q plot, Shapiro-Wilk|
|**E**qual Variance (Homoscedasticity)|Constant variance of residuals|Residual vs fitted plot, Breusch-Pagan|

> [!question]- **Interview Q: What happens if the homoscedasticity assumption is violated?** **Answer:** This is called **heteroscedasticity**. The OLS estimates remain unbiased but are no longer the most efficient (BLUE — Best Linear Unbiased Estimator).
> 
> Standard errors are incorrect, so hypothesis tests and confidence intervals are unreliable.
> 
> **Fixes:** Log-transform the target, use weighted least squares (WLS), or use robust standard errors.

---

## 9.5 Multiple Linear Regression

$$y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \ldots + \beta_p x_p + \epsilon$$

> [!question]- **Interview Q: How do you handle multicollinearity?** **Answer:** **Multicollinearity** = high correlation between predictor variables. It inflates standard errors, making coefficient estimates unstable.
> 
> **Detection:** VIF (Variance Inflation Factor). VIF > 5–10 indicates a problem. $$VIF_j = \frac{1}{1-R_j^2}$$
> 
> **Fixes:**
> 
> - Drop one of the correlated variables
> - Use PCA to create orthogonal features
> - Apply Ridge regression (L2 regularization)
> - Collect more data

---

## 9.6 Logistic Regression

Used for **binary classification**. Models probability:

$$P(y=1|x) = \frac{1}{1+e^{-(\beta_0 + \beta_1 x)}} = \sigma(\beta_0 + \beta_1 x)$$

- Output: probability between 0 and 1
- Uses log-likelihood (not OLS)
- Coefficients interpreted as **log-odds**

> [!question]- **Interview Q: Why can't we use linear regression for binary classification?** **Answer:**
> 
> 1. Linear regression can predict values outside [0,1] — not valid as probabilities
> 2. The relationship between a binary outcome and predictors is not linear
> 3. Residuals are not normally distributed for binary outcomes
> 4. Heteroscedasticity is inherent (variance depends on the mean)

---

# 10. Feature Transformations

## 10.1 Standardization (Z-score Normalization)

$$z = \frac{x - \mu}{\sigma}$$

- Result: Mean = 0, Std Dev = 1
- **Does not** bound values to a specific range

> [!tip] When to Use
> 
> - SVM, PCA, Linear/Logistic Regression, Neural Networks
> - When features have different units/scales
> - When algorithm is sensitive to feature magnitude

---

## 10.2 Min-Max Normalization

$$X' = \frac{X - X_{\min}}{X_{\max} - X_{\min}}$$

- Result: Values in range [0, 1]
- Sensitive to outliers

> [!tip] When to Use
> 
> - Neural networks with sigmoid/tanh activation
> - KNN, K-means
> - When you need bounded output

---

## 10.3 Log Transformation

$$X' = \log(X) \quad \text{or} \quad \log(X+1) \text{ to handle zeros}$$

> [!tip] When to Use
> 
> - Right-skewed distributions (income, prices)
> - Compressing large ranges
> - Multiplicative relationships

---

## 10.4 Box-Cox Transformation

$$X' = \begin{cases} \frac{X^\lambda - 1}{\lambda} & \lambda \neq 0 \ \log(X) & \lambda = 0 \end{cases}$$

Generalizes log, square root, and other power transforms. $\lambda$ is estimated from data to maximize normality.

---

## 10.5 Standardization vs Normalization

|Property|Standardization|Min-Max Normalization|
|---|---|---|
|Output range|No fixed range|[0, 1]|
|Handles outliers|Better|Sensitive|
|Preserves distribution shape|Yes|Yes|
|Use with|SVM, PCA, LR|Neural nets, KNN|
|Requires normal distribution|No|No|

---

# 11. Outlier Detection

## 11.1 IQR Method

$$\text{Lower Bound} = Q_1 - 1.5 \times IQR$$ $$\text{Upper Bound} = Q_3 + 1.5 \times IQR$$

Points outside these bounds are flagged as outliers.

---

## 11.2 Z-Score Method

$$z = \frac{x - \mu}{\sigma}$$

- $|z| > 3$ → likely outlier (under normality assumption)

---

## 11.3 Modified Z-Score (Robust)

$$M_i = \frac{0.6745(x_i - \tilde{x})}{MAD}$$

where $MAD = \text{median}(|x_i - \tilde{x}|)$

- $|M_i| > 3.5$ → outlier
- More robust than standard Z-score when data is not normal

---

## 11.4 Handling Outliers

|Strategy|When to Use|
|---|---|
|Remove|Clear data entry errors|
|Cap/Winsorize|When outlier is real but extreme ($Q_1/Q_3$ capping)|
|Transform|Log or Box-Cox to reduce their influence|
|Keep|When outlier is genuine and informative (fraud detection!)|
|Separate model|Model outliers explicitly|

> [!question]- **Interview Q: Should you always remove outliers?** **Answer:** No. It depends on the context:
> 
> - In **fraud detection**, the outlier _is_ the signal — never remove it
> - In **salary analysis**, a CEO's salary is a genuine data point but may need special handling
> - In **data entry errors**, removal is appropriate
> 
> Always ask: "Is this outlier an error, a rare-but-real event, or the thing I'm trying to detect?"

---

# 12. Resampling Methods

## 12.1 Cross-Validation

|Method|Description|Use Case|
|---|---|---|
|K-Fold|Split into k folds, rotate validation set|General purpose|
|Stratified K-Fold|Maintains class proportions|Imbalanced classification|
|Leave-One-Out (LOO)|K = n|Small datasets|
|Time Series CV|Respect temporal order|Time series models|

> [!question]- **Interview Q: What's the difference between validation set and test set?** **Answer:**
> 
> - **Validation set**: Used during model development to tune hyperparameters
> - **Test set**: Used once at the end to estimate generalization performance — never for tuning
> 
> Using the test set multiple times leads to **information leakage** and overly optimistic performance estimates.

---

## 12.2 Bootstrapping

Repeatedly sample **with replacement** from the dataset to estimate sampling distributions of statistics.

$$\hat{\theta}_{boot} = \frac{1}{B}\sum_{b=1}^{B} \hat{\theta}^{(b)}$$

> [!tip] Uses
> 
> - Estimating confidence intervals without parametric assumptions
> - Computing standard errors for complex statistics
> - Bagging in ensemble methods (Random Forest)

---

## 12.3 Cross-Validation vs Bootstrapping

||Cross-Validation|Bootstrapping|
|---|---|---|
|**Purpose**|Model evaluation|Parameter uncertainty|
|**Data usage**|No replacement|With replacement|
|**Main output**|Test error estimate|CI of any statistic|
|**Bias**|Low|Slightly biased (correctable)|
|**Use in ML**|Model selection, hyperparameter tuning|Ensemble methods, confidence intervals|

---

# 13. Industry Use Cases — A/B Testing

## 13.1 Full A/B Testing Framework

> [!example] Scenario An e-commerce company wants to test if a new checkout page increases time spent and conversion rate.

### Step 1 — Design the Experiment

- **Control (Group A):** Old checkout page
- **Treatment (Group B):** New checkout page
- **Metrics:** Time spent (continuous), Purchase (binary)
- **Duration:** Run until statistical power is achieved
- **Randomization:** Users randomly assigned to A or B

### Step 2 — Sample Size Calculation

Before running the experiment, determine required $n$ per group:

$$n = \frac{2\sigma^2(z_{\alpha/2} + z_\beta)^2}{\delta^2}$$

Where $\delta$ = minimum detectable effect.

### Step 3 — Collect Data

|Metric|Group A|Group B|
|---|---|---|
|Time spent (min)|[3,5,4,6,5,5,6,4]|[6,7,7,7,8,6,7,8]|
|Purchases (0/1)|[0,1,0,1,1,0,0,1]|[1,1,1,1,1,1,0,1]|

### Step 4 — Analyze: T-Test on Time Spent

$$\bar{X}_A = 4.75, \quad \bar{X}_B = 7.0$$

$$t = \frac{4.75 - 7.0}{\sqrt{s_A^2/n_A + s_B^2/n_B}} \approx -5.91$$

Critical value ($t_{critical} = 2.145$ at df=14, α=0.05)

Since $|-5.91| > 2.145$ → **Reject $H_0$** — significant difference in time spent.

### Step 5 — Analyze: Chi-Square on Conversions

||Purchased|Not Purchased|
|---|---|---|
|Group A|4|4|
|Group B|7|1|

$$\chi^2 \approx 3.6$$, $\chi^2_{critical} = 3.841$ → **Fail to reject $H_0$** — no significant difference in conversion.

### Step 6 — Conclusion

> [!success] Finding Group B spends **significantly more time** on the checkout page (p < 0.05), but the conversion rate difference is **not statistically significant** yet.
> 
> **Recommendation:** Continue collecting data for conversion metric (possibly underpowered). The engagement improvement is promising.

---

## 13.2 Common A/B Testing Pitfalls

> [!warning] Pitfalls to Mention in Interviews
> 
> 1. **Peeking problem**: Stopping the test early when p < 0.05 inflates Type I error
> 2. **Multiple comparisons**: Testing many metrics multiplies false discovery rate
> 3. **Network effects**: Users in control group affected by treatment group (violates independence)
> 4. **Novelty effect**: Users behave differently just because something is new
> 5. **Sample Ratio Mismatch**: Assignment ratios don't match expected split — signals a bug
> 6. **Seasonality**: Running A/B test during Black Friday skews results

---

# 14. Python Implementations

## 14.1 Descriptive Statistics

```python
import numpy as np
import pandas as pd
from scipy import stats

data = [12, 15, 14, 10, 18, 22, 13, 11, 16, 45]  # 45 is an outlier

# Central tendency
print(f"Mean:   {np.mean(data):.2f}")
print(f"Median: {np.median(data):.2f}")
print(f"Mode:   {stats.mode(data).mode[0]}")

# Dispersion
print(f"Std Dev: {np.std(data, ddof=1):.2f}")  # ddof=1 for sample
print(f"Variance: {np.var(data, ddof=1):.2f}")
print(f"IQR: {np.percentile(data, 75) - np.percentile(data, 25):.2f}")

# Shape
print(f"Skewness: {stats.skew(data):.3f}")
print(f"Kurtosis: {stats.kurtosis(data):.3f}")  # Excess kurtosis
```

---

## 14.2 Z-Test

```python
import math
from scipy import stats

# One-sample Z-test
X_bar = 54      # Sample mean
mu = 52         # Hypothesized population mean
sigma = 10      # Known population std dev
n = 100         # Sample size

z = (X_bar - mu) / (sigma / math.sqrt(n))
p_two_tailed = 2 * (1 - stats.norm.cdf(abs(z)))

print(f"Z-statistic: {z:.4f}")
print(f"P-value (two-tailed): {p_two_tailed:.4f}")
print(f"Reject H0: {p_two_tailed < 0.05}")
```

---

## 14.3 T-Tests

```python
import numpy as np
from scipy import stats

# --- Paired T-Test ---
before = np.array([10, 12, 11, 14, 13])
after  = np.array([14, 15, 16, 17, 16])
t_stat, p_value = stats.ttest_rel(after, before)
print(f"Paired T-test: t={t_stat:.3f}, p={p_value:.4f}")

# --- Independent T-Test ---
group_a = np.array([3, 5, 4, 6, 5, 5, 6, 4])
group_b = np.array([6, 7, 7, 7, 8, 6, 7, 8])
t_stat, p_value = stats.ttest_ind(group_a, group_b, equal_var=False)  # Welch's t-test
print(f"Independent T-test: t={t_stat:.3f}, p={p_value:.4f}")

# --- One-Sample T-Test ---
sample = np.array([50, 52, 53, 49, 51, 54, 48, 52])
t_stat, p_value = stats.ttest_1samp(sample, popmean=50)
print(f"One-sample T-test: t={t_stat:.3f}, p={p_value:.4f}")
```

---

## 14.4 ANOVA

```python
import numpy as np
from scipy import stats

group1 = np.array([20, 22, 19, 24, 21])
group2 = np.array([30, 28, 29, 31, 30])
group3 = np.array([25, 26, 24, 27, 25])

f_stat, p_value = stats.f_oneway(group1, group2, group3)
print(f"F-statistic: {f_stat:.3f}, p-value: {p_value:.4f}")

# Post-hoc test (Tukey HSD) — run if ANOVA is significant
from statsmodels.stats.multicomp import pairwise_tukeyhsd
import pandas as pd

all_data = np.concatenate([group1, group2, group3])
labels = ['G1']*5 + ['G2']*5 + ['G3']*5
result = pairwise_tukeyhsd(all_data, labels, alpha=0.05)
print(result.summary())
```

---

## 14.5 Chi-Square Test

```python
import numpy as np
from scipy import stats

# Observed contingency table
observed = np.array([
    [4, 4],   # Group A: [purchased, not purchased]
    [7, 1]    # Group B: [purchased, not purchased]
])

chi2, p, dof, expected = stats.chi2_contingency(observed)
print(f"Chi2: {chi2:.3f}, p-value: {p:.4f}, dof: {dof}")
print(f"Expected frequencies:\n{expected}")
```

---

## 14.6 Linear Regression

```python
import numpy as np
import statsmodels.api as sm
import matplotlib.pyplot as plt

# Data
time_spent   = np.array([5, 10, 15, 20, 25, 30, 35])
amount_spent = np.array([50, 60, 80, 100, 120, 130, 155])

# Fit model
X = sm.add_constant(time_spent)  # Adds intercept
model = sm.OLS(amount_spent, X).fit()
print(model.summary())

# Key metrics
print(f"\nR²: {model.rsquared:.4f}")
print(f"Adjusted R²: {model.rsquared_adj:.4f}")
print(f"Intercept: {model.params[0]:.2f}")
print(f"Slope: {model.params[1]:.2f}")

# Prediction
new_X = sm.add_constant([40])
prediction = model.predict(new_X)
print(f"Predicted amount for 40 min: {prediction[0]:.2f}")
```

---

## 14.7 Outlier Detection

```python
import numpy as np

def detect_outliers_iqr(data):
    Q1 = np.percentile(data, 25)
    Q3 = np.percentile(data, 75)
    IQR = Q3 - Q1
    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR
    return [x for x in data if x < lower or x > upper]

def detect_outliers_zscore(data, threshold=3):
    mean, std = np.mean(data), np.std(data)
    return [x for x in data if abs((x - mean) / std) > threshold]

data = [10, 12, 11, 13, 10, 9, 11, 12, 100, 11, 10]
print(f"IQR outliers: {detect_outliers_iqr(data)}")
print(f"Z-score outliers: {detect_outliers_zscore(data)}")
```

---

## 14.8 Confidence Interval (Bootstrap)

```python
import numpy as np

def bootstrap_ci(data, statistic=np.mean, n_boot=10000, ci=95):
    boot_stats = [statistic(np.random.choice(data, size=len(data), replace=True)) 
                  for _ in range(n_boot)]
    lower = np.percentile(boot_stats, (100 - ci) / 2)
    upper = np.percentile(boot_stats, 100 - (100 - ci) / 2)
    return lower, upper

data = np.random.normal(50, 10, 100)
lower, upper = bootstrap_ci(data)
print(f"Bootstrap 95% CI for mean: ({lower:.2f}, {upper:.2f})")
```

---

# 15. Advanced Interview Questions

> [!question]- **Q: What is Simpson's Paradox?** A trend observed within each subgroup disappears or reverses when groups are combined, due to a confounding variable.
> 
> **Example:** A university appears to admit men at a higher rate overall, but when broken down by department, women are admitted at equal or higher rates. The confounding variable is _department_ — women apply more to competitive departments.
> 
> **Lesson:** Always segment data; aggregate statistics can be deeply misleading.

> [!question]- **Q: Explain the bias-variance tradeoff.** $$\text{Total Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$$
> 
> - **Bias**: Error from wrong assumptions. High bias → underfitting.
> - **Variance**: Sensitivity to training data fluctuations. High variance → overfitting.
> 
> |Model|Bias|Variance|
> |---|---|---|
> |Simple linear regression|High|Low|
> |Deep neural network|Low|High|
> |Random Forest|Medium|Medium|
> 
> Solutions: Regularization (Ridge/Lasso), ensemble methods, cross-validation.

> [!question]- **Q: What is the difference between MLE and MAP estimation?**
> 
> - **MLE (Maximum Likelihood Estimation):** Finds parameters that maximize the likelihood of observing the data. No prior assumption.
> - **MAP (Maximum A Posteriori):** Incorporates a prior distribution over parameters. Equivalent to MLE + regularization.
> 
> $$\hat{\theta}_{MLE} = \arg\max_\theta P(D|\theta)$$ $$\hat{\theta}_{MAP} = \arg\max_\theta P(\theta|D) = \arg\max_\theta P(D|\theta) \cdot P(\theta)$$
> 
> MAP with Gaussian prior = Ridge regression. MAP with Laplace prior = Lasso.

> [!question]- **Q: Explain Bayesian vs Frequentist statistics.**
> 
> ||Frequentist|Bayesian|
> |---|---|---|
> |Probability|Long-run frequency of events|Degree of belief|
> |Parameters|Fixed, unknown|Random variables with distributions|
> |Inference|p-values, CIs|Posterior distributions|
> |Prior knowledge|Not incorporated|Explicitly modeled|
> |Interpretation|"95% of CIs contain true value"|"95% probability parameter is in this interval"|
> 
> In practice: Frequentist is dominant in hypothesis testing; Bayesian excels when prior knowledge is available or for small datasets.

> [!question]- **Q: What is regularization and why is it needed?** Regularization adds a penalty term to the loss function to prevent overfitting:
> 
> - **Ridge (L2):** $\text{Loss} + \lambda\sum\beta_j^2$ — shrinks coefficients toward zero, keeps all features
> - **Lasso (L1):** $\text{Loss} + \lambda\sum|\beta_j|$ — can shrink some coefficients to exactly zero (feature selection)
> - **Elastic Net:** Combination of L1 and L2
> 
> Higher $\lambda$ → more regularization → simpler model → higher bias, lower variance.

> [!question]- **Q: What is heteroscedasticity and how do you detect it?** **Heteroscedasticity** = non-constant variance of residuals across different values of X.
> 
> **Detection:**
> 
> - Residual vs Fitted plot (fan shape = heteroscedasticity)
> - Breusch-Pagan test
> - White's test
> 
> **Consequences:** OLS estimators remain unbiased but lose efficiency. Standard errors are wrong → invalid inference.
> 
> **Fixes:** Log/sqrt transform, Weighted Least Squares (WLS), robust standard errors (HC3).

> [!question]- **Q: Explain p-hacking and how to prevent it.** **P-hacking** (data dredging) = manipulating analysis until p < 0.05 is obtained.
> 
> Examples:
> 
> - Stopping the experiment early when p < 0.05
> - Collecting more data specifically when p ≈ 0.05
> - Testing many subgroups and reporting only significant ones
> - Trying multiple statistical tests and reporting the favorable one
> 
> **Prevention:**
> 
> - Pre-register hypotheses and analysis plan
> - Apply Bonferroni or FDR corrections for multiple comparisons
> - Use sequential testing methods (alpha spending)
> - Report all tests conducted, not just significant ones

> [!question]- **Q: What is the difference between parametric and non-parametric tests?**
> 
> ||Parametric|Non-Parametric|
> |---|---|---|
> |Distribution assumption|Yes (usually normal)|No|
> |Data type|Continuous|Any|
> |Power|Higher (when assumptions met)|Lower|
> |Examples|t-test, ANOVA, Pearson r|Mann-Whitney, Kruskal-Wallis, Spearman|
> 
> Use non-parametric when: small sample, non-normal distribution, ordinal data, or many outliers.

---

# 16. Common Interview Traps

|Question|Wrong Answer|Right Answer|
|---|---|---|
|"What is a p-value?"|"Probability H₀ is true"|Probability of data given H₀ is true|
|"What does 95% CI mean?"|"95% chance true value is in this interval"|95% of such intervals contain the true value|
|"Is correlation = causation?"|"If r is high enough, yes"|Never — causation requires experimental design|
|"Should I remove outliers?"|"Always remove them"|Depends on source and domain context|
|"High R² means good model?"|"Yes"|No — could be overfitting; check test performance|
|"Low p-value means large effect?"|"Yes"|No — large n can make tiny effects significant|
|"ANOVA tells you which groups differ?"|"Yes"|No — only that some differ; need post-hoc tests|
|"Normal distribution always holds with large n?"|"Yes (CLT)"|CLT applies to _means_, not individual observations|

---

# 17. Quick Revision Sheet

## Formulas

|Concept|Formula|
|---|---|
|Population Mean|$\mu = \frac{\sum x_i}{n}$|
|Sample Variance|$s^2 = \frac{\sum(x_i-\bar{x})^2}{n-1}$|
|Standard Error|$SE = \frac{s}{\sqrt{n}}$|
|Z-score|$z = \frac{x-\mu}{\sigma}$|
|Z-test|$z = \frac{\bar{X}-\mu_0}{\sigma/\sqrt{n}}$|
|T-test (independent)|$t = \frac{\bar{X}_1-\bar{X}_2}{\sqrt{s_1^2/n_1+s_2^2/n_2}}$|
|ANOVA F-stat|$F = \frac{MSB}{MSW}$|
|Chi-Square|$\chi^2 = \sum\frac{(O-E)^2}{E}$|
|Pearson r|$r = \frac{Cov(X,Y)}{\sigma_X\sigma_Y}$|
|Confidence Interval|$\bar{x} \pm z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$|
|R-Squared|$R^2 = 1 - \frac{SS_{res}}{SS_{tot}}$|
|IQR Outlier Bounds|$Q_1 - 1.5 \times IQR$, $Q_3 + 1.5 \times IQR$|
|Min-Max Normalization|$X' = \frac{X-X_{min}}{X_{max}-X_{min}}$|
|Binomial|$P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$|
|Poisson|$P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$|

---

## Which Test When?

|Scenario|Test|
|---|---|
|Compare sample mean to known value (large n)|Z-test|
|Compare sample mean to known value (small n)|One-sample t-test|
|Compare 2 independent group means|Independent t-test|
|Compare paired/before-after measurements|Paired t-test|
|Compare 3+ group means|One-way ANOVA|
|Association between 2 categorical variables|Chi-Square|
|Non-normal data, 2 groups|Mann-Whitney U|
|Non-normal data, 3+ groups|Kruskal-Wallis|
|Normality check|Shapiro-Wilk / Q-Q plot|

---

## Key Numbers to Remember

|Concept|Value|
|---|---|
|z for 95% CI (two-tailed)|1.96|
|z for 99% CI|2.576|
|z for outlier threshold|3.0|
|IQR multiplier for outliers|1.5|
|Typical minimum sample for CLT|n ≥ 30|
|Standard power target|0.80 (80%)|
|Default significance level|α = 0.05|
|VIF threshold for multicollinearity|VIF > 5–10|

