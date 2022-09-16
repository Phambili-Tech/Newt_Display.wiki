# Overview #

## Summary ##
The NEWT API framework is built between three main components

![NEWT API Framework](Cloud.jpg)

- The NEWT device - which serves as a "dumb terminal" for API information
- The NEWT Cloud - a nodeJS suite of microservices that serve as a preprocessing server
- The MQTT Broker - which routes requests between the NEWT Device and the NEWT cloud

## NEWT Device ##
The NEWT device performs two interaction actions to obtain information:

> ### Initial Configuration ###
> NEWT, on initial boot up, makes a POST request to the NEWT cloud ("https://newt.darianmakes.com/Newt-Functions"). NEWT sends the DEVICE_ID and
recieves the following information:
> - NEWT device Latitude and Longitude (derived from the new public IP address and saved in the NEWT cloud)
> - Default units of measure (imperial or metric)
> - Latest available software version for download
> - Rouing information for the MQTT service

> ### MQTT Subscriptions ###
> After initialization, NEWT connects to the MQTT broker to request and receive API updates.
Detail on each update is in each subsequent section. Requests are made to the "newt_requests" topic.
Relevant API information is received on the <device_id>/<API_name> topic (e.g. "newt_12345qwerty/weather") 

## MQTT Broker ##
NEWT API framerwork currently used Shifter.io to route MQTT traffic between the NEWT device and the NEWT cloud.

## NEWT Cloud ##
The NEWT cloud is a set of nodeJS microservices that and build in the AWS Cloud (using AWS Lambda for compute and AWS S3 for device details storage).
API requests are sent from the MQTT broker to the NEWT Cloud via webhooks. The request is processed and returned to the requesting devicevida MQTT topics.

