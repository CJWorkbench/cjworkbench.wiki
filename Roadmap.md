So you want to contribute to the Workbench? Excellent. Here's where we are going and what needs doing.

*Contact us at hello@cjworkbench.org to to join our Slack!*

## Modules
Modules are the "language" through which the user expresses their task. We need lots, and we need some experimentation to figure out the best abstractions and UI.

In particular we need *import modules.* If the user can't import the data they want, nothing else matters. Our hit list right now includes:

- Facebook API
- Postgres
- [CKAN](https://ckan.org/) data portal
- Google Trends

Processing modules needed:

- Histogram style data cleaning (ala [Open Refine facets](http://datadrivenjournalism.net/resources/Getting_to_Know_your_Dataset_with_the_OpenRefine_Facets))
- Date parsing/cleanup
- 

We've got box and line charts under control. But other visualization work is needed:
- Customization and annotation
- Scatterplot
- Crazy fun stuff. We are using [nivo](nivo.rocks). See anything you like?

# Core
These are core platform features. This requires more familiarity with Django and React, and more coordination with the development team.

- Integrated data library. This will operate through "data repository connectors." Rather than loading a specific data set, this lists data all sets in a repo, e.g. Google Drive, CKAN.

- Workflow revision control. We have an undo/revision stack, but it's invisible to the user at the moment. (Data files are already revision controlled.)

- Big data backend engineering. Right now we can handle tens of thousands of rows. We'd like that to be millions. 
