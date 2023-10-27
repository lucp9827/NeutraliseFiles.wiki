# The protocol for the Annual summary report

This Page describes the protocol that will be followed for producing the annual summary report. 

You can find the annual summary report [here](https://github.com/lucp9827/NeutraliseFiles/blob/main/Report/report.md). 

Questions or suggestions for this report can be communicated through the Issues tab on <https://github.com/lucp9827/NeutraliseFiles/>, these will be evaluated and handled by the Core Team. 

## Information

* Provide an overview of the tests and the scenarios included for evaluation. This can be presented in an appendix. 
* Provide information about the package version. 

## Type I error rate

* Screen tests under $H_0$ scenarios and report about controlling the nominal type I error rate. The results will be presented as boxplots of type I error rates: one boxplot per test/distribution combination. Jittered points are added to the boxplot, with colours referring to the sample size.
* Tests that have a type I error rate larger than the nominal 5\% level of significance will not be further evaluated (95\% confidence limits accounting for the Monte Carlo sampling variability will be used for this purpose). 

## Power

* For each test that controls the type I error rate, present power-power curves for comparison with the best test are presented, separately for $n=20$ and $n=200$. Each power-power plot is complemented with a numerical summary: proportion of scenarios for which the test has larger power than the best test, and the median of the power differences for scenarios under which the test has smaller power than the best test. 

* Based on the previous set of graphs, a few overall good tests will be selected, and these tests are two-by-two compared with power-power plots. 
* Based on the two previous sets of graphs, and using information on the moments of the distributions, we try to understand under what scenarios tests perform better or worse than others. 