# Air Quality #

### Description: ###

Newt obtains air quality via the World Air Quality Index Project
https://aqicn.org/contact/

### Information Sent: ###

  ```json
	{
    "deviceID": "newtQWERTY1234",
    "userID": "N/A",
    "request": "airQuality",
    "majorV": 1,
    "majorV": 1,
    "majorV": 0
	}
  ```
### JSON received: ###

Note: 5 days received
```json
{
    "current": {
        "aqi": 36, //Air Quality Index
        "icon": "G", //AQ Icon
        "desc": "Good" //AQ Description
    },
    "attributions": [ //List of Providers
        "Texas Commission on En...",
        "Air Now - US EPA",
        "World Air Quality Inde..."
    ],
    "forecast": [{ //Daily Forecast
            "avg": 45, //Average AQ Index
            "max": 61, //High AQ Index
            "min": 36, ///Low AQ Index
            "icon": "G", //Icon
            "d": "THU"  //Day
        },
        {
            "avg": 39,
            "max": 59,
            "min": 25,
            "icon": "G",
            "d": "FRI"
        }
    ]
}
```
