Now that you have learned [How to Write a Service](https://github.com/droxit/ROXcomposer-gui/wiki/01-How-to-Write-a-Service) you will want to actually be able to use it with the ROXcomposer. For that, the service must first be found by the ROXcomposer and you will have to provide the connection parameters.

### Finding the Service

There are two ways for your service to be found by the ROXcomposer - either through a python **classpath** or by using an absolute path.

If you want the service to be added through the **classpath**, you will have to add `labelizer.py` to the ROXcomposer library so that Python is able to find it. Use `pip3 show roxcomposer` to find the directory in which your operating system stores additional Python libraries.

You can simply use the **absolute path** to `labelizer.py`, too.

### Parameters

When the ROXcomposer finds `labelizer.py` it will also want a json file (`labelizer.json`) with the services' parameters. The parameters contain information on where the service runs, its unique name and (possibly) logging information. 

To run the labelizer you must first create a `json` file containing these parameters and add it to the roxcomposers' services folder. If you are using the GUI it will create this json for you (see [Adding the Parameters in the GUI](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service#adding-the-parameters-in-the-gui)).

`labelizer.json`:
```json
{
 "classpath": "roxcomposer.tests.classes.labelizer.Labelizer", 
 "params": {
     "ip": "127.0.0.1", 
     "port": 4010, 
     "name": "labelizer", 
     "filepath": "/path/to/file/labeled_words.json"
 }
}
```

The `classpath` can also be replaced with `path` and its value should be the absolute path to the python script. 

Depending on whether you want to use the cli or the GUI you will have to store this parameter file in a different directory.

### Adding the Parameters in the GUI

For GUI use you can simply go to the services page and add a new service:

![create new service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_write_a_service-create_service.png)

And change the parameters to this:

![labelizer parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_write_a_service-labelizer.png)

And save the changes.

Now you can start the labelizer and follow the [How to Build a Pipeline](https://github.com/droxit/ROXcomposer-gui/wiki/03-How-to-Build-a-Pipeline) tutorial.


/// old

Let's have a look on the `params` dictionary of a simple service.

```python3
params = {
    "ip": "127.0.0.1",
    "port": 4010,
    "name": "labelizer",
    "logging": {
        "filename": "pipeline.log",
        "level": "DEBUG"
    }
}
```

Intuitively, the `port` and `ip` keys specify port and IP address on which the service should be started, i.e. `http://127.0.0.1:4010` in this case. The `name` parameter contains a corresponding service name. Using a `logging` parameter, you are able to define how logs should be handled. In this case, all logs with severity level "DEBUG" are written to a "pipeline.log" file in project's main folder.