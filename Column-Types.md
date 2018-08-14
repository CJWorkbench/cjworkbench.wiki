# Introduction

Workbench uses `pandas.DataFrame` objects. Here are the valid column types and how to use them.

Every column can be represented as a `pandas.Series`:

```python
import pandas as pd
import numpy as np

# a DataFrame
table: pandas.DataFrame = pd.DataFrame({
    'A': ['a', 'b', 'c'],
    'B': [1, 2, 3],
})

# a Series
a_series: pandas.Series = df['A']
```

The rest of this page answers the questions: what Workbench data type is my series? And how do I work with that type?

## From a module's perspective

A module defines this method:

```python
import pandas as pd
import numpy as np

def render(table, params)
    # ...
    return table  # or another pd.DataFrame
```

The **input table** has these guarantees:

* Each column has a different name.
* Each column is a series with type **text**, **number** or **datetime**.

Workbench will also post-process your **output table** to conform to these guarantees (for the benefit of the _next_ module). Duplicate columns will be renamed, and unhandled data types will be converted to text.

# Text

We have two strategies for handling text:

* an `object` array, filled with either `str` or `numpy.nan`. [Pandas docs](https://pandas.pydata.org/pandas-docs/stable/text.html)
* a "Categorical" array: a packed array of integer indexes into an array of unique string values. Workbench guarantees that the input categories are unordered and contain no unused values. [Pandas docs](https://pandas.pydata.org/pandas-docs/stable/categorical.html)

When should you use `object` and when should you use categories? Our current strategy is: choose whichever is easiest.

## is series text?

Workbench _only_ uses categorical arrays and object arrays to handle strings. So there's the test logic:

```python
def is_text(series):
    return hasattr(series, 'cat') or series.dtype == object
```

## generate test text series

* An object array: `series = pd.Series(['a', 'b', np.nan])`
* A category array: `series = pd.Series(['a', 'b', np.nan], dtype='category')`

## manipulate text data

* Treat either as an object array using `str` functions: for instance, `series.str.lower()`
* You can also use `if hasattr(series, 'cat')` and then deal with `series.cat.rename_categories()` and so forth. These functions can be very fast and memory-efficient. Category logic is tricky: for instance, you can't simply say `series = series.cat.rename_categories(series.cat.categories.str.upper())` because the `upper()` call may return duplicates, which would throw an error. If you know you want the output to be categories and you're not optimizing, the _simplest_ approach is to use `series.str.func().astype('category')`

## convert number => text

Beware `series.astype(str)` because it will try to convert `np.nan` to str, which will not give the result you expect. To convert properly, use this two-step process:

```python
text_series = number_series.astype(str)  # np.nan => "NaN"
text_series[number_series.isna()] = np.nan  # "NaN" from previous line => np.nan
text_series = text_series.as_type('category')  # optionally
```

# Number

Number arrays are arrays of integers or floats of any size, or `numpy.nan`. Pandas operations will upcast if need be. The most-compatible dtype is `numpy.float64`. (`numpy.int64` is great in some cases, but it doesn't support `numpy.nan`. `numpy.float64` does.)

## is series number?

```python
from pandas.api.types import is_numeric_dtype
def is_number(series):
    return is_numeric_dtype(series)
```

## generate test number series

```python
series1 = pandas.Series([1, 2, 3, numpy.nan])  # automatic dtype -- float64 in this case
series2 = pandas.Series([1, 2.1, 3], dtype=numpy.float32)  # manual dtype
```

## manipulate number data

A slew of pandas operations operate on an array at a time, instead of a value at a time. For instance:

```python
series2 = series * 2  # series2 has same length as series, doubled values
series3 = series2 - series1  # arraywise subtraction -- here, series3 will equal to series1
```

## convert text => number

```
number_series = pandas.to_numeric(text_series)  # throws ValueError
number_series = pandas.to_numeric(text_series, errors='coerce')  # np.nan for each parse error
```

# Datetime

## is series datetime?

```python
def is_datetime(series):
    return hasattr(series, 'dt')
```

## generate test datetime series

```python
# Dates are long to write
series = pandas.Series(['2018-08-07T17:12:00.003-04:00'], dtype='datetime64[ns]')
```

## convert text => datetime

If the input series is ISO8601-formatted, all is well. Otherwise, chaos.

For instance: pandas will interpret `03:12` to be _today_'s time. A proper converter has its work cut out for it.

```python
datetime_series = pandas.to_datetime(text_series)  # throws ValueError
datetime_series = pandas.to_datetime(text_series, errors='coerce')  # np.nan for each parse error
```

## manipulate datetime data

[Pandas docs](https://pandas.pydata.org/pandas-docs/stable/timeseries.html)

Two cool ideas:

```python
series.dt.floor('d')  # `.dt` rounds dates down
series2 - series1  # subtraction gives timedelta64 values (not Workbench-compatible)
(series2 - series1) / np.timedelta64(1, 's')  # np.float64 -- Workbench-compatible
```

## datetime to text

```python
iso8601_series = series.dt.strftime('%Y-%m-%dT%H:%M:%SZ')
```