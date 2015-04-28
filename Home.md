# Getting started

* Start by cloning the repository
* Open the binocularAPI.py file and set your API key and client secret.
```
api_key = "[API_KEY goes here]"
client_secret = "[CLIENT SECRET GOES HERE]"
```
* Make sure your device have Internet connection
* Call the method `getDevicetypes()`

At this point you should have some JSON data presented in your terminal (or equivalent) comming from Binocular.

## In bash
In bash you can test the script (after editing credentials) by doing th following commands:

```
$ python
```
```
>>> import binocularAPI
```
```
>>> binocularAPI.getDevicetypes()
```
