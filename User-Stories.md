* [Topics Dashboard](#Topics-Dashboard)
* [Search, Filter and Sort](#search-filter-and-sort)
* [Vote on article](#vote-on-article)
* [Tags](#tags)
* [Create Report](#create-report)
* [(Admin)Word Lists](#word-lists)
* [(Admin)Configure Sources](#configure-sources)
* [(Admin)Configure Users](#configure-users)
* [(Admin)Configure Report Types](#configure-report-types)
* [(Admin)Configure ACLs and roles](#configure-ACLs-and-roles)


## Topics Dashboard

A user wants to see the most important news topics, so that he can find relevant news items easier. 
 

## Search, Filter and Sort
A user wants to find News Items by searching for any text string. 
He wants to get ranked list of results to further work with. 

https://dev.taranis.cyberrange.rocks/assess?search=Asus&range=week

## Vote on article
A user wants to mark an item as important, so that it is easier to find later. 
 
## Tags 
A user wants to find news times based on an “tag”, an attribute or an important keyword, so that he can easier find relevant news items. 

https://dev.taranis.cyberrange.rocks/assess?tags=ICSA-23-166-01 

https://dev.taranis.cyberrange.rocks/assess?tags=Siemens&tags=ICSA-23-166-10

=> Tag filter can result in empty Storylist: https://dev.taranis.cyberrange.rocks/assess?tags=Siemens&tags=ICSA-23-166-10&tags=Deutschland&tags=xxxxx

|functionality|priority| issues | description  |
|-------------|--------|--------|--------|
|[Asses#filters](https://github.com/ait-cs-IaaS/Taranis-NG/wiki/Assess#filters)|low|[#134](https://github.com/ait-cs-IaaS/Taranis-NG/issues/134) :heavy_check_mark: | [BUGFIX] Filtering issues with sepcial charcters  |
| [UserStories-wordlist](https://github.com/ait-cs-IaaS/Taranis-NG/wiki/User-Stories#word-lists)| medium/high (after story clustering) | [#126](https://github.com/ait-cs-IaaS/Taranis-NG/issues/126)| Update WordLists for filtering/tagging  | 
| | low | [#135](https://github.com/ait-cs-IaaS/Taranis-NG/issues/135) |individualisierte Queries/zusammengesetzte Tags | 
| | medium | [#110](https://github.com/ait-cs-IaaS/Taranis-NG/issues/110) :heavy_check_mark:| reset the news_item_filter in FilterStore |  


## Create Report 
A User wants to create a Report. So that it can later be shared. 

https://dev.taranis.cyberrange.rocks/report/0

# Admin Stories 

## Word Lists
An admin wants to use Word Lists to either Filter News Items while collecting, or enhance them with a Bot.
The admin should be able to import & export a wordlist. And use the wordlist based on its designated usage.
For example to add Tags with the word_list_bot.

![wordlist_1](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/dcd510a9-b9a3-43cb-a616-2a241cec3fef)


![wordlist_2](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/ecf3c284-cb8a-4dd5-b98b-4333fbf802c2){width=50%}

![wordlist_3](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/ef8a7a55-6f0a-4515-a656-888289e8c355){width=50%}

![wordlist_4](https://github.com/ait-cs-IaaS/Taranis-NG/assets/88492381/e368fe0b-65ab-405a-bf8e-c08ad2e3af92){width=50%}



## Configure Sources
An admin wants to configure OSINT Sources to be gathered.

## Configure Report Types
An admin wants to configure new Report Types. 


## Configure Users
An admin wants to create and delete users. They want to ensure they have the necessary access for their task. 


## Configure ACLs and roles
An admin wants to define which permissions each role has. 