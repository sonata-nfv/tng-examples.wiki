# VnV media pilot test streaming performance
This is a performance test for immersive media pilot.

## Scenario
The testing scenario consists on measure the latency between the different components of the Network Service and the total latency, between the video generation and the end-user player. The original Network Service is a simpler one, without the Content Management System and only one instance of the Media Aggregator and one instance of the Media Streaming Engine.

We have four different types of probes to perform and analyse the test results:
* Content Producer Emulator (CPE): this probe sends a video through RTMP to the Media Aggregator. This component emulates the behaviour of a real camera. 
* Content Consumer Emulator (CCE): this probe request the video from the Media Streaming Engine as the real end-user's players do. 
* FFPROBE: this probe is introduced in diferent points of the flow to extract the timestamp of the video. This timestamps are written to a file inside a common volume.
* Parser: after finish the test, this probe will parse and extract some conclusions about the total delay and also about the delay between the different components. This can help to discover bottle-necks in the service.  


## Test flow
1. 
1. Execution of the test: The video traffic is in all the links and the FFPROBE instances are saving the timestamps of each key-frame in the common volume. 
1. Result of the test: The average latency is calculated on the Parser probe and is compared with the threshold value which is configured in the test descriptor. 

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
              - CAMERA: test
              - CMS: cms-vnfd.api.serviceendpoint
          - id: cpe
            name: cpe
            image: sonatanfv/tng-media-pilot-cpe
            description: "Content Producer Emulator (CPE) To generate a RTMP flow"
            parameters:
              - AGGREGATOR: ma-vnfd.rtmp.serviceendpoint
              - APP: test
              - STREAM: test
          - id: cce
            name: cce
            image: sonatanfv/tng-media-pilot-cce
            description: "Content Consumer Emulator (CCE) To play HLS flows from Streaming engine"
            parameters:
              - STREAMMING_ENGINE: mse-vnfd.hls.serviceendpoint
              - STREAM: test      
  - id: excercise
    steps:
      - name: configure_service
        description: Configuration of the service previuos start tests
        run: initiator
        index: 0
        start_delay: 0
        instances: 1
        output:
          - results: logs.txt
            verdict: status.txt
      - name: run_camera
        description: Starting the CPE that simulates the camera
        run: cpe
        index: 1
        start_delay: 5
        instances: 1
        output:
          - results: logs.txt
            graphs: detail.json        
        dependency:
          - initiator
      - name: run_players
        description: Starting the CCE that simulates the consumer
        run: cce
        index: 2
        start_delay: 15
        instances: 10
        output:
          - results: logs.txt
            graphs: detail.json
        dependency:
          - cpe
  - id: verification
    steps:
      - name: configuration
        description: Check service was configured
        step: configure_service
        condition:
          - parser:
              file: status.txt
              find: "OK"
              value: present
              verdict: pass
      - name: user_experience
        description: Check bandwithd received
        step: run_players
        condition:
          - parser:
              file: detail.json
              type: json
              find: 'error_rate'
              value: "< 0.05"
              verdict: pass
```


## Components involved