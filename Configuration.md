1. [The JSON](https://github.com/jkguiang/AutoDQM/wiki/Configuration#the-json)
2. [Adding Your Subsystem](https://github.com/jkguiang/AutoDQM/wiki/Configuration#adding-your-subsystem)

## The JSON
If AutoDQM is not already configured for your subsystem, you can easily push configurations for it. AutoDQM has a conveniently named `configs.json` whose current state can be found [here](https://github.com/jkguiang/AutoDQM/blob/release-v2.0.0/configs.json), where each entry in the JSON contains the appropriate instructions for AutoDQM's processing algorithms. Let's break it down:

#### Example entry:
```python
1 "CSC": {
2     "main_gdir":"DQMData/Run {0}/CSC/Run summary/CSCOfflineMonitor/",
3     "hists":[
4       {
5         "ks_cut":0.0,
6         "norm_type": "row",
7         "path":"Occupancy/hORecHits"
8       }

...

25      {
26        "ks_cut":0.0,
27        "path":"recHits/hRHGlobal*"
28      },

...

40      {
41        "always_draw":true,
42        "path":"Digis/hWirenGroupsTotal"
43      },
```
`"CSC"`: Each entry in the JSON is indexed by the acronym of the subsystem: in this case, "CSC". Each subsystem is, itself, another python dictionary.

`"main_gdir"`: The path to the DQM histograms for any subsystem included in the DQM `.root` files. Generally, each run has a different run number in its directory path, so we put a pythonic `"{0}"` in its place so that the path string may be used dynamically in the processing script.

`"hists"`: This is a list of python dictionaries which each contain the path to specific histograms for AutoDQM to process as well as several tuning parameters.

   - `"path"`: This specifies the path to the histogram. If there are many histograms of the same type, you may use an asterisk to tell AutoDQM to find all histograms of a matching path (see line 27 above). **_This is the ONLY required parameter for every histogram_**
   - `"ks_cut"`: This is the cut for the Kolmogorov-Smirnov Test that is run on 1D histograms.
   - `"norm_type"`: Currently AutoDQM only normalizes histograms by two schemes: row-by-row or as a whole. If you would like AutoDQM to normalize this histogram row-by-row, you would include this option, pointing to `"row"`. Otherwise, you do not need to include this parameter.
   - `"always_draw"`: Include this parameter pointing to the boolean value `true` to tell AutoDQM to _always_ draw this histogram.

## Adding Your Subsystem
To add your subsystem, simply clone the latest release, make the necessary additions to `configs.json`, then make a pull request. We will then look over the changes you've submitted and approve them.
