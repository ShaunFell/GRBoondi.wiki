GRBoondi offers various tools to aid development. They range from data management to file readers.

# Data management

GRBoondi offers two types of data managers. The first is a time series container which stores data in the following format

| time | data |
| --- | --- |
| t1 | {x1,x2,x3,x4,...} |
| t2 | {x1,x2,x3,x4,...} |

etc. The class is called `TimeDataContainer` and is templated over a data type for the data vectors. 

 * You can add a data point by calling the `update(double time, std::vector<data_type> data_point)` method.