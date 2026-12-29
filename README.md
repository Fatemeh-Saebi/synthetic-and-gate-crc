# Synthetic AND-gate genetic circuit for colorectal cancer stem cells

Mathematical model of a CRISPR/Cas9-based synthetic genetic circuit that behaves as a logical **AND gate**
on two promoters, **TCF/LEF (CD44)** and **PROM1 P1 (CD133)**, to selectively express the pro-apoptotic
gene **hBAX** in CD44⁺/CD133⁺ colorectal cancer stem cells (CSCs).
[Synthetic_AND gate Notebook](https://github.com/Fatemeh-Saebi/synthetic-and-gate-crc/blob/main/synthetic_biology.ipynb)
Course project 

## Circuit logic

1. The TCF (CD44) promoter drives **Cas9**.
2. The P1 (CD133) promoter drives **sgRNA** targeting *LacI* (flanked by hammerhead ribozymes).
3. SV40 constitutively expresses the **LacI** repressor, which blocks the CMV–lacO promoter of **hBAX**.
4. Only when both Cas9 and the sgRNA are present is *LacI* cleaved, which de-represses hBAX → apoptosis.

## Model

- Promoter activity: Hill functions, `P = TF^n / (K^n + TF^n)`
- AND gate: product of the two promoter activities, `P_CD44 × P_CD133`
- Dynamics (Cas9, sgRNA, LacI, hBAX): ODE system solved with `scipy.integrate.odeint`
- Noise: Euler–Maruyama stochastic simulation of the same system
- With the default inputs (β-catenin = 5, stemness TF = 5, K_CD44 = 3, K_CD133 = 2, n = m = 2)
  the AND-gate output is **0.634**.

## Notebook contents (`synthetic_biology.ipynb`)

| Section | Description |
|---|---|
| Hill functions | CD44 / CD133 promoter response and AND output |
| ODE model | Time course of Cas9, sgRNA, LacI, hBAX |
| Noise | Stochastic version of the circuit |
| AND-gate output | Quantitative value at default inputs |
| Surface plot | 3D AND-gate activation surface over both TF concentrations |
| Promoter strength | Strong vs. moderate vs. weak promoters |

## Run

```bash
pip install -r requirements.txt
jupyter notebook synthetic_biology.ipynb
```

## Notes

All parameters are in arbitrary units and were chosen for illustration, not fitted to experimental data.
Experimental validation (flow cytometry, Western blot, in vitro and xenograft models) is future work.

## Reference

Liu Y. et al., *Synthesizing AND gate genetic circuits based on CRISPR-Cas9 for identification of bladder
cancer cells*, Nature Communications 5, 5393 (2014).
