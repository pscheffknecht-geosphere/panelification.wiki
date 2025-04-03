# Panelification - Visualizer for Spatial Verification

## Requiremens and Environment
Panelification runs in its own conda environment, which can be created with the following command:
`conda create --name panelification python=3.8 numpy scipy pygrib pandas cartopy matplotlib flask pyresample joblib h5py xarray gdal netCDF pymsql`

## Usage
### Running Panelification - Command Line Arguments
| Argument | Short | Type | Default | Explanation |
| --- | --- | --- | --- | --- |
| `--parameter` | `-p` | `str` | `precip` | Select the parameter, currently only rain is fully supported. `precip` and `precip2` are both rain, but `precip2` has a higher scale and is automatically activated if the accumulation time is 24 hours or more.|
| `--precip_verif_dataset` | | `str` | `INCA` | Select the verification data set. `INCA` is the Austrian gridded precipitation analysis. Other options are `ANTILOPE` (French analysis), `OPERA` (European precipitation analysis based on radar), and `INCA_archive` (Austrian INCA analysis, from the GeoSphere Data Hub). `INCA_archive` will work anywhere, `INCA` will only work on GeoSphere machines, other observations need to be added to `../OBS` manually before they can be used. |
| `--region` | | `str` | `Dynamic` | Select the region from `regions.py`, if none is given, Panelification will search for the overlap of all models and observations and will verify in a rectangular subdomain that leaves 0.25° of border in each direction. |
| `--name` | `-n` | `str` | | Prefix which will be added to the names of any output file. |
| `--start` | `-s` | `str` |  | Starting date of the verification time window as `YYYYMMDDHH` - no spaces or formatting. Note that this may preven some models from being used if it sets the start of the verification window to a time where not model output is available. |
| `--duration` | `-d` | `int` | `1` | Length of the verification time window in hours. Note that this may preven some models from being used if it sets the end of the verification window to a time where not model output is available. |
| `--lead` | `-l` | `[int]` | `12` | Lead time before the start of the verification window, can either be 1, 2, or 2N values, where N is the number of different model configurations being verified. If one value is given, lead time range is from 0 to the given number of hours. Two values will be used as min and max lead time. Giving 2N values will determine the min and max lead time for each model configuration. |
| `--subdomains` | `-u` | `[str]` | `Default` | Select the verification subdomains as defined in `regions.py`. Any regions which does not have a `Default` subdomain will not work without manual selection. `--region Dynamic` does not require any subdomain selection. |
| `--sorting` |  | `str` | `default` | Sort panels by models as given in the command (`default`), or alphabetically (`model`) or by init time (`init`). |
| `--draw_subdomain` |  | `bool` | `True` | Toggle drawing the verification subdomain borders. |
| `--case` | `-c` | `str` |  | Select case from DCMDB - ***currently not working*** |
| `--experiments` | `-e` | `[str]` | | Experiments within the DCMDB case - ***currently not wroking*** |
| `--custom_experiment_file` |  | `str` | `custom_experiments.py` | Select the file which will be imported to get information abut custom experiments, this allows users to define their own models by name and setting paths, max lead times, output interval, color used for time series, etc... |
| `--custom_experiments` | | `[str]` |  | Select which models from your custom experiment file should be used in the verification |
| `--draw` | | `bool` | `False` | Select whether the results should be drawn as panels, if precipitation exceeds avg > 5 mm or max > 100 mm. For smaller values, see `--forcedraw`. |
| `--forcedraw` | | `bool` | `False` | Force plotting regardless of precipitation amount. |
| `--cmap` | | `str` | `mycolors` | Select the colormap, default `mycolors` is the GeoSphere precipitation color map. |
| `--forcescore` | | `bool` | `False` | Force scoring even if precipitation is low or zero. |
| `--draw_p90` |  | `bool` | `False | Toggle hatched contouring of the 90th percentile of precipitation in model and obs plots. This can be useful to understand how the D90-value works. |
| `--clean` | | `bool` | `False` | Toggle plotting without verification information. |
| `--mode` | | `str` | `normal` | Select between plotting modes, `normal` will draw the precipitation from the model and obs fields, `resampled` will draw the values after resampling to the verification subdomain. These are used to calculate the scores. `diff` will draw the difference between the model and observations instead. |
| `--fix_nans` | | `bool` | `False` | Replace any NaNs found in any obs or model field with zeros. |
| `--save` |  | `bool` | `False` | Save all original and resampled fields and scores to a pickle file. This can easily produce files with more than 1 GB, so use with caution. Useful for manual visualization of parts of the data. |
| `--fss_mode` | | `str` | `ranks` | Selects the coloring for the FSS plot, `ranks` will mark perfect scores, top 3 and below skill, and leave the rest white, unless `--greens` is selected. `relative` will calculate the average skilfull value for the same at each window size and precipitation threshold and visualize the deviation from this mean instead. 00|
| `fss_calc_mode` | | `str` | `same` | Determines the argument when calling the Fourrier filter from scipy (`same`, `full`, `valid`). An additional mode, `valid_adaptive` was added to allow the window to become a rectangle if only one side would exit the resampled data. |
| `--rank_by_fss_metric` | | `str` | `fss_condensed_weighted` | Select which score will be used for calculation of the overall ranks. Select between `fss_condensed` (equal weight for all window sizes and precipitation thresholds) and `fss_condensed_weighted`, which weights higher precipitation and smaller window sizes more strongly, reward models which are good at extreme precipitation and small spatial scales. |
| `--save_full_fss` | | `bool` | `False` | Save entire FSS score matrices to pickle file. |
| `--hidden` | | `bool` | `False` | Hide model names, this will also toggle `--clean` when used. |
| `--panel_rows_columns` | | [int, int] | `None` | Manually select the number of rows and columns in the panels. Will add lines until there is enough room if too small. |
| `--logfile` | | `str` | `None` | When given, the output will be redirected into a file. |
| `--loglevel` | | `str`| `info` | Select between `error`, `warning`, `info`, and `debug`, determines verbosity of the program. Can be combined with `--logfile`. |
| `--rank_score_time_series` | | [str] | `None` | Select scores for which time series are appended. Select from `fss_condensed` `fss_condensed_weighted`, `bias`, `mae`, `rms`, `corr` (pearson correlation), and `d90` (90th percentile displacement from the FSS. |
| `--highlight_threshold` | | `int` | `[]` | Add a green contour line for a certain precipitation threshold. |
| `--time_series_panel_width` | | `float` | `0.66` | Select width of time series plots, ***currently not working*** |
| `--tile` | | `[int, int`] | `None` | Like `--panel_rows_columns`. |
| `--check_ecfs` | | `bool` | `False` | Check ECFS for model data if the custom experiment files are not found at their given path but `ecfs_path_template` is given in the custom experiment information. |
| `--zoom_to_subdomain` | | `bool` | `False` | Zoom plots over subdomain +0.25° in each direction. |
| `--intranet_update` | | `bool` | `False` | Update panesl on the GeoSphere intranet website. Will not work on other machines, might get removed in future versions. |
| `--greens` | | `bool` | `True` | Add shades of green to FSS rank plot to indicate the FSS value. |
| `--dpi` | | int | 150 | Select the dpi of the output graphics. Use 300 or higher for clear plots for publications and/or presentations. Can create large PNGs and take a long time if many models are being compared. |

### Activating and Using the Web Interface
### Adding Your Own Simulations
### Adding Your Own Observations

## Output
### Classical Scores
### FSS Panel Explained
### Condensed Weighted FSS

## Parameters
### Rain
### Hail
### Lightning
### Brightness Temperature

## Paralellization Hack for Matplotlib