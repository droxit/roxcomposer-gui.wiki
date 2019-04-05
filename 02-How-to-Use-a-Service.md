Now that you have learned [How to Write a Service](https://github.com/droxit/ROXcomposer-gui/wiki/01-How-to-Write-a-Service) you will want to actually be able to use it with the ROXcomposer. \
For that, the service must first be found by the ROXcomposer and you will have to provide the connection parameters.

### Starting the Service - Parameters

So far, you have the files `labelizer.py` (the service script) and `labeled_words.json` (the labels list that the labelizer uses) in your file system. \
To start the service on the ROXcomposer you must provide a **json file** (`labelizer.json`) with the services' **parameters**. The parameters contain information on where the service runs, its unique name and optional logging information. 

If you are using the GUI it will create this json for you (see [Adding the Parameters in the GUI](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service#adding-the-parameters-in-the-gui)). \
If you are using the cli create this json file and add it to the `/services/` directory of your ROXcomposer:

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

Intuitively, the `port` and `ip` keys specify port and IP address on which the service should be started, i.e. `http://127.0.0.1:4010` in this case. \
The `name` parameter contains a corresponding service name. \
**Attention!** The `name` of your service should not contain special characters or spaces. \
Using a `logging` parameter, you are able to define how logs should be handled. For example a subparameter `filename` will tell the ROXcomposer where to write the log to, and `level` indicates at which severity level the log should be written.

Here is an example with the logging parameters:

```json
{
    "ip": "127.0.0.1",
    "port": 4010,
    "name": "labelizer",
    "logging": {
         "filename": "pipeline.log",
         "level": "DEBUG"
}
```

If you are using the cli store this in the `/services/` folder of your roxcomposer directory. \
If you are using the GUI such a file will be automatically created when you add a service in the GUI, it will be stored in the `/services/` directory of the GUI.

### Adding the Parameters in the GUI

For GUI use you can simply go to the services page and add a new service:

![create new service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_write_a_service-create_service.png)

And change the parameters to this:

![labelizer parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_write_a_service-labelizer.png)

And save the changes. \
This file will be saved in the GUI folder as `/services/labelizer.json`.


### Path vs. Classpath
---------------------


Now you can start the labelizer and follow the [How to Build a Pipeline](https://github.com/droxit/ROXcomposer-gui/wiki/03-How-to-Build-a-Pipeline) tutorial.