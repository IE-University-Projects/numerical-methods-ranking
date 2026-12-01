# Ranking sports teams as a rootfinding problem

Numerical Methods project. A team's rating is the solution of an equation, so ranking teams is a rootfinding problem.

- **Colley**: a linear system written as a fixed point (contraction theorem, predicted vs. actual iterations, error bounds) and solved by Newton in one step.
- **Bradley–Terry**: a nonlinear system from maximum likelihood, solved by fixed-point iteration, Newton and damped Newton. Unbeaten teams have no finite solution; a virtual game fixes this.

Data: a 4-team toy league (checked by hand) and 2017 FBS college football, with UCF as the running example.

## Run

```
pip install -r requirements.txt
jupyter notebook ranking.ipynb
```

The full notebook takes about 4 minutes to run, mostly the starting-point experiment.

## Data

- `data/cfb2017.csv`: all 776 games of the 2017 season between two FBS teams, bowls included (main analysis).
  Source: Kenneth Massey, https://masseyratings.com/scores.php?s=cf2017&sub=11604
- `data/cfb2017_div1.csv`: all 1503 Division I games (FBS and FCS), used for one Colley comparison.
  Source: https://masseyratings.com/scores.php?s=cf2017&sub=11590

## Figures

`figures/` holds the Colley error plot and the Bradley–Terry convergence plot, written by the notebook.
