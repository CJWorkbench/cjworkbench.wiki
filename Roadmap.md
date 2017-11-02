So you want to contribute to the Workbench? Excellent. Here's where we are going and what needs doing.

*Contact us at hello@cjworkbench.org to to join our Slack!*

## Modules
Modules are the "language" through which the user expresses their task. We need lots, and we need some experimentation to figure out the best abstractions and UI. 

Modules come in two flavors: internal and external. Internal modules are in the [main repo](https://github.com/CJWorkbench/cjworkbench/tree/master/server/modules) and can access anything in the backend. External modules are in their own repos (like [this one](https://github.com/CJWorkbench/groupby)) and can access a more limited, safe subset. The external module API is evolving, and will gradually expand in capability. 

A module is two files: 
  - A Python file that takes a [Pandas](http://pandas.pydata.org/) table and some parameters, and return a Pandas table. [Example](https://github.com/CJWorkbench/sortbynumericcolumn/blob/master/sortbynumericcolumn.py).
  - A JSON file that describes the module name, description, and parameters -- each of which becomes a UI element. [Example](https://github.com/CJWorkbench/sortbynumericcolumn/blob/master/sortbynumericcolumn.json).

Right now we particularly need *import modules.* If the user can't import the data they want, nothing else matters. Our hit list right now includes:

- Facebook API
- SQL (Postgres etc. probably via [SQLAlchemy](https://www.sqlalchemy.org/))
- [CKAN](https://ckan.org/) data portal
- Google Trends

Processing modules needed:

- Histogram style data cleaning (ala [Open Refine facets](http://datadrivenjournalism.net/resources/Getting_to_Know_your_Dataset_with_the_OpenRefine_Facets))
- Date parsing/cleanup

We've got box and line charts under control. But other visualization work is needed:
- Customization and annotation
- Scatterplot
- Crazy fun stuff. We are using [nivo](nivo.rocks). See anything you like?

# Core
These are core platform features. This requires more familiarity with Django and React, and more coordination with the development team.

- Integrated data library. This will operate through "data repository connectors." Rather than loading a specific data set, this feature will lists data all sets available in a repo, e.g. Google Drive, CKAN.

- Workflow revision control. We have an undo/revision stack, but it's invisible to the user at the moment. (Data files are already revision controlled.)

- Process and user isolation. External modules need to run inside a VM, probably a docker container, for security and stability reasons.

- Custom JavaScript in external modules. This would allow users to write custom UI and visualizations. The problem of hosting custom JavaScript code is complex, but probably involves an iframe (this is how [Overview plugins](https://github.com/overview/overview-server/wiki/Overview-API-Overview) work.) 

- Big data backend engineering. Right now we can handle tens of thousands of rows. We'd like that to be millions. 
