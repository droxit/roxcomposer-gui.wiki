Now that you have learned [how to write a service](https://github.com/droxit/ROXcomposer-gui/wiki/01-How-to-Write-a-Service) you will want to actually be able to use it with the ROXcomposer. \
For that, the service must first be found by the ROXcomposer and you will have to provide the connection parameters. \
You can either directly communicate with the composer via REST API, or use the GUI to facilitate the process of starting your service.

In this tutorial step you will learn about:

* [Service JSON Parameters](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Add-a-Service#service-json-parameters)
* [Start Service Using the REST API](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Add-a-Service#start-service-using-the-rest-api)
* [Start Service Using the GUI](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Add-a-Service#start-service-using-the-gui)

## Service JSON Parameters

Each service must have certain parameters before it can be started on the ROXcomposer. You can also add optional parameters that are used inside the service, but the following parameters are absolutely required for the service to run:

```
* ip: IPv4 address of service (four numbers between 0 and 255 separated by a dot, e.g. 12.13.14.15).
* port: Port number to be used (number between 0 and 65535).
* name: unique service identifier, all lowercase no whitespaces or special characters.
* path: absolute path to the service implementation
     or classpath: if you install your service as a python package you can provide the classpath 
```

These parameters must be saved in a `name_of_your_service.json` file in the following format:

```json
{
 "path": "path/to/file/name_of_your_service.py", 
 "params": {
     "ip": "127.0.0.1", 
     "port": 4010, 
     "name": "name_of_your_service"
 }
}
```

or, if you are using classpath:

```json
{
 "path": "path.to.your_service.YourServiceClass", 
 "params": {
     "ip": "127.0.0.1", 
     "port": 4010, 
     "name": "name_of_your_service"
 }
}
```

Intuitively, the `port` and `ip` keys specify port and IP address on which the service should be started, i.e. `http://127.0.0.1:4010` in this case. \
The `name` parameter contains a corresponding service name. \
**Attention!** The `name` of your service should not contain special characters or spaces. \
Using a `logging` parameter, you are able to define how logs should be handled. For example a subparameter `filename` will tell the ROXcomposer where to write the log to, and `level` indicates at which severity level the log should be written.

Here is an example with the logging parameters:

```json
{
     "path": "path/to/file/name_of_your_service.py", 
     "params": {
         "ip": "127.0.0.1", 
         "port": 4010, 
         "name": "name_of_your_service",
         "logging": {
             "logpath": "pipeline.log",
             "level": "DEBUG"
         }
    }
}
```


## Start Service Using the REST API

So far, you have the files `labelizer.py` (the service script) and `labeled_words.json` (the labels list that the labelizer uses) in your file system. \
Now, save a parameter JSON file (`labelizer.json`) with the services' parameters: 

`labelizer.json`:
```json
{
 "path": "path/to/file/labelizer.py", 
 "params": {
     "ip": "127.0.0.1", 
     "port": 4010, 
     "name": "labelizer", 
     "filepath": "/path/to/file/labeled_words.json"
 }
}
```

Now, to start your service you can use any framework to communicate with the ROXcomposer's REST API. Here is an example using the python request framework:

```python3
import json
import requests

# service parameters
labelizer_json = {
     "path": "/path/to/labelizer.py",
     "params": {
         "ip": "127.0.0.1",
         "port": 4010,
         "name": "labelizer",
         "filepath": "/path/to/file/labeled_words.json"
     }
}

# send request to start_service endpoint
response = requests.post("http://localhost:7475/start_service", data=json.dumps(labelizer_json),
              headers={"content-type": "application/json"})

# (optional) print the response
print(response.text)
```

Running this script should yield the following line:

`{"message":"service [labelizer] created"}`

## Start Service Using the GUI

For GUI use you can simply go to the services page and add a new service:

![create new service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/start_service/1_add_new_service.png)

And change the parameters to this:

![edit parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/start_service/2_edit_service.png)

Add a custom parameter for the label file:
![edit parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/start_service/3_add_custom_param.png)

Don't forget to save your changes. \
![save](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/start_service/4_save_changes.png)
This file will be saved in the GUI folder as `/services/labelizer.json`.

Now you can start your server by clicking the run-button.\
![start service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/start_service/5_start_service.png)


### Path vs. Classpath
---------------------

There are two ways for your services to be found by the composer:
you can either provide the full absolute path to the python file in your parameters JSON file, or a classpath.

#### Path

```
path: "absolute/path/to/service.py"
```

This is nice if you only develop a single service that is for your personal use. However, you might want to create a whole package with your custom services that you want to share with other users. Then, providing a classpath will be a lot more convenient.

#### Classpath

To make your package available as a python packe run the following lines in the location of your code:

```
make python-package
make install
```

Now you will be able to reference your service class in the parameters JSON file as follows:

```
classpath: "your_package.service.ServiceClassName"
```

## Actually Using the Service
Now your labelizer is running on the ROXcomposer, the next step would be to follow the [How to Build a Pipeline](https://github.com/droxit/ROXcomposer-gui/wiki/03-How-to-Build-a-Pipeline) tutorial to make a pipeline with our labelizer so that we can send and label some data.