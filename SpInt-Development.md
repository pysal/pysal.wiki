# Progress
### Proposal Description/Timeline

- Generalized linear model (GLM) base class for modeling count data (Poisson model)<sup>1</sup>. (Week 1 & 2; ~ May 23rd - June 3rd) 
    - Coefficient estimation via iteratively re-weighted least squared routine (see code sample 3. above)
    - Coefficient estimation via maximum likelihood and gradient optimization (using scipy and/or [autograd](https://github.com/HIPS/autograd))
    - Include support for sparse matrix data structure
    - Poisson GLM diagnostics such as AIC, BIC, deviance, log-likelihood, null deviance, deviance residuals, working residuals, etc.
    - Unit tests/documentation

- Zero flows, zero-inflation, overdispersion, and heteroskedasticity. (Week 3 & 4; ~ June 6th - June 17th) 
    - Tests for overdispersion<sup>4,</sup><sup>5,</sup><sup>6</sup>
    - Poisson Pseudo Maximum Likelihood (PPML) estimator<sup>2</sup>
    - Zero-inflated Poisson Model<sup>3</sup>
    - Unit tests/documentation

- Exploratory tools. (Week 5 & 6; ~ June 20th - July 1st) 
    - Vector-based spatial autocorrelation statistic<sup>7</sup> (see code sample 4. above).
    - Vector randomization for permutation-based hypothesis testing of vector spatial autocorrelation
    - Automate origin/destination specific calibration to investigate non-stationary processes
    - Unit tests/documentation
    
- Flow-based spatial weight specifications. (Week 7 & 8; ~ July 4th - July 15th)
 - Origin-destination weights<sup>8</sup>
 - Network origin-destination weights<sup>9</sup>
 - Unit tests/documentation

- Spatial autoregressive (SAR) specifications. (Week 9 & 10 & 11; ~ July 18th - August 5th)
    - Log-normal SAR<sup>8</sup>
    - Poisson SAR model<sup>10</sup>
    - Poisson SAR gravity model<sup>11</sup>
    - Unit tests/documentation

- Wrap up and prepare module for release. (Week 12 & 13; ~ August 8th - August 23rd)
    - Optimize code
    - Double check tests/documentation
    - Finalize educational materials and provide sample analysis workflow using exploratory tools, diagnostic tests, and formal models

- Additional goals if there is any extra time and project is ahead of schedule: 
    - Competing destinations specifications<sup>16,</sup><sup>17</sup>
    - Spatial eigenvector filter (SF) specifications<sup>9</sup>
    - Non-parametric “universal” model varieties <sup>12,</sup><sup>13,</sup><sup>14</sup>
    - Non-parametric Neural Network routines for calibrating spatial interaction models<sup>15</sup>

#### Citations

1. Nelder, J. A., & Wedderburn, R. W. M. (1972). Generalized Linear Models. Journal of the Royal Statistical Society. Series A (General), 135(3), 370–384. http://doi.org/10.2307/2344614
2. Santos Silva, J. M. C., & Tenreyro, S. (2006). The Log of Gravity. The Review of Econoomics and Statsitics, 88(4), 641–658.
3. Burger, M., Van Oort, F., & Linders, G.-J. (2009). On the specification of the gravity model of trade: zeros, excess zeros and zero-inflated estimation. Spatial Economic Analysis, 4(2), 167–190.
4. Dean, C., & Lawless, J. F. (1989). Tests for Detecting Overdispersion in Poisson Regression Models. Journal of the American Statistical Association, 84(406), 467–472. http://doi.org/10.2307/2289931
5. Dean, C. B. (1992). Testing for Overdispersion in Poisson and Binomial Regression Models. Journal of the American Statistical Association, 87(418), 451–457. http://doi.org/10.2307/2290276
6. Cameron, A. C., & Trivedi, P. K. (1990). Regression-based tests for overdispersion in the Poisson model. Journal of Econometrics, 46(3), 347–364. http://doi.org/10.1016/0304-4076(90)90014-K
7. Liu, Y., Tong, D., & Liu, X. (2014). Measuring Spatial Autocorrelation of Vectors: Measuring Spatial Autocorrelation of Vectors. Geographical Analysis, n/a–n/a. http://doi.org/10.1111/gean.12069
8. LeSage, J. P., & Pace, R. K. (2008). Spatial econometric Modeling Of Origin-Destination Flows. Journal of Regional Science, 48(5), 941–967. http://doi.org/10.1111/j.1467-9787.2008.00573.x
9. Chun, Y. (2008). Modeling network autocorrelation within migration flows by eigenvector spatial filtering. Journal of Geographical Systems, 10(4), 317–344. http://doi.org/http://dx.doi.org.ezproxy1.lib.asu.edu/10.1007/s10109-008-0068-2 
10. Lambert, D. M., Brown, J. P., & Florax, R. J. G. M. (2010). A two-step estimator for a spatial lag model of counts: Theory, small sample performance and an application. Regional Science and Urban Economics, 40(4), 241–252. http://doi.org/10.1016/j.regsciurbeco.2010.04.001
11. Sellner, R., Fischer, M. M., & Koch, M. (2013). A Spatial Autoregressive Poisson Gravity Model: A SAR Poisson Gravity Model. Geographical Analysis, 45(2), 180–201. http://doi.org/10.1111/gean.12007
12. Simini, F., González, M. C., Maritan, A., & Barabási, A.-L. (2012). A universal model for mobility and migration patterns. Nature, 484(7392), 96–100. http://doi.org/10.1038/nature10856
13. Yan, X.-Y., Zhao, C., Fan, Y., Di, Z., & Wang, W.-X. (2013). Universal Predictability of Mobility Patterns in Cities. arXiv:1307.7502 [physics]. Retrieved from http://arxiv.org/abs/1307.7502
14. Lenormand, M., Huet, S., Gargiulo, F., & Deffuant, G. (2012). A Universal Model of Commuting Networks. PLoS ONE, 7(10), e45985. http://doi.org/10.1371/journal.pone.0045985
15. Fischer, M. M. (2006). Neural Networks: A General Framework for Non-Linear Function Approximation. Transactions in GIS, 10(4), 521–533. http://doi.org/10.1111/j.1467-9671.2006.01010.x
16. Fotheringham, A. S. (1983). A new set of spatial-interaction models: the theory of competing destinations. Environment and Planning A, 15(1), 15–36.
17. Fotheringham, A. S. (1985). Spatial competition and agglomeration in urban modelling. Environment and Planning A, 17(2), 213–230.




# General

For general development issues.

# Poisson SAR (lag) model

For discussion and notes pertaining to the Poisson SAR model and its theory, estimation, and implementation.

## Literature

1. [Spatial Econometric Modeling of Origin-Destination Flows](http://onlinelibrary.wiley.com/doi/10.1111/j.1467-9787.2008.00573.x/abstract)

### Summary

### Questions/Issues

2. [A Spatial Autoregressive Poisson Gravity Model] (http://onlinelibrary.wiley.com/doi/10.1111/gean.12007/abstract)

### Summary

They propose a Poisson model for flows which also has an autoregressive component composed of an origin-based dependence and a destination-based dependence. They do not include the third type of dependence originally proposed by LeSage & Pace (2008), which is an origin-destination-based dependence and they do not really state why they do not include it. They suggest a two-stage nonlinear least squares estimator for the model. Interestingly, this estimator assumed that the sum of the spatial autocorrelation parameters on the origin-based dependence and the destination-based dependence is less than or equal to one. There is no mention of the effects when this assumption is breached in the event that the two parameters are collectively greater than 1. Furthermore, using the two-stage estimation routine means that final estimates of the spatial autocorrelation parameters are never actually obtained. Simulation results show that the estimator is unbiased but these results are based on a relatively unrealistic sample (linear organization of units where each unit has two neighbors except first and last) and on the premise that the spatial structure has been correctly specified (first order contiguity).

### Questions/Issues

1. In this paper the authors state that they are using a nonlinear least squares estimator because the maximum likelihood estimate of the multivariate Poisson distribution does not have an analytically closed form. In the notes they then clarify that it is possible write out the likelihood but that computationally intensive recursive algorithms are needed to compute the likelihood. Whats more confusing to me is how/why they made the jump to the multivariate Poisson distribution. On pages 181-182 they describe the basic Poisson distribution and its ML estimator. They then introduce the SAR component, talk about dispersion properties, and model interpretation (i.e., direct and indirect effects), before finally describing their estimator where they have now assumed a multivariate Poisson (p. 188). Anyone have any insights or literature as to how/how they made the move to the multivariate Poisson given the introduction of the SAR component? 