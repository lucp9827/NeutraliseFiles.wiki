# Introduction 
### Neutralise
The two-sample problem is one of the earliest problems in statistics: given two samples, the question is whether or not the observations were sampled from the same distribution. Many statistical tests have been developed for this problem, and many tests have been evaluated in simulation studies, but hardly any study has tried to set up a neutral comparison study. We introduce an open science initiative that potentially allows for neutral comparisons of two-sample tests. It is designed as an open-source R package, a repository, and an online R Shiny app. We refer to https://github.com/lucp9827/Neutralise for more details on how to use the R package. 

### NeutraliseFiles
NeutraliseFiles is the collection of results from the Neutralise framework. 
NeutraliseFiles contains the following 5 directories;

1. **Data:** This Folder contains the available data generator functions.
2. **Settings:** This Folder contains the settings for the existing data generators. If the settings have been simulated, the setting files change from an R-data file extension to an R workspace.
3. **Issues:** This Folder contains text files with possible issues in the functionality and lay-out of the R-files (Data generator/Settings file/ Method file) for the Neutralise function.
4. **Methods:** This Folder contains the available statistical methods.
5. **Results:** This folder contains the result of all combinations of statistical methods and simulation scenarios available, a text file ‘Finished’ with information on the simulation runs already done, an R-file describing the status of all methods, and a Local folder for the results of the single operating mode.

Additionally, you can find 4 .RData files that contain all the summarized results in this repository and a shiny app that can run locally.
All these elements are also added to a zip-file. 

### Core team

Decisions about new R functionalities (e.g. new visualisation methods), publications, communication, and outreach, will be taken by the core team. Issues that cannot be solved by the technical support staff, will be forwarded to the core team and they need to make decisions (e.g. when simulation scenarios are detected to be similar, then the technical support staff cannot make a call, and the core team needs to be consulted).
Changes to NeutraliseFiles will be communicated through new version releases.

The constitution of the core teams is still in progress; associate editors of statistical journals with research expertise in two-sample hypothesis testing will be contacted to participate in the Neutralise initiative. The goal will be a constitution of 5 to 7 members. 

### Technical support

The technical support includes maintenance of the R-package, the first responder to the issues reported in Github, and handling the pull request. When a pull request also involves new functionalities for the R-package (e.g. new visualisation methods for the results), then the core team will be contacted.  


# Adding code/results to NeutraliseFiles

This initiative is set up as an open science collaboration, and we hope that many users will make use of it and return the code and results to enhance this initiative. **It just takes 5 steps!** New users to GitHub can find a quickstart guide of Github on the following website: https://docs.github.com/en/get-started/quickstart/hello-world

1. Go to github.com/login and sign in
2. Go to https://github.com/lucp9827/NeutraliseFiles 
3. [Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) (copy) the repository ‘NeutraliseFiles’ to your own account.
4. Add your code and results to this copy of NeutraliseFiles on your own account. Make sure the new files are in the correct directories. Commit changes made to ‘NeutraliseFiles’ folders.
5. Create a pull request to merge changes (commits) with the original NeutraliseFiles. 

All the pull requests will be checked by the core team and if validated they will be added to the repository. 
Pull requests are validated based on the following; 
* the codes are in the correct format and in the correct directory (check format: [Methods](https://github.com/lucp9827/Neutralise/blob/master/Demonstration/Demonstration.md#223-adding-a-new-statistical-test-to-the-methods-directory),[Data generation methods](https://github.com/lucp9827/Neutralise/blob/master/Demonstration/Demonstration.md#221-adding-a-new-data-generation-method-to-the-data-directory)), 
* the results are in the correct directory and can be reproduced by the core team 
* specification on what is added to NeutraliseFiles
* contact information 

If a pull request isn't validated, feedback will be given to the user so that adjustments can be made. 

# Bugs/Issues/Suggestions

If you find bugs or have suggestions, please post them as [GitHub issues](https://github.com/lucp9827/NeutraliseFiles/issues). 

The core team will not adjust code provided by users. However, the core team will initiate contact with the contributors to communicate these issues and support the contributor to solve these issues. When the issue can not be solved, the code will be removed from NeutraliseFiles. Any changes to NeutraliseFiles due to issues will be communicated transparently and through a new version release of NeutraliseFiles. This version release is accompanied by full report on all the changes. 

Issues with Neutralise due to  future updates of R will be handled by  the technical staff and the  core team..  When code from contributors is dependent on a package that is not compatible with a future R-version, this event will be handled as an issue and communicated to the contributor. Any changes due to updates, will be communicated through a new version release of the repository/package. 


# Version release

There will be a new version release when new methods/results are included, and/or when issues/bugs are fixed. These version releases will be accompanied by a detailed report on what has changed. 

# Yearly Summary

We provide a yearly report on the results of NeutraliseFiles. You can find more information [here](https://github.com/lucp9827/NeutraliseFiles/wiki/Yearly-Summary-Report), and the last yearly report [here](https://github.com/lucp9827/NeutraliseFiles/blob/main/Report/report.md). 
