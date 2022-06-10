# DearEIS API



**Table of Contents**

- [deareis](#deareis)
	- [Circuit](#deareis-circuit)
		- [get_element](#deareis-circuit-get_element)
		- [get_elements](#deareis-circuit-get_elements)
		- [get_label](#deareis-circuit-get_label)
		- [get_parameters](#deareis-circuit-get_parameters)
		- [impedance](#deareis-circuit-impedance)
		- [impedances](#deareis-circuit-impedances)
		- [set_label](#deareis-circuit-set_label)
		- [set_parameters](#deareis-circuit-set_parameters)
		- [to_circuitikz](#deareis-circuit-to_circuitikz)
		- [to_latex](#deareis-circuit-to_latex)
		- [to_stack](#deareis-circuit-to_stack)
		- [to_string](#deareis-circuit-to_string)
		- [to_sympy](#deareis-circuit-to_sympy)
	- [DataSet](#deareis-dataset)
		- [average](#deareis-dataset-average)
		- [copy](#deareis-dataset-copy)
		- [from_dict](#deareis-dataset-from_dict)
		- [get_bode_data](#deareis-dataset-get_bode_data)
		- [get_frequency](#deareis-dataset-get_frequency)
		- [get_imaginary](#deareis-dataset-get_imaginary)
		- [get_impedance](#deareis-dataset-get_impedance)
		- [get_label](#deareis-dataset-get_label)
		- [get_magnitude](#deareis-dataset-get_magnitude)
		- [get_mask](#deareis-dataset-get_mask)
		- [get_num_points](#deareis-dataset-get_num_points)
		- [get_nyquist_data](#deareis-dataset-get_nyquist_data)
		- [get_path](#deareis-dataset-get_path)
		- [get_phase](#deareis-dataset-get_phase)
		- [get_real](#deareis-dataset-get_real)
		- [set_label](#deareis-dataset-set_label)
		- [set_mask](#deareis-dataset-set_mask)
		- [set_path](#deareis-dataset-set_path)
		- [subtract_impedance](#deareis-dataset-subtract_impedance)
		- [to_dataframe](#deareis-dataset-to_dataframe)
		- [to_dict](#deareis-dataset-to_dict)
	- [FitResult](#deareis-fitresult)
		- [from_dict](#deareis-fitresult-from_dict)
		- [get_bode_data](#deareis-fitresult-get_bode_data)
		- [get_frequency](#deareis-fitresult-get_frequency)
		- [get_impedance](#deareis-fitresult-get_impedance)
		- [get_label](#deareis-fitresult-get_label)
		- [get_nyquist_data](#deareis-fitresult-get_nyquist_data)
		- [get_residual_data](#deareis-fitresult-get_residual_data)
		- [to_dataframe](#deareis-fitresult-to_dataframe)
		- [to_dict](#deareis-fitresult-to_dict)
	- [FitSettings](#deareis-fitsettings)
		- [from_dict](#deareis-fitsettings-from_dict)
		- [to_dict](#deareis-fitsettings-to_dict)
	- [PlotSeries](#deareis-plotseries)
		- [get_color](#deareis-plotseries-get_color)
		- [get_label](#deareis-plotseries-get_label)
		- [get_line_data](#deareis-plotseries-get_line_data)
		- [get_marker](#deareis-plotseries-get_marker)
		- [get_scatter_data](#deareis-plotseries-get_scatter_data)
		- [has_legend](#deareis-plotseries-has_legend)
		- [has_line](#deareis-plotseries-has_line)
		- [has_markers](#deareis-plotseries-has_markers)
	- [PlotSettings](#deareis-plotsettings)
		- [add_series](#deareis-plotsettings-add_series)
		- [find_series](#deareis-plotsettings-find_series)
		- [from_dict](#deareis-plotsettings-from_dict)
		- [get_label](#deareis-plotsettings-get_label)
		- [get_series_color](#deareis-plotsettings-get_series_color)
		- [get_series_label](#deareis-plotsettings-get_series_label)
		- [get_series_line](#deareis-plotsettings-get_series_line)
		- [get_series_marker](#deareis-plotsettings-get_series_marker)
		- [get_series_theme](#deareis-plotsettings-get_series_theme)
		- [get_type](#deareis-plotsettings-get_type)
		- [recreate_themes](#deareis-plotsettings-recreate_themes)
		- [remove_series](#deareis-plotsettings-remove_series)
		- [set_label](#deareis-plotsettings-set_label)
		- [set_series_color](#deareis-plotsettings-set_series_color)
		- [set_series_label](#deareis-plotsettings-set_series_label)
		- [set_series_line](#deareis-plotsettings-set_series_line)
		- [set_series_marker](#deareis-plotsettings-set_series_marker)
		- [set_type](#deareis-plotsettings-set_type)
		- [to_dict](#deareis-plotsettings-to_dict)
	- [PlotType](#deareis-plottype)
	- [Project](#deareis-project)
		- [add_data_set](#deareis-project-add_data_set)
		- [add_fit](#deareis-project-add_fit)
		- [add_plot](#deareis-project-add_plot)
		- [add_simulation](#deareis-project-add_simulation)
		- [add_test](#deareis-project-add_test)
		- [delete_data_set](#deareis-project-delete_data_set)
		- [delete_fit](#deareis-project-delete_fit)
		- [delete_plot](#deareis-project-delete_plot)
		- [delete_simulation](#deareis-project-delete_simulation)
		- [delete_test](#deareis-project-delete_test)
		- [edit_data_set_label](#deareis-project-edit_data_set_label)
		- [edit_data_set_path](#deareis-project-edit_data_set_path)
		- [edit_plot_label](#deareis-project-edit_plot_label)
		- [from_dict](#deareis-project-from_dict)
		- [from_file](#deareis-project-from_file)
		- [from_json](#deareis-project-from_json)
		- [get_all_fits](#deareis-project-get_all_fits)
		- [get_all_tests](#deareis-project-get_all_tests)
		- [get_data_sets](#deareis-project-get_data_sets)
		- [get_fits](#deareis-project-get_fits)
		- [get_label](#deareis-project-get_label)
		- [get_notes](#deareis-project-get_notes)
		- [get_path](#deareis-project-get_path)
		- [get_plot_series](#deareis-project-get_plot_series)
		- [get_plots](#deareis-project-get_plots)
		- [get_simulations](#deareis-project-get_simulations)
		- [get_tests](#deareis-project-get_tests)
		- [merge](#deareis-project-merge)
		- [parse](#deareis-project-parse)
		- [replace_data_set](#deareis-project-replace_data_set)
		- [save](#deareis-project-save)
		- [set_label](#deareis-project-set_label)
		- [set_notes](#deareis-project-set_notes)
		- [set_path](#deareis-project-set_path)
		- [to_dict](#deareis-project-to_dict)
		- [update](#deareis-project-update)
	- [SimulationResult](#deareis-simulationresult)
		- [from_dict](#deareis-simulationresult-from_dict)
		- [get_bode_data](#deareis-simulationresult-get_bode_data)
		- [get_frequency](#deareis-simulationresult-get_frequency)
		- [get_impedance](#deareis-simulationresult-get_impedance)
		- [get_label](#deareis-simulationresult-get_label)
		- [get_nyquist_data](#deareis-simulationresult-get_nyquist_data)
		- [to_dataframe](#deareis-simulationresult-to_dataframe)
		- [to_dict](#deareis-simulationresult-to_dict)
	- [SimulationSettings](#deareis-simulationsettings)
		- [from_dict](#deareis-simulationsettings-from_dict)
		- [to_dict](#deareis-simulationsettings-to_dict)
	- [TestResult](#deareis-testresult)
		- [from_dict](#deareis-testresult-from_dict)
		- [get_bode_data](#deareis-testresult-get_bode_data)
		- [get_frequency](#deareis-testresult-get_frequency)
		- [get_impedance](#deareis-testresult-get_impedance)
		- [get_label](#deareis-testresult-get_label)
		- [get_nyquist_data](#deareis-testresult-get_nyquist_data)
		- [get_residual_data](#deareis-testresult-get_residual_data)
		- [to_dict](#deareis-testresult-to_dict)
	- [TestSettings](#deareis-testsettings)
		- [from_dict](#deareis-testsettings-from_dict)
		- [to_dict](#deareis-testsettings-to_dict)
- [deareis.plot.mpl](#deareis-plot-mpl)
	- [plot](#deareis-plot-mpl-plot)
	- [plot_bode](#deareis-plot-mpl-plot_bode)
	- [plot_circuit](#deareis-plot-mpl-plot_circuit)
	- [plot_data](#deareis-plot-mpl-plot_data)
	- [plot_exploratory_tests](#deareis-plot-mpl-plot_exploratory_tests)
	- [plot_fit](#deareis-plot-mpl-plot_fit)
	- [plot_mu_xps](#deareis-plot-mpl-plot_mu_xps)
	- [plot_nyquist](#deareis-plot-mpl-plot_nyquist)
	- [plot_residual](#deareis-plot-mpl-plot_residual)



# **deareis**

## **deareis.Circuit**

A class that represents an equivalent circuit.

```python
class Circuit(object):
	elements: Series
	label: str = ""
```

_Constructor parameters_

```python
elements: Series
```
- The elements of the circuit wrapped in a Series connection.

```python
label: str = ""
```
- The label assigned to the circuit.


_Functions and methods_

### **deareis.Circuit.get_element**

Get the circuit element with a given integer identifier.

```python
def get_element(self, ident: int) -> Optional[Element]:
```

_Parameters_

```python
ident: int
```
- The integer identifier corresponding to an element in the circuit.

_Returns_
```python
Optional[Element]
```

### **deareis.Circuit.get_elements**

Get the elements in this circuit.

```python
def get_elements(self, flattened: bool = True) -> List[Union[Element, Connection]]:
```

_Parameters_

```python
flattened: bool = True
```
- Whether or not the elements should be returned as a list of only elements or as a list of elements and connections.

_Returns_
```python
List[Union[Element, Connection]]
```

### **deareis.Circuit.get_label**

Get the label assigned to this circuit.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.Circuit.get_parameters**

Get a mapping of each circuit element's integer identifier to an OrderedDict representing that element's parameters.

```python
def get_parameters(self) -> Dict[int, OrderedDict[str, float]]:
```

_Returns_
```python
Dict[int, OrderedDict[str, float]]
```

### **deareis.Circuit.impedance**

Calculate the impedance of this circuit at a single frequency.

```python
def impedance(self, f: float) -> complex:
```

_Parameters_

```python
f: float
```
- The frequency in hertz.

_Returns_
```python
complex
```

### **deareis.Circuit.impedances**

Calculate the impedance of this circuit at multiple frequencies.

```python
def impedances(self, f: Union[list, ndarray]) -> ndarray:
```

_Parameters_

```python
f: Union[list, ndarray]
```


_Returns_
```python
ndarray
```

### **deareis.Circuit.set_label**

Set the label assigned to this circuit.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```
- The new label.

### **deareis.Circuit.set_parameters**

Assign new parameters to the circuit elements.

```python
def set_parameters(self, parameters: Dict[int, Dict[str, float]]):
```

_Parameters_

```python
parameters: Dict[int, Dict[str, float]]
```
- A mapping of circuit element integer identifiers to an OrderedDict mapping the parameter symbol to the new value.

### **deareis.Circuit.to_circuitikz**

Get the LaTeX source needed to draw a circuit diagram for this circuit using the circuitikz package.

```python
def to_circuitikz(self, node_width: float = 3.0, node_height: float = 1.5, working_label: str = "WE+WS", counter_label: str = "CE+RE", hide_labels: bool = False) -> str:
```

_Parameters_

```python
node_width: float = 3.0
```
- The width of each node.

```python
node_height: float = 1.5
```
- The height of each node.

```python
working_label: str = "WE+WS"
```
- The label assigned to the terminal representing the working and working sense electrodes.

```python
counter_label: str = "CE+RE"
```
- The label assigned to the terminal representing the counter and reference electrodes.

```python
hide_labels: bool = False
```
- Whether or not to hide element and terminal labels.

_Returns_
```python
str
```

### **deareis.Circuit.to_latex**

Get the LaTeX math expression corresponding to this circuit's impedance.

```python
def to_latex(self) -> str:
```

_Returns_
```python
str
```

### **deareis.Circuit.to_stack**


```python
def to_stack(self) -> List[Tuple[str, Union[Element, Connection]]]:
```

_Returns_
```python
List[Tuple[str, Union[Element, Connection]]]
```

### **deareis.Circuit.to_string**

Generate the circuit description code (CDC) that represents this circuit.

```python
def to_string(self, decimals: int = -1) -> str:
```

_Parameters_

```python
decimals: int = -1
```
- The number of decimals to include for the current element parameter values and limits.
-1 means that the CDC is generated using the basic syntax, which omits element labels, parameter values, and parameter limits.

_Returns_
```python
str
```

### **deareis.Circuit.to_sympy**

Get the SymPy expression corresponding to this circuit's impedance.

```python
def to_sympy(self, substitute: bool = False) -> Expr:
```

_Parameters_

```python
substitute: bool = False
```
- Whether or not the variables should be substituted with the current values.

_Returns_
```python
Expr
```




## **deareis.DataSet**

Extends `pyimpspec.DataSet` to reduce the amount of data written do disk and to recreate the data when loading from disk.

```python
class DataSet(DataSet):
	frequency: ndarray
	impedance: ndarray
	mask: Dict[int, bool] = {}
	path: str = ""
	label: str = ""
	uuid: str = ""
```

_Constructor parameters_

```python
frequency: ndarray
```


```python
impedance: ndarray
```


```python
mask: Dict[int, bool] = {}
```


```python
path: str = ""
```


```python
label: str = ""
```


```python
uuid: str = ""
```



_Functions and methods_

### **deareis.DataSet.average**

Create a DataSet by averaging the impedances of multiple DataSet instances.

```python
def average(data_sets: List[DataSet], label: str = "Average") -> DataSet:
```

_Parameters_

```python
data_sets: List[DataSet]
```
- The DataSet instances to average.

```python
label: str = "Average"
```
- The label that the new DataSet should have.

_Returns_
```python
DataSet
```

### **deareis.DataSet.copy**

Create a copy of an existing DataSet.

```python
def copy(data: DataSet, label: Optional[str] = None) -> DataSet:
```

_Parameters_

```python
data: DataSet
```
- The existing DataSet to make a copy of.

```python
label: Optional[str] = None
```
- The label that the copy should have.

_Returns_
```python
DataSet
```

### **deareis.DataSet.from_dict**


```python
def from_dict(dictionary: dict) -> DataSet:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
DataSet
```

### **deareis.DataSet.get_bode_data**

Get the data necessary to plot this DataSet as a Bode plot: the base-10 logarithms of the frequencies, the base-10 logarithms of the absolute magnitudes of the impedances, and the negative phase angles/shifts of the impedances in degrees.

```python
def get_bode_data(self, masked: Optional[bool] = False) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.DataSet.get_frequency**

Get the frequencies in this DataSet.

```python
def get_frequency(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all frequencies are returned.
True means that only frequencies that are to be omitted are returned.
False means that only frequencies that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.get_imaginary**

Get the imaginary parts of the impedances in this DataSet.

```python
def get_imaginary(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.get_impedance**

Get the complex impedances in this DataSet.

```python
def get_impedance(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.get_label**

Get the label assigned to this DataSet.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.DataSet.get_magnitude**

Get the absolute magnitudes of the impedances in this DataSet.

```python
def get_magnitude(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.get_mask**

Get the mask for this DataSet.
The keys are zero-based indices and the values are booleans.
True means that the data point is to be omitted and False means that the data point is to be included.

```python
def get_mask(self) -> Dict[int, bool]:
```

_Returns_
```python
Dict[int, bool]
```

### **deareis.DataSet.get_num_points**

Get the number of data points in this DataSet

```python
def get_num_points(self, masked: Optional[bool] = False) -> int:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
int
```

### **deareis.DataSet.get_nyquist_data**

Get the data necessary to plot this DataSet as a Nyquist plot: the real and the negative imaginary parts of the impedances.

```python
def get_nyquist_data(self, masked: Optional[bool] = False) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **deareis.DataSet.get_path**

Get the path to the file that was parsed to generate this DataSet.

```python
def get_path(self) -> str:
```

_Returns_
```python
str
```

### **deareis.DataSet.get_phase**

Get the phase angles/shifts of the impedances in this DataSet in degrees.

```python
def get_phase(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.get_real**

Get the real parts of the impedances in this DataSet.

```python
def get_real(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **deareis.DataSet.set_label**

Set the label assigned to this DataSet.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```
- The new label.

### **deareis.DataSet.set_mask**

Set the mask for this DataSet.

```python
def set_mask(self, mask: Dict[int, bool]):
```

_Parameters_

```python
mask: Dict[int, bool]
```
- The new mask.
The keys must be zero-based indices and the values must be boolean values.
True means that the data point is to be omitted and False means that the data point is to be included.

### **deareis.DataSet.set_path**

Set the path to the file that was parsed to generate this DataSet.

```python
def set_path(self, path: str):
```

_Parameters_

```python
path: str
```
- The path.

### **deareis.DataSet.subtract_impedance**

Subtract either the same complex value from all data points or a unique complex value for each data point in this DataSet.

```python
def subtract_impedance(self, Z: Union[complex, List[complex], ndarray]):
```

_Parameters_

```python
Z: Union[complex, List[complex], ndarray]
```
- The complex value(s) to subtract from this DataSet's impedances.

### **deareis.DataSet.to_dataframe**

Create a pandas.DataFrame instance from this DataSet.

```python
def to_dataframe(self, masked: Optional[bool] = False, frequency_label: str = "f (Hz)", real_label: Optional[str] = "Zre (ohm)", imaginary_label: Optional[str] = "Zim (ohm)", magnitude_label: Optional[str] = "|Z| (ohm)", phase_label: Optional[str] = "phase angle (deg.)", negative_imaginary: bool = False, negative_phase: bool = False) -> DataFrame:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

```python
frequency_label: str = "f (Hz)"
```
- The label assigned to the frequency data.

```python
real_label: Optional[str] = "Zre (ohm)"
```
- The label assigned to the real part of the impedance data.

```python
imaginary_label: Optional[str] = "Zim (ohm)"
```
- The label assigned to the imaginary part of the impedance data.

```python
magnitude_label: Optional[str] = "|Z| (ohm)"
```
- The label assigned to the magnitude of the impedance data.

```python
phase_label: Optional[str] = "phase angle (deg.)"
```
- The label assigned to the phase of the imedance data.

```python
negative_imaginary: bool = False
```
- Whether or not the sign of the imaginary part of the impedance data should be inverted.

```python
negative_phase: bool = False
```
- Whether or not the sign of the phase of the impedance data should be inverted.

_Returns_
```python
DataFrame
```

### **deareis.DataSet.to_dict**


```python
def to_dict(self, session: bool = True) -> dict:
```

_Parameters_

```python
session: bool = True
```


_Returns_
```python
dict
```




## **deareis.FitResult**

A class containing the result of a circuit fit.

```python
class FitResult(object):
	uuid: str
	timestamp: float
	circuit: Circuit
	parameters: Dict[str, Dict[str, FittedParameter]]
	frequency: ndarray
	impedance: ndarray
	real_residual: ndarray
	imaginary_residual: ndarray
	mask: Dict[int, bool]
	chisqr: float
	red_chisqr: float
	aic: float
	bic: float
	ndata: int
	nfree: int
	nfev: int
	method: Method
	weight: Weight
	settings: FitSettings
```

_Constructor parameters_

```python
uuid: str
```
- The universally unique identifier assigned to this result.

```python
timestamp: float
```
- The Unix time (in seconds) for when the test was performed.

```python
circuit: Circuit
```
- The final, fitted circuit.

```python
parameters: Dict[str, Dict[str, FittedParameter]]
```
- The mapping to the mappings of the final, fitted values of the element parameters.

```python
frequency: ndarray
```
- The frequencies used to perform the fit.

```python
impedance: ndarray
```
- The complex impedances of the fitted circuit at each of the frequencies.

```python
real_residual: ndarray
```
- The residuals of the real part of the complex impedances.

```python
imaginary_residual: ndarray
```
- The residuals of the imaginary part of the complex impedances.

```python
mask: Dict[int, bool]
```
- The mask that was applied to the DataSet that the circuit was fitted to.

```python
chisqr: float
```
- The chi-squared value calculated for the result.

```python
red_chisqr: float
```
- The reduced chi-squared value calculated for the result.

```python
aic: float
```
- The calculated Akaike information criterion.

```python
bic: float
```
- The calculated Bayesian information criterion.

```python
ndata: int
```
- The number of data points.

```python
nfree: int
```
- The degrees of freedom.

```python
nfev: int
```
- The number of function evaluations.

```python
method: Method
```
- The iterative method that produced the result.

```python
weight: Weight
```
- The weight function that produced the result.

```python
settings: FitSettings
```
- The settings that were used to perform the fit.


_Functions and methods_

### **deareis.FitResult.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> FitResult:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
FitResult
```

### **deareis.FitResult.get_bode_data**

Get the data required to plot the results as a Bode plot (log |Z| and phi vs log f).

```python
def get_bode_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of frequencies in the data set and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.FitResult.get_frequency**

Get an array of frequencies within the range of frequencies in the data set.

```python
def get_frequency(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of fitted frequencies.

_Returns_
```python
ndarray
```

### **deareis.FitResult.get_impedance**

Get the complex impedances produced by the fitted circuit within the range of frequencies in the data set.

```python
def get_impedance(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of fitted frequencies and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
ndarray
```

### **deareis.FitResult.get_label**

Generate a label for the result.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.FitResult.get_nyquist_data**

Get the data required to plot the results as a Nyquist plot (-Z" vs Z').

```python
def get_nyquist_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of frequencies in the data set and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **deareis.FitResult.get_residual_data**

Get the data required to plot the residuals (real and imaginary vs log f).

```python
def get_residual_data(self) -> Tuple[ndarray, ndarray, ndarray]:
```

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.FitResult.to_dataframe**

Get a `pandas.DataFrame` instance containing a table of fitted element parameters.

```python
def to_dataframe(self) -> DataFrame:
```

_Returns_
```python
DataFrame
```

### **deareis.FitResult.to_dict**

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




## **deareis.FitSettings**

A class to store the settings used to perform a circuit fit.

```python
class FitSettings(object):
	cdc: str
	method: Method
	weight: Weight
	max_nfev: int
```

_Constructor parameters_

```python
cdc: str
```
- The circuit description code (CDC) for the circuit to fit.

```python
method: Method
```
- The iterative method to use when performing the fit.

```python
weight: Weight
```
- The weight function to use when performing the fit.

```python
max_nfev: int
```
- The maximum number of function evaluations to use when performing the fit.


_Functions and methods_

### **deareis.FitSettings.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> FitSettings:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
FitSettings
```

### **deareis.FitSettings.to_dict**

Return a dictionary that can be used to recreate an instance.

```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```




## **deareis.PlotSeries**

A class that represents the data used to plot an item/series.

```python
class PlotSeries(object):
	label: str
	scatter_data: List[ndarray]
	line_data: List[ndarray]
	color: List[float]
	marker: int
	line: bool
	legend: bool
```

_Constructor parameters_

```python
label: str
```


```python
scatter_data: List[ndarray]
```


```python
line_data: List[ndarray]
```


```python
color: List[float]
```


```python
marker: int
```


```python
line: bool
```


```python
legend: bool
```



_Functions and methods_

### **deareis.PlotSeries.get_color**


```python
def get_color(self) -> List[float]:
```

_Returns_
```python
List[float]
```

### **deareis.PlotSeries.get_label**


```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.PlotSeries.get_line_data**


```python
def get_line_data(self) -> List[ndarray]:
```

_Returns_
```python
List[ndarray]
```

### **deareis.PlotSeries.get_marker**


```python
def get_marker(self) -> int:
```

_Returns_
```python
int
```

### **deareis.PlotSeries.get_scatter_data**


```python
def get_scatter_data(self) -> List[ndarray]:
```

_Returns_
```python
List[ndarray]
```

### **deareis.PlotSeries.has_legend**


```python
def has_legend(self) -> bool:
```

_Returns_
```python
bool
```

### **deareis.PlotSeries.has_line**


```python
def has_line(self) -> bool:
```

_Returns_
```python
bool
```

### **deareis.PlotSeries.has_markers**


```python
def has_markers(self) -> bool:
```

_Returns_
```python
bool
```




## **deareis.PlotSettings**

A class representing a complex plot that can contain one or more data sets, Kramers-Kronig test results, equivalent circuit fitting results, and simulation results.

```python
class PlotSettings(object):
	plot_label: str
	plot_type: PlotType
	series_order: List[str]
	labels: Dict[str, str]
	colors: Dict[str, List[float]]
	markers: Dict[str, int]
	show_lines: Dict[str, bool]
	themes: Dict[str, int]
	uuid: str
```

_Constructor parameters_

```python
plot_label: str
```


```python
plot_type: PlotType
```


```python
series_order: List[str]
```


```python
labels: Dict[str, str]
```


```python
colors: Dict[str, List[float]]
```


```python
markers: Dict[str, int]
```


```python
show_lines: Dict[str, bool]
```


```python
themes: Dict[str, int]
```


```python
uuid: str
```



_Functions and methods_

### **deareis.PlotSettings.add_series**


```python
def add_series(self, series: Union[DataSet, TestResult, FitResult, SimulationResult]):
```

_Parameters_

```python
series: Union[DataSet, TestResult, FitResult, SimulationResult]
```


### **deareis.PlotSettings.find_series**


```python
def find_series(self, uuid: str, datasets: List[DataSet], tests: Dict[str, List[TestResult]], fits: Dict[str, List[FitResult]], simulations: List[SimulationResult]) -> Union[DataSet, TestResult, FitResult, SimulationResult, NoneType]:
```

_Parameters_

```python
uuid: str
```


```python
datasets: List[DataSet]
```


```python
tests: Dict[str, List[TestResult]]
```


```python
fits: Dict[str, List[FitResult]]
```


```python
simulations: List[SimulationResult]
```


_Returns_
```python
Union[DataSet, TestResult, FitResult, SimulationResult, NoneType]
```

### **deareis.PlotSettings.from_dict**


```python
def from_dict(dictionary: dict) -> PlotSettings:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
PlotSettings
```

### **deareis.PlotSettings.get_label**


```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.PlotSettings.get_series_color**


```python
def get_series_color(self, uuid: str) -> List[float]:
```

_Parameters_

```python
uuid: str
```


_Returns_
```python
List[float]
```

### **deareis.PlotSettings.get_series_label**


```python
def get_series_label(self, uuid: str) -> str:
```

_Parameters_

```python
uuid: str
```


_Returns_
```python
str
```

### **deareis.PlotSettings.get_series_line**


```python
def get_series_line(self, uuid: str) -> bool:
```

_Parameters_

```python
uuid: str
```


_Returns_
```python
bool
```

### **deareis.PlotSettings.get_series_marker**


```python
def get_series_marker(self, uuid: str) -> int:
```

_Parameters_

```python
uuid: str
```


_Returns_
```python
int
```

### **deareis.PlotSettings.get_series_theme**


```python
def get_series_theme(self, uuid: str) -> int:
```

_Parameters_

```python
uuid: str
```


_Returns_
```python
int
```

### **deareis.PlotSettings.get_type**


```python
def get_type(self) -> PlotType:
```

_Returns_
```python
PlotType
```

### **deareis.PlotSettings.recreate_themes**


```python
def recreate_themes(self):
```

### **deareis.PlotSettings.remove_series**


```python
def remove_series(self, uuid: str):
```

_Parameters_

```python
uuid: str
```


### **deareis.PlotSettings.set_label**


```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```


### **deareis.PlotSettings.set_series_color**


```python
def set_series_color(self, uuid: str, color: List[float]):
```

_Parameters_

```python
uuid: str
```


```python
color: List[float]
```


### **deareis.PlotSettings.set_series_label**


```python
def set_series_label(self, uuid: str, label: str):
```

_Parameters_

```python
uuid: str
```


```python
label: str
```


### **deareis.PlotSettings.set_series_line**


```python
def set_series_line(self, uuid: str, state: bool):
```

_Parameters_

```python
uuid: str
```


```python
state: bool
```


### **deareis.PlotSettings.set_series_marker**


```python
def set_series_marker(self, uuid: str, marker: int):
```

_Parameters_

```python
uuid: str
```


```python
marker: int
```


### **deareis.PlotSettings.set_type**


```python
def set_type(self, plot_type: PlotType):
```

_Parameters_

```python
plot_type: PlotType
```


### **deareis.PlotSettings.to_dict**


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




## **deareis.PlotType**

An enumeration.

```python
class PlotType(IntEnum):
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





## **deareis.SimulationResult**

A class containing the result of a simulation.

```python
class SimulationResult(object):
	uuid: str
	timestamp: float
	circuit: Circuit
	settings: SimulationSettings
```

_Constructor parameters_

```python
uuid: str
```
- The universally unique identifier assigned to this result.

```python
timestamp: float
```
- The Unix time (in seconds) for when the simulation was performed.

```python
circuit: Circuit
```
- The simulated circuit.

```python
settings: SimulationSettings
```
- The settings that were used to perform the simulation.


_Functions and methods_

### **deareis.SimulationResult.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> SimulationResult:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
SimulationResult
```

### **deareis.SimulationResult.get_bode_data**

Get the data required to plot the results as a Bode plot (log |Z| and phi vs log f).

```python
def get_bode_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of frequencies and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.SimulationResult.get_frequency**

Get an array of frequencies within the range of simulated frequencies.

```python
def get_frequency(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of frequencies defined by the minimum and maximum frequencies used to generate the original simulation result.

_Returns_
```python
ndarray
```

### **deareis.SimulationResult.get_impedance**

Get the complex impedances produced by the simulated circuit within the range of frequencies used to generate the original simulation result.

```python
def get_impedance(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of simulated frequencies and used to calculate the impedance produced by the simulated circuit.

_Returns_
```python
ndarray
```

### **deareis.SimulationResult.get_label**

Generate a label for the result.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.SimulationResult.get_nyquist_data**

Get the data required to plot the results as a Nyquist plot (-Z" vs Z').

```python
def get_nyquist_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of frequencies and used to calculate the impedance produced by the simulated circuit.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **deareis.SimulationResult.to_dataframe**

Get a `pandas.DataFrame` instance containing a table of element parameters.

```python
def to_dataframe(self) -> DataFrame:
```

_Returns_
```python
DataFrame
```

### **deareis.SimulationResult.to_dict**

Return a dictionary that can be used to recreate an instance.

```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```




## **deareis.SimulationSettings**

A class to store the settings used to perform a simulation.

```python
class SimulationSettings(object):
	cdc: str
	min_frequency: float
	max_frequency: float
	num_freq_per_dec: int
```

_Constructor parameters_

```python
cdc: str
```
- The circuit description code (CDC) for the circuit to simulate.

```python
min_frequency: float
```
- The minimum frequency (in hertz) to simulate.

```python
max_frequency: float
```
- The maximum frequency (in hertz) to simulate.

```python
num_freq_per_dec: int
```
- The number of frequencies per decade to simulate.
The frequencies are distributed logarithmically within the inclusive boundaries defined by `min_frequency` and `max_frequency`.


_Functions and methods_

### **deareis.SimulationSettings.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> SimulationSettings:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
SimulationSettings
```

### **deareis.SimulationSettings.to_dict**

Return a dictionary that can be used to recreate an instance.

```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```




## **deareis.TestResult**

A class containing the result of a Kramers-Kronig test.

```python
class TestResult(object):
	uuid: str
	timestamp: float
	circuit: Circuit
	num_RC: int
	mu: float
	pseudo_chisqr: float
	frequency: ndarray
	impedance: ndarray
	real_residual: ndarray
	imaginary_residual: ndarray
	mask: Dict[int, bool]
	settings: TestSettings
```

_Constructor parameters_

```python
uuid: str
```
- The universally unique identifier assigned to this result.

```python
timestamp: float
```
- The Unix time (in seconds) for when the test was performed.

```python
circuit: Circuit
```
- The final, fitted circuit.

```python
num_RC: int
```
- The final number of parallel RC circuits connected in series.

```python
mu: float
```
- The mu-value that was calculated for the result.

```python
pseudo_chisqr: float
```
- The pseudo chi-squared value calculated according to eq. N in Boukamp (1995).

```python
frequency: ndarray
```
- The frequencies used to perform the test.

```python
impedance: ndarray
```
- The complex impedances of the fitted circuit at each of the frequencies.

```python
real_residual: ndarray
```
- The residuals of the real part of the complex impedances.

```python
imaginary_residual: ndarray
```
- The residuals of the imaginary part of the complex impedances.

```python
mask: Dict[int, bool]
```
- The mask that was applied to the DataSet that was tested.

```python
settings: TestSettings
```
- The settings that were used to perform the test.


_Functions and methods_

### **deareis.TestResult.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> TestResult:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
TestResult
```

### **deareis.TestResult.get_bode_data**

Get the data required to plot the results as a Bode plot (log |Z| and phi vs log f).

```python
def get_bode_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of tested frequencies and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.TestResult.get_frequency**

Get an array of frequencies within the range of tested frequencies.

```python
def get_frequency(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of tested frequencies.

_Returns_
```python
ndarray
```

### **deareis.TestResult.get_impedance**

Get the complex impedances produced by the fitted circuit within the range of tested frequencies.

```python
def get_impedance(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of tested frequencies and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
ndarray
```

### **deareis.TestResult.get_label**

Generate a label for the result.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **deareis.TestResult.get_nyquist_data**

Get the data required to plot the results as a Nyquist plot (-Z" vs Z').

```python
def get_nyquist_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- If the value is greater than zero, then logarithmically distributed frequencies will be generated within the range of tested frequencies and used to calculate the impedance produced by the fitted circuit.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **deareis.TestResult.get_residual_data**

Get the data required to plot the residuals (real and imaginary vs log f).

```python
def get_residual_data(self) -> Tuple[ndarray, ndarray, ndarray]:
```

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **deareis.TestResult.to_dict**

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




## **deareis.TestSettings**

A class to store the settings used to perform a Kramers-Kronig test.

```python
class TestSettings(object):
	test: Test
	mode: Mode
	num_RC: int
	mu_criterion: float
	add_capacitance: bool
	add_inductance: bool
	method: Method
	max_nfev: int
```

_Constructor parameters_

```python
test: Test
```
- The type of test to perform: complex, real, imaginary, or CNLS.
See pyimpspec and its documentation for details about the different types of tests.

```python
mode: Mode
```
- How to perform the test: automatic, exploratory, or manual.
The automatic mode uses the procedure described by Schönleber et al. (2014) to determine a suitable number of parallel RC circuits connected in series.
The exploratory mode is similar to the automatic mode except the user is allowed to choose which of the results to accept and the initial suggestion has additional weighting applied to it in an effort to reduce false negatives that would lead to the conclusion that the data is invalid.
The manual mode requires the user to pick the number of parallel RC circuits connected in series.

```python
num_RC: int
```
- The (maximum) number of parallel RC circuits connected in series.

```python
mu_criterion: float
```
- The threshold value used in the procedure described by Schönleber et al. (2014).

```python
add_capacitance: bool
```
- Add a capacitance in series to the Voigt circuit.

```python
add_inductance: bool
```
- Add an inductance in series to the Voigt circuit.

```python
method: Method
```
- The iterative method to use if the CNLS test is chosen.

```python
max_nfev: int
```
- The maximum number of function evaluations to use if the CNLS test is chosen.


_Functions and methods_

### **deareis.TestSettings.from_dict**

Create an instance from a dictionary.

```python
def from_dict(dictionary: dict) -> TestSettings:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
TestSettings
```

### **deareis.TestSettings.to_dict**

Return a dictionary that can be used to recreate an instance.

```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```







# **deareis.plot.mpl**

## **deareis.plot.mpl.plot**


```python
def plot(settings: PlotSettings, project: Project, fig: Optional[Figure] = None, axis: Optional[Axes] = None, num_per_decade: int = 100, show_legend: Optional[bool] = None) -> Tuple[Figure, Axes]:
```

_Parameters_
```python
settings: PlotSettings
```


```python
project: Project
```


```python
fig: Optional[Figure] = None
```


```python
axis: Optional[Axes] = None
```


```python
num_per_decade: int = 100
```


```python
show_legend: Optional[bool] = None
```


_Returns_
```python
Tuple[Figure, Axes]
```
## **deareis.plot.mpl.plot_bode**


```python
def plot_bode(data: Union[DataSet, KramersKronigResult, FittingResult], color_mag: str = "black", color_phase: str = "black", line: bool = False, fig: Optional[Figure] = None, axes: List[Axes] = [], num_per_decade: int = 100) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
data: Union[DataSet, KramersKronigResult, FittingResult]
```


```python
color_mag: str = "black"
```


```python
color_phase: str = "black"
```


```python
line: bool = False
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


```python
num_per_decade: int = 100
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **deareis.plot.mpl.plot_circuit**


```python
def plot_circuit(circuit: Circuit, f: Union[List[float], ndarray] = [], min_f: float = 0.1, max_f: float = 100000.0, data: Optional[DataSet] = None, visible_data: bool = False, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
circuit: Circuit
```


```python
f: Union[List[float], ndarray] = []
```


```python
min_f: float = 0.1
```


```python
max_f: float = 100000.0
```


```python
data: Optional[DataSet] = None
```


```python
visible_data: bool = False
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **deareis.plot.mpl.plot_data**


```python
def plot_data(data: DataSet, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
data: DataSet
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **deareis.plot.mpl.plot_exploratory_tests**


```python
def plot_exploratory_tests(scored_tests: List[Tuple[float, KramersKronigResult]], mu_criterion: float, data: DataSet, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
scored_tests: List[Tuple[float, KramersKronigResult]]
```


```python
mu_criterion: float
```


```python
data: DataSet
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **deareis.plot.mpl.plot_fit**


```python
def plot_fit(fit: Union[FittingResult, KramersKronigResult], data: Optional[DataSet] = None, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Tuple[Axes]]]:
```

_Parameters_
```python
fit: Union[FittingResult, KramersKronigResult]
```


```python
data: Optional[DataSet] = None
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Tuple[Axes]]]
```
## **deareis.plot.mpl.plot_mu_xps**


```python
def plot_mu_xps(scored_tests: List[Tuple[float, KramersKronigResult]], mu_criterion: float, color_mu: str = "black", color_xps: str = "black", color_criterion: str = "black", fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
scored_tests: List[Tuple[float, KramersKronigResult]]
```


```python
mu_criterion: float
```


```python
color_mu: str = "black"
```


```python
color_xps: str = "black"
```


```python
color_criterion: str = "black"
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **deareis.plot.mpl.plot_nyquist**


```python
def plot_nyquist(data: Union[DataSet, KramersKronigResult, FittingResult], color: str = "black", line: bool = False, fig: Optional[Figure] = None, axis: Optional[Axes] = None, num_per_decade: int = 100) -> Tuple[Figure, Axes]:
```

_Parameters_
```python
data: Union[DataSet, KramersKronigResult, FittingResult]
```


```python
color: str = "black"
```


```python
line: bool = False
```


```python
fig: Optional[Figure] = None
```


```python
axis: Optional[Axes] = None
```


```python
num_per_decade: int = 100
```


_Returns_
```python
Tuple[Figure, Axes]
```
## **deareis.plot.mpl.plot_residual**


```python
def plot_residual(result: Union[KramersKronigResult, FittingResult], color_re: str = "black", color_im: str = "black", fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
result: Union[KramersKronigResult, FittingResult]
```


```python
color_re: str = "black"
```


```python
color_im: str = "black"
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```