
### 1.2 Using segments
To analyze data sets that contain data points that need to be fitted by a different set of underlying parameters, segment indices can be used. For that, a `segment_col` in the `csv_config` file can be specified. This column should contain the _segment index_ specifying for each data point to which segment it belongs. The segment indices are required to be consecutive and start at index 0. 

The likelihood maximization that determines the parameter estimates is run independently for each segment. That means there is no difference between running different segments in separate runs or as part of the same data set. The same behavior is used for 1d scans. However, the predictions as well as the calculation of the joint probabilities that are used for the correlation functions are calculated by iterating through the entire data set. For that, the following scheme is used
![](Segments_scheme.png)
Note that in the example below, the prior calculation to go from time points 2 to 3 and vice versa both take the parameters of the 0th segment.

For each segment in the data set, one parameter file is required, submitted in the order of the segment indices. For example:
```
./RealTrace -b parametersA.txt parametersB.txt ... 
```
will use the parameters in the file `parametersA.txt` for the segment with index 0 and the parameters in the file `parametersB.txt` for the segment with index 1, etc...