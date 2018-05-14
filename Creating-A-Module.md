Workbench comes with many modules for loading data, cleaning it, visualizing it, etc. But it's also a "package manager" for all those little pieces of code that are necessary to do data work. You can create your own modules with Python, and they can optionally JavaScript to produce embeddable visualizations or custom UI elements, and share them with others in the Module Library.

## The Basics
Workbench loads custom modules from GitHub. There must be at least two files in your repo: a JSON configuration file which defines module metadata and parameters, and a Python script which does the actual data processing. You can also add a JavaScript file which produces output in the right pane, as Workbench's built-in charts do. 

We recommend you also write tests for your new module.

Once you've checked your module into Github, you can add it with the Import Module from Github command in Workbench.

Here are some examples of existing Workbench modules:
- [Drop Empty Rows](https://github.com/CJWorkbench/dropna)
- [Filter] (https://github.com/CJWorkbench/filter)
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
