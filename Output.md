## Graphics
### Observations
Each set of panels will contain the observations as first graphic in the top left spot. This will also show the name of the obs data set.

### Title of each panel
The title consists of the model configuration or experiment name as given in `custom_experiments.py` or whichever file is selected, followed by the ***init time of the simulation***. The number in parentheses is the rank among the sample shown.

![grafik](https://github.com/user-attachments/assets/bc952c89-5275-45df-9191-c5f2f55ca5e3)

### Classical Scores
For each model, Panelification calculates several classical scores, pretending that each grid point is a station. This includes bias, MAE, RMSE, and the Pearson correlation coefficient. The D90 is based on the Fraction Skill Score and is defined as half of the smallest window size for which the FSS is skillful when comparing the 10% of grid points with the highest precipitation with the observations and the model. Note that this means that the absolute threshold will not be the same.
![grafik](https://github.com/user-attachments/assets/db8ddca5-23ac-4d67-99d6-ca76882d7e95)


### Display of the Fraction Skill Score
![grafik](https://github.com/user-attachments/assets/0ad57659-4fcf-4ea2-82dd-1f83b73d55e0)

Instead of showing all numbers, Panelification visualizes the FSS by marking the best performing simulations among the comparison. The hierarchy is:
1. Check whether the score is perfect, if so, assign bright green
2. Check whether the score is in the top 3 for the given combination of threshold and window, if so, make half of the square golden, silver or bronze.
3. Check if the score is at least skillful, if not, mark it with a frequency bias indicator
4. Check whether `--greens` is activated, if so, mark all skillful scores accordingly 

### D90-Marking
The option `--draw_p90` activates hatching the 10% of grid points with the highest precipitation. This allows to compare how these values are distributed in the different experiments.

![grafik](https://github.com/user-attachments/assets/a3511db0-0d24-4e4b-8fe2-6c1235078e27)

### Time Series
When using `--rank_score_time_series`, the user can specify a list of scores which are calculated by Panelification. For each of the given scores, a plot is produced that shows the corresponding score for each of the models in the comparison. Each model configuration will be represented by a line plot where the score is shown for each init time of the model. In many cases, this results in scores that will improve from left to right, as the simulation lead time decreases.

![grafik](https://github.com/user-attachments/assets/891c56cd-f9c4-45c6-809a-93a3eef19617)

## ASCII Files
In addition to the graphics, Panelification will also store scores in ASCII files, which are located in `SCORES`. This includes scalar values, the FSS is *not* stored here. See below.

## FSS Values
Full Fraction Skill Score values will only be saved if `--save_full_fss` is active, by default this option is off. These files will be stored in `DATA`.

## Full Data
This option will cause Panelification to save all data used while generating the panels, this includes the full precipitation fields for each model and the observations as well as the resampled precipitation fields used for scoring. In addition, these files will also contain all scores, including full FSS matrices. This option can generate large files, so use it with caution.