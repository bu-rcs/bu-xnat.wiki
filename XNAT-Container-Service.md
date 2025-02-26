This page contains detailed information about the XNAT Container Service.

The XNAT container service is an add-on to XNAT. It serves as an interface for pulling and running docker containers on XNAT data. These docker containers can be pulled from docker hub. Docker containers need to be set up to specifically work with XNAT data.

The container service requires you to set up what XNAT calls command definitions. Command definitions are JSON files that control how docker containers are created and how they are run. The XNAT website has a webpage detailing command definitions, but that webpage is incomplete. Below is a filled in explanation of every option within the command definition.

## XNAT Command Definition Expanded

Below is a completely blank command definition file. This contains all of the possible options when running a docker container with the container service.

```
{
    "name": "",
    "label": "",
    "description": "",
    "version": "",
    "schema-version": "1.0",
    "type": "docker",
    "info-url": "",
    "image": "",
    "index": "", // only valid for docker images
    "hash": "", // only valid for docker images
    "working-directory": "",
    "command-line": "",
    "reserve-memory": "",
    "limit-memory": "",
    "limit-cpu": "",
    "override-entrypoint": false,
	"runtime": "nvidia",
	"ipc-mode": "host",
	"shm-size": "1073741824",
	"network": "xnat-services",
	"container-name": "",
	"container-labels": {},
	"generic-resources": {},
	"ulimits": {},
    "mounts": [
        {
            "name": "",
            "writable": false,
            "path": ""
        }
    ],
    "environment-variables": {
        "envName1": "envVal1",
        "envName2": "#inputReplacementKey#"
    },
    "ports": {
        "80": "8080",
        "22": "52222"
    }, // "ports" only valid for docker images
    "inputs": [
        {
            "name": "",
            "description": "",
            "type": "",
            "required": true,
            "matcher": "",
            "default-value": "",
            "replacement-key": "",
            "command-line-flag": "",
            "command-line-separator": "",
            "true-value": "",
            "false-value": ""
        }
    ],
    "outputs": [
        {
            "name": "",
            "description": "",
            "required": true,
            "mount": "",
            "glob": ""
        }
    ],
    "secrets": [
         {
            "source": {"type": "", "identifier": "", ...},
            "destination": {"type": "", "identifier": "", ...}
         }
    ],
    "xnat": [
        {
            "name": "",
            "description": "",
            "contexts": [""],
            "external-inputs": [
                {
                    "name": "",
                    "description": "",
                    "type": "",
                    "matcher": "",
                    "default-value": "",
                    "user-settable": true,
                    "provides-value-for-command-input": "",
                    "provides-files-for-command-mount": "",
                    "via-setup-command": "repo/image:version[:commandname]"
                }
            ],
            "derived-inputs": [
                {
                    "name": "",
                    "description": "",
                    "type": "",
                    "matcher": "",
                    "default-value": "",
                    "user-settable": true,
                    "provides-value-for-command-input": "",
                    "provides-files-for-command-mount": "",
                    "via-setup-command": "repo/image:version[:commandname]",
                    "derived-from-wrapper-input": "",
                    "derived-from-xnat-object-property": ""
                }
            ],
            "output-handlers": [
                {
                    "name": "",
                    "type": "",
                    "accepts-command-output": "",
                    "via-wrapup-command": "",
                    "as-a-child-of-wrapper-input": "",
                    "label": ""
                }
            ]
        }
    ]
}
```

Each option within this command definition file is expanded upon in the table below:

