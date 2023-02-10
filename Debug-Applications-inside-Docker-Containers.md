# Introduction

This page is an example guide how to debug apps inside docker containers.

### Preconditions

- Install vscode IDE [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
- Install Docker extension:
	- [https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker&ssr=false#review-details](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker&ssr=false#review-details)
- Install remote extensions:
    - [https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)
    - [https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-explorer](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-explorer)
    - [https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
    - [https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh-edit](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh-edit)
	- [https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### Connect to Docker container

With already running Docker container \ Docker compose open Docker extension and then right click on the containe you want to connect into and select 'Attach Visual Studio Code'
![](https://lh6.googleusercontent.com/ACweBPL_bBiuhUdrGjLGgx2kyBGVcHWIhOo4wcRx7lAp7d7z03b1bgGttG3n3ekq1T4=w2400)
Additional pop up window in the top middle of the screen might pop up with list of containers to select.

### Edit Container configuration file

Press `F1` to open vscode find window and start typing `Open Container` to open json file with configuration for current container. Official info [here](https://code.visualstudio.com/docs/devcontainers/containers)
![](https://lh5.googleusercontent.com/9xwTrPr1vtG8g-a20xCrDWEhbaOgSig6UIzJ5QOX-kIOJw1SxZ-TlKZ73NoS7ZbXnIs=w2400)
This is example of configuration for python project:
![](https://lh5.googleusercontent.com/V3OjJlzeyMctn9W0TOuwYGRPaePctni0gbpenpfqO-01TTC2gi-eToAngzXx8TzoZ2k=w2400)
```json
{
	"workspaceFolder": "/var",
	"extensions": [
		"asciidoctor.asciidoctor-vscode",
		"donjayamanne.githistory",
		"hbenl.vscode-test-explorer",
		"mhutchie.git-graph",
		"ms-python.black-formatter",
		"ms-python.python",
		"ms-python.vscode-pylance",
		"ms-toolsai.jupyter",
		"ms-toolsai.jupyter-keymap",
		"ms-toolsai.jupyter-renderers",
		"ms-vscode.test-adapter-converter",
		"pucelle.run-on-save"
	]
}
```
The `"workspaceFolder": "/var"` is absolute path inside container that will be open by default on conection to the container. The `"extensions"` is a list with Vscode unique Identifies that you can find on extesion page for example `Unique Identifier	ms-vscode-remote.vscode-remote-extensionpack` provided extensions will be installed on container connect.

### Create debug configuration (Python examples)

Open `Run and debug` section in vscode and click `create a launch.json file` button.
![](https://lh6.googleusercontent.com/QM6hSc2r7XX32GhS-9awgaVlPK-SUH0jausQ4E5cKgp6ywG7-yu2TV2bsHjYnT67vTU=w2400)
A prompt window with supported configs will pop up this is why it is important to install python extension `"ms-python.python"` inside the container.
![](https://lh3.googleusercontent.com/OnIJCJb70Giddk-llrvyNLHU_ToyrD3ustb7kK1PL8tlva6hl1tFLgO2oTF5DtwisXo=w2400)
Select `Python` then any configuration like `Python File` a json file with configurations will open up.

## Edit debug configuration file (Python examples)

Here is example how `launch.json` looks like
![](https://lh3.googleusercontent.com/P3b5VWrvhcBaTFlzjY4XjIyl_dC7Itm2UgMO4_6Ji0Zfuns0kul5oLw2wMf9bDWbxAY=w2400)

## This is few common examples with configurations:

### The default `Cureent File` one
If you will start debug config in some file that file will be the starting point.
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```
### This is example of configuration to specific `.py` file
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run .py file with absolute path",
            "type": "python",
            "request": "launch",
            "program": "/your/full/absolute/path/run_this_file.py",
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```
### This is example of configuration to specific `.py` file with argumets
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run 'this_file.py --some_output=example.json --some_arg=True'",
            "type": "python",
            "request": "launch",
            "program": "/your/full/absolute/path/this_file.py",
            "console": "integratedTerminal",
            "args": [
                "--some_output=example.json",
                "--some_arg=True"
            ],
            "justMyCode": true
        }
    ]
}
```
### This is example of running Celery app with params provided with space

`celery -A your.module:app worker --concurrency 6 -n worker1@%h -Q your_queue --logfile some_log_file`
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Celery app with params",
            "type": "python",
            "request": "launch",
            "module": "celery",
            "console": "integratedTerminal",
            "justMyCode": false,
            "args": [
                "-A",
                "your.module:app",
                "worker",
                "--concurrency",
                "6",
                "-n",
                "worker1@%h",
                "-Q",
                "the name of your queue",
                "--logfile",
                "the name of your logfile"
            ],
        },
    ]
}
```
### This is an example of running FastAPI web server
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "FastAPI",
            "type": "python",
            "request": "launch",
            "module": "uvicorn",
            "args": [
                "run:app",
                "--host",
                "0.0.0.0",
                "--port",
                "4500",
                "--log-level",
                "debug",
                "--reload",
            ],
            "jinja": true,
            "justMyCode": false
        },
    ]
}
```
