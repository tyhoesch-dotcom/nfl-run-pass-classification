# nfl-run-pass-classification
Logistic regression model predicting NFL run vs. pass plays using real data from games. Built in R using the nflfast data. 
## Data
- Training: 2024–2025 regular and postseason plays (66,737 plays)
- Test: 2023 season (34,200 plays), held out
- Source: nflfastR. Excluded scrambles, overtime, and non-run/pass plays.

## Method
- Predictors: down, yards to go (log), field position, shotgun, no-huddle,
  two-minute drill, time remaining (log)
- Down × yards-to-go interaction; backward selection by AIC
- Diagnostics: VIF (multicollinearity), Cook's distance, linearity check

## Results (2023 test set)
- AUC: 0.78
- Accuracy: 72.0% at a 0.5 threshold vs. a 60.0% pass-rate baseline
- Shotgun formation was the strongest predictor (odds ratio ≈ 3.8)
- McFadden R²: 0.18

## Reproduce
install.packages(c("nflfastR","dplyr","mltools","data.table","MASS","car","broom","pROC"))
Knit analysis/NFL_Project.Rmd

## Author
Tyler Hoesch — University of Pittsburgh, Statistics & Economics
