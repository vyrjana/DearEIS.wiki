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
