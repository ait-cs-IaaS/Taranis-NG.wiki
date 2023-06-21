## Installation

Manual installation
```
wget https://github.com/ait-cs-IaaS/Taranis-NG/releases/download/bmi_poc/BMI_POC.tar.gz
tar xf BMI_POC.tar.gz
cd BMI_POC
```

Alternatively: clone via git (for latest version on `awake` branch)
```
git clone https://github.com/ait-cs-IaaS/Taranis-NG.git
cd Taranis-NG/docker/
```

## Configuration

Copy env.sample to .env
```
cp env.sample .env
```

Open file `.env` and change port if needed:

```
vim .env
TARANIS_NG_PORT=8080
```

## Startup & Usage 

Start-up application
```
docker compose up -d
```

Use the application 
```
https://<url>:<TARANIS_NG_PORT>/login
```

## Initial Setup :bust_in_silhouette:

1. Open `https://<url>:<TARANIS_NG_PORT>/config/collectors/sources` and click [Import] to import json-file with sources (see below)
1. Go to `https://<url>:<TARANIS_NG_PORT>/config/nodes` and trigger workers 
1. Use the application as described in the documentation: [Functionalities](https://github.com/ait-cs-IaaS/Taranis-NG/wiki#functionality)


OSINT Sources examples:
![image](https://github.com/ait-cs-IaaS/Taranis-NG/assets/6696618/24bfa9d1-3405-4092-a56f-c1e1ef2ed974)


Example RSS Sources:

```
{
   "version":1,
   "data":[
      {
         "description":"",
         "name":"BSI Bund",
         "parameter_values":[
            {
               "value":"https://www.bsi.bund.de/SiteGlobals/Functions/RSSFeed/RSSNewsfeed/RSSNewsfeed.xml",
               "parameter":{
                  "key":"FEED_URL"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      },
      {
         "description":"",
         "name":"CZ.NIC",
         "parameter_values":[
            {
               "value":"http://en.blog.nic.cz:80/feed/",
               "parameter":{
                  "key":"FEED_URL"
               }
            },
            {
               "value":"content:encoded",
               "parameter":{
                  "key":"CONTENT_LOCATION"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      },
      {
         "description":"",
         "name":"cert.at Aktuelles",
         "parameter_values":[
            {
               "value":"https://cert.at/cert-at.de.current.rss_2.0.xml",
               "parameter":{
                  "key":"FEED_URL"
               }
            },
            {
               "value":"description",
               "parameter":{
                  "key":"CONTENT_LOCATION"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      },
      {
         "description":"",
         "name":"cert.at Blog",
         "parameter_values":[
            {
               "value":"https://cert.at/cert-at.de.blog.rss_2.0.xml",
               "parameter":{
                  "key":"FEED_URL"
               }
            },
            {
               "value":"description",
               "parameter":{
                  "key":"CONTENT_LOCATION"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      },
      {
         "description":"",
         "name":"cert.at Tagesberichte",
         "parameter_values":[
            {
               "value":"https://cert.at/cert-at.de.daily.rss_2.0.xml",
               "parameter":{
                  "key":"FEED_URL"
               }
            },
            {
               "value":"description",
               "parameter":{
                  "key":"CONTENT_LOCATION"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      },
      {
         "description":"",
         "name":"cert.at Warnings",
         "parameter_values":[
            {
               "value":"https://cert.at/cert-at.de.warnings.rss_2.0.xml",
               "parameter":{
                  "key":"FEED_URL"
               }
            },
            {
               "value":"description",
               "parameter":{
                  "key":"CONTENT_LOCATION"
               }
            }
         ],
         "collector":{
            "type":"RSS_COLLECTOR"
         }
      }
   ]
}
```