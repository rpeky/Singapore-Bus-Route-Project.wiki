# Welcome to the Singapore-Bus-Route-Project wiki!

## Scope

### Background of Project
This hobby project is really just a big shower thought (I had while I was on the toilet without my phone) that went too far a few years ago, but was a good opportunity to both de-rust the brain and learn whichever programming language looked fun (I'm quite the noob at programming; master google, sensei documentation and mr stackoverflow are my good friends).

There is not really a specific reason why anyone would try to find a way to visit every Bus Stop in Singapore, especially since that there are 5082 stops (according to the official API, and ignoring repeated visits which increases stop count). Consider this:

Since the earliest bus starts at 0530 at the interchange and last bus returns around 0000, that gives 18.5h of available bus riding time in a day (about 77% of the day) 

With an unknown average travel and wait time between bus stops; taking the very optimistic and unrealistic 1 min as a lower bound, minimum time to travel would still take 5082 minutes (or 3 days 12 hours 42 minutes) / 77% = 6600m (4 days 14 hours). 

Actual average time to travel to every bus stop would be a multiple of 6600 minutes since we calculated the average time between stops as 1 minute...



## Approach

### Method
*Warning* May not be the most efficient way of working this out

Every bus stop has a set of unique properties:
- Unique 5 digit Bus Stop Code
- Direction of stop (1 or 2 depending on the interchange)
- Distance from home interchange
- Stop sequence from interchange (interchange is always stop 1 or the last stop in the route)
- Bus services (e.g. bus 2, bus 12e, bus 14a)
- Description of stop (e.g. Tampines Interchange, Bedok Stn Exit A, Blk 81)

Which can be scraped off the different API requests to the LTA transport API using some spaghetti functions

We can then create a traveler (ourselves) that takes the bus and makes decisions based on which stops have not been visited yet!

This Traveler will also have a set of properties which we can output to follow along IRL

Traveler properties:
- Total distance travelled
- Total stops visited
- Current bus onboard
- List of stops visited
- List of actions/decisions
- List of all the stops to check if he has finished his journey and go home 
- Bool of whether traveler is still on the bus

Followed by a bunch of functions to make decisions and update data, which I am still working on

Then some calculations here and there which I am also still working on

### Limitations
I will be limiting all means of travel to taking the bus. 
This means there is no crossing the road to take a bus stop opposite the road (its not a language or API limitation, my brain is just too small to plot and calculate the whole island using the roads and crosswalks)



## Resources
### Land Transport DataMall API: https://datamall.lta.gov.sg/content/datamall/en.html
For providing the API, without which I would have to survey every stop in SG
![image](https://github.com/rpeky/Singapore-Bus-Route-Project/assets/35019166/e024b146-06ee-4810-8291-c9d8774ac5e9)

### BusRouter SG: https://busrouter.sg/?lng=en
For giving a visualization of what the routes look like from the API json data
![download](https://github.com/rpeky/Singapore-Bus-Route-Project/assets/35019166/b295e48f-7771-470c-912d-df9ac2d46fe7)

### LandTransportGuru

Bus prefix and suffix meanings: https://landtransportguru.net/bus-service-prefixes-and-suffixes/

![image](https://github.com/rpeky/Singapore-Bus-Route-Project/assets/35019166/406b3057-237c-4e8f-950e-4848209eb3db)

Bus Stop encyclopedia: https://landtransportguru.net/bus-stops/

![image](https://github.com/rpeky/Singapore-Bus-Route-Project/assets/35019166/a7fd2717-2802-4229-a26b-7ee9c53302a7)


LandTransportGuru really is a fun resource to read from, very informative of all things public transport!
Just a nice resource to 
