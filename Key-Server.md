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

## builtin function
### combine
build a function that will combine several strategy trying to achieve the same purpose by different mean into one.
for example, finding the correct area_peril_id for a location with one method using (latitude, longitude)
and one using postcode.
each strategy will be applied sequentially on the location that steal have OASIS_UNKNOWN_ID in their id_columns after the precedent strategy

### split_loc_perils_covered
split the value of LocPerilsCovered into multiple line, taking peril group into account
drop all line that are not in the list model_perils_covered

### prepare
Prepare the dataframe by setting default, min and max values and type
support several simple DataFrame preparation:
    default: create the column if missing and replace the nan value with the default value
    max: truncate the values in a column to the specified max
    min: truncate the values in a column to the specified min
    type: convert the type of the column to the specified numpy dtype
        Note that we use the string representation of numpy dtype available at
        https://numpy.org/doc/stable/reference/arrays.dtypes.html#arrays-dtypes-constructing

### rtree
        Function Factory to associate location to area_peril based on the rtree method

        !!!
        please note that this method is quite time consuming (specialy if you use the nearest point option
        if your peril_area are square you should use area_peril function fixed_size_geo_grid
        !!!

        file_path: is the path to the file containing the area_peril_dictionary.
            this file must be a geopandas Dataframe with a valid geometry.
            an example on how to create such dataframe is available in PiWind
            if you are new to geo data (in python) and want to learn more, you may have a look at this excellent course:
            https://automating-gis-processes.github.io/site/index.html

        file_type: can be any format readable by geopandas ('file', 'parquet', ...)
            see: https://geopandas.readthedocs.io/en/latest/docs/reference/io.html
            you may have to install additional library such as pyarrow for parquet

        id_columns: column to transform to an 'id_column' (type int32 with nan replace by -1)

        nearest_neighbor_min_distance: option to compute the nearest point if intersection method fails
            we use:
            https://automating-gis-processes.github.io/site/notebooks/L3/nearest-neighbor-faster.html
            but alternatives can be found here:
            https://gis.stackexchange.com/questions/222315/geopandas-find-nearest-point-in-other-dataframe

### fixed_size_geo_grid
associate an id to each square of a grid define by the limit of lat and lon

### merge
        this method will merge the locations Dataframe with the Dataframe present in file_path
        All non match column present in id_columns will be set to -1

        this is an efficient way to map a combination of column that have a finite scope to an idea.


We do not have to write all functions from scratch. There are some [generic functions](general-config-file) that can be utilised. However, even if we want to build custom functions for everything, we have to still use one predefined function which is the ```prepare``` function. The ```prepare``` function gets us to define the columns that we are going to end up with. We can also define the default values of these columns and they will be applied if the column is not defined in the ```columns``` parameter of another step, then the default value will be applied. 


### simple_pivot
        allow to pivot columns of the locations dataframe into multiple rows
        each pivot in the pivot list may define:
            "on": to rename a column into a new one
            "new_cols": to create a new column with a certain values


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


## [custom lookup](custom-lookup)

On top of allowing user to set their own steps to create a lookup, Oasis builtin lookup provide a easy way to add your own custom functions if more complex behavior are needed.

### 1. creating a custom class
to create our own functions we first need to create our custom class that will inherit from the built-in lookup
the simplest way is to create a <module_name>.py file in the folder where your lookup_config.json file is (module_name can be any name of your choice).
in lookup_config.json change
"builtin_lookup_type": "new_lookup",
to
"lookup_module_path": "<module_name>.py",

in <module_name>.py we create our custom class <model_id>KeysLookup where <model_id> is the model_id in your lookup config.
```python
from oasislmf.lookup.builtin import Lookup

class <model_id>Lookup(Lookup):
    pass
```

This is done, Oasis will now use you custom lookup in the key server (although for the moment the custom lookup behave exactly like the built-in one)

You may want to have your custom lookup in a different path, it is possible lookup_module_path can be an absolute path of a path relative to 
lookup_config.json

there is two other ways to have oasis call your custom lookup class specifying in lookup_config.json:
* "lookup_module" will load the module and use the class named f'{self.config['model']['model_id']}KeysLookup'
* "lookup_class" will load and return the class from the python environment.
"lookup_class": "my_package.MySpecialLookup" will do like "from my_package import MySpecialLookup"

### 2. creating static function
if your custom function is static (doesn't need have parameters) you can just add a static method to your lookup class with the signature
fct_name(locations)=>locations

for example let's say we want to have a default height if missing based on the number of Storeys.
with numberofstoreys between 0 and 100

```python
from oasislmf.lookup.builtin import Lookup
import pandas as pd

class <model_id>Lookup(Lookup):
    @staticmethod
    def storey_nb_to_height(locations):
        missing_height_with_storeys = ~locations['numberofstoreys'].isna() & locations['buildingheight'].isna()
        loc_missing = locations[missing_height_with_storeys]
        loc_missing['buildingheight'] = locations['numberofstoreys'].clip(0, 100) * 3 # as a default each storey is 3 meters
        return pd.concat([loc_missing, locations[~missing_height_with_storeys])
```

then we can call our function by adding it in our strategy in lookup_config.json
"strategy": ["storey_nb_to_height", ...]


### 3. creating parametric function
you may want to have function that will depend on parameter that will be specify in you lookup config.
let's take our storey example above and put the min max and storey heigh as parameters.

then the code will be changed to:
```python
from oasislmf.lookup.builtin import Lookup
import pandas as pd

class <model_id>Lookup(Lookup):

    def build_storey_nb_to_height(self, min, max, height):
        def fct(locations):
            missing_height_with_storeys = ~locations['numberofstoreys'].isna() & locations['buildingheight'].isna()
            loc_missing = locations[missing_height_with_storeys]
            loc_missing['buildingheight'] = locations['numberofstoreys'].clip(min, max) * height # as a default each storey is 3 meters
            return pd.concat([loc_missing, locations[~missing_height_with_storeys])
       
       return fct
```

as the function has parameters, on top of adding the step name to strategy we also need to specify the parameter in step_definition:

```json
    "step_definition": {
        "default_height":{
            "type": "storey_nb_to_height",
            "columns": ["numberofstoreys", "buildingheight"],
            "parameters": {
                "min": 0,
                "max": 100,
                "height": 3,
            }
        },
        ...
        }
     "strategy": ["default_height", ...] # step name and function name can be the same but if different make sure it is the step name in startegy
```
custom parametric function let you be as flexible as you need and also let you use builtin function.
in this example we will use custom function to use two different method of geo-localization depending on the data available.
if we have lat lon we use it otherwise we use a mapping file based on the locuserdef1 column.


```python
from oasislmf.lookup.builtin import Lookup
import pandas as pd

class <model_id>Lookup(Lookup):
    def build_peril_methods(self, file_path_loc_id, file_path_rtree1, file_type_rtree,
                            nearest_neighbor_min_distance=-1, id_columns=[], **kwargs):
        merge = self.build_merge(file_path_loc_id, id_columns=[], **kwargs)
        rtree1 = self.build_rtree(file_path_rtree1, file_type_rtree, id_columns, nearest_neighbor_min_distance)

        def fct(locations):
            # get all invalid lat long and use locuserdef1
            null_gdf = locations["longitude"].isna() | locations["latitude"].isna()
            null_gdf_loc = merge(locations[null_gdf])

            # rtree method
            gdf_loc1 = rtree1(locations[~null_gdf])

            return pd.concat([gdf_loc1, null_gdf_loc])

        return fct```

in lookup_config.json, we define the step and its parameters:

```json
"peril_methods":{
            "type": "peril_methods",
            "columns": ["latitude", "longitude", "locuserdef1"],
            "parameters": {
                "file_path_loc_id": "%%KEYS_DATA_PATH%%/locuserdef1_mapping.csv",
                "file_path_rtree": "%%KEYS_DATA_PATH%%/areaperil_dict.parquet",
                "file_type_rtree": "parquet",
                "id_columns": ["area_peril_id"],
                "nearest_neighbor_min_distance": -1
            }
        },
```

