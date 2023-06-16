* [Description](#description)
* [Functionalities](#functionalities)
* [Screenshots](#screenshots)


## Description
The Analyze endpoint [/analyze] displays a list of all currently open report items. They can be created, edited, deleted and filtered. 
Different types of reports can be created. Those types can be created, updated and deleted by the _admin user_ in the Administration/Report Types endpoint [/config/reportitems/types].

_In one of the next releases, it will also be possible to create Products from reports displayed in the Analyze endpoint._

## Functionalities
### CRUD [/analyze]
* create: reports can be created for any given report type 
* read: 
* update: 
* delete: 

### Filter [/analyze]
* search: items can be filtered by string search
* display: number of items displayed per page
* offset: number that defines first item displayed
* filter: filter by creation date
* completed/incomplete: filter by report's status  

### Report Types [/config/reportitems/types]


## Screenshots
Incomplete reports created today

![Screenshot from 2023-06-16 08-38-33](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/bf64b0ed-da18-4e58-8314-58246ff7b3bd)
