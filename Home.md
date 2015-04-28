# Getting started

* Start by cloning the repository
* Open the `binocularAPI.py` file and set your API key and client secret.
```
api_key = "[API_KEY goes here]"
client_secret = "[CLIENT SECRET GOES HERE]"
```
* Make sure your device have Internet connection
* Call the method `getDevicetypes()`

At this point you should have some JSON data presented in your terminal (or equivalent) comming from Binocular.

## In bash/terminal
In bash you can test the script (after editing credentials) by doing the following commands:

```
$ python
```
```
>>> import binocularAPI
```
```
>>> binocularAPI.getDevicetypes()
```

# Example of some API call

Get all devicetypes
```
>>> binocularAPI.getDevicetypes()
```

Get a device with the deviceId
```
>>> binocularAPI.getDevice("55f6b42d54b75359b88b5315")
```

Get data from many device ids
```
>>> binocularAPI.getDataFromManyDevices(["55f6b42d54b75359b88b5315", "55f6b42d54b75359b88b5316"])
```

Post some data by a deviceId. The data must conform to the,as specified in the Binocular cloud, data model.
```
>>> binocularAPI.sendData("55f6b42d54b75359b88b5315", {"MyVar":"MyVal"})
```

Post some flags by a deviceId. The flags must conform to the,as specified in the Binocular cloud, flag model.
```
>>> binocularAPI.setFlags("55f6b42d54b75359b88b5315", {"myFlag":"myFlagValue"})
```
# Data format

* Data must conform to definied datamodel in the Binocular cloud
* Flags must conform to definied flagmodels in the Binocular cloud

