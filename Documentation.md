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
Calls on API as per the documentation, returns information from 'Bus Arrival' containing when the next bus arrives, bus service available at the stop and operator of that service.
There are a total of 5082 Bus Stops, so there should be 5082 individual Bus Arrival outputs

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

```python
def generate_BusServicesData_returnsUnsure(skips):
    skippos = str(skips*500)
    if skippos == 0:
        target = urlparse('http://datamall2.mytransport.sg/ltaodataservice/BusServices')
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
        filename = "0_BusServicesRequest_data.json"
        cwd = os.getcwd()
        newdir = os.path.join(cwd, 'BusServicesRequest_data')
        full_path = os.path.join(newdir, filename)
        with open(full_path, "w") as outfile:
            json.dump(jsonObj, outfile, sort_keys=True, indent=4, ensure_ascii=False)

    else:
        target = urlparse('http://datamall2.mytransport.sg/ltaodataservice/BusServices?$skip='+skippos)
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
        filename = str(skips)+"_BusServicesRequest_data.json"
        cwd = os.getcwd()
        newdir = os.path.join(cwd, 'BusServicesRequest_data')
        full_path = os.path.join(newdir, filename)
        with open(full_path, "w") as outfile:
            json.dump(jsonObj, outfile, sort_keys=True, indent=4, ensure_ascii=False)
```
Calls on API as per the documentation, returns information about 'Bus Services' containing when the Origin and Destination codes (Interchange Bus Stop Code), Direction, Loop Description for each bus (each bus should have 2 different entries because it can start from either interchange)

Should generate 2 files

(Truncated Example)
```json
{
    "odata.metadata": "http://datamall2.mytransport.sg/ltaodataservice/$metadata#BusServices",
    "value": [
        {
            "AM_Offpeak_Freq": "8-12",
            "AM_Peak_Freq": "5-08",
            "Category": "TRUNK",
            "DestinationCode": "97009",
            "Direction": 1,
            "LoopDesc": "",
            "Operator": "GAS",
            "OriginCode": "65009",
            "PM_Offpeak_Freq": "09-14",
            "PM_Peak_Freq": "8-10",
            "ServiceNo": "118"
        },
        {
            "AM_Offpeak_Freq": "8-11",
            "AM_Peak_Freq": "10-10",
            "Category": "TRUNK",
            "DestinationCode": "65009",
            "Direction": 2,
            "LoopDesc": "",
            "Operator": "GAS",
            "OriginCode": "97009",
            "PM_Offpeak_Freq": "9-12",
            "PM_Peak_Freq": "4-08",
            "ServiceNo": "118"
        },
        {
            "AM_Offpeak_Freq": "-",
            "AM_Peak_Freq": "14-16",
            "Category": "TRUNK",
            "DestinationCode": "96119",
            "Direction": 1,
            "LoopDesc": "",
            "Operator": "GAS",
            "OriginCode": "65199",
            "PM_Offpeak_Freq": "-",
            "PM_Peak_Freq": "-",
            "ServiceNo": "118A"
        },
        {
            "AM_Offpeak_Freq": "-",
            "AM_Peak_Freq": "-",
            "Category": "TRUNK",
            "DestinationCode": "65191",
            "Direction": 1,
            "LoopDesc": "",
            "Operator": "GAS",
            "OriginCode": "96111",
            "PM_Offpeak_Freq": "-",
            "PM_Peak_Freq": "24-57",
            "ServiceNo": "118B"
        }
    ]
}
```
***
### generate_BusRoutesData_returnsUnsure(skips):

```python
def generate_BusRoutesData_returnsUnsure(skips):
    skippos = str(skips*500)
    if skippos == 0:
        target = urlparse('http://datamall2.mytransport.sg/ltaodataservice/BusRoutes')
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
        filename = "0_BusRoutesRequest_data.json"
        cwd = os.getcwd()
        newdir = os.path.join(cwd, 'BusRoutesRequest_data')
        full_path = os.path.join(newdir, filename)
        with open(full_path, "w") as outfile:
            json.dump(jsonObj, outfile, sort_keys=True, indent=4, ensure_ascii=False)

    else:
        target = urlparse('http://datamall2.mytransport.sg/ltaodataservice/BusRoutes?$skip='+skippos)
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
        filename = str(skips)+"_BusRoutesRequest_data.json"
        cwd = os.getcwd()
        newdir = os.path.join(cwd, 'BusRoutesRequest_data')
        full_path = os.path.join(newdir, filename)
        with open(full_path, "w") as outfile:
            json.dump(jsonObj, outfile, sort_keys=True, indent=4, ensure_ascii=False)
```
WIP
(Truncated Example)

```json
{
    "odata.metadata": "http://datamall2.mytransport.sg/ltaodataservice/$metadataBusRoutes",
    "value": [
        {
            "BusStopCode": "75009",
            "Direction": 1,
            "Distance": 0,
            "Operator": "SBST",
            "SAT_FirstBus": "0500",
            "SAT_LastBus": "2300",
            "SUN_FirstBus": "0500",
            "SUN_LastBus": "2300",
            "ServiceNo": "10",
            "StopSequence": 1,
            "WD_FirstBus": "0500",
            "WD_LastBus": "2300"
        },
        {
            "BusStopCode": "76059",
            "Direction": 1,
            "Distance": 0.6,
            "Operator": "SBST",
            "SAT_FirstBus": "0502",
            "SAT_LastBus": "2302",
            "SUN_FirstBus": "0502",
            "SUN_LastBus": "2302",
            "ServiceNo": "10",
            "StopSequence": 2,
            "WD_FirstBus": "0502",
            "WD_LastBus": "2302"
        },
        {
            "BusStopCode": "76069",
            "Direction": 1,
            "Distance": 1.1,
            "Operator": "SBST",
            "SAT_FirstBus": "0504",
            "SAT_LastBus": "2304",
            "SUN_FirstBus": "0503",
            "SUN_LastBus": "2304",
            "ServiceNo": "10",
            "StopSequence": 3,
            "WD_FirstBus": "0504",
            "WD_LastBus": "2304"
        }
    ]
}
```
***

WIP


## BusStopClass

### class Bus_Stop():
I made this class to create the bus stop object used throughout the project, will act as the bus stop

## TravellerClass

### class Traveller():
I made this class to create the bus stop object used throughout the project, will act as the bus stop