[[images/home/autodqm_logo.png]]
AutoDQM is a statistical tool for Data Quality Management (DQM) at the Large Hadron Particle Collider.
1. [Motivation](https://github.com/jkguiang/AutoDQM/wiki#motivation)
2. [The Statistical Arsenal](https://github.com/jkguiang/AutoDQM/wiki#the-statistical-arsenal)
2. [Example Output](https://github.com/jkguiang/AutoDQM/wiki#example-output)

## Motivation
[[images/home/D_plus_R_equals.png]]
Before AutoDQM, DQM shifters were tasked with looking at hundreds of DQM histograms, looking for hard-to-spot issues in data collection. AutoDQM runs long established statistical tests using ROOT on these graphs and outputs outliers on a simple, but effective, GUI that expedites the shifters' task.

## The Statistical Arsenal
AutoDQM uses a variety of long-established statistical tests to determine how similar a "data" run is to a reference run selected by the DQM shifter.
### Bin-by-Bin Pull Values
[[images/home/pull_values.png]]
For 2D histograms AutoDQM produces a duplicate of the original graph with each bin value replaced by the pull value calculated between that bin in the reference and data histograms.
### Kolmogorov-Smirnov Test

## Example Output:
[[images/home/example_output.png]]
Here, Run 301531 was taken as the 'data' run with Run 300811 as the reference. AutoDQM outputted a more readable graph with clear indications that there are some dead cells.