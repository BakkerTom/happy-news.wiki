# Getting Started

## Requirements

* `docker-engine >= 1.13.0`
* `docker-compose >= 1.13.0`
* Linux

## Installing Docker

Follow the steps on the [Docker](https://docs.docker.com/engine/installation/) website to install Docker and Docker Compose. 

## Getting the source

* `git clone https://github.com/BakkerTom/happy-news.git`.
* `cd happy-news/`

## Configuration

Before deploying the code some configuration values have to be set in the following files:

### API

`.docker/config/api/application.yml`
```yaml
default-user:
  username: <username for the default user> # This user will be generated if no users are present
  password: <password for the default password>
oauth2:
  client:
    client-id: <client id for oauth2> # Choose one and write it down
    secret: <secret for oauth2> # Choose one and write it down
```

### Web

`web/src/main/client/config/config.json`
```json
{
  "url": "<url to the api>",
  "oauthId": "<client id from api>",
  "oauthSecret": "<secret from api>"
}
```

### Crawler

`.docker/config/crawler/application.yml`
```yaml
crawler:
  delay: 3600000 # The delay between each crawl in seconds
  news:
    apikey: "<api key for newsapi.org>" # Request on https://newsapi.org/
    apiurl: "https://newsapi.org/v1/articles"
  twitter: # Request on https://dev.twitter.com/
    consumerkey: "<consumerkey>"
    consumersecret: "<consumersecret>"
    accestoken: "<accesstoken>"
    accestokensecret: "<accesstokensecret>"
  quotes:
    delay: 10800000 # The delay between each crawl for quotes in seconds
extractor:
  article:
    apikey: "<api key for mercury>" # Request on https://mercury.postlight.com/web-parser/
    apiurl: "https://mercury.postlight.com/parser?url="
```

### Android

`src/main/res/values/string.xml`
```xml
<string name="api_url" translatable="false">url to api</string>
```

## Running the server

Run `./update-docker.sh`. This pulls the latest version and updates the running services.

Docker binds to the ports configured in `docker-compose.yml`. If you want to bind these to specific hostnames it is possible to proxy requests using packages like Apache2 or nginx.

## Building the app

Open the project in Android Studio or IntelliJ IDEA. Go to `Build | Generate Signed APK...` and follow the steps on the screen. Remember the password to the created keystore and key as you will need them later when you create a new version. The generated APK can be uploaded the Play Store.