# VnV media pilot test streaming performance
This is a performance test for immersive media pilot.

## Scenario
The testing scenario consists on measure the latency between the different components of the Network Service and the total latency, between the video generation and the end-user player. The Network Service is composed by three VNF:
* 1 CMS
* 1 MA
* 1 MSE

We have three different types of probes to perform and analyse the test results:
* Content Producer Emulator (CPE): this probe sends a video through RTMP to the Media Aggregator. This component emulates the behaviour of a real camera. 
* Content Consumer Emulator (CCE): this probe request the video from the Media Streaming Engine as the real end-user's players do. 
* FFPROBE: this probe is introduced in different points of the flow to extract the timestamp of the video. This timestamps are written to a file inside a common volume.

![](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-examples/images/mediatest.png)

## Test flow
1. Deployment of the NS: The Network Service is deployed.
2. Configuration of the NS: 
    * Register a camera through the CMS API (This will create an endpoint for the emulated camera or CPE in the Media Aggregator to start the streaming). 
    * Request the video list (To know the name of the camera) and select one (to get the final URL of the video).  
3. Execution of the test:
    * Start the CPE with url of the camera registered.
    * Wait a few seconds to give time to the MSE to generate the minimum video segments (10s).
    * Start the CCE with the final URL of the video.
    * The video traffic will be in all the links as is shown in the figure bellow. The FFPROBE instances will store somewhere the timestamps of each key-frame in a common place.
    * Start the Parser probe when test finish or after a time defined in the descriptor to return the maximum, minimum and average video delay. 
4. Result of the test: The maximum, minimun and average delay will be calculated on the Parser probe and will return these values between each component of the service. 

## Test descriptor
Test descriptor definition:

```yaml
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml"
vendor: "eu.5gtango.atos"
name: "test-immersive-media"
version: "0.2"
author: "Ignacio Dominguez, Felipe Vicens (ATOS), Santiago Rodríguez (OPT)"
description: >
  "Performance test for video analysis"
test_tags: rtmp-media-service
test_category: benchmarking
phases:
  - id: setup
    steps:
      - name: deployment
        description: Deploying a NS
        action: deploy
      - name: configuration
        description:
        action: configure
        probes:
          - id: cpe
            name: cpe
            image: ignaciodomin/media-cpe:plane
            description: "Content Producer Emulator (CPE) To generate a RTMP flow"
            parameters:
              - key: AGGREGATOR
                value: ma-vnfd.rtmp.serviceendpoint
              - key: APP
                value: plane
              - key: STREAM
                value: plane
          - id: ffprobe
            name: ffprobe
            image: ignaciodomin/media-ffprobe:dev
            description: "Video Timestamp Extractor"
            parameters:
              - key: STREAMING_ENGINE
                value: <streaming_engine>
              - key: STREAM
                value: plane
          #- id: cce
          #  name: cce
          #  image: sonatanfv/tng-media-pilot-cce
          #  description: "Content Consumer Emulator (CCE) To play HLS flows from Streaming engine"
          #  parameters:
          #    - key: STREAMING_ENGINE
          #      value: mse-vnfd.hls.serviceendpoint
          #    - key: STREAM
          #      value: test      
          #- id: parser
          #  name: parser
          #  image: ????
          #  description: "Calculates the maximum, minimun and average delay between each component of the service"
          #  parameters:
          #    - key: ??
          #      value: ??
          #    - key: ??
          #      value: ??
  - id: excercise
    steps:
      - name: cpe
        description: Starting the CPE that simulates the camera
        run: cpe
        entrypoint: /app/entrypoint.sh
        instances: 1
        output:
          - results: logs.txt 
      - name: ffprobe
        description: Starting the FFPROBE
        run: ffprobe
        entrypoint: /app/entrypoint.sh
        start_delay: 10
        instances: 1
        output:
          - results: logs.txt
        dependencies:
          - cpe
      #- name: cce
      #  description: Starting the CCE that simulates the consumer
      #  run: cce
      #  entrypoint: /app/entrypoint.sh
      #  start_delay: ?
      #  instances: 1
      #  output:
      #    - results: logs.txt
      #  dependencies:
      #    - cpe
      #    - ffprobe
      #- name: parser
      #  description: Starting the Parser
      #  run: parser
      #  entrypoint: /app/entrypoint.sh
      #  instances: 1
      #  output:
      #    - results: logs.txt
      #      graphs: detail.json
      #  dependencies:
      #    - cpe
      #    - ffprobe
      #    - cce
  - id: verification
    steps:
      - name: cpe
        description: Checks that cpe was executed without errors
        step: cpe
        conditions:
          - name: status
            file: logs.txt
            find: "KO"
            condition: not present
            verdict: pass
      - name: ffprobe
        description: Checks that ffprobe was executed without errors
        step: ffprobe
        conditions:
          - name: status
            file: logs.txt
            find: "KO"
            condition: not present
            verdict: pass
      #- name: cce
      #  description: Checks that cce was executed without errors
      #  step: cce
      #  conditions:
      #    - name: status
      #      file: logs.txt
      #      find: "KO"
      #      condition: not present
      #      verdict: pass
      #- name: user_experience
      #  description: Checks the maximum, minimum and average delay
      #  step: parser
      #  conditions:
      #    - name: minimum_delay
      #      file: detail.json
      #      type: json
      #      find: 'minimum_delay'
      #      condition: "<"
      #      value: "0.05"
      #      verdict: pass
      #    - name: maximum_delay
      #      file: detail.json
      #      type: json
      #      find: 'maximum_delay'
      #      condition: "<"
      #      value: "0.05"
      #      verdict: pass
      #    - name: 'average_delay'
      #      file: detail.json
      #      type: json
      #      find: 'average_delay'
      #      condition: "<="
      #      value: "0.05"
      #      verdict: pass
```

