# Endpoints

## Authentication and roles
Authentication is managed with a custom header, which will be supplied by the api gateway

Headers:
* X-Auth-Permissions: String (each permission separated by ,)

## GET /
* Permission: read 
* Response Body:
```
{ 
 areas: [
  {
   id: String
   silos: [String] 
  }
 ]
}
```

## GET /area/:id
* Permission: read 
* Response Body:
```
{ 
 silos: [String] 
}
```

## GET /area/:id/silo/:id/tresholds
* Permission: read 
* Response Body:
```
[
 { 
  type: String (temperature, humidity, pressure, capacity)
  maximum: Double
  minimum: Double
 }
]
```

## GET /area/:id/silo/:id/parameters
* Permission: read 
* Response Body:
```
[
 { 
  type: String (temperature, humidity, pressure, capacity)
  value: Double
 }
]
```

## GET /area/:id/silo/:id/history
* Permission: read 
* Response Body:
```
[
 { 
  date: ISODate
  average_temperature: Double
  average_humidity: Double
  average_pressure: Double
 }
]
```

## POST /area/:id/silo/:id/parameters
* Permission: create 
* Request Body:
```
{ 
 type: String (temperature, humidity, pressure, capacity)
 value: Double
 active: Boolean (if type == capacity)
}
```

## PUT /area/:id/silo/:id/thresholds
* Permission: update
* Request Body:
```
[
 { 
  type: String (temperature, humidity, pressure, capacity)
  maximum: Double
  minimum: Double
 }
]
```