API Description

Concepts:

You need to understands the basic concept of OpenSensorCloud, based on three important items:
* Device : represent a physical device wheere your sensor reside
* Feed: represent datas from a sensor, feeds are connected to a device, a represents a set of values


## API URL:

http://api.opensensorcloud.com

## AUTHENTIFICATION

To use the API you need to add X-ApiKey in the header with your API KEY.
The API Key is available from your  [profile page](http://opensensorcloud.com/user/me)

## GET DATAS

GET URL: http://api.opensensorcloud.com/device/<DEVICE_ID>

cUrl Example 
```shell
curl -i --header "Accept: application/json" 
--header "Content-Type: application/json" 
--header "X-ApiKey: 5707e849499b5fb1037515dac8db1bd1" 
-X http://api.opensensorcloud.com/device/536e6066a38184a1ce000001
```

## UPLOAD DATAS

### Post to a device

URL:
http://api.opensensorcloud.com/device/<DEVICE_ID>

Content:

An array of related feed measure. For each feed, there must be a either a data: field.
The data field contains a list of data, this list can contains one or more element.
Feeds are referenced eith by their ID or by ther name. 

Format exemple:

Single feed update, single value
```json
[{"name":"lum","data":[{"value":20}]}]
```
Single feed update, multiple values with time stamp

```json
[{"name":"lum","data":[
   {"value":20,"timestamp":12333338888},
   {"value":20,"timestamp":12333338888},
   {"value":20,"timestamp":12333338888}
   ]}]
```
Multiple feed update
```json
[
  {"name":"lum" ,"data":[{"value":  20}]},
  {"name":"temp","data":[{"value":99.0}]},
  {"name":"door","data":[{"value":true}]},

]
```
cUrl example with multiple feed update
> curl -i --header "Accept: application/json" --header "Content-Type: application/json" --header "X-ApiKey: 5707e849499b5fb1037515dac8db1bd1" -X POST -d '[{"name":"lum","value":"20"},{"name":"temp","value":"99"}]' http://api.opensensorcloud.com/device/536e6066a38184a1ce000001