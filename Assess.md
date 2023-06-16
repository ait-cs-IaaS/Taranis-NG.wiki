* [Description](#description)
* [Functionalities](#functionalities)
* [Screenshots](#screenshots)



## Description
Assess displays a list of collected news items from various sources, which can be searched, filtered, and sorted based on different attributes (see [Filters](#Filters)). Furthermore, news items can be merged, add to reports, inspected in detail and have their state changed  (see [Items](#Items)).

## Functionalities
### Filters
* search: Items can be filtered by string search
* display: Number of items displayed per page 
* offset: Number that defines first item displayed
* source group: Filter items by particular source group
* source: Filter items by source 
* range: Define what time range (all, today, last week) is displayed
* tag: Filter by item's tag
* read, important, items in reports, relevant: Filter by item's state
* sort: Filter by published date, relevance
* [DEBUG] chart properties: Change threshold and max of second y-axis in item's graphic
* [DEBUG] reload: 

### Items
Items in list view:
* open & details: Each item or item aggregation can be displayed in more detail
* add to report: Add item to a report 
* unread, mark as read, mark as important: Item's state changes
* delete: Delete item
* If multiple items are selected, those can be merged or added to reports at once (buttons in bottom bar appear).  

Detail view: 
* Relevance of item/aggregate can be changed with "up/down" buttons 

Charts: 
* Each item displays a chart if data has been aggregated in the last 7 days. 
* Line and bar chart display the same data, which is the accumulation of items over the course of one day
* The y-axis of the line chart can be adapted and is the same for all charts in the current items list. Therefore, charts can be compared properly. 


## Screenshots
News items filtered by tag "Google", range "week" and sorted by relevance

![Screenshot from 2023-06-16 10-59-29](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/0d402354-f660-4c06-a66f-a8e1cc66ee07)

![assess-1](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/4c37a4cd-31a4-4870-8323-39ce1b391256)

Selected items can be merged or added to reports (bottom bar appears)
![assess-2](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/de817286-816d-4e2d-ad96-3a50372d36d5)

Detail view a news item aggregate (3 joined news items)
![Screenshot from 2023-06-14 17-51-38](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/30e451cb-0f63-4eb8-b629-aadb7431c807)

