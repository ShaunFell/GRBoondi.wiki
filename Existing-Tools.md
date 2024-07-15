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
| {x1, x2, x3,...} | val | 
| {y1, y2, y3,...} | val |

etc. The class is called `DataContainer` and is templated over a data type for the scalar data and coordinates. You can

 * add a data point using the `add_data(std::vector<data_type> coord, data_type data_point)` method.
 * grab all coordinates using the `get_coords()` method.
 * get all data using the `get_data()` method.
 * get a column of the coordinate data using `get_column(int n)` or `get_columns(int min_inx, int max_inx)`.


# Data Manipulation

There are various tools to manipulate data, such as nearest neighbor finding and linear interpolation.

### Nearest Neighbors

Given a set of N-dimensional vectors and a query N-dimensional vector, this algorithm finds the n nearest neighbors. Simply call the function using 

```
DataManipulation::find_nearest_neighbors(std::vector<std::vector<data_t>> a_matrix_data,std::vector<data_t> a_query_point, int a_n_neighbors)
```

where `data_t` is a template datatype. This returns value is a `std::pair<std::vector<data_t>, std::vector<std::vector<data_t>>>` type. The first position is the indicies of the nearest neighbors and the second is a vector of the nearest neighbors themselves. 


### Linear 2D interpolation

This function linearly interpolates scalars defined on a 2-dimensional plane. You can call the function using

```
DataManipulation::lin_interp_2d(std::vector<data_t> P1, std::vector<data_t> P2,
                     std::vector<data_t> P3, std::vector<data_t> query_point)
```

where `data_t` is the template datatype. The return value is a `data_t` datatype.


# File Reading

GRBoondi also offers utilities to read and import data from files which are in the format

| col1 | col2 | col3 | ... |
| ---- | ---- | ---- | --- |
| val1 | val2 | val3 | ... |
| val1 | val2 | val3 | ... |
| val1 | val2 | val3 | ... |

etc. In other words, a simple N x M matrix of data, which gets read in line by line. You can use the reader by initializing the class using

```
SimpleDataReader reader{filename};
```
where `filename` is the name of the file to be read in. You can access all the data by using the `get_data()` method, which returns a `DataContainer` object. A simple metamethod is the `transpose` method, which simply transposes all the data and returns a vector of vectors. 

# Examples

See the [Kerr-de Sitter](https://github.com/ShaunFell/GRBoondi/tree/ea22bcd57f7b19942411718f1539e50c8ea19cd0/Examples/ProcaKerrdeSitter) example for usage of these utilities, specifically the `SimulationParameters.hpp` file.

