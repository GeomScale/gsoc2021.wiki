## Overview  

The analysis of metabolic networks is a linear programming and computational geometry oriented task. 
The different types of analysis for a metabolic network can be divided in *biased* and *unbiased* methods. 
Up to now, *volestipy* supports an essential unbiased method, i.e uniform random sampling. 
Aim of this project is to develop two fundamental biased methods for metabolic networks analysis in the `volestipy` framework and basic visualizations for such analyses.

* **Flux Balanace Analysis (FBA):** a solution to the optimisation problem for maximiziing an objective function of interest, e.g biomass function, and 

* **Flux Variability Analysis (FVA):** a widely used computational tool for evaluating the minimum and maximum range of each reaction flux.


## Related work  
Constraint-based metabolic modelling approaches for the analysis of metabolic networks, have been implemented in the framework of the  [COBRA Toolbox](https://opencobra.github.io/cobratoolbox/stable/modules/analysis/multiSpecies/microbiomeModelingToolbox/mgPipe/index.html?highlight=mgpipe) for over a decade. 
However, to the best of our knowledge, as metabolic networks under study become bigger and bigger in terms of dimension, 
these analyses become more and more challenging. 

## Details of your coding project

The project could be split in the following tasks:

* The student should understand the theory and the algorithms of FBA and FVA by reading the literature and contacting the mentors in the bonding period as well as the core architecture of the `volestipy` library. 
* Develop FBA module.
* Develop FVA module.
* Develop visualization components for corresponding metabolic networks analysis modules.
* Run tests to evaluate modules built
* Write tests and documentation  

## Expected impact

This project will benefit the most the `volestipy` library as it will allow to it to run a great distance in becoming a toolbox for the analysis of metabolic networks. Such a toolbox would be of high value to researches from a great range of biological fields, from personalized medicine to ecosystems resolution.

## Mentors
Students, please contact both mentors below after completing at least one of the tests below.

- [Vissarion Fisikopoulos](https://vissarion.github.io) <vissarion.fisikopoulos at gmail.com> is an expert in mathematical software, computational geometry and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2019) and the R-project (2017-2019).

- [Apostolos Chalkis](https://tolischal.github.io) <tolis.chal at gmail.com> is a PhD student in Computer Science. His research focuses on mathematical computing, optimization and computational finance. He has previous experience in GSoC 2018 and 2019 as a student under Org. `R-project`, implementing state-of-the-art algorithms for sampling from high dimensional multivariate distributions. He is one of the authors of `volesti`.

- [Elias Tsigaridas](https://www-polsys.lip6.fr/~elias) <elias.tsigaridas at inria.fr> is an expert in computational nonlinear algebra and geometry with experience in mathematical software. He has contributed to the implementation, in C and C++, of several solving algorithms for various open source computer algebra libraries and has previous GSOC mentoring experience with the R-project (2019).

- [Haris Zafeiropoulos](https://hariszaf.github.io/profile) <haris-zaf at hcmr.gr> is a PhD candidate in the Biology Department at University of Crete. His focus is on microbial ecology and ecosystem functioning at the microbial dimension by making use of bioinformatics and furhter computational approaches. He has contibuted to the implementation of the Python interface of `volesti`.


## Tests
Students, please do one or more of the following tests before contacting the mentors above.


**Easy:** Compile and use the Python extension to sample on the flux space of the metabolic network of [E.coli](bigg.ucsd.edu/models/e_coli_core)

**Medium:** Plot the flux distribution of a certain reaction and then the distributions of two co-ordinates at the same time. 

**Hard:** Install [gurobipy](https://www.gurobi.com/documentation/9.1/quickstart_mac/cs_python_installation_opt.html#subsection:pythoninstallation), build a model and then solve it to get the maximum for an objective function. 

<br/>

:100: 
**IMPORTANT:** For tips ask the mentors!
:100:
<br/>

## Solutions of tests
Students, please post a link to your test results here.
