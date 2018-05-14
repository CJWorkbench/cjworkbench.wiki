Workbench comes with many modules for loading data, cleaning it, visualizing it, etc. But it's also a "package manager" for all those little pieces of code that are necessary to do data work. You can create your own modules with Python, and they can optionally JavaScript to produce embeddable visualizations or custom UI elements, and share them with others in the Module Library.

## The Basics
Workbench loads custom modules from GitHub. There must be at least two files in your repo: a JSON configuration file which defines module metadata and parameters, and a Python script which does the actual data processing. You can also add a JavaScript file which produces output in the right pane, as Workbench's built-in charts do. 

We recommend you also write tests for your new module.

Once you've checked your module into Github, you can add it with the Import Module from Github command in Workbench.

Here are some examples of existing Workbench modules:
- [Drop Empty Rows](https://github.com/CJWorkbench/dropna)
- [Filter](https://github.com/CJWorkbench/filter)
- [Line Chart](https://github.com/CJWorkbench/linechart)

### The Module JSON file
The JSON file is required for every module and defines metadata including the module name, an internal unique identifier, and most importantly all the parameters that are displayed in the module UI.

For example, if you were to create a Twitter module that allowed users to search by user or a term, your module configuration could look something like this

```
{
 "name": "Search and Replace",
 "id_name": "S&R",
 "category" : "Clean",
 "description" : “Search for text and replace it with something else",
 ""help_url": "https://mymodules.com/docs/search-and-replace",
 "parameters": [
        {
         "name" : "Search for",
         "id_name" : "search",
         "type" : "string",
        },
        {
         "name": "Replace with",
         "id_name" : "replace",
         "type": "string",
        },
        {
         "name": "Column (or None for all)",
         "id_name": "column",
         "type": column
        }
    ]
}
```

This module has three parameters: two strings and a column selector.

### The Module Python file

The Python file must contain a single function called `render` which takes two parameters: a [Pandas](https://pandas.pydata.org/) dataframe and a dictionary of parameter values, and returns a Pandas dataframe, like this:

```
def render(table, params):
   s = params['search']
   r = params['replace']
   col = params['column']
   
if col is None:
   return table.replace(s, r)
else
    return table[col].replace(s,r)
```

To help the user set parameters, *this function should return the input unchanged when the module is initially applied*. If the module produces no output return `None` or an empty Pandas dataframe. If the module encounters an error, return an error string instead of a Pandas table.

You can import Python libraries to use in your module, but you must put the import statement *inside* your `render` function.

### Importing a module
Simply click on “Import from GitHub” to add a module from GitHub. Workbench will ensure that your module is ready to load and let you know if it runs into any trouble. Once you fix the issue, and commit the changes to GitHub, you can attempt to import the module from GitHub once again.

All imported modules are versioned, by typing the imported code to the Github revisions. *Currently applied modules are never updated to new module code versions.* This is so that existing workflows will never break when modules are updated. To update an applied module to the latest version, you must remove the module from the Workflow and re-add it.

## The JSON module description in detail

### Module metadata
All modules must define the following keys

- `name` - The user-visible name of the module
- `id_name` - An internal unique identifier. It must never change, or currently applied modules will break.
- `category` - The category the module appears under in the Module Library

The following keys are optional but recommended:

- `description` - An optional one-line description used to help users search for modules
- `help_url` - An optional link to a help page describing how to use the module
- `icon` - Must be one of a set of internal icons; see other module JSON files for options.

### Parameters

Each parameter must define the following keys:

- `name` - User visible
- `id_name` - Internal unique identifier. Must not change, or Workbench will think it's a brand new parameter. However, different modules can use the same `id_name`.

They can have several optional keys:

- `default` - The initial value of the parameter. 
- `placeholder` - The text that appears when the parameter field is empty, or column is selected.
- `visible_if` - Hides or shows this parameter based on the value of a menu or checkbox parameter.

The `visible_if` key is JSON object (content is inside braces) which itself has the following keys:

- `id_name` - Which parameter controls the visibility of this parameter. It must be a menu or checkbox.
- `values` - A list of menu values separated by |, or `true` or `false` for a checkbox
- `invert` - Optional. If set to true, the parameter is visible if the controlling parameter does *not* have one of the `values`.

Some parameter types also support custom flags; see below.

### Parameter types
Workbench currently supports the following parameter types:

- `string` - Yup. Can have `multiline` set to true if you want an expandable text field.
- `integer` - An integer value
- `float` - A string value
- `column` - Allows the user to select a column. The `placeholder` value appears when no column is selected.
- `multicolumn` - Allows the user to select multiple columns.
- `menu` - A fixed list of menu items, separated by the pipe character (|). Menu item indices are zero-based when setting the `default` and when passed to the `render` function.
- `checkbox` - A simple boolean control.
- `statictext` - Just shows the `name` as text, has no parameter value. Useful to explain to the user what to do.



