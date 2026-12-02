# econ5200-PS4
# Three Designs, One Question

**ECON 5200: Causal Machine Learning & Applied Analytics, Problem Set 4**

Does a job-training programme raise workers' earnings? This project builds a simulated labour market where the true effect is known ($2,000), then tests whether three identification strategies can recover it.

## The simulated world

- 30,000 workers, seed `42`, true programme effect = **2.0** (constant across workers)
- Unobserved **motivation** raises both enrolment and earnings (upward bias)
- Programme **targeting** (eligibility when prior earnings < 20) pushes lower earners in (downward bias)
- Result: the naive enrolled-vs-not gap is **-11.08**, the wrong sign

## Designs and results

| Design | Identifying assumption | Estimate | Note |
|---|---|---|---|
| Covariate adjustment | No unobserved confounding given age, education, prior earnings | 3.43 (SE 0.065) | Still biased up by unobserved motivation |
| IV (distance to office) | Distance affects earnings only through enrolment | 1.94 (SE 0.313) | First-stage F = 1,387, well above 104.7 |
| Fuzzy RD (eligibility cutoff) | Continuity at the cutoff, no manipulation | 2.94 (robust CI 2.01 to 4.21) | Sensitive to bandwidth |

**Chosen design: IV.** Office-clustered 95%
