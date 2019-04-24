Once you have a pipeline ready for processing after [Building the Pipeline](https://github.com/droxit/ROXcomposer-gui/wiki/03-How-to-Build-a-Pipeline), you will want to actually send data and see what happens to it.

In the following tutorial step you will learn about:

* [Observation](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#observation)
* [How to Send a Message via GUI](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#how-to-send-a-message-via-gui)
* [How to Send a Message via REST API](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#how-to-send-a-message-via-rest-api)
* [Monitoring](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#monitoring)
* [Further Information](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#further-information)
* [Other Documentation](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message#other-documentation)

## Observation

Before you send anything to your service make sure you are **watching** the service of interest. Watching is a mechanism that makes the logs of the watched service visible. This means that you will not see any logs until you are watching a service that receives data. \

Being able to control which services you are watching allows you to have a clean log, which can be great for debugging when you only want to see logs of the service you are working on, or set some points of interest that log intermediate steps.

You can enable observation of a service either directly in the pipeline or on the service page.

![watching a service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/message/1_watch.png)

## How to Send a Message via GUI

Now, because we implemented the labelizer ourselves we know that it expects the input data to be json formatted:

```
{
    "document": "some string that should be labeled"
}
```

This is not a restriction that applies to every service, keep in mind that the message could be any string. \
If you are handling large amount of data the message might be a filepath to the file that should be processed, or a url to a webpage. \
You can get creative in how your pipeline communicates.

Now let's send the message "I like tomatoes" and see what happens with it in our labelizer

![send the message](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/message/2_send_message.png)

## How to Send a Message via REST API

The above example through REST API:
```python3
import json
import requests

message_text = {"document": "I like tomatoes"}
message_info = {"name": "labelizer_pipe", "data": message_text}

# send the message
response = requests.post("http://localhost:7475/post_to_pipeline", data=json.dumps(message_info),
                         headers={"content-type": "application/json"})
print(response.text)
```

This should yield a line similar to:
```
{"message":"pipeline initiated","message_id":"a5012259-089c-4b0b-b9c0-bc7df1e35e12"}
```

## Monitoring

To observe what happens with information inside a service we have **logging** and a **message status** overview. 

#### Logging

Logs can be viewed in the **Logs** page and are displayed according to its receival date, i.e. the top most log line is the oldest and the lowest one the newest. \
Logs are pulled from the ROXconnector and saved to an internal database. Per default, **logs are deleted after one day**.

There are different types of logs: **Service logs** and **System logs**. 

Service logs are sent by the ROXcomposer when services are being watched and contain information about the service's activity, e.g. when a message was received or dispached by that service. Service logs have the following parameters:

* Service - the name of the service
* Message - the message the service is sending (e.g. 'received' for when a message is received or 'started' when the service was started)
* Level - log level 

System logs do not have a defined structure and they are produced inside the ROXcomposer, e.g. when an exception is encountered or when a service crashes due to missing exception handling. 

#### Logging with the Labelizer

The labelizer produces logs at two points in the pipeline: once when the message is received, to state what the message was, and once at dispatch to show what happened to the message:

```python
self.logger.info("received message: {} ".format(msg))
```
and
```python
self.logger.info("dispatching message: {}".format(dispach_msg))
```

You could of course log any number of intermittent steps. Error logs will be displayed in a red font.

To view these logs, navigate to the logs page:

![logs](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/message/how_to_send_a_message-logs.png)

Now we can observe what happened to the message: it receives the labels "fruit" and "red". If an error had occurred we could also see it here.


#### Message Status

Lastly, you can see the status of a message in the messages page. Each message will have its own card here indicating whether it is being processed, has already been finalized or exited with an error.

![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/message/how_to_send_a_message-messages.png)

With this you can observe at which point in the pipeline the processing is currently happening or if your message has been lost in limbo because the last service it visited failed to process it correctly. You can also see how long the processing took so far and when the message was sent originally.

To view this additional information simply click on the message card and an information window will unfold beneath it:

![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/message/how_to_send_a_message-messages2.png)


## Further Information

Congratulations! You have completed the tutorial on how to use the ROXcomposer and wrote your first service! \
See [How to Contribute](How-to-Contribute) if you would like to add functionality or report a bug. 

## Other Documentation

There are multiple sources for documentation, visit the following pages to get docs of ROXcomposer, ROXconnector, REST API reference and JOTB service documentation:

* [ROXcomposer documentation](https://github.com/droxit/roxcomposer/wiki)
* [ROXconnector documentation](https://github.com/droxit/roxconnector/wiki)
* [REST API reference](https://github.com/droxit/roxcomposer/wiki/REST-API)
* [JOTB services documentation]() 
