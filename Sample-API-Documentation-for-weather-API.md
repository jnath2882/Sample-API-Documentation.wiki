# Introduction
## Overview
Welcome to the API documentation for Example weather API. This API allows developers to access weather data for any location in the world. Below you will find detailed information about the API endpoints, request parameters, and response formats.
## Base URLs
```
https://api.exampleweatherapi.com/v1
```
## Authentication
All requests must be authenticated using an API key. Send the API key in the header:
```
Authorization: Bearer YOUR_API_KEY
```
## Endpoints
### 1. Get Current Weather
Retrieve the current weather for a specific location.


**Endpoints:** 
```
GET /weather/current
```


**Query Parameters:**
- `location` (required): The name of the city or the geographic coordinates (latitude, longitude).
- `units` (optional): The unit system to use. Possible values are `metric` (default) and `imperial`.

**Example Request:**
```
GET /weather/current?location=London&units=metric
```


**Response:**
```json
{
  "location": "London",
  "temperature": 15,
  "humidity": 80,
  "pressure": 1012,
  "description": "Light rain",
  "wind_speed": 5.5,
  "units": "metric"
}
```

### 2. Get Weather Forecast
Retrieve the weather forecast for the next 7 days for a specific location.


**Endpoint:**
```
GET /weather/forecast
```


**Query Parameters:**

* `location` (required): The name of the city or the geographic coordinates (latitude, longitude).
* `units` (optional): The unit system to use. Possible values are `metric` (default) and `imperial`.


**Example Request:**
```
GET /weather/forecast?location=New York&units=imperial
```


**Response:**

```JSON
{
  "location": "New York",
  "units": "imperial",
  "forecast": [
    {
      "date": "2025-02-09",
      "temperature": {
        "min": 32,
        "max": 45
      },
      "humidity": 70,
      "description": "Partly cloudy"
    },
    {
      "date": "2025-02-10",
      "temperature": {
        "min": 30,
        "max": 42
      },
      "humidity": 65,
      "description": "Sunny"
    },
     {
      "date": "...",
      "temperature": {
        "min": "...",
        "max": "..."
      },
      "humidity": "...",
      "description": "..."
    }
  ]
}
```


### 3. Get Historical Weather Data
Retrieve historical weather data for a specific location and date range.


**Endpoint:**


```
GET /weather/historical
```


**Query Parameters:**


* `location` (required): The name of the city or the geographic coordinates (latitude,longitude).
* `start_date` (required): The start date of the historical data in `YYYY-MM-DD` format.
* `end_date` (required): The end date of the historical data in `YYYY-MM-DD` format.
* `units` (optional): The unit system to use. Possible values are `metric` (default) and `imperial`.


**Example Request:**


```
GET /weather/historical?location=Tokyo&start_date=2025-01-01&end_date=2025-01-07&units=metric
```


**Response:**


```JSON
{
  "location": "Tokyo",
  "units": "metric",
  "historical_data": [
    {
      "date": "2025-01-01",
      "temperature": {
        "min": 5,
        "max": 10
      },
      "humidity": 60,
      "description": "Clear sky"
    },
    {
      "date": "2025-01-02",
      "temperature": {
        "min": 6,
        "max": 11
      },
      "humidity": 62,
      "description": "Cloudy"
    },
     {
      "date": "...",
      "temperature": {
        "min": "...",
        "max": "..."
      },
      "humidity": "...",
      "description": "..."
    }
  ]
}
```


## Error Codes
The ExampleWeatherAPI uses standard HTTP status codes to indicate the success or failure of API requests. Below are some common error codes you may encounter:


* `400 Bad Request:` The request was invalid or cannot be otherwise served.
* `401 Unauthorized:` Authentication failed or API key is missing.
* `403 Forbidden:` The request is understood, but it has been refused or access is not allowed.
* `404 Not Found:` The requested resource could not be found.
* `500 Internal Server Error:` An error occurred on the server.
## Support
If you have any questions or need further assistance, please contact our support team at [support@exampleweatherapi.com](mailto:support@exampleweatherapi.com).