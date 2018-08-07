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

# Text

We have two strategies for handling text:

* an `object` array, filled with either `str` or `numpy.nan`. [Pandas docs](https://pandas.pydata.org/pandas-docs/stable/text.html)
* a "Categorical" array: a packed array of integer indexes into an array of unique string values. [Pandas docs](https://pandas.pydata.org/pandas-docs/stable/categorical.html)

Our current strategy is: choose whichever is easiest.

## is series text?

Workbench _only_ uses categorical arrays and object arrays to handle strings. So there's the test logic:

```python
def is_text(series):
    return hasattr(series, 'cat') or series.dtype == object
```

## generate test data

* An object array: `series = pd.Series(['a', 'b', np.nan])`
* A category array: `series = pd.Series(['a', 'b', np.nan], dtype='category')`

## manipulate

* Treat either as an object array using `str` functions: for instance, `series.str.lower()`
* You can also use `if hasattr(series, 'cat')` and then deal with `series.cat.rename_categories()` and so forth. These functions can be very fast and memory-efficient. Category logic is tricky: for instance, you can't simply say `series = series.cat.rename_categories(series.cat.categories.str.upper())` because the `upper()` call may return duplicates, which would throw an error. If you know you want the output to be categories and you're not optimizing, the _simplest_ approach is to use `series.str.func().astype('category')`

## convert number => text

You can usually use `.str` methods on _any_ column, and that's the quickest way to convert anything to string. Beware `series.astype(str)` because it will try to convert `np.nan` to str, which will not give the result you expect. To convert properly, use this two-step process:

```python
text_series = number_series.astype(str)  # np.nan => "NaN"
text_series[number_series.isna()] = np.nan  # "NaN" from previous line => np.nan
text_series = text_series.as_type('category')  # optionally
```