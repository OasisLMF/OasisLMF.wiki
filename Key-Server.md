# Interface for Keys lookup

The Keys look up process interface now has a new generic interface in order to reduce the amount of code needed to define and run a keys look up process. 



## Setup

### Basic execution

This section goes through step by step on how to run a basic model.

Before we use the new interface we should explore how we run the lookup process in general. This can be done with the command below:

```
oasislmf model run --config ./us_oasislmf_mdk.json
```

What we have done is merely run the model using the [oasislmf](https://pypi.org/project/oasislmf/) pip module. Here we have to define the config file. If we look at the config file for this example, we get the following contents:

```json
{
  "analysis_settings_json": "analysis_settings.json",
  "lookup_data_dir": "keys_data/US_FLOOD",
  "model_data_dir": "model_data/US_FLOOD",
  "model_version_csv": "keys_data/US_FLOOD/ModelVersion.csv",
  "oed_accounts_csv": "tests/exposures/test_acc.csv",
  "oed_location_csv": "tests/exposures/test_loc_10_eve1.csv",
  "write_chunksize": 200000,
  "lookup_config_json": "keys_data/US_FLOOD/new_key_server.json"
}
```

What we have is the parameters for the execution of the model which we will explore in the general [config](general-config-file) subsection.

It has to be noted that the ```lookup_config_json``` parameter is the one that we add if we want to use the new interface as this is the [lookup config](lookup-config-file) that defines the steps for the lookup. The process behind running the keys lookup happens in the [oasislmf](https://pypi.org/project/oasislmf/) package via the steps below:

![basic key flow](./static/key_flow.png "basic key flow"){:height=40% width=40%}

Once the flow above has executed, the class that you have defined that inherits the [```Lookup```](https://github.com/OasisLMF/OasisLMF/blob/master/oasislmf/lookup/builtin.py) class. This then runs the ```process_locations``` function which will run the series of functions defined in the [lookup config](lookup-config-file) that are defined in the ```"strategy"``` section. When it comes to the ```process_locations``` function we do not overwrite it as the ```process_locations``` function in the base ```Lookup``` class is the function responsible for going through the ```"stratergy"``` list in the config. If we define a function in the strategy list, the ```process_locations``` function checks to see if our class has this. If it does not, then it runs a build function around this, assigns it to the return function as an attribute under the name of the step to our class and fires this. This may seem a little convoluted but do not worry, we will cover this more in depth now. First of all, we have to acknowledge that every step function has to return a pandas data frame that will get fed into the next step function. For our first example, we will build a function that will accept parameters and return a data frame. For this mini example, we will accept two integers and a string for a column name. We will then add the two integers and assign the result for ever row under the name of the column. We will call this function ```simple_add``` which can be defined with the code below:

```python
def build_simple_add(one: int, two: int, name: str) -> "_internal_function":
    """
    This function builds the _internal_function making it ready to be called.
    
    :param one: (int) the first number to be added
    :param two: (int) the second number to be added
    :return: (_internal_function) the internal function ready to be called with a dataframe
    """
    def _internal_function(locations: DataFrame) -> DataFrame:
        """
        Adds the parameter one and two together and assigns it to a column under the name parameter.
        
        :param locations: (DataFrame) the dataframe to be processed from a previous step
        :return: (DataFrame) the input dataframe with the new column
        """
        locations[name] = one + two
        return locations
    return _internal_function
```

  As long as this function is defined in our lookup class that we have defined which inherits the [```Lookup```](https://github.com/OasisLMF/OasisLMF/blob/master/oasislmf/lookup/builtin.py) class, we can call it in our  [lookup config](lookup-config-file) file with the setup below:

```json
{
    "model": {
        "supplier_id": "OasisLMF",
        "model_id": "PiWind",
        "model_version": "0.0.0.1"
    },
    "builtin_lookup_type": "new_lookup",
    "keys_data_path": "./",
    "step_definition": {
        "simple_add": {
            "columns": ["example"]
            "type": "simple_add",
            "parameters": {
                "one": 1,
                "two": 2,
                "name": "example"
            }
        }
    }
    "strategy": ["simple_add"]
}
```

This will run our ```simple_add``` function with the parameters defined in the JSON file above. Once the strategy sequence has finished the final result data frame will be passed forward for further processing. Even though we have built our ```build_simple_add``` function we have to ensure that we do not have a ```simple_add``` attribute or function defined in our class otherwise this will try and run and the ```build_simple_add``` function will not be touched. It also has to be noted that we have signposted our ```["example"]``` column name in the ```"columns"``` field. This is to ensure that our ```example``` field is not wiped at the end of the process. 

We do not have to write all functions from scratch. There are some [generic functions](general-config-file) that can be utilised. However, even if we want to build custom functions for everything, we have to still use one predefined function which is the ```prepare``` function. The ```prepare``` function gets us to define the columns that we are going to end up with. We can also define the default values of these columns and they will be applied if the column is not defined in the ```columns``` parameter of another step, then the default value will be applied. 



#### [Lookup config file](#lookup-config-file)

If we are to define a basic config file we can so with the following:

```json
{
    "model": {
        "supplier_id": "OasisLMF",
        "model_id": "PiWind",
        "model_version": "0.0.0.1"
    },
    "builtin_lookup_type": "new_lookup",
    "keys_data_path": "./",
    "step_definition": {
        "peril":{
            "type": "rtree",
            "columns": ["latitude", "longitude"],
            "parameters": {
                "file_path": "%%KEYS_DATA_PATH%%/areaperil_dict.parquet",
                "file_type": "parquet",
                "id_columns": ["area_peril_id"], 
                "nearest_neighbor_min_distance": -1
            }
        },
        "split_loc_perils_covered":{
            "type": "split_loc_perils_covered" ,
            "columns": ["locperilscovered"],
            "parameters": {
                "model_perils_covered": ["WTC", "WSS"]
            }
        },
        "create_coverage_type": {
            "type": "simple_pivot",
            "parameters": {
                "pivots": [{"new_cols": {"coverage_type": 1}},
                           {"new_cols": {"coverage_type": 3}}]
            }
        },
        "vulnerability": {
            "type": "merge",
            "columns": ["peril_id", "coverage_type", "occupancycode"],
            "parameters": {"file_path": "%%KEYS_DATA_PATH%%/vulnerability_dict.csv",
                           "id_columns": ["vulnerability_id"]
                          }
        }
    },
    "strategy": ["split_loc_perils_covered", "peril", "create_coverage_type", "vulnerability"]
}
```





#### [General config file](#general-config-file)

The general config file has to have to following parameters:

- **analysis_settings_json**: This points to a [analysis settings config file](#analysis-settings-config)

- **lookup_data_dir**: This points to the directory of data that describes the data that describes the data of objects such as buildings and the location of the buildings within a grid.

- **model_data_dir**: the directory of the data around the model. For instance, the probability of the event happening is housed in this data. This data is applied to the processed data from the **look_up** data which has coded the location of an asset such as a building in a grid square. 

- **model_version_csv**: the directory of the data that depicts the version of the model (seeing as this is just a single value, this could just be a direct value itself instead of reading a file for that single value)

- **oed_accounts_csv**: 

- **oed_location_csv**:

- **write_chunksize**:

- **lookup_config_json**:

  

  

  ****



#### [Analysis settings config file](#analysis-settings-config)

A general analysis settings config file has the following layout:

```json
{
        "gul_output": true,
        "gul_summaries": [
            {
                "aalcalc": true,
                "eltcalc": true,
                "id": 1,
                "lec_output": true,
                "leccalc": {
                    "outputs": {
                        "full_uncertainty_aep": true,
                        "full_uncertainty_oep": true
                    },
                "return_period_file": true
                }
            }
        ],
        "gul_threshold": 0,
        "model_settings": {
         },
        "model_version_id": "US_FLOOD",
        "module_supplier_id": "Fathom",
        "number_of_samples": 10
}
```





## [Standard lookup functions](standard-lookup-functions)

The 



```
oasislmf model run --config ./oasislmf_MENAEQ_MDK_local.json
```

