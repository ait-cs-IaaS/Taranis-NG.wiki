* [Description](#description)
* [Functionalities](#functionalities)
* [Screenshots](#screenshots)


## Description
The Analyze endpoint [/analyze] displays a list of all report items. They can be created, edited, deleted and filtered. 
Different types of reports can be created. Those types can be managed (CRUD) by the _admin user_ in the Administration/Report Types endpoint [/config/reportitems/types].

_In one of the next releases, it will also be possible to create Products from reports displayed in the Analyze endpoint._

## Functionalities
### Analyze - CRUD 
* create: reports can be created for any given report type ("NEW REPORT" button). After creating a new report, it can instantly be filled with data.
* read & update: details of reports can be edited/read by clicking on them.  News items added to reports (assess) are also displayed in the report item view.
* delete: one or multiple reports can be deleted at once

### Analyze - Filter 
* search: items can be filtered by string search
* display: number of items displayed per page
* offset: number that defines first item displayed
* filter: filter by creation date
* completed/incomplete: filter by report's status  

### Report Types  :bust_in_silhouette:
Admin users can manage report types (Administration tab). Each report type can have different attribute groups. To those groups various attributes (Text Area, Date, TLP, CPE, etc.) can be added. 

## Screenshots
Analyze - Incomplete reports created today 
![Screenshot from 2023-06-16 08-38-33](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/bf64b0ed-da18-4e58-8314-58246ff7b3bd)


Analyze - Add new report item 
![Screenshot from 2023-06-16 09-15-24](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/0867256a-279f-4149-b60a-2513389aa527)

Analyze - Deleting multiple reports at once 
![Screenshot from 2023-06-16 09-32-58](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/b55c2c6e-c828-4520-8ccc-02804fa82004)


Analyze - Report item view 
![Screenshot from 2023-06-16 09-35-19](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/417336b7-3400-4d55-bfcb-d32e9b102746)

Report Types - Create new Report Type
![Screenshot from 2023-06-16 09-39-24](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/04c3ad31-56e5-4bc4-a7a9-ff413266f85a)

