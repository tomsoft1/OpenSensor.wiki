API Description

Concepts:

You need to understands the basic concept of OpenSensorCloud, based on three important items:
* Device : represent a physical device wheere your sensor reside
* Feed: represent datas from a sensor, feeds are connected to a device, a represents a set of values


## API URL:

http://api.opensensorcloud.com

## AUTHENTIFICATION

To use the API you need to add X-ApiKey in the header with your API KEY.
The API Key is available from your  [profile page](http://opensensor.myapp.fr)

## GET DATAS

## UPLOAD DATAS

> curl -i --header "Accept: application/json" --header "Content-Type: application/json" --header "X-ApiKey: 5707e849499b5fb1037515dac8db1bd1" -X POST -d '[{"name":"lum","value":"20"},{"name":"temp","value":"99"}]' http://localhost:4567/device/536e6066a38184a1ce000001