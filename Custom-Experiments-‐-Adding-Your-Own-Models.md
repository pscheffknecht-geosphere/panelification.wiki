## The `custom_experiments_*.py` File
Custom experiments are defined in dictionaries, which have an entry for each model configuration. Below is an example of some models defined for ATOS. Note that the `--custom_experiment_file` command line argument will let you pick which file to use. This also allows users to neatly separate anything immediate and short term from other models that they may use on a regular basis.

```python
# examples of custom experiments   

"ifs-highres": {   
        "init_interval"    : 24,
        "output_interval"  : 1,
        "max_leadtime"     : 240,
        "accumulated"      : True,
        "path_template"    : "/home/kmek/panelification/MODEL/ifs-highres/ecmwf_precip_%Y%m%d_%H+%LLLL.grb",
        "unit_factor"      : 1000.,
        "on_mars"          : True,
        "color"            : "black"
        },
    "deode_arome_500_austria": {
        "init_interval"    : 24,
        "output_interval"  : 1,
        "max_leadtime"     : 48,
        "accumulated"      : True,
        "path_template"    : ["/perm/kmek/deode500/CY48t3_AROME_CASES/%Y/%m/%d/%H/GRIBPFDEODAUSTRIA_CASES+%LLLLh00m00s",
                              "/home/kmek/panelification/MODEL/DEODE_AT_500m/%Y/%m/%d/%H/GRIBPFDEODAUSTRIA_CASES+%LLLLh00m00s"],
        "ecfs_path_template":"ec:/kmek/deode/CY48t3_AROME/archive/%Y/%m/%d/%H/GRIBPFDEODAUSTRIA_CASES+%LLLLh00m00s",
        "unit_factor"      : 1.,
        "on_mars"          : False,
        "color"            : "navy"
        },
    "arome-paris" : {
        "base_experiment"  : "deode_arome_500_austria",
        "path_template"    : "/scratch/rm6/meteofrance/paris500/%Y%m%d00/rain%Y%m%d%H%LL.grib"
        },
 ```

| Key | Explanation |
| --- | --- |
| `init_interval` | Determines how often the experiment is available. E.g., if `init_interval` is set to 6, Panelification will only look for 00, 06, 12, and 18 UTC forecasts. However, it is fine to just set it to one hour, if a forecast does not exist, Panelification will just skip over it. |
| `output_interval` | Determines how often output is produced for a given model. This is important of the end or start of the verification window falls on an hour when no model output is available. For instance, Panelification will skip a model with 3 hour output interval if the verification window length is not divisible by 3. It will also skip over a forecast if the init interval is 6 hours, the output intervall is 3 hours but the 3 hour verification window starts at 14 UTC. Because it will assume output is only available at 12, 15, and 18 UTC, not 14 and 17 UTC. |
| `max_leadtime` | Panelification will skip over any model whose max leadtime is shorter than lead + verification window length. |
| `accumulated` | Panelification will need to know whether the precipitation in the output file is accumulated or not. |
| `path_template` | Tells Panelification where to look for the files, this can be a list, in which case the entries are tried in sequence until files are found. *Note that if the start and end are found in different directories, it can still work, but if the two files contain different grids, it will fail.* |
| `unit_factor` | Needed for files which do not contain the precipitation in mm. |
| `on_mars` | ***Only on ECMWF machines!*** If `True`, a mars request template needs to be present in `mars_request_templates.py` |
| `ecfs_path_template` | ***Only on ECMWF machines!*** If given, Panelification will first search the path template, and only if the files re not found, it will try to copy the files from ECFS. | 
| `color` | Select the color for the experiment used in time series plots. |
| `base_experiment` | If this is set, you can skip some of the basic settings like init interval, output interval, etc... |

## `mars_request_templates.py`

Contains a dictionary of strings which are filled to form a mars request. If a custom experiment is available on mars, *the same key must be avialable* in the both, the custom experiments and mars request template dictionary.  