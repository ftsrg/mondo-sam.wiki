## Reporting

The automatic diagram generation depends on the appropriate CSV format that contains the measurement results. The results follow a long row orientated concept, which means, every row in the CSV represents a certain result of the execution of an atomic phase restricted to only one metric. For instance, only one running benchmark with one existing tool and scenario, but with five evaluated phases (two measured metrics for each phase such as time and memory) entails a CSV file with ten rows. 

One required expectation about the CSV file is the precisely corresponding header. The necessary columns are the following:

* `PhaseName`: Identifies the executed atomic phase. It is recommended to name differently the phases which involve various functionalities.
* `Tool`: The name of the measured tool.
* `Iteration`: Indicates the number of executions of one certain phase in a running benchmark.
* `CaseName`: Identifies the benchmark case after its name.
* `MetricValue`: The exact value of the measured metric. This one will be represented on the y-axis on the plots.
* `RunIndex`: Similarly to the iteration parameter, it denotes an index, however, it is related to the number of running benchmarks with same configurations. The RunIndex parameter assures that every benchmark with the same configuration can be treated separately, and thus, (typically) the median of the uniform metric values are represented. In the other case, if the RunIndex values were the same as the other configuration parameters (as Tool, Scenario, Size etc.), the values of the same metrics would be summarised.
* `MetricName`: Indicates the measured metric after its name.
* `Sequence`: Identifies a precise order amongst the evaluated phases in a benchmark. Actually, this parameter is not used during the reporting process.
* `Scenario`: Denotes the name of the current scenario.
* `Size`: Basically, it represents the used model after its size, however it is also can be used as an identifier of the models, in the case, if the precise size cannot be quantified for the models.

The result serializer and the Python converter always provides an appropriate format.

The reporting mechanism is controlled by the `reporting/config.json` file. A possible configuration is seen below:

```javascript
{
  "Plot": [
    {
      "X_Dimension": "Size",
      "Legend": "Tool",
      "Summarize_Function": [
        "Check",
        "Edit"
      ],
      "Title": "Check+Edit phase, SCENARIO CASENAME",
      "Metrics": [
        "Time"
      ],
      "Metric_Scale": -6,
      "Min_Iteration": 1,
      "Max_Iteration": -1,
      "Y_Label": "Time (ms)",
      "X_Axis_Scale": "con",
      "Y_Axis_Scale": "log2",
      "Extensions": [
        "png"
      ]
    }
  ]
}
```

As it is seen above, key-value parameters define what kind of plots are being generated precisely. The parameters and their possible values are the following:
 * `X_Dimension`: Defines the represented dimension on the x-axis. Its value can be chosen from the predefined header.
 * `Legend`: Indicates the legend on the plot. The results will be grouped by this parameter.
 * `Summarize_Function`: It includes arbitrary number of benchmark phases as an array. Every listed phase and the corresponding metric values to them will be summarised on the diagrams. For clarity's sake, the configuration above entails that the values of the defined metric (Time) will be summarised, restricted to the given phases, Check and Edit.
 * `Title`: This string will be showed on the plots as a title. In order to receive comprehensive fitting titles to the current diagram, it is feasible to define templates in the title, which will be injected by the current value of certain parameter. For instance, the configuration above defines a title with the templates SCENARIO and CASENAME. As a result, the certain name of the scenario and the current benchmark case will be inserted to the string, thus, it will correspond to represented data as well. The possible templates: `SCENARIO`, `TOOL`, `SIZE`, `CASENAME`, `PHASENAME`. It is necessitated to write every one of them uppercase.
 * `Metrics`: Similarly to the Summarize_Function, it represents an array, and contains the metrics which will be represented on plots. In other words, the listed metrics and the belonging values to them will be summarised on the diagrams.
 * `Metric_Scale`: The MetricValue columns's results will be modified with adjusted parameter. This parameter denotes the exponent of ten with which the MetricValue will be multiplied. In this case, `-6` means that a values will be divided by a million. If the value of this parameter equals to `0`, the results will not be changed. On the other hand, if the value is `3`, the values of the metrics will be multiplied by one thousand. The value of the parameter can be any arbitrary integer.
 * `Min_Iteration`: Determines the first represented iteration. With the usage of `Max_Iteration`, they define an interval.
 * `Max_Iteration`: Similarly the previous one, but defines the maximum iteration. If the value equals to -1 (or lower), every possible iteration will take into account.
 * `Y_Label`: Names the label on y-axis.
 * `X_Axis_Scale and Y_Axis_Scale`: Determine the scales on axes. Three options are available: `con` - continuous, `log2` - two-base logarithm, `factor` - handle the values as factors. The latter is recommended in that case, if the gaps between the values cannot be represented equally, or the values on the x/y dimension are not numbers (actually, if the certain values are not numbers, they are treated as factors automatically by the reporting script).
 * `Extensions`: The generated plots will be saved to the given formats. More than one can be listed in the same time.