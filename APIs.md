# Summary #
The NEWT API framework is built between three main components

![NEWT API Framework](Cloud.jpg)

- The NEWT device - which serves as a "dumb terminal" for API information
- The NEWT Cloud - a nodeJS suite of microservices that serve as a preprocessing server
- The MQTT Broker - which routes requests between the NEWT Device and the NEWT cloud

## NEWT Device ##
The NEWT device performs two interaction actions to obtain information:

> ### Initial Configuration ###
> NEWT, on initial boot up, makes a POST request to the NEWT cloud ("https://newt.darianmakes.com/Newt-Functions"). NEWT sends the DEVICE_ID and
receives the following information:
> - NEWT device Latitude and Longitude (derived from the new public IP address and saved in the NEWT cloud)
> - Default units of measure (imperial or metric)
> - Latest available software version for download
> - Routing information for the MQTT service

> ### MQTT Subscriptions ###
> After initialization, NEWT connects to the MQTT broker to request and receive API updates.
Detail on each update is in each subsequent section. Requests are made to the "newt_requests" topic.
Relevant API information is received on the <device_id>/<API_name> topic (e.g. "newt_12345qwerty/weather") 

## MQTT Broker ##
NEWT API framework currently used Shifter.io to route MQTT traffic between the NEWT device and the NEWT cloud.

## NEWT Cloud ##
The NEWT cloud is a set of nodeJS microservices that and build in the AWS Cloud (using AWS Lambda for compute and AWS S3 for device details storage).
API requests are sent from the MQTT broker to the NEWT Cloud via webhooks. The request is processed and returned to the requesting device via MQTT topics.

# API List #
## Weather ##

### Description: ###

Newt obtains weather via Apple Weather API.
https://developer.apple.com/documentation/weatherkitrestapi

### Information Sent: ###

  ```json
	{
    "deviceID": "newtQWERTY1234",
    "userID": "N/A",
    "request": "allForecasts",
    "majorV": 1,
    "majorV": 1,
    "majorV": 0
	}
  ```
### JSON received: ###

#### Current Weather ####
```json
{
    "i": "C", //Icon Character
    "t": [ //Current Temperature
        25, //C
        76  //F
    ],
    "fl": [ //Feels Like Temperature
        25, //C
        77  //F
    ],
    "w": [ //Wind Speed
        8, //KPH
        5  //MPH
    ],
    "wg": [ Wind Gusts
        17, //MPH
        11  //KPH
    ],
    "ap": [ //Air Pressure
        1016, //hPA
        "30.01" //inHg
    ],
    "apt": "rising", //air pressure trend
    "v": [ //visibility
        32652, //km
        20289  //miles
    ],
    "wd": 117, //wind direction - degrees
    "c": 0, //cloud cover
    "uv": 0, //UV Index
    "h": 56  //humidity percentage
}
```

#### Daily Weather - 5 days ####  
```json
[{
        "dno": 4, //day of the week 0 = Sunday; 7 = Saturday
        "day": "THU", //Day of the Week
        "tmax": [ //Max Daily Temp
            31, //C
            88  //F
        ],
        "tmin": [ //Max Daily Temp
            17, //C
            63  //F
        ],
        "p": 0, //Chance of Precenpitation - %
        "i": "f", //Weather icon
        "uv": 9,  //UV Index
        "sr": [ //Sunrise Information
            "07:10", //24 Hour
            "7:10",  //12 Hour
            "AM"     //AM or PM
        ],
        "ss": [ //Sunset Information
            "19:33", //24 Hour
            "7:33",  //12 Hour
            "PM"     //AM or PM
        ],
        "mp": "waningGibbous" //Moon Phase
    },
    {
        "dno": 5,
        "day": "FRI",
        "tmax": [
            33,
            91
        ],
        "tmin": [
            19,
            67
        ],
        "p": 0,
        "i": "f",
        "uv": 8,
        "sr": [
            "07:11",
            "7:11",
            "AM"
        ],
        "ss": [
            "19:31",
            "7:31",
            "PM"
        ],
        "mp": "thirdQuarter"
    }
	]
```

#### Hourly Weather - 11 hours ####  
```json
[{
        "h": "9", //Time - 12 hour
        "am": "PM", //AM or PM
        "htf": "21", //Time - 24 hour
        "t": [ //Temperature
            25, //C
            78  //F
        ],
        "p": 0, //Chance of Precenpitation - %
        "i": "C", //icon
        "uv": 0   //UV Index
    },
    {
        "h": "10",
        "am": "PM",
        "htf": "22",
        "t": [
            24,
            76
        ],
        "p": 0,
        "i": "C",
        "uv": 0
    }
]
```

