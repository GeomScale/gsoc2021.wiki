## Overview  

Inferring microbial interactions is among the most challenging and fundamental tasks in modern biology.
Metabolic networks can provide essential insight on the underlying mechanisms that govern biological systems; thus they have been proved the most valuable in microbial interaction inference.
Uniform random sampling is commonly used for obtaining an accurate picture of the whole solution space of a metabolic network. 
Sampling on metabolic networks at the microbial community level allows the robust highlighting of competition or/and cooperation among the organisms.

## Related work  

Since now, constraint-based metabolic modelling approaches at the community level have been implemented in the framework of the  [COBRA Toolbox](https://opencobra.github.io/cobratoolbox/stable/modules/analysis/multiSpecies/microbiomeModelingToolbox/mgPipe/index.html?highlight=mgpipe) on the [mgPipe](https://github.com/opencobra/cobratoolbox/tree/master/src/analysis/multiSpecies/microbiomeModelingToolbox/mgPipe) pipeline. 
[micom](https://micom-dev.github.io/micom/index.html) is a Python package addressing the same challenges. 
However, to the best of our knowledge, there is no software package supporting random sampling at the community level.

## Details of your coding project

The project could be split in the following tasks:

* The student should understand the theory and the algorithms of random sampling on metabolic networks as well as the basics of microbial interactions, by reading the literature and contacting the mentors in the bonding period. 
* Apply sampling methods implemented in [`volestipy`](https://github.com/GeomScale/volume_approximation) 
* Implement sampling for pairs of metabolic networks.
* Extract reactions found to compete robustly.
* Write tests and documentation  

## Expected impact

This project will benefit the most a great range of biological fields; from medicine to ecology, microbial interactions is the key to explain the underlying mechasnisms. The Python interface will allow the wide use of the software by the biological community.

## Mentors
Students, please contact both mentors below after completing at least one of the tests below.

- [Vissarion Fisikopoulos](https://vissarion.github.io) <vissarion.fisikopoulos at gmail.com> is an expert in mathematical software, computational geometry and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2019) and the R-project (2017-2019).

- [Apostolos Chalkis](https://tolischal.github.io) <tolis.chal at gmail.com> is a PhD student in Computer Science. His research focuses on mathematical computing, optimization and computational finance. He has previous experience in GSoC 2018 and 2019 as a student under Org. `R-project`, implementing state-of-the-art algorithms for sampling from high dimensional multivariate distributions. He is one of the authors of `volesti`.

- [Elias Tsigaridas](https://www-polsys.lip6.fr/~elias) <elias.tsigaridas at inria.fr> is an expert in computational nonlinear algebra and geometry with experience in mathematical software. He has contributed to the implementation, in C and C++, of several solving algorithms for various open source computer algebra libraries and has previous GSOC mentoring experience with the R-project (2019).

- [Haris Zafeiropoulos](https://hariszaf.github.io/profile) <haris-zaf at hcmr.gr> is a PhD candidate in the Biology Department at University of Crete. His focus is on microbial ecology and ecosystem functioning at the microbial dimension by making use of bioinformatics and furhter computational approaches. He has contibuted to the implementation of the Python interface of `volesti`.


## Tests
Students, please do one or more of the following tests before contacting the mentors above.


**Easy:** Compile and run `volesti`. Use the R extension to visualize sampling in a polytope.

**Medium:** Use the R extension to sample on the flux space of the metabolic network of [E.coli](bigg.ucsd.edu/models/e_coli_core)

**Hard:** Move the sample points returned from the **Medium** test in Python and plot the distributions of two co-ordinates (reaction fluxes).

<br/>

:100: 
**IMPORTANT:** For tips ask the mentors!
:100:
<br/>

## Solutions of tests
Students, please post a link to your test results here.
