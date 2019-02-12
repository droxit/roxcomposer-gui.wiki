Logs can be viewed in the **Logs** page and are displayed according to its receival date, i.e. the top most log line is the oldest and the lowest one the newest. 

![log](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/logs.png?raw=true)


Logs are pulled from the ROXconnector and saved to an internal database. Per default, **logs are deleted after one day**.

There are different types of logs: **Message logs** and **Service logs**. Message logs contain information about messages that were sent to a pipeline, with the following parameters:

* Internal message ID.
* Service - the service the message is currently at.
* Level - log level.
* Time - the time at which the log was made.

Service logs are sent by the ROXcomposer when services are being watched and contain information about the service's activity, e.g. when a message was received or dispached by that service. Service logs have the following parameters:

* Service - the name of the service
* Message - the message the service is sending (e.g. 'received' for when a message is received or 'started' when the service was started)
* Level - log level 