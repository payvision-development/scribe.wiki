## Go run

To get Scribe up and running simply set the environment variables defined below and run the file `main.go`

```shell
export SCRIBE_USER="user"
export SCRIBE_PASS="pass"
export SCRIBE_FRESHSERVICE_URL="https://foo.freshservice.com"
export SCRIBE_FRESHSERVICE_EMAIL="hulk@outerspace.com"
export SCRIBE_FRESHSERVICE_APIKEY="key"
export SCRIBE_VSTS_APIKEY="key"

go run cmd/scribe/main.go
```
<p align="center">
  <img src="https://raw.githubusercontent.com/payvision-development/scribe/master/img/go-run.png" alt="go-run" width="700">
</p>

## Docker

Build the docker image:

    docker build -t scribe .

Or download the image from  `docker pull payvisiondevelopment/scribe:1.1.0`

Run the image with the required environment variables:

```shell
docker run --rm -it 
    -e SCRIBE_USER="user"
    -e SCRIBE_PASS="pass"
    -e SCRIBE_FRESHSERVICE_URL="https://foo.freshservice.com"
    -e SCRIBE_FRESHSERVICE_EMAIL="hulk@outerspace.com"
    -e SCRIBE_FRESHSERVICE_APIKEY="key"
    -e SCRIBE_VSTS_APIKEY="key"
    -p 8080:8080 scribe
```

### Health endpoint

Check the health endpoint to verify the app is up and running:

```json
GET /status HTTP/1.1

{
    "Service": "Scribe",
    "Description": "Azure Devops Release event integration with Freshservice",
    "Status": "OK",
    "Version": "1.1.0",
    "Info": {
        "Started": "2019-01-01T00:00:00.000000000+01:00",
        "Events": 0
    }
}
```