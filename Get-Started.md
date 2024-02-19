# Get Started with Blnk
Blnk is a RESTFUL server. It exposes interaction with your Blnk server. The api exposes the following endpoints

# How To Install

## Option 1: Docker Image
```bash
$ docker run -v `pwd`/blnk.json:/blnk.json -p 5001:5001 jerryenebeli/blnk:latest
```

## Option 2: Building from source
To build Blnk from source code, you need:
* Go [version 1.16 or greater](https://golang.org/doc/install).

```bash
$ git clone https://github.com/jerry-enebeli/Blnk && cd Blnk
$ make build
```


## Create Config file ``blnk.json``

```json 
{
  "project_name": "Blnk",
  "time_zone": "",
  "data_source": {
    "dns": "postgres://postgres:@postgres:5432/blnk?sslmode=disable"
  },
  "redis": {
    "dns": "redis:6379"
  },
  "account_number_generation": {
    "enable_auto_generation": true,
    "http_service": {
      "url": "http://localhost:5003/mocked-account",
      "headers": {
        "Authorization": "Bearer some_auth_token"
      }
    }
  },
  "server": {
    "domain": "blnk.io",
    "ssl": false,
    "ssl_email": "jerryenebeli@gmail.com",
    "port": "5003"
  },
  "notification": {
    "slack": {
      "webhook_url": "http://webhook.com"
    },
    "webhook": {
      "url": "",
      "headers": {}
    }
  }
}
```


| Property | Description                                                                                                                              |
| ------ |------------------------------------------------------------------------------------------------------------------------------------------|
| port | Preferred port number for the server. default is  ```5100```                                                                             |
| project_name | Project Name.                                                                                                                            |
| default_currency | The default currency for new transaction entries. This would be used if a currency is not passed when creating a new transaction record. |
| enable_ft | Enable fault tolerance. default is false.                                                                                                |
| data_source | Database of your choice.                                                                                                                 |
| data_source.name | Name of preferred database. Blnk currently supports a couple of databases.                                                               |
| data_source.name | DNS of database                                                                                                                          

## Create Environment Variable
If blnk.json config file is not found. the following are required environment variables

| Property | Description                                                                                                                              |
| ------ |------------------------------------------------------------------------------------------------------------------------------------------|
| BLNK_SERVER_PORT | Preferred port number for the server. default is  ```5100```                                                                             |
| BLNK_SERVER_SSL_EMAIL | Preferred port number for the server. default is  ```5100```                                                                             |
| BLNK_SERVER_SSL_DOMAIN | Preferred port number for the server. default is  ```5100```                                                                             |
| BLNK_SERVER_SSL | Project Name.                                                                                                                                                                                                                        |
| BLNK_PROJECT_NAME | DNS of database                                                                                                                          |
| BLNK_REDIS_DNS | redis dns                                                                                                                          |
| BLNK_DATA_SOURCE_DNS | DNS of database                                                                                                                          |


### Supported Databases
| Data Base | Support |
| ------ | ------ |
| Postgres | ✅ |

