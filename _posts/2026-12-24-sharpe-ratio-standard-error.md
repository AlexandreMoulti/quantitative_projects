---
title: "Sample post: how precise is a Sharpe ratio?"
description: A short example with maths, code and a table. Replace it with your own.
math: true
---

For independent, normally distributed returns, the standard error of an estimated per-period Sharpe ratio $$\widehat{SR}$$ over $$T$$ observations is approximately

$$
\mathrm{se}(\widehat{SR}) \approx \sqrt{\frac{1 + \tfrac{1}{2}\widehat{SR}^2}{T}}
$$

To annualise it from daily data, multiply by $$\sqrt{252}$$.

```python
from math import sqrt

def annual_sharpe_se(sharpe, years, periods=252):
    sr = sharpe / sqrt(periods)
    return sqrt(periods) * sqrt((1 + sr**2 / 2) / (years * periods))

for years in (1, 5, 10, 20):
    print(years, round(annual_sharpe_se(1.0, years), 2))
```

For an annual Sharpe ratio of 1:

| Years of daily data | Standard error |
|---:|---:|
| 1 | 1.00 |
| 5 | 0.45 |
| 10 | 0.32 |
| 20 | 0.22 |

Autocorrelated or fat-tailed returns need a different formula.
