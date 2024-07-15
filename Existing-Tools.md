GRBoondi offers various tools to aid development. They range from data management to file readers.

# Data management

GRBoondi offers two types of data managers. 

The first is a time series container which stores data in the following format

| time | data |
| --- | --- |
| t1 | {x1,x2,x3,x4,...} |
| t2 | {x1,x2,x3,x4,...} |

etc. The class is called `TimeDataContainer` and is templated over a data type for the data vectors. You can

 * add a data point by calling the `update(double time, std::vector<data_type> data_point)` method.
 * extract the vector of time points by calling `.get_time_data()`.
 * extract a particular time point by using the `[]` operator, i.e. `TimeDataContainer[0.4]` returns the vector of data at that point.

The second is a simple scalar data container. It stores data in the following format

| coordinate | scalar data |
| --- | --- |
| {x1, x2, x3,...} | | val| 
| {y1, y2, y3,...} | val |

etc. The class is called `DataContainer` and is templated over a data type for the scalar data and coordinates. You can

 * 