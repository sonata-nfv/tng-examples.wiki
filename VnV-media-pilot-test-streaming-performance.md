# VnV media pilot test streaming performance
This is a performance test for immersive media pilot.

## Scenario
The testing scenario consists on measure the latency between the different components of the Network Service and the total latency, between the video generation and the end-user player. The Network Service is composed by three VNF:
* 1 CMS
* 1 MA
* 1 MSE

We have four different types of probes to perform and analyse the test results:
* Content Producer Emulator (CPE): this probe sends a video through RTMP to the Media Aggregator. This component emulates the behaviour of a real camera. 
* Content Consumer Emulator (CCE): this probe request the video from the Media Streaming Engine as the real end-user's players do. 
* FFPROBE: this probe is introduced in diferent points of the flow to extract the timestamp of the video. This timestamps are written to a file inside a common volume.
* Parser: after finish the test, this probe will parse and extract some conclusions about the total delay and also about the delay between the different components. This can help to discover bottle-necks in the service.  

![](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-examples/images/mediatest.png)

## Test flow
1. Deployment of the NS: The Network Service is deployed.
1. Configuration of the NS: i) Register a camera through the CMS API (This will create an endpoint for the emulated camera or CPE in the Media Aggregator to start the streaming). ii) Request the video list (To know the name of the camera) and select one (to get the final URL of the video).  
1. Execution of the test: i) Start the CPE with url of the camera registered. ii) Wait a few seconds to give time to the MSE to generate the minimum video segments (10s). iii) Start the CCE with the final URL of the video. iv) The video traffic will be in all the links as is shown in the figure bellow. The FFPROBE instances will store somewhere the timestamps of each key-frame in a common place. v) Start the Parser probe when test finish or after a time defined in the descriptor to return the maximum, minimum and average video delay. 
1. Result of the test: The maximum, minimun and average delay will be calculated on the Parser probe and will return these values between each component of the service. 

## Test descriptor
Test descriptor definition:

```yaml
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/test-descriptor/testdescriptor-schema.yml"
vendor: "eu.5gtango.atos"
name: "test-immersive-media"
version: "0.1"
author: "Ignacio Dominguez, Felipe Vicens (ATOS)"
description: >
  "Performance test for video analysis"
service_platforms: sonata
test_tags: rtmp-media-service
test_category: benchmarking
phases:
  - id: setup
    steps:
      - name: deployment
        description: Deploying a NS
        action: deploy
        # instantiation_parameters:
        #  - ingress: x.x.x.x
        #  - egress: x.x.x.x
      - name: configuration
        description:
        action: configure
        probes:
          - id: initiator
            name: initiator
            image: sonatanfv/tng-media-pilot-initiator
            description: "A service initial configuration container"
            parameters:
              - key: CAMERA
                value: test
              - key: CMS
                value: cms-vnfd.api.serviceendpoint
          - id: cpe
            name: cpe
            image: sonatanfv/tng-media-pilot-cpe
            description: "Content Producer Emulator (CPE) To generate a RTMP flow"
            parameters:
              - key: AGGREGATOR
                value: ma-vnfd.rtmp.serviceendpoint
              - key: APP
                value: test
              - key: STREAM
                value: test
          - id: cce
            name: cce
            image: sonatanfv/tng-media-pilot-cce
            description: "Content Consumer Emulator (CCE) To play HLS flows from Streaming engine"
            parameters:
              - key: STREAMMING_ENGINE
                value: mse-vnfd.hls.serviceendpoint
              - key: STREAM
                value: test      
  - id: excercise
    steps:
      - name: configure_service
        description: Configuration of the service previuos start tests
        run: initiator
        index: 0 ----> NOT REQUIRED !!!
        start_delay: 0
        instances: 1
        output:
          - results: logs.txt
            verdict: status.txt
      - name: run_camera
        description: Starting the CPE that simulates the camera
        run: cpe
        index: 1 ----> NOT REQUIRED !!!
        entrypoint: /app/entrypoint.sh ----> NEW!!!! Mandatory if start_delay <> 0 or dependencies
        start_delay: 5
        instances: 1
        output:
          - results: logs.txt
            graphs: detail.json        
        dependencies:
          - initiator
      - name: run_players
        description: Starting the CCE that simulates the consumer
        run: cce
        index: 2 ----> NOT REQUIRED !!!
        entrypoint: /app/entrypoint.sh ----> NEW!!!! Mandatory if start_delay <> 0 or dependencies. It is the probe image entrypoint
        command: "/bin/sh" ----> OPTIONAL - Present if you need to add parameters to entrypoint (like CMD in Dockerfile)
        start_delay: 15
        instances: 10
        output:
          - results: logs.txt
            graphs: detail.json
        dependencies:
          - cpe
  - id: verification
    steps:
      - name: configuration
        description: Check service was configured
        step: configure_service
        conditions: ----> list of conditions instead of a condition with a list of parsers
          - name: status --> included name because more than one condition can be requested
            file: status.txt
            find: "OK"
            condition: present -> condition like field name instead of "value" 
            verdict: pass
      - name: user_experience
        description: Check bandwithd received
        step: run_players
        conditions:
          - name: error_rate
            file: detail.json
            type: json
            find: 'error_rate'
            condition: "<"
            value: "0.05"  ---> condition + value instead of a unique value "< 0.05"
            verdict: pass
```


## Components involved