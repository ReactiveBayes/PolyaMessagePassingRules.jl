# PolyaMessagePassingRules

!!! warning "Licence: GPL-3"
    This package is licensed under **GPL-3**, because its dependency PolyaGammaHybridSamplers is.
    The engine and the other rule packages are MIT and do not depend on it; a model that loads
    this package is subject to the GPL.

Two [factor nodes](@extref MessagePassingRulesBase glossary-factor-node) for count data through
the logistic, [`BinomialPolya`](@ref) and [`MultinomialPolya`](@ref). Both are augmented with
Pólya-Gamma variables, so that the [messages](@extref MessagePassingRulesBase glossary-message)
towards their weights are normal and a normal prior on the weights stays conjugate. Use them for
binomial or logistic regression, and for multinomial regression.

```@docs
PolyaMessagePassingRules
```

!!! info "Where these rules run"
    [ReactiveMP](https://reactivebayes.github.io/ReactiveMP.jl/dev/) runs these rules on a factor
    graph, which [RxInfer](https://github.com/ReactiveBayes/RxInfer.jl) builds from a
    [GraphPPL](https://github.com/ReactiveBayes/GraphPPL.jl) model. The examples here call the
    rules directly, as a test does.

## [The augmentation](@id polya-augmentation)

For a count `y` out of `b` trials with log-odds `ψ`, the Pólya-Gamma identity of Polson, Scott
and Windle (2013),

```math
\frac{(e^{\psi})^{y}}{(1 + e^{\psi})^{b}}
  = 2^{-b} e^{\kappa \psi} \int_0^\infty e^{-\omega \psi^2 / 2} \, \mathrm{PG}(\omega \mid b, 0) \, d\omega,
\qquad \kappa = y - b / 2,
```

makes the likelihood Gaussian in `ψ` given `ω ~ PG(b, ψ)`. The
[rules](@extref MessagePassingRulesBase glossary-rule) replace `ω` by its mean at the current
estimate of `ψ`, read from the message on the weights' own edge. A model must therefore give that
message an [initial message](@extref MessagePassingRulesBase glossary-initial-message). The
[average energies](@extref MessagePassingRulesBase glossary-average-energy) are those of the
original likelihoods, not of the augmented ones.

## Pages

- [BinomialPolya](@ref page-binomial-polya): `y ~ Binomial(n, σ(xᵀβ))`, with its algorithm
  [`BinomialPolyaApproximation`](@ref).
- [MultinomialPolya](@ref page-multinomial-polya): `x ~ Multinomial(N, p(ψ))` by logistic
  stick-breaking, with its algorithm [`MultinomialPolyaApproximation`](@ref) and the helpers
  [`logistic_stick_breaking`](@ref) and [`compose_Nks`](@ref).

## Credits

`BinomialPolya`, `MultinomialPolya` and their rules are İsmail Şenöz's
([@ismailsenoz](https://github.com/ismailsenoz)), first implemented in ReactiveMP in
[ReactiveMP.jl#438](https://github.com/ReactiveBayes/ReactiveMP.jl/pull/438) and
[ReactiveMP.jl#445](https://github.com/ReactiveBayes/ReactiveMP.jl/pull/445). They rest on the
Pólya-Gamma augmentation of [1], and `MultinomialPolya` on its logistic stick-breaking form [2].

1. N. G. Polson, J. G. Scott and J. Windle, "Bayesian inference for logistic models using
   Pólya–Gamma latent variables," Journal of the American Statistical Association
   108(504):1339–1349, 2013.
   [doi:10.1080/01621459.2013.829001](https://doi.org/10.1080/01621459.2013.829001)
2. S. W. Linderman, M. J. Johnson and R. P. Adams, "Dependent multinomial models made easy:
   stick-breaking with the Pólya-gamma augmentation," Advances in Neural Information Processing
   Systems 28, 2015, pp. 3456–3464. [arXiv:1506.05843](https://arxiv.org/abs/1506.05843)
