---
layout: post
title: Factor analysis defaults in lavaan and Mplus
date: 2026-12-11
summary: A comparison between two statistical software applications.
categories: coding lavaan mplus
---

In statistical software like R, Mplus, or SPSS, the default analysis settings are important to consider. Normally, I only think about defaults when the bank contacts me, but different software settings (depending on the analysis) can drastically change your results. 

Two of the structural equation modeling (SEM) programs I use most frequently are lavaan (Rosseel, 2012) in R and Mplus (Muthén & Muthén, 2017).

### A brief history

Mplus is a proprietary statistical software developed by Bengt and Linda Muthén that allows researchers to analyze data in the SEM framework. It contains a large array of models (including latent variable, generalized linear, multilevel, factor analytical, latent class, time series, etc.) and both frequentist and Bayesian estimators. The software was originally released in 1998, and has been frequently updated since. The main programmer is Tihomir Asparouhov, and the Muthéns help with development and direction. Mplus also facilitates Monte Carlo simulation.

In 2010, Yves Rosseel released lavaan, which is an open-source SEM package for R which mimics many of the functionalities that Mplus offers. Lavaan is short for "**la**tent **va**riable **an**alysis," which I didn't realize until recently. Lavaan allows for the specification of many of the same types of models that Mplus can handle, and many additional packages have been published which extend the functionality; for example, blavaan (which allows for Bayesian estimation) and lavaangui (which gives lavaan a graphical interface). 

Lavaan is a popular alternative to Mplus for one simple reason: it's free. Mplus can get a bit pricey—a full commercial license for one year is $1095 at the time of writing. Open-source software offers users a respite from costs that may be otherwise prohibitively expensive.

Rumor has it that there may be some bad blood between Mplus and lavaan, as lavaan presumably draws prospective customers away from Mplus. Whenever Mplus gets updated, Rosseel typically updates lavaan shortly afterwards and implements the same functionalities. Still, Mplus remains the standard for commercial use because there is accountability: if your company uses lavaan for an analysis and gets the wrong answer due to a bug, your company is liable. If you use Mplus and get a wrong answer, Mplus is liable.

### Example code

As mentioned, both programs can handle SEM models. As an example, here is how you can specify a 3-indicator factor model in both Mplus and lavaan:

**Mplus:**  
`VARIABLE:`  
`NAMES = Y1 Y2 Y3;`  
`MODEL:`  
`X BY Y1 Y2 Y3;`

**lavaan:**  
`X =~ Y1 + Y2 + Y3`  

Both of these declarations are extremely bare-bones: No mean structure or variance information is explicitly included. However, both of the programs will impose a number of default settings on the analysis, which will drastically influence the result you obtain.

### Defaults

The Mplus defaults are listed in the Mplus user manual (Muthén & Muthén, 2017). The lavaan defaults can be obtained by running `lavOptions()`, which prints all default settings for the basic lavaan call. In lavaan, you can either run a model with the basic lavaan call `lavaan()`, or you can run it with a more high-level command such as `sem()` or `cfa()`. I always use `lavaan()` because it gives me more control over the exact settings my model is choosing. So, the defaults I list will all correspond to the `lavaan()` call. They may be quite different with `sem()` or `cfa()`. 

Here is a table of some relevant defaults for the two programs:

|   Option    | Mplus default | How to change (Mplus) | lavaan default | How to change (lavaan call) |
| -------- | ------- | ------- | ------- | ------- |
| Estimator  | Maximum likelihood | `ANALYSIS: ESTIMATOR = ;` | Maximum likelihood | `estimator = ""` |
| Missing data handling | FIML | `DATA: LISTWISE = ON;` | Listwise deletion | `missing = "FIML"` |
| Indicator intercepts | Estimated | `[Y1-Y3@0];` | Fixed to 0 | `int.ov.free = TRUE` or `Y1 ~ 1` | 
| Indicator residual variances | Estimated | `Y1-Y3@0;` | Fixed to 0 | `auto.var = TRUE` or `Y1 ~~ Y1` | 
| Factor means | Fixed to 0 | `[X];` | Fixed to 0 | `int.lv.free = TRUE` or `X ~ 1` | 
| Factor variances | Estimated | `X@0;` | Fixed to 0 | `auto.var = TRUE` or `X ~~ X` |
| Identification criterion | First loading fixed to 1 | `X BY Y1* Y2 Y3;  X@1;` | No default behavior | `auto.fix.first = TRUE` or `X =~ 1*Y1` | 
| Indicator residual covariance | Fixed to 0 | `Y1 WITH Y2` | Fixed to 0 | `Y1 ~~ Y2` |
| Exogenous factor covariance | Estimated | `X1 WITH X2@0` | Fixed to 0 | `auto.cov.lv.x = TRUE` or `X1 ~~ X2` |
| Observed predictor means | Fixed to sample values | `[X1];` | Fixed to sample values | `fixed.x = FALSE` or `X1 ~ 1` | 
| Observed predictor variances | Fixed to sample values | `X1;` | Fixed to sample values | `fixed.x = FALSE` or `X1 ~~ X1` | 
| Observed predictor covariances | Fixed to sample values | `X1 WITH X2;` | Fixed to sample values | `fixed.x = FALSE` or `X1 ~~ X2` | 

Hopefully, this is helpful! It's important to keep some of these defaults in mind when estimating models. Standard good practice is to manually specify some of this stuff (e.g., list all variances to be estimated), because otherwise differences in default settings may cause you to obtain discrepant results between software applications. Good luck lavaaning!











