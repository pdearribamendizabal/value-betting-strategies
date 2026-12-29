# Does the staking strategy matter? A bootstrap study

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

Risk analysis of four bankroll strategies on 2,250 real *value bets* (odds that look higher than they should be). From my Bachelor's Thesis in Statistics. It works like any capital-allocation problem: same opportunities, different sizing rules, very different risk.

![Bankroll over the historical sequence for each strategy](images/strategies.png)

## One history is not enough

A single sequence of bets tells you little, so I resampled it with bootstrap to see the spread of possible outcomes. All start with 1,000 units.

| Strategy | Average final bankroll | Probability of ruin | Probability of ending with a loss |
|---|---|---|---|
| Flat stake | 10,260 | 26 % | 0 % |
| Progressive | 14,591 | 35 % | 0 % |
| Proportional, fixed bankroll | 7,563 | 15 % | 0 % |
| **Proportional, dynamic bankroll** | **27,287** | **0 %** | 12 % |

- **Staking a share of the current bankroll** avoided ruin and grew the most, but with violent swings.
- **Fixed amounts** look calm on average and still went bust in 15 to 35 % of simulations.

![Average bankroll in the simulations](images/strategies_simulation.png)

## Read with care

These are simulated results on past data. They ignore account limits, changing odds and transaction costs, and resampling assumes the future looks like the sample. **This is a statistics project, not betting advice.**

## Run it

```bash
pip install -r requirements.txt
jupyter lab aplicacion_estrategias.ipynb
```

`dataset_definitivo.csv` holds the cleaned and labelled bets (2024-2025, detected with [BetBurger](https://www.betburger.com/)).

Bachelor's Thesis in Statistics, University of Valladolid, 2025. Supervisors: Agustín Mayo Íscar and Francisco Hernando Gallego.

---

**Pablo de Arriba Mendizábal** · [LinkedIn](https://www.linkedin.com/in/pdearribamendizabal) · [More projects](https://github.com/pdearribamendizabal)
