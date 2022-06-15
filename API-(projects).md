## **deareis.Project**

A class representing a collection of notes, data sets, test results, fit results, simulation results, and complex plots.

```python
class Project(object):
	args
	kwargs
```

_Constructor parameters_

```python
args
```


```python
kwargs
```



_Functions and methods_

### **deareis.Project.add_data_set**

Add a data set to the project.

```python
def add_data_set(self, data: DataSet):
```

_Parameters_

```python
data: DataSet
```


### **deareis.Project.add_fit**

Add the provided fit result to the provided data set.

```python
def add_fit(self, data: DataSet, fit: FitResult):
```

_Parameters_

```python
data: DataSet
```


```python
fit: FitResult
```


### **deareis.Project.add_plot**

Add the provided plot to the list of plots.

```python
def add_plot(self, plot: PlotSettings):
```

_Parameters_

```python
plot: PlotSettings
```


### **deareis.Project.add_simulation**

Add the provided simulation result to the list of simulation results.

```python
def add_simulation(self, simulation: SimulationResult):
```

_Parameters_

```python
simulation: SimulationResult
```


### **deareis.Project.add_test**

Add the provided Kramers-Kronig test result to the provided data set's list of Kramers-Kronig test results.

```python
def add_test(self, data: DataSet, test: TestResult):
```

_Parameters_

```python
data: DataSet
```


```python
test: TestResult
```


### **deareis.Project.delete_data_set**

Delete a data set from the project.

```python
def delete_data_set(self, data: DataSet):
```

_Parameters_

```python
data: DataSet
```


### **deareis.Project.delete_fit**

Delete the provided fit result from the provided data set's list of fit results.

```python
def delete_fit(self, data: DataSet, fit: FitResult):
```

_Parameters_

```python
data: DataSet
```


```python
fit: FitResult
```


### **deareis.Project.delete_plot**

Delete the provided plot from the list of plots.

```python
def delete_plot(self, plot: PlotSettings):
```

_Parameters_

```python
plot: PlotSettings
```


### **deareis.Project.delete_simulation**

Remove the provided simulation result from the list of simulation results.

```python
def delete_simulation(self, simulation: SimulationResult):
```

_Parameters_

```python
simulation: SimulationResult
```


### **deareis.Project.delete_test**

Delete the provided Kramers-Kronig test result from the provided data set's list of Kramers-Kronig test results.

```python
def delete_test(self, data: DataSet, test: TestResult):
```

_Parameters_

```python
data: DataSet
```


```python
test: TestResult
```


### **deareis.Project.edit_data_set_label**

Edit the label of a data set in the project.
Ensures that each data set has a unique label.

```python
def edit_data_set_label(self, data: DataSet, label: str):
```

_Parameters_

```python
data: DataSet
```


```python
label: str
```


### **deareis.Project.edit_data_set_path**

Edit the path of a data set in the project.

```python
def edit_data_set_path(self, data: DataSet, path: str):
```

_Parameters_

```python
data: DataSet
```


```python
path: str
```


### **deareis.Project.edit_plot_label**

Edit the label of a plot in the project.
Ensures that each plot has a unique label.

```python
def edit_plot_label(self, plot: PlotSettings, label: str):
```

_Parameters_

```python
plot: PlotSettings
```


```python
label: str
```


### **deareis.Project.from_dict**

Create an instance from a dictionary.

```python
def from_dict(state: dict) -> Project:
```

_Parameters_

```python
state: dict
```


_Returns_
```python
Project
```

### **deareis.Project.from_file**

Create an instance by parsing a file containing a Project that has been serialized using JSON.

```python
def from_file(path: str) -> Project:
```

_Parameters_

```python
path: str
```


_Returns_
```python
Project
```

### **deareis.Project.from_json**

Create an instance by parsing a JSON string.

```python
def from_json(json: str) -> Project:
```

_Parameters_

```python
json: str
```


_Returns_
```python
Project
```

### **deareis.Project.get_all_fits**

