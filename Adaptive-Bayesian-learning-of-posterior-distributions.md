## Background  

Computing expected values of functions with respect to a posterior distribution is crucial
for countless Bayesian models and relevant applications. The problem involves the computation
of a multivariate integral. Powerful methods to estimate the integral are
based on Monte Carlo estimation and importance sampling. However, in many instances in practice
the approximation of the posterior distribution, that importance sampling requires, may
not be sufficiently good and thus the accuracy would be low or the run-time too large.
Moreover, when the posterior distribution has a complex multimodal density then
Markov Chain Monte Carlo (MCMC) sampling algorithms may have a poor performance which leads to
bad estmations. During this project the student will implement the algorithm in [1]
which provides generic approximations to n-dimensional posterior distributions through
an importance sampling strategy.


## Related work

The algorithm in [1] does not use MCMC sampling. In particular, the importance function
is a product of k univariate of Student-t densities and a k-dimensional betaLiouville density.
The parameters of the densities and the number of components in the mixtures are adaptively
optimized along the Monte Carlo sampling. Their motivation comes from sophisticated Bayesian
models from econometrics. Our basic idea is based on [2] celebrated theorem which states that
the posterior density can be written as a product of n univariate marginal densities and a
n-dimensional copula density for which the marginal probability of each variable is a uniform
density on (0, 1).

## Details of your coding project  

The implementation of the student will be an addition to C++ `volesti` package. She/he will (a)
implement exact sampling from univariate t-student, beta, Dirichlet and finite mixture of
beta-Liouville densities, (b) a minimizer function for chi-squared distance between two densities,
(c) implement adaptive importance sampling algorithm and (d) implement non-adaptive importance sampling algorithm.

## Expected impact  

The impact will be really important in Bayesian inference, multivariate integration and certain applications
in econometrics

## Mentors

- [Apostolos Chalkis](https://tolischal.github.io) <tolis.chal at gmail.com> is a PhD student in Computer Science. His research focuses on mathematical computing, optimization and computational finance. He has previous experience in GSoC 2018 and 2019 as a student under Org. `R-project`, implementing state-of-the-art algorithms for sampling from high dimensional multivariate distributions. He was GSOC mentor in three projects with Geomscale (2020). He is one of the authors of `volesti`.

- [Marios Papachristou](https://papachristoumarios.github.io/) < papachristoumarios at gmail.com > is a PhD student in the Computer Science Department at Cornell University. His primary research interests lie within the field of Data Science. He has previous experience in GSoC 2018 and 2020 as a student under Org. FOSS and GeomScale. He was GSoC mentor in GSoC 2019.  

- [Elias Tsigaridas](https://www-polsys.lip6.fr/~elias) <elias.tsigaridas at inria.fr> is an expert in computational nonlinear algebra and geometry with experience in mathematical software. He has contributed to the implementation, in C and C++, of several solving algorithms for various open source computer algebra libraries and has previous GSOC mentoring experience with the R-project (2019) and Geomscale (2020).

## Tests

- Easy: compile and run `volesti`. Read the CRAN package [documentation](https://cran.rstudio.com/web/packages/volesti/volesti.pdf), generate a random H-polytope and compute its volume.
- Medium: Use the R package [cubature](https://CRAN.R-project.org/package=cubature) to compute the integral of `f(x) = exp^{-a||x||^2}` over the cube `[-1,1]^n`, for various values of `a` and dimension `n` until it crashes.
- Hard: Use `volesti` to approximate the same integrals as in previous test by [simple Monte Carlo](https://en.wikipedia.org/wiki/Monte_Carlo_integration) based on uniform sampling and by Importance Sampling using multivariate spherical Gaussian. Comment on the accuracy and run-time. 
