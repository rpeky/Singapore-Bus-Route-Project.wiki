# Documentation

I will try to explain how the functions work

Functions:
* JsonProcessingFunctions

Classes:
* BusStopClass
* TravellerClass

## JsonProcessingFunctions

### headers
As per API documentation instructions

To insert your own Account Key

```python
headers = {'AccountKey' : '',
           'accept' : 'application/json'  
          }
```

### generate_BusArrivalData_returnsBusServiceID(BusStopCode):

```python
def generate_BusArrivalData_returnsBusServiceID(BusStopCode):
    #make sure the int BusStopCode becomes a string
    target = urlparse('http://datamall2.mytransport.sg/ltaodataservice/BusArrivalv2?BusStopCode='+str(BusStopCode))
    target.geturl()
    method = 'GET'
    body = ''

    h = http.Http()

    response, content = h.request(
        target.geturl(),
        method,
        body,
        headers
        )

    jsonObj = json.loads(content)
    #create file to read in future
    with open(str(BusStopCode)+"_BusArrivalRequest_BusStop_data.json","w") as outfile:
        json.dump(jsonObj, outfile, sort_keys=True, indent=4, ensure_ascii=False)
```
Calls on API as per the documentation, returns information about 'Services' containing when the next bus arrives, bus service available at the stop and operator of that service.

(for example Bus Stop 85019)

```json
{
    "BusStopCode": "85019",
    "Services": [
        {
            "NextBus": {
                "DestinationCode": "17009",
                "EstimatedArrival": "2023-07-22T23:48:27+08:00",
                "Feature": "WAB",
                "Latitude": "1.3265186666666666",
                "Load": "SEA",
                "Longitude": "103.94391566666667",
                "OriginCode": "84009",
                "Type": "SD",
                "VisitNumber": "1"
            },
            "NextBus2": {
                "DestinationCode": "17009",
                "EstimatedArrival": "2023-07-23T00:02:53+08:00",
                "Feature": "WAB",
                "Latitude": "0.0",
                "Load": "SEA",
                "Longitude": "0.0",
                "OriginCode": "84009",
                "Type": "DD",
                "VisitNumber": "1"
            },
            "NextBus3": {
                "DestinationCode": "",
                "EstimatedArrival": "",
                "Feature": "",
                "Latitude": "",
                "Load": "",
                "Longitude": "",
                "OriginCode": "",
                "Type": "",
                "VisitNumber": ""
            },
            "Operator": "SBST",
            "ServiceNo": "14"
        },
        {
            "NextBus": {
                "DestinationCode": "94009",
                "EstimatedArrival": "2023-07-22T23:53:24+08:00",
                "Feature": "WAB",
                "Latitude": "1.3314316666666666",
                "Load": "SEA",
                "Longitude": "103.93434416666666",
                "OriginCode": "55009",
                "Type": "SD",
                "VisitNumber": "1"
            },
            "NextBus2": {
                "DestinationCode": "94009",
                "EstimatedArrival": "2023-07-23T00:11:26+08:00",
                "Feature": "WAB",
                "Latitude": "1.3526123333333333",
                "Load": "SEA",
                "Longitude": "103.88916516666667",
                "OriginCode": "55009",
                "Type": "SD",
                "VisitNumber": "1"
            },
            "NextBus3": {
                "DestinationCode": "",
                "EstimatedArrival": "",
                "Feature": "",
                "Latitude": "",
                "Load": "",
                "Longitude": "",
                "OriginCode": "",
                "Type": "",
                "VisitNumber": ""
            },
            "Operator": "SBST",
            "ServiceNo": "45"
        }
    ],
    "odata.metadata": "http://datamall2.mytransport.sg/ltaodataservice/$metadata#BusArrivalv2/@Element"
}
```
***
### generate_BusServicesData_returnsUnsure(skips):

WIP


## BusStopClass

### class Bus_Stop():
I made this class to create the bus stop object used throughout the project, will act as the bus stop

## TravellerClass

### class Traveller():
I made this class to create the bus stop object used throughout the project, will act as the bus stop