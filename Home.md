# Introduction
## Overview
The API provides access to an application performance management system. This RESTful API enables users to retrieve application performance insights, manage application data, and integrate with external monitoring tools. This API allows you to retrieve, create, update, and delete resources.
## Base URL
```
https://api.example.com/v1
```
## Authentication
This API uses Bearer Token Authentication. All requests must be authenticated using an API key. Send the API key in the header:
```
Authorization: Bearer YOUR_API_KEY
```
## Endpoints
### 1. Get Application Performance Metrics
**Endpoint:** <br>
```
Host: api.example.com
```
**Description:**<br>
Retrieves real-time performance metrics for a specified application. <br>
**Request Headers:**
| Key | Value Type | Description |
| -- | -- | -- |
| Authorization | String | API key for authentication |

**Request Parameters:**
| Parameter | Type | Required | Description |
| -- | -- | -- | -- |
| app_id | String | Yes | Unique identifier of the application |

**Response:**
```
{
  "app_id": "12345",
  "cpu_usage": "65%",
  "memory_usage": "2.5GB",
  "response_time": "120ms",
  "status": "Healthy"
}
```



| Status Code | Description            |
|-------------|------------------------|
| 200         | Success                |
| 201         | Created                |
| 400         | Bad Request            |
| 401         | Unauthorized           |
| 404         | Nor Found              |
| 500         | Internal Server Error  |