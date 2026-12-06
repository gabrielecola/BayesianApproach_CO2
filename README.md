# A Bayesian Approach to CO₂ Emissions

How much CO₂ does a car emit per kilometre, and which of its features drive that number? This project answers with five Bayesian regression models, from a simple linear model to a hierarchical Poisson model, fitted with Stan and JAGS and compared on held-out data.

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Stan](https://img.shields.io/badge/Stan%20(rstanarm)-B2001D?style=flat-square)
![JAGS](https://img.shields.io/badge/JAGS-2C9AB7?style=flat-square)
![R Markdown](https://img.shields.io/badge/R%20Markdown-2C5364?style=flat-square)
[![Full report](https://img.shields.io/badge/Read%20the%20full%20report-0E2830?style=flat-square&logo=markdown&logoColor=white)](BayesianApproach_CO2.md)

---

## Data

[CO₂ Emission by Vehicles](https://www.kaggle.com/datasets/debajyotipodder/co2-emission-by-vehicles) (Kaggle), originally from the Government of Canada open data portal, covering seven years of models.

| | |
|---|---|
| Vehicles | 7,385 |
| Variables | 12 |
| Target | `co2_emissions_g_km` |
| Predictors | make, model, vehicle class, engine size, cylinders, transmission, fuel type, city / highway / combined fuel consumption |

The data is split 70/30 into training and test sets.

<p float="left">
  <img src="https://user-images.githubusercontent.com/103529789/182400978-e70be261-d913-4856-8122-e87aa55efc17.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/182402913-ff512d3c-f1b0-4f1d-982b-ae00efab2a1d.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/182401373-a11aec8c-ade4-4cd5-9bdd-aa580a4b9da1.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/182402420-ec9ac32a-67f3-4d34-a605-38c9e4af3110.png" width="350"/>
</p>

---

## Models

| # | Model | Fitted with |
|---|---|---|
| 1 | Bayesian linear regression, first specification | Stan (`rstanarm::stan_glm`) |
| 2 | Bayesian linear regression, second specification | Stan (`rstanarm::stan_glm`) |
| 3 | Bayesian Poisson regression | JAGS |
| 4 | Bayesian Poisson regression with overdispersion | JAGS |
| 5 | Bayesian hierarchical Poisson regression | JAGS |

All models use weakly informative priors, with a sensitivity analysis at the end of the report. Each model goes through the same checks:

- **MCMC diagnostics:** trace plots, R-hat and effective sample size.
- **Posterior predictive checks:** replicated datasets compared with the observed data.
- **Model comparison:** expected log predictive density (`elpd`) with leave-one-out cross-validation (`loo`), and RMSE on the test set.

---

## Results

<img src="https://user-images.githubusercontent.com/103529789/179559461-ad7fa0e7-6f73-485d-b5b7-d58df658d66d.png" width="650"/>

- The two Stan linear models have the lowest test RMSE.
- Among the JAGS models, the hierarchical Poisson model fits best, which is expected since it is the most flexible.

The [full report](BayesianApproach_CO2.md) walks through every step with code, diagnostics and plots.

---

## Run it

Open `BayesianApproach_CO2.Rproj` in RStudio, install the packages and knit `BayesianApproach_CO2.Rmd`:

```r
install.packages(c("tidyverse", "rstanarm", "bayesplot", "loo", "coda", "rjags", "R2jags",
                   "janitor", "corrplot", "patchwork", "MLmetrics", "AER", "wesanderson"))
```

JAGS itself must be installed separately from [mcmc-jags.sourceforge.io](https://mcmc-jags.sourceforge.io/).
