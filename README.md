# Bermudan Swaption Pricing in the One-Factor Hull–White Model

This repository contains a course project on the pricing of a Bermudan payer swaption in the one-factor Hull–White model.

The study is based on two numerical approaches:
- a recombining trinomial tree with backward induction;
- a Monte Carlo method combined with the Longstaff–Schwartz least-squares regression procedure.

Before addressing the Bermudan case, the corresponding European swaption is priced as a benchmark using a Jamshidian-type decomposition and a direct Monte Carlo valuation. The project then compares the two Bermudan pricing methods in terms of valuation, sensitivity analysis, numerical stability, convergence, and computational cost.

The repository is intentionally kept close to the original academic submission. It contains the report and the notebook used for the numerical implementation.

---

## Project overview

The objective of the project is to study Bermudan swaption pricing in a coherent one-factor interest-rate framework and to compare two standard numerical methods used for early-exercise problems.

The implementation is carried out in a stylized setting with:
- a flat initial zero-coupon curve;
- a one-factor Hull–White short-rate model;
- an at-the-money payer swaption specification used as the baseline case.

A first step of the work consists in validating the implementation on the European case. Once this benchmark is established, the Bermudan swaption is priced with both a trinomial tree and a Longstaff–Schwartz Monte Carlo approach.

---

## Product and model

The product studied is a Bermudan payer swaption, that is, an option giving the right to enter into a payer interest-rate swap on several predetermined exercise dates.

The numerical setup used in the project is the following:
- flat initial curve: P(0,T) = exp(-r0 T), with r0 = 2%;
- Hull–White parameters: a = 0.10 and sigma = 0.01;
- European exercise date at 2 years;
- underlying swap running from 2.5 years to 7 years on a semiannual grid;
- Bermudan exercise dates every six months from 2 years to 6 years.

The Hull–White model is used in its one-factor short-rate formulation under the risk-neutral measure. Its main advantages in this context are the exact fit to the initial curve, the affine bond-pricing structure, and the possibility of implementing both tree-based and simulation-based pricing methods.

---

## Numerical methods

### 1. European benchmark

Before treating early exercise, the project first prices the corresponding European payer swaption using:
- a Jamshidian-type decomposition;
- a direct Monte Carlo valuation.

This benchmark step is used to validate the implementation in a simpler setting before moving to the Bermudan case.

### 2. Bermudan pricing by trinomial tree

The first Bermudan pricing method is a recombining trinomial tree built on the centered Gaussian factor of the Hull–White model.

At each node:
- the continuation value is computed by backward induction;
- the exercise value is evaluated whenever the date belongs to the Bermudan exercise set;
- the option value is taken as the maximum of continuation and exercise values.

This approach is natural in a one-factor short-rate setting and is well suited to early-exercise features.

### 3. Bermudan pricing by Longstaff–Schwartz Monte Carlo

The second method is a least-squares Monte Carlo approach.

The continuation value is approximated by regression on polynomial basis functions of the simulated state variable. In this implementation, polynomial functions up to degree three are used.

This method is more flexible than the tree approach and is easier to extend to richer state spaces, although it is also more sensitive to simulation noise and regression design choices.

---

## Main results

The project shows that:
- the European Monte Carlo estimate is close to the Jamshidian-type benchmark;
- the Bermudan swaption value is higher than the European value, as expected;
- the trinomial tree and Longstaff–Schwartz methods lead to close Bermudan prices;
- the sensitivity results are consistent with financial intuition:
  - prices decrease as the strike increases;
  - prices increase with volatility;
  - on the chosen grid, prices decrease when the mean-reversion parameter increases.

The study also includes:
- a convergence analysis for the tree with respect to the time step;
- a convergence analysis for the Monte Carlo method with respect to the number of simulated paths;
- a comparison of CPU times across methods.

