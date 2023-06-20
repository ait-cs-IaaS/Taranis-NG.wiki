## Installation

clone via git
```
git clone https://github.com/ait-cs-IaaS/Taranis-NG.git
cd Taranis-NG/docker
```

manual installation
```
curl -o bmi_poc.zip https://github.com/...
unzip bmi_poc.zip
cd bmi_poc
```

## Configuration

Copy env.sample to .env
```
cp env.sample .env
vim .env
```

Edit file `.env` following mind following variables:

```
TARANIS_NG_HTTPS_URI=https://localhost:4443
TARANIS_NG_HOSTNAME=localhost
TARANIS_NG_HTTPS_PORT=4443
TARANIS_NG_HTTP_PORT=8080
```

## Docker

`docker-compose up -d`

## Initial Setup

Add OSINT Sources:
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