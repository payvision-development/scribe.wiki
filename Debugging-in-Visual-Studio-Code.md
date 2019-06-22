## Install delve
There are 2 ways to install delve

* Run the command `Go: Install/Update Tools`, select dlv, press Ok to install/update delve
* Or install it manually install delve as per the [Installation Instructions](https://github.com/go-delve/delve/tree/master/Documentation/installation)

## Set up configurations in launch.json
Once delve is installed, run the command `Debug: Open launch.json`. launch.json file already exists in the source code under .vscode directory. Remember to set your own environment variables values. 

### Start debugging

In order to receive events from Azure Devops locally you should expose your local web server to get a public URL using some tunnelling and reverse proxy tool such as `ngrok`.

<p align="center">
  <img src="https://raw.githubusercontent.com/payvision-development/scribe/master/img/vscode-debugging.png" alt="vscode-debugging">
</p>