Get a mapping of data set UUIDs to the corresponding list of fit results of those data sets.

```python
def get_all_fits(self) -> Dict[str, List[FitResult]]:
```

_Returns_
```python
Dict[str, List[FitResult]]
```

### **deareis.Project.get_all_tests**

Get a mapping of data set UUIDs to the corresponding Kramers-Kronig test results of those data sets.

```python
def get_all_tests(self) -> Dict[str, List[TestResult]]:
```

_Returns_
```python
Dict[str, List[TestResult]]
```

### **deareis.Project.get_data_sets**

Get the project's data sets.

```python
def get_data_sets(self) -> List[DataSet]:
```

_Returns_
```python
List[DataSet]
```

### **deareis.Project.get_fits**

Get fit results of the provided data set.

```python
def get_fits(self, data: DataSet) -> List[FitResult]:
```

_Parameters_

```python
data: DataSet
```


_Returns_
```python
List[FitResult]
```

### **deareis.Project.get_label**

Get the project's label.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.Project.get_notes**

Get the project's notes.

```python
def get_notes(self) -> str:
```

_Returns_
```python
str
```

### **deareis.Project.get_path**

Get the project's currrent path.
An empty string signifies that no path has been set previously.

```python
def get_path(self) -> str:
```

_Returns_
```python
str
```

### **deareis.Project.get_plot_series**

Get PlotSeries instances of each of the plotted items/series in the provided plot.

```python
def get_plot_series(self, plot: PlotSettings, num_per_decade: int = 100) -> List[PlotSeries]:
```

_Parameters_

```python
plot: PlotSettings
```


```python
num_per_decade: int = 100
```


_Returns_
```python
List[PlotSeries]
```

### **deareis.Project.get_plots**

Get all of the plots.

```python
def get_plots(self) -> List[PlotSettings]:
```

_Returns_
```python
List[PlotSettings]
```

### **deareis.Project.get_simulations**

Get all of the simulation results.

```python
def get_simulations(self) -> List[SimulationResult]:
```

_Returns_
```python
List[SimulationResult]
```

### **deareis.Project.get_tests**

Get the Kramers-Kronig test results of the provided data set.

```python
def get_tests(self, data: DataSet) -> List[TestResult]:
```

_Parameters_

```python
data: DataSet
```


_Returns_
```python
List[TestResult]
```

### **deareis.Project.merge**

Create an instance by merging multiple Project instances.
All UUIDs are replaced to avoid collisions.
The labels of certain objects are also replaced to avoid collisions.

```python
def merge(projects: List[Project]) -> Project:
```

_Parameters_

```python
projects: List[Project]
```


_Returns_
```python
Project
```

### **deareis.Project.parse**


```python
def parse(state: dict) -> dict:
```

_Parameters_

```python
state: dict
```


_Returns_
```python
dict
```

### **deareis.Project.replace_data_set**

Replace a data set in the project with another one.

```python
def replace_data_set(self, old: DataSet, new: DataSet):
```

_Parameters_

```python
old: DataSet
```


```python
new: DataSet
```


### **deareis.Project.save**

Serialize the project as a file containing a JSON string.

```python
def save(self, path: Optional[str] = None):
```

_Parameters_

```python
path: Optional[str] = None
```


### **deareis.Project.set_label**

Set the project's label.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```


### **deareis.Project.set_notes**

Set the project's notes.

```python
def set_notes(self, notes: str):
```

_Parameters_

```python
notes: str
```


### **deareis.Project.set_path**

Set the path to use when calling the `save` method without arguments.

```python
def set_path(self, path: str):
```

_Parameters_

```python
path: str
```


### **deareis.Project.to_dict**

Return a dictionary that can be used to recreate an instance.

```python
def to_dict(self, session: bool) -> dict:
```

_Parameters_

```python
session: bool
```


_Returns_
```python
dict
```

### **deareis.Project.update**


```python
def update(self, args, kwargs):
```

_Parameters_

```python
args
```


```python
kwargs
```
