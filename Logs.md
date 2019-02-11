**To be added**
Logs can be viewed in the **Log** page and are displayed sorted by time, where the topmost log line is the oldest and the lowest one the newest. 

![log](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/logs.png?raw=true)


Logs are pulled from the ROXconnector and saved to the internal database. Per default, logs are deleted from the database after one day.

**Warning!** Logs are deleted after a certain time (a day by default).

There are different types of logs: **Message logs** and **Service logs**. Message logs contain information about messages that were sent to a pipeline, with the following parameters:

* Message ID
* Service - the service the message is currently at
* Level - message Level
* Time - the time at which the Log was made