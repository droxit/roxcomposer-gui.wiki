### Add to library

The last step is to add the Labelizer code to the ROXcomposer library so that Python is able to find it. Use `pip3 show roxcomposer` to find the directory in which your operating system stores additional Python libraries.

### Parameters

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

Intuitively, the `port` and `ip` keys specify port and IP address on which the service should be run, i.e. `http://127.0.0.1:4010` in this case. The `name` parameter contains a corresponding service name. Using a `logging` parameter, you are able to define how logs should be handled. In this case, all logs with severity level "DEBUG" are written to a "pipeline.log" file in project's main folder.