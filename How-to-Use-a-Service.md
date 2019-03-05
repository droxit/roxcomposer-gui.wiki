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

The `ip` and `port` flags specify port and IP address on which the service should be run. The `name` parameter contains a corresponding service name. Using the `logging` parameters, you are able to define how logs should be handled. In this case, all logs with severity level "DEBUG" should be written to to a "pipeline.log" file.