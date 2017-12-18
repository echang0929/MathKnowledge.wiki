## Introduction

### Linear Models

Models may be broadly classified as **deterministic** or **probabilistic**.

* In a deterministic model, the system outcomes and responses are precisely defined, often by a set of equations. Deterministic models abound in the sciences and engineering; examples include Ohm's law ( $E=IR$ ), the ideal gas law ( $PV=nRT$ ), and the first law of thermodynamics ( $\oint dW=J\oint dQ$ ). 
* In probabilistic models, the system outcomes or responses exhibit variability, because the model either contains random elements or is impacted in some way by random forces.

There is certainly no more important class of probabilistic model than the probabilistic **linear model** (**linear regression model**)
$$ y = \beta_0 + \beta_1x_1 + \beta_2x_2 + · · · + \beta_kx_k + \varepsilon $$ 

where 
* $y$ is the **outcome** or **response** variable, 
* $x_1, x_2, ..., x_k$ are a set of **predictor** or **regressor** variables, sometimes called **covariates**, 
* $\beta_0, \beta_1, ..., \beta_k$ are a set of **unknown parameters**, and 
* $\varepsilon$ is the **random error term**. 

We typically assume that the error term $\varepsilon$ has expected value zero.
$$ E(y) = \beta_0 + \beta_1x_1 + \beta_2x_2 + · · · + \beta_kx_k $$ 

Linear regression models are used widely for several reasons. 

* First, they are natural approximating polynomials for more complex functional relationships.
* The second reason for the popularity of linear regression models is that it is straightforward to estimate the unknown parameters $\beta_0,\beta_1,...,\beta_k$.
* Finally, there is a really nice, elegant, and well-developed statistical theory for the linear model.

### Nonlinear Models