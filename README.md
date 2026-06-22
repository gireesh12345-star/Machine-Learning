# Beyond the U-Curve: the Bias–Variance Tradeoff and Double Descent

A short teaching tutorial (with runnable code) on the classical bias–variance tradeoff
and the modern phenomenon of **double descent**, where test error peaks at the
interpolation threshold (`p = n`) and then falls again as models grow.



## Run it

**Google Colab (no setup):** upload `double_descent_tutorial.ipynb`, then
*Runtime ▸ Run all*. Both figures regenerate in under a minute.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook double_descent_tutorial.ipynb
```

## What the figures show

**Figure 1** — polynomial regression on `f(x) = sin(2πx)`: degree 1 underfits, degree 9
overfits, degree 3 is the sweet spot. The right panel decomposes test error into
bias², variance, and irreducible noise; their sum is the classic U-curve.

**Figure 2** — test error vs model size `p/n`: the unregularised ("ridgeless") fit spikes
at the interpolation threshold `p = n` and then descends a second time; ridge
regularisation flattens the spike.

## References

Geman, S., Bienenstock, E., & Doursat, R. (1992). Neural networks and the bias/variance dilemma. *Neural Computation*, 4(1), 1–58.

Belkin, M., Hsu, D., Ma, S., & Mandal, S. (2019). Reconciling modern machine-learning practice and the classical bias–variance trade-off. *PNAS*, 116(32), 15849–15854. doi:10.1073/pnas.1903070116

Belkin, M., Hsu, D., & Xu, J. (2020). Two models of double descent for weak features. *SIAM Journal on Mathematics of Data Science*, 2(4), 1167–1180. *(basis of the Part 2 experiment)*

Nakkiran, P., Kaplun, G., Bansal, Y., Yang, T., Barak, B., & Sutskever, I. (2021). Deep double descent: where bigger models and more data hurt. *J. Stat. Mech.*, 124003 (also ICLR 2020).

Hastie, T., Montanari, A., Rosset, S., & Tibshirani, R. (2022). Surprises in high-dimensional ridgeless least squares interpolation. *Annals of Statistics*, 50(2), 949–986.

Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning* (2nd ed.), Ch. 7. Springer.

## Licence

Released under the MIT Licence see `LICENSE`.