## Components involved

![](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-examples/images/vnv-demo.png)
[vnv-demo.xml](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-examples/images/vnv-demo.xml)

## CURATOR INPUT
`curl -H "Content-type:application/json" -X POST "pre-int-vnv.5gtango.eu:6200/api/v1/test-preparations" -d @examples/curator-input.json`

curator-input.yml
```json
{
  "network_service_descriptor": {
    "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/service-descriptor/nsd-schema.yml",
    "vendor": "eu.sonata-nfv",
    "name": "mediapilot-service",
    "version": "0.2",
    "author": "Ignacio Dominguez @: atos",
    "description": "This NS provides the video streaming service for the immersive media pilot.",
    "network_functions": [
      {
        "vnf_id": "vnf-ma",
        "vnf_vendor": "eu.5gtango",
        "vnf_name": "ma-vnfd-k8s",
        "vnf_version": "0.2"
      },
      {
        "vnf_id": "vnf-mse",
        "vnf_vendor": "eu.5gtango",
        "vnf_name": "mse-vnfd-k8s",
        "vnf_version": "0.2"
      },
      {
        "vnf_id": "vnf-cms",
        "vnf_vendor": "eu.5gtango",
        "vnf_name": "cms-vnfd-k8s",
        "vnf_version": "0.1"
      }
    ],
    "connection_points": [
      {
        "id": "nscpexternal",
        "interface": "ipv4",
        "type": "external"
      }
    ],
    "testing_tags": [
      "http"
    ],
    "virtual_links": [
      {
        "id": "vlexternal",
        "connectivity_type": "E-LAN",
        "connection_points_reference": [
          "vnf-ma:rtmp",
          "vnf-mse:hls",
          "vnf-cms:api",
          "nscpexternal"
        ]
      },
      {
        "id": "cms-aggregator",
        "connectivity_type": "E-Line",
        "connection_points_reference": [
          "vnf-cms:api",
          "vnf-ma:api"
        ]
      },
      {
        "id": "aggregator-mse",
        "connectivity_type": "E-Line",
        "connection_points_reference": [
          "vnf-ma:rtmp",
          "vnf-mse:rtmp"
        ]
      }
    ]
  },
  "paths": "",
  "test_descriptor": {
    "author": "Ignacio Dominguez, Felipe Vicens (ATOS)",
    "description": "Performance test for video analysis",
    "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml",
    "name": "test-immersive-media",
    "vendor": "eu.5gtango.atos",
    "version": "0.1",
    "phases": [
      {
        "id": "setup",
        "steps": [
          {
            "action": "deploy",
            "description": "Deploying a NS",
            "name": "deployment"
          },
          {
            "action": "configure",
            "description": null,
            "name": "configuration",
            "probes": [
              {
                "description": "A service initial configuration container",
                "id": "initiator",
                "image": "ignaciodomin/media-initiator:dev",
                "name": "initiator",
                "parameters": [
                  {
                    "key": "CAMERA",
                    "value": "test"
                  },
                  {
                    "key": "CMS",
                    "value": "$(vnf-cms/endpoints/id:floating-ip/address)"
                  },
                  {
                    "key": "MA",
                    "value": "$(vnf-ma/endpoints/id:floating-ip/address)"
                  },
                  {
                    "key": "MSE",
                    "value": "$(vnf-mse/endpoints/id:floating-ip/address)"
                  }
                ]
              },
              {
                "id": "ffprobe",
                "name": "ffprobe",
                "image": "ignaciodomin/media-ffprobe:dev",
                "description": "Ffprobe",
                "parameters": [
                  {
                    "key": "STREAMING_ENGINE",
                    "value": "$(vnf-mse/endpoints/id:floating-ip/address)"
                  },
                  {
                    "key": "STREAM",
                    "value": "plane"
                  }
                ]
              },
              {
                "id": "parser",
                "name": "parser",
                "image": "ignaciodomin/media-parser:dev",
                "description": "Parser",
                "parameters": []
              },
              {
                "description": "Content Producer Emulator (CPE) To generate a RTMP flow",
                "id": "cpe",
                "image": "ignaciodomin/media-cpe:plane",
                "name": "cpe",
                "parameters": [
                  {
                    "key": "AGGREGATOR",
                    "value": "$(vnf-ma/endpoints/id:floating-ip/address)"
                  },
                  {
                    "key": "APP",
                    "value": "test"
                  },
                  {
                    "key": "STREAM",
                    "value": "test"
                  }
                ]
              },
              {
                "description": "Content Consumer Emulator (CCE) To play HLS flows from Streaming engine",
                "id": "cce",
                "image": "ignaciodomin/media-cce:dev",
                "name": "cce",
                "parameters": [
                  {
                    "key": "STREAMMING_ENGINE",
                    "value": "$(vnf-mse/endpoints/id:floating-ip/address)"
                  },
                  {
                    "key": "STREAM",
                    "value": "test"
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "id": "exercise",
        "steps": [
          {
            "name": "cpe",
            "description": "Starting the CPE that simulates the camera",
            "run": "cpe",
            "index": 1,
            "entrypoint": "/app/entrypoint.sh",
            "command": "/bin/sh",
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "ffprobe",
            "description": "Starting the CCE that simulates the consumer",
            "run": "ffprobe",
            "index": 2,
            "entrypoint": "/app/entrypoint.sh",
            "start_delay": 5,
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "cce",
            "description": "Starting the CCE that simulates the consumer",
            "run": "cce",
            "index": 3,
            "entrypoint": "/app/entrypoint.sh",
            "start_delay": 20,
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "parser",
            "description": "Starting the CCE that simulates the consumer",
            "run": "ffprobe",
            "index": 4,
            "entrypoint": "/app/entrypoint.sh",
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ],
            "dependencies": [
              "cpe",
              "ffprobe",
              "cce"
            ]
          }
        ]
      },
      {
        "id": "verification",
        "steps": [
          {
            "name": "cpe",
            "description": "Check cpe",
            "step": "cpe",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "cce",
            "description": "Check cce",
            "step": "cce",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "ffprobe",
            "description": "Check ffprobe",
            "step": "ffprobe",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "parser",
            "description": "Check obtained results",
            "step": "parser",
            "conditions": [
              {
                "name": "error_rate",
                "file": "detail.json",
                "type": "json",
                "find": "error_rate",
                "condition": "<",
                "value": "0.05",
                "verdict": "pass"
              }
            ]
          }
        ]
      }
    ],
    "service_platforms": [
      "SONATA"
    ],
    "test_category": [
      "benchmarking"
    ],
    "test_tags": [
      "rtmp-media-service"
    ]
  }
}
```
## EXECUTOR INPUT
curl -H 'content-Type: application/json' -X POST -d @../../input.json http://pre-int-vnv-bcn.5gtango.eu:6300/api/v1/test-executions

