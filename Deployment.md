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
docker-compose up -d
```

Use the application 
```
http://<url>:<TARANIS_NG_PORT>/login
```

## Initial Setup :bust_in_silhouette:

1. Open `http://<url>:<TARANIS_NG_PORT>/config/collectors/sources` and click [Import] to import json-file with sources (see below)
1. Go to `http://<url>:<TARANIS_NG_PORT>/config/nodes` and trigger workers 
1. Use the application as described in the documentation: [Functionalities](https://github.com/ait-cs-IaaS/Taranis-NG/wiki#functionality)


OSINT Sources examples:
![image](https://github.com/ait-cs-IaaS/Taranis-NG/assets/6696618/24bfa9d1-3405-4092-a56f-c1e1ef2ed974)


Example RSS Sources:

https://github.com/ait-cs-IaaS/Taranis-NG/blob/140fe0f4bb3bed8e78621df690729516c052a4dc/src/core/tests/functional/osint_sources_test_data_v2.json

https://github.com/ait-cs-IaaS/Taranis-NG/blob/140fe0f4bb3bed8e78621df690729516c052a4dc/src/core/tests/functional/osint_sources_test_data_v1.json