# Black–Scholes and risk-neutral valuation

A step-by-step derivation of the Black–Scholes PDE and call formula. It then shows that pricing under the risk-neutral measure and pricing under the real-world measure give the same result.

**Notebook:** [black_scholes_derivation.ipynb](black_scholes_derivation.ipynb)

| Section | Derivation |
|:--|:--|
| I. Hedging and no-arbitrage | Delta hedge → Black–Scholes PDE |
| II. The drift in the PDE | PDE coefficients → stock process under Q (Feynman–Kac) |
| III. Girsanov's theorem | Weights, their normalization, law and independence of the increments |
| IV. The discounted price is a martingale under Q | PDE → no drift → martingale → pricing formula |
| V. The pricing integral | S(T) as a function of y ~ N(0,1) → European call formula |
| VI. Alternative route: the density of S(T) | Density of y → Jacobian → log-normal density of S(T) → the same call formula |
| VII. Two pricing routes | Q-expectation = weighted P-expectation |
| VIII. The full picture | The whole derivation in nine steps, with the measure used in each |
| Bonus: the heat equation | Short note: change of variables → heat equation → the same Q-expectation |
| Conclusion | What we proved and the assumptions behind it |

The notebook contains only text and formulas, so there is nothing to run. GitHub displays it directly.