```json

{
  "callbacks": [
    {
      "name": "running",
      "path": "/api/v1/test-preparations/bc066267-cc01-4544-9e9f-78f65796c280/change/"
    },
    {
      "name": "finish",
      "path": "/api/v1/test-preparations/bc066267-cc01-4544-9e9f-78f65796c280/tests/12345/finish"
    },
    {
      "name": "cancel",
      "path": "/api/v1/test-preparations/bc066267-cc01-4544-9e9f-78f65796c280/tests/12345/cancel"
    }
  ],
  "test": {
    "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml",
    "vendor": "eu.5gtango.atos",
    "name": "test-immersive-media",
    "version": "0.1",
    "author": "Ignacio Dominguez, Felipe Vicens (ATOS)",
    "description": "\"Performance test for video analysis\"\n",
    "service_platforms": "sonata",
    "test_tags": "rtmp-media-service",
    "test_category": "benchmarking",
    "phases": [
      {
        "id": "setup",
        "steps": [
          {
            "name": "deployment",
            "description": "Deploying a NS",
            "action": "deploy"
          },
          {
            "name": "configuration",
            "description": null,
            "action": "configure",
            "probes": [
              {
                "id": "cpe",
                "name": "cpe",
                "image": "ignaciodomin/media-cpe:plane",
                "description": "Content Producer Emulator (CPE) To generate a RTMP flow",
                "parameters": [
                  {
                    "key": "AGGREGATOR",
                    "value": "172.31.13.192"
                  },
                  {
                    "key": "STREAM",
                    "value": "plane"
                  }
                ]
              },
              {
                "id": "ffprobe",
                "name": "ffprobe",
                "image": "ignaciodomin/media-ffprobe:dev",
                "description": "Ffprobe",
                "parameters": [
                  {
                    "key": "STREAMING_ENGINE",
                    "value": "172.31.13.191"
                  },
                  {
                    "key": "STREAM",
                    "value": "plane"
                  }
                ]
              },
              {
                "id": "cce",
                "name": "cce",
                "image": "ignaciodomin/media-cce:dev",
                "description": "Content Consumer Emulator (CCE) To play HLS flows from Streaming engine",
                "parameters": [
                  {
                    "key": "STREAMING_ENGINE",
                    "value": "172.31.13.191"
                  },
                  {
                    "key": "STREAM",
                    "value": "plane"
                  }
                ]
              },
              {
                "id": "parser",
                "name": "parser",
                "image": "ignaciodomin/media-parser:dev",
                "description": "Parser",
                "parameters": [
                ]
              }
            ]
          }
        ]
      },
      {
        "id": "exercise",
        "steps": [
          {
            "name": "cpe",
            "description": "Starting the CPE that simulates the camera",
            "run": "cpe",
            "index": 1,
            "entrypoint": "/app/entrypoint.sh",
            "command": "/bin/sh",
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "ffprobe",
            "description": "Starting the CCE that simulates the consumer",
            "run": "ffprobe",
            "index": 2,
            "entrypoint":"/app/entrypoint.sh",
            "start_delay": 5,
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "cce",
            "description": "Starting the CCE that simulates the consumer",
            "run": "cce",
            "index": 3,
            "entrypoint":"/app/entrypoint.sh",
            "start_delay": 20,
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ]
          },
          {
            "name": "parser",
            "description": "Starting the CCE that simulates the consumer",
            "run": "ffprobe",
            "index": 4,
            "entrypoint":"/app/entrypoint.sh",
            "instances": 1,
            "output": [
              {
                "results": "logs.txt"
              }
            ],
            "dependencies": [
              "cpe",
              "ffprobe",
              "cce"
            ]
          }
        ]
      },
      {
        "id": "verification",
        "steps": [
          {
            "name": "cpe",
            "description": "Check cpe",
            "step": "cpe",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "cce",
            "description": "Check cce",
            "step": "cce",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "ffprobe",
            "description": "Check ffprobe",
            "step": "ffprobe",
            "conditions": [
              {
                "name": "status",
                "file": "status.txt",
                "find": "ERROR",
                "condition": "not present",
                "verdict": "pass"
              }
            ]
          },
          {
            "name": "parser",
            "description": "Check obtained results",
            "step": "parser",
            "conditions": [
              {
                "name": "error_rate",
                "file": "detail.json",
                "type": "json",
                "find": "error_rate",
                "condition": "<",
                "value": "0.05",
                "verdict": "pass"
              }
            ]
          }
        ]
      }
    ]
  }
}
```
