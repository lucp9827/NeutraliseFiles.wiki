## General
As a general policy we aim to be as transparent as possible, reach as many researchers in the field as possible, and adhere to the open science and open source philosophy. This policy should maximally guarantee a neutral comparison of two-sample tests. 

Despite our openness, we need some policies and rules of conduct. These are primarily meant to (1) allow collaboration with many people on a single project, (2) maximize transparency, (3) avoid bias (and hence strive for neutral comparisons),  and (4) allow for maintenance. 

In short (some details follow later):
* Contributors are asked to prepare their R code according to some general guidelines
* Communication with contributors will make use of GitHub as much as possible (transparent communication)
* Contributions (via a pull request on GitHub) are first checked for their technical correctness by a technical staff member (data engineer) of the Data Science Institute (DSI) of Hasselt University. This person is not a statistician and can only evaluate the contributions in terms of their adherence to the required format. 
* When contributions go through the technical evaluation, new scenarios will be compared to the existing scenarios. When new scenarios are very similar to the existing ones, the data engineer will contact the Core Team. The Core Team will make a final call on the inclusion of the new scenarios (this is to avoid an overflow of similar scenarios ). Decisions and suggestions are communicated via GitHub. 
* Contributions may also exist in new R functions (e.g. for visualizing and summarising the results). Such contributions will be looked at by the core team which makes the final decision on inclusion or not (majority vote). 
* Contributors are asked to explicitly state the null and alternative hypotheses of the methods in their code files. These hypotheses will be revised by the Core Team, each time the R-package gets updated.   
* When R and R packages are updated, then the data engineer of DSI will check the Neutralise package and update the package if required. If some of the methods no longer work because of updates of some of the R packages, the original contributor of the method will be contacted and he/she will be asked to solve the problem. If the contributor does not do it, then the Core Team will try to resolve the issue. 
* The Core Team aims to have 5 to 7 members.
* Once a year the Core Team publishes online an updated summary of the simulation results. Note this is only a summary; the detailed simulation results remain of course available all of the time. 
* The Core Team has the task to promote the use of the Neutralise R package and to disseminate the results as widely as possible.
* Once a year the Core team evaluates the protocol for the annual summary report, and evaluates suggestions made by users. 

**Constitution of the Core Team : **

**The constitution of the core teams is still in progress**; associate editors of statistical journals with research expertise in two-sample hypothesis testing will be contacted to participate in the Neutralise initiative. The goal will be a constitution of 5 to 7 members. 

## Novel contributions 

As stated in the general guidelines of the policy, new contributions of scenarios (i.e. data generation methods and/or settings) will be compared to the existing scenarios. When new scenarios are very similar to the existing ones, the data engineer will contact the Core Team. 
The Core Team will then make a final call to include or exclude these scenarios, based on the reasoning to include these scenarios as well as on a dissimilarity measure between the scenarios. This dissimilarity measure has the following form: $\Sigma_j\frac{(M_{j1}-M_{j2})^2}{j(j+1)}$, where $M_{jk}$ is the j-th (scaled) moment in scenario k (moment 1 will be ignored, because under $H_0$ the means are equal under all scenarios). This distance is inspired by the principal component decomposition of the Anderson-Darling statistic (truncated after moment 4).  With these distances a Multidimensional Scaling plot will be constructed. A crucial limitation of this distance is that it is limited to scenarios with distributions for which the first 4 moments are defined. Since this is considered to be too limitative for the Neutralise project, other alternatives will be investigated. 

**At this time, a “beta version” of the MDS plot is available in the Neutralise package.  This function makes it already possible for users to evaluate their new setting and/or Data generation method in comparison with the included data generation Methods. However, the procedure to classify a new contribution as novel / not-novel is still in progress and will now only be used as one of the elements in the decision process of the Core Team.**

## R Code format for methods and data generation methods

Code for methods and data generation methods should be formatted as explained in the following subsections. This is also explained with examples in the demonstration file of the Neutralise package.
In general, when code depends on new libraries, the function should be specified as ‘package::function’ to avoid overlapping packages. Code that includes ‘library()’ or ‘require()’ will not be accepted.
### Data generation method
If you want to add a new data generation method to the NeutraliseFiles system, you need to add an R-file to the Data directory that contains the code to simulate data.
First, you add a Description as a comment in the R-file. After which you can add the main function to generate the data. This function may refer to other functions in the same R-file or to other packages. When there is a package dependency, write the function in the following way: ‘package::functionname’.
The main function must contain only the following input parameters
* ‘n1’ , ‘n2’ -> sample size per group: Neutralise automatically tests all scenarios for sample sizes: 10-10, 20-20, 100-100, 10-100
* ‘parameters’ -> vector that has the length of the amount of parameters needed to simulate data + 1 (the ‘null’ column, which indicates if a setting is specified under the null hypothesis (see section 2.2.2 of the Neutralise demonstration file for more details).


The main function has only one output, a data frame ’db’. This data frame contains the simulated data where the first column ‘y’ is the simulated data (n1 + n2). The second column ‘group’ defines the group of the observation (1=group1, 2=group2).
### Methods
Statistical tests can be added to the NeutraliseFiles system as an R file with a single function. This function must be named Test and specify one argument db, which is a data frame with two columns that is a result of the data generation method (see subsection 2.2.1 of the Neutralise demonstration file for more details). This function may refer to other functions in the same R-file or to other packages.


The R-file must contain a header that gives a NAME, HYPOTHESIS and a DESCRIPTION of the method and REFERENCES to the literature if appropriate. Also, at the end of the R-file comments add the ’END’ comment.
 
## Pull requests
All the pull requests will be checked by a technical staff member of DSI core team and if validated they will be added to the repository. Pull requests are validated based on the following;

* the codes are in the correct format and in the correct directory

* the results are in the correct directory and can be reproduced

* specifications about what is added to NeutraliseFiles

* contact information


If a pull request isn't validated, feedback will be given to the contributor so that adjustments can be made.
## Issues
Issues and bugs can be reported in the Github issues tab, this will ensure complete transparency on these issues and how they are handled. 


The core team will not adjust code provided by users. However, the core team will initiate contact with the contributors to communicate these issues and support the contributor to solve these issues. When the issue can not be solved, the code will be removed from NeutraliseFiles. Any changes to NeutraliseFiles due to issues will be communicated transparently and through a new version release of NeutraliseFiles. This version release is accompanied by a full report on all the changes. 
Issues with Neutralise due to future updates of R will be handled by the technical staff and the core team.  When code from contributors is dependent on a package that is not compatible with a future R-version, this event will be handled as an issue and communicated to the contributor. Any changes due to updates will be communicated through a new version release of the repository/package. 